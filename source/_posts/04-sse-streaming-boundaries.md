---
title: "逐字显示做完了，首字还是要等 12 秒：SSE 流式的五个边界"
date: 2026-11-30 12:00:00
categories: "知识库"
description: "流式不解决首字；单实例广播；done 必须在事务提交后；读超时看门狗。SSE 流式的五个边界。"
tags: ["SSE", "流式", "后端", "不报错的坑"]
copyright: true
---

> 「不报错的坑」系列第 4 篇。项目背景：政策问答知识库，文档审核发布后才可检索。前几篇讲「答案不对」，这篇讲「答案对了，但等待的方式不对」。

## 先说结论

用户要的是「回答像打字机一样逐字出现」。我们做了后端 SSE 增量流、前端打字机、断线回退轮询，演示效果很好。

但本地实测的第一个数字是：**首字 12.5 秒**。之后 1.5 秒内，可见文本从 3 字增长到 89 字。

也就是说，流式没有让回答变快，它只是让「等待」变得可见。前 12.5 秒花在检索、语义判定和模型首 token 上，和流式无关。

这篇记五个边界，都是上线前后容易忽略的。

## 边界一：首字延迟不在流里

SSE 只影响「第一个 token 之后」的体验。要优化首字，得拆开看：

- 检索（词法 + 向量 + 重排）；
- 语义相关性判定（一次独立的模型调用）；
- 模型首 token（TTFT）；
- 网络与代理缓冲。

当时的 12.5 秒里，检索和判定占了大头。流式改造前，用户同样等这么久，只是页面只有一个「正在等待回答…」，感知不到进度。

所以优化的顺序应该是：先量 TTFT 和各段耗时，再决定是并行检索、缓存 embedding、合并判定与精排，还是换更快的模型。**不要用「我们已经流式了」回答「为什么还是慢」。**

## 边界二：单实例内存广播

`AnswerStreams` 的实现很直接：按问题 ID 维护通道，worker 推送增量，SSE 连接订阅。

```java
// 单实例内存广播；多实例部署需要换成 Redis 之类的共享通道
private final Map<UUID, Channel> channels = new ConcurrentHashMap<>();
```

单实例部署没问题。多实例时：

- 只有真正领到任务的实例能推送；
- 另一台机器上的 SSE 连接收不到增量，会一直等到超时，然后回退轮询；
- 结果是**答案正确，但没有逐字效果**。

这不是 bug，是部署边界。接口和前端不用改，把 `AnswerStreams` 换成共享通道实现即可。但在那之前，负载均衡如果没做粘性会话，用户会随机体验两种模式。

另外两个细节：

- 通道结束后保留 60 秒，覆盖「回答刚结束、客户端才连上」；
- 单条回答最多缓存 64K 字符，超出后不再为后来的订阅补发，但仍继续推给已连上的订阅者。

## 边界三：`done` 必须在事务提交之后

这是最容易写错的一处。

`AnswerService.answer()` 带 `@Transactional`，模型调用也在事务里。如果 worker 在方法返回前就发 `done`，客户端立刻去读 `GET /questions/{id}`，可能读到 `RUNNING` 或还没有段落——「明明说完成了，详情却是空的」。

所以收尾放在事务方法返回之后：

```java
boolean handled = answers.answer(job.questionId());
jobs.succeed(job.id(), token);
// 只有真正执行了这条问题的 worker 才收尾增量流；重复领取不能把别人的流关掉
if (handled) {
  finishStream(job.questionId());
}
```

`finishStream` 再读一次问题状态，只有 `SUCCEEDED` / `FAILED` 才发 `done`，否则发 `fail` 让客户端回退轮询。

代价是：模型调用还在事务里，流式把等待时间拉长到网关输出时间，一个回答会占用数据库连接更久。当前 worker 并发 2、连接池 10，够用；并发再提高，应该先把模型调用移出事务。

## 边界四：`HttpClient` 的超时只覆盖到响应头

这个坑很隐蔽。`HttpRequest.timeout(...)` 的语义是「等到响应头」，不是「读完整个响应体」。流式响应头很快返回，之后上游如果卡住不发数据，`readLine()` 会一直阻塞，worker 线程就被挂住了。

JDK 的 `HttpClient` 没有现成的「读超时」，只能自己包一层：

```java
private static final class GuardedBody extends FilterInputStream {
  private final ScheduledFuture<?> guard;

  GuardedBody(InputStream body, Duration timeout) {
    super(body);
    this.guard = WATCHDOG.schedule(() -> {
      try { close(); } catch (IOException ignored) { }
    }, timeout.toMillis(), TimeUnit.MILLISECONDS);
  }

  @Override
  public void close() throws IOException {
    guard.cancel(false);
    super.close();
  }
}
```

到点关闭响应体，`readLine()` 抛 `IOException`，上层归一化成「网关不可达」，不会让 worker 永久卡死。正常读完时 `close()` 会取消看门狗，不留定时任务。

SSE 服务端还有一层：`SseEmitter(0L)` 关掉 MVC 自带超时，改由控制器自己的 120 秒 deadline 收尾；每 15 秒写一行注释心跳，避免 nginx 之类的代理把安静的长连接掐掉。

## 边界五：未闭合的 Markdown，和「预览不是答案」

逐字显示时，模型还没输出完，`**`、反引号、列表符号都可能只出现一半。页面上会短暂看到原始标记，结束后才渲染正常。

这是「边生成边按 Markdown 解析」的固有限制。可以接受，也可以先按纯文本显示、结束后再解析；但不要为了消掉这一瞬间的 `**` 去做复杂的增量 Markdown 解析器。

更重要的是：**逐字区域只是预览，不是答案。**

- `done` 之后，前端仍要读一次 `GET /questions/{id}`，拿段落、引用和证据有效性；
- 读到正式段落前，等打字机把剩余文本追上，再替换，避免「最后一下跳字」；
- 生成期间来源被撤回或权限变化，后端会丢弃结果，前端可能在预览后看到失败状态——这是正确行为，不能把预览当成最终回答；
- 网关忽略 `stream` 直接返回整段 JSON 时，适配器把整段作为一次增量下发，打字机靠 800ms 追赶窗口追平，不会长时间落后。

## 上线检查清单

- [ ] 首字耗时是否单独埋点？不要只统计「回答总耗时」。
- [ ] 多实例部署时，SSE 是否有共享通道或粘性会话？否则会随机退化为轮询。
- [ ] `done` 是否在事务提交后发出？重复领取任务的 worker 会不会关掉别人的流？
- [ ] 流式读取是否有总时限看门狗？`HttpRequest.timeout` 不够。
- [ ] 代理是否缓冲 SSE？心跳间隔是否小于代理空闲超时？
- [ ] 前端是否把预览当最终答案？`done` 后有没有再读详情？
- [ ] 生成中来源变化时，前端能否正确回退到失败/重新等待？

## 最后

流式解决的是「感知延迟」，不是「真实延迟」。把这两件事分开量，才不会在一个已经很快的系统上继续加动画，也不会在一个首字 12 秒的系统上宣称「我们已经优化了等待」。

> 系列其他篇见 [系列索引](/web-blog/knowledge-base/)。
