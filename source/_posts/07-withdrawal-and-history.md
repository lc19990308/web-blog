---
title: "撤回一份文档后，历史回答该不该消失？"
date: 2026-11-30 15:00:00
categories: "知识库"
description: "撤回是授权事件不是删除；历史回答按实际投喂证据整段屏蔽；旧引用统一 404。"
tags: ["权限", "发布", "审计", "不报错的坑"]
copyright: true
---

> 「不报错的坑」系列第 7 篇。项目背景：政策问答知识库，文档审核发布后才可检索。这篇讲这个系统最特有的部分：发布、撤回、权限与历史回答的交界。

## 先说结论

一个回答引用了 A 和 B。半年后 B 被撤回。整段回答消失，还是只删 B 的引用？如果 A 还在，能不能保留回答、只去掉 B？如果用户已经失去空间权限呢？管理员呢？

我们的规则是：**撤回不是删除，是授权事件；历史回答按「段落依赖的全部证据」整体屏蔽，而不是按页面上的引用逐条删。**

这句话听起来保守，但它是目前能同时满足「可审计、不泄露、可重新发布」的做法。

![撤回与历史回答的授权边界](/web-blog/images/knowledge-base/withdrawal-history.png)

图：发布指针、撤回水位与历史读取的三段关系。

## 1. 撤回不删数据，只清指针

`withdraw` 只做三件事：清空当前发布指针、递增发布代次、写审计。文档、快照、发布记录都保留。

```java
UPDATE space SET current_publication_id = NULL,
                 publication_epoch = publication_epoch + 1,
                 state_version = state_version + 1,
                 updated_at = now()
WHERE id = :space
```

`last_withdrawal_epoch` 由数据库触发器记录：

```sql
CREATE TRIGGER space_withdrawal_epoch
  BEFORE UPDATE OF current_publication_id ON space
  FOR EACH ROW
  WHEN (OLD.current_publication_id IS NOT NULL AND NEW.current_publication_id IS NULL)
  EXECUTE FUNCTION record_space_withdrawal_epoch();
```

为什么用触发器而不是应用层再写一条 SQL？因为滚动升级时，旧实例可能还在写指针；触发器保证「只要指针被清空，水位一定被记录」。

正常发布消耗一个代次并插入 `space_publication` 行；撤回消耗一个代次但不插行。V12 迁移回填历史数据时，把「代次出现空洞」一律当作撤回保守处理。这个细节很重要：**代次不是版本号，是授权边界。**

## 2. 当前发布指针是唯一真相

搜索和问答只认 `space.current_publication_id`；草稿、「审核通过」标记、空间版本号、索引里的「已发布」标记都不算。

撤回后：

- 普通用户的搜索、文档详情、旧引用返回 404；历史会话仍可打开，但依赖撤回来源的段落 `MASKED`；新提问不会返回撤回内容；
- 管理员还能用 `source=latest` 检索已撤回快照、预览或下载文档，响应里 `contentSource=WITHDRAWN`；
- 但管理员的**历史引用**仍然 404，历史段落仍然 `MASKED`。

最后一条很容易被误解：管理员不是「什么都能看」，只是绕过了空间成员关系；发布代次、撤回水位、当前快照这三道检查仍然生效。

正常发新版本不等于撤回：只要被引用的文档版本仍在当前快照里，且没有新的撤回水位，旧引用可以继续读；一旦发生撤回，水位之前的代次全部失效，即使后来重新发布同一文档，旧引用也不会复活。

这也是本项目里最容易写错的地方：**文档预览的授权路径，和历史回答的授权路径，不是同一条。**

## 3. 历史回答要过四道检查

`paragraphStillAuthorized` 对每个段落做判断。简化后的关键谓词是：

```sql
-- 外层是 answer_paragraph p；这里只保留历史授权的关键谓词
AND NOT EXISTS (
  SELECT 1 FROM paragraph_evidence e
  JOIN model_call_evidence v ON v.call_id = e.call_id AND v.ordinal = e.ordinal
  JOIN space s ON s.id = v.space_id
  LEFT JOIN space_member m ON m.space_id = s.id AND m.user_id = :user AND m.can_read
  LEFT JOIN space_publication source_pub
    ON source_pub.id = v.publication_id
   AND source_pub.space_id = s.id
   AND source_pub.epoch = v.epoch
   AND source_pub.epoch > s.last_withdrawal_epoch
  LEFT JOIN space_publication current_pub
    ON current_pub.id = s.current_publication_id
  LEFT JOIN space_snapshot_document sd
    ON sd.snapshot_id = current_pub.snapshot_id
   AND sd.space_id = s.id
   AND sd.document_version_id = v.document_version_id
  WHERE e.paragraph_id = p.id
    AND ((m.user_id IS NULL AND NOT EXISTS (
           SELECT 1 FROM user_role r
           WHERE r.user_id = :user AND r.role = 'SYSTEM_ADMIN'
         ))
         OR source_pub.id IS NULL
         OR sd.document_version_id IS NULL)
)
```

四道检查：

1. 段落属于当前用户；
2. 用户仍是空间成员，或系统管理员；
3. 证据的发布代次晚于最近一次撤回水位；
4. 证据的文档版本仍在当前发布快照里。

任何一条不满足，整段 `MASKED`，只返回段落 ID、状态和通用原因 `SOURCE_UNAVAILABLE`；不返回正文、来源名称、引用 ID 或摘要。

`NO_EVIDENCE` 段落没有证据依赖，所以不受影响；它本来就不含来源。

## 4. 为什么整段屏蔽，而不是只删一条引用

因为模型一次调用看到的是 A 和 B，落库的 `paragraph_evidence` 是「实际投喂的全部资料」，不只是页面最终展示的 `citation`。

例子：

- P1 的输入是 A、B，页面只引用 A；
- P2 只看 C；
- 撤回 B 后，P1 整段屏蔽，P2 保留。

你无法从生成文本可靠反推「哪句话用了 B」，所以只能按实际投喂的证据包整体处理。想做到更细粒度，必须在生成时分组投喂，让每个段落只依赖一组证据——这是设计目标，不是当前实现。

这也解释了为什么「只删 B 的引用、保留回答」是错的：正文可能仍然包含 B 的结论，只是页面上不再标注。

## 5. 旧引用为什么返回 404，而不是 403 或跳转

`GET /citations/{id}` 和 `/content` 先找 citation，再校验段落授权；任一不通过统一 404：

```java
if (!target.ownerId().equals(user.id())) throw ApiException.notFound();
if (!questions.paragraphStillAuthorized(target.paragraphId(), user.id())) {
  throw ApiException.notFound();
}
```

三个原因：

- 403 会泄露「这条引用存在，只是你没权限」；
- 跳转到当前可读文档，等于用新权限洗白旧引用；
- 404 让「找不到」和「无权限」不可区分，符合不泄露存在性的要求。

## 6. 撤回与切版的竞态

撤回请求必须带 `expectedPublicationId` 和原因。如果管理员打开页面后，另一个发布先成功，撤回返回 `409 PUBLICATION_CHANGED`，刷新后重新确认当前发布；如果撤回先赢，未终结的申请和延迟任务都被取消，旧任务不能复活空间。

生成过程中撤回或切版，`AnswerService` 在落库前会再校验一次；不通过就丢弃本次结果，问题终态 `FAILED` / `failureCode=CONTEXT_CHANGED`，用户重新提问。不会把跨越授权边界的回答写进历史。

撤回也不需要等索引清理：搜索在检索前限定授权和当前快照，返回前再校验；旧索引或缓存不会让内容复活。

## 7. 还没修完的粒度问题

当前 `paragraphStillAuthorized` 检查的是 `paragraph_evidence` 的全部证据，而 `selectEvidence` 默认取 10 条，最终引用可能只有 2–3 条。于是：

> 撤回一份没有被引用的候选文档，也会让整段回答消失。

这跟第 4 节的「整段屏蔽」不是一回事：第 4 节是「模型确实看过 B」，当前这个是「B 只是陪跑候选」。方案里已经定了改为只检查被 `citation` 引用的证据，没有 citation 的旧数据回退到全部证据；代码还没改。

这也是这个项目最值得继续投入的地方：**屏蔽单位越接近「模型实际依赖」，历史回答就越不会误伤。**

## 自检清单

- [ ] 撤回是否只清指针、递增代次、写审计，不删文档/快照/发布记录？
- [ ] `last_withdrawal_epoch` 是否由数据库触发器维护，能覆盖滚动升级？
- [ ] 历史读取是否同时检查成员、撤回水位、当前快照？
- [ ] `MASKED` 响应是否不含正文、引用 ID、来源名称、摘要？
- [ ] 旧引用是否统一 404，不跳转、不返回 403？
- [ ] 管理员边界是否明确：只绕过成员关系，不绕过发布/撤回/快照？
- [ ] 撤回与切版竞态是否用 `expectedPublicationId` + 409 处理？
- [ ] 生成中撤回是否 `CONTEXT_CHANGED`，不落库？
- [ ] 屏蔽粒度是否按「实际投喂证据」而不是「页面引用」？

## 最后

撤回是授权事件，不是删除事件。历史回答该不该消失，最终取决于你把「回答依赖什么」定义得多诚实：只算页面上的引用，就会泄露；算上模型实际看过的全部证据，就会误伤；两者之间的取舍，才是这个模块真正的设计。

> 系列其他篇见 [系列索引](/web-blog/knowledge-base/)。
