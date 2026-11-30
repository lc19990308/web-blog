---
title: "向量召回扫了 2000 块，但候选不是按相关度选的"
date: 2026-11-30 10:00:00
categories: "知识库"
description: "ORDER BY id LIMIT 2000 把语义检索变成抽样；切块、重索引与 pgvector 升级顺序。"
tags: ["RAG", "向量检索", "pgvector", "不报错的坑"]
copyright: true
---

> 「不报错的坑」系列第 2 篇。项目背景：政策问答知识库，文档审核发布后才可检索。上一篇写引用怎么失真，这一篇写召回怎么在语料变大后悄悄退化。

> 数据快照：文中 45 块、16 份文档 67 块等数字来自 2026-11-25 至 11-28 的验收与重索引记录，不代表当前库。

## 先说结论

我们的向量召回曾经长这样：

```sql
SELECT ... FROM document_chunk c
WHERE c.embedding IS NOT NULL
ORDER BY c.id
LIMIT 2000
```

然后在 JVM 里算余弦，取最相似的 60 条。45 个文本块时，Recall@20 是 100%，看起来完全正确。

问题在于：`ORDER BY c.id` 是按 UUID 排序，不是按相似度。块数少于 2000 时，它只是「取全量再排序」，顺序无所谓；一旦超过 2000，数据库先任意截断 2000 块，再由应用排序——**排序是对的，但候选集已经是抽样**。没有日志、没有指标、接口也不会报错。

按当时 4000 字/块的切法，要很大的语料量才触顶；切成 800 字/块后，按每份几万字粗算，几十份就可能越过 2000。

## 一个不会报错的截断

这段逻辑的坑在于「两种模式长得像」：

```java
boolean ann = vectors.ann();
int limit = ann ? VECTOR_TOP : VECTOR_SCAN_LIMIT; // 60 / 2000
```

- 有 pgvector：数据库按 `<=>` 取最近 60 条，正确；
- 没有 pgvector：应用内余弦，先取 2000 条，再排序取 60 条。

2000 以内，两者召回的是同一批候选（近似索引可能有少量排序差异），测试能过；超过 2000，后者开始漏召回，但返回结构、字段、排序都没变。你只能通过「本来该答对的问题开始答错」间接发现它。

我们后来补了三个指标：

- `aiqa.retrieval.vector.mode`：1 = ann，0 = memory；
- `aiqa.retrieval.vector.scanned`：本次实际取回多少候选；
- `aiqa.retrieval.vector.truncated`：memory 模式触顶次数。

第三个是告警项。**降级可以接受，降级不可见不可接受。**

## 4000 字块配 1024 维向量，语义被平均掉了

另一个当时没想清楚的问题：块太大。

4000 字的制度文档可能包含「报销时限 + 住宿标准 + 审批流程」三件事，压成一个 1024 维向量，语义被平均；检索命中后，整块 4000 字进 prompt，模型还要自己找哪一句相关。

改成 800 字窗口、120 字重叠：

```java
int end = Math.min(start + maxChunkLength, body.length());
if (end < body.length()) {
  int lineBreak = body.lastIndexOf('\n', end - 1);
  if (lineBreak > start + maxChunkLength / 2) {
    end = lineBreak + 1;
  } else if (Character.isHighSurrogate(body.charAt(end - 1))) {
    end--;
  }
}
// 下一块回退 overlap 个字符，避免条款被窗口边界切断后两侧都读不完整
start = Math.max(start + 1, end - chunkOverlap);
```

三个细节：

1. 优先在换行处切，避免把一句话劈开；换行太靠前时按硬窗口切；
2. 代理对不能从中间切断，否则 emoji 或生僻字会变成乱码；
3. 重叠区间不改变 `source_location`，引用定位仍指向原页/原行。

但切块规则一改，**旧块不会自动消失**。新问题会同时召回新旧两种切法，同一段政策出现两次。必须按空间重索引：

```sh
POST /api/v1/spaces/{spaceId}/reindex
```

重索引是「先删后插」的单事务，期间该空间检索为空，要放维护窗口。历史引用不受影响，因为 `model_call_evidence` 存的是冻结文本副本，不是对当前块的引用。

这里还有一个反直觉的验证结论：开发库重索引后，16 份文档只有 67 块，最大块 154 字——语料本身太短，根本没触发 800 字窗口。也就是说，**重索引成功不等于切块逻辑被验证过**；窗口、重叠、代理对边界得靠构造长文本的单测覆盖。

## pgvector 接进来：双写、降级、维度

允许安装 pgvector 后，方案是「新旧并存、可回退」：

```sql
-- 独立迁移目录 db/migration-pgvector，只有 pgvector profile 才加载
CREATE EXTENSION IF NOT EXISTS vector SCHEMA public;

ALTER TABLE document_chunk ADD COLUMN embedding_vec vector(1024);

UPDATE document_chunk
SET embedding_vec = embedding::vector(1024)
WHERE embedding IS NOT NULL;

CREATE INDEX ix_document_chunk_embedding_vec
  ON document_chunk USING hnsw (embedding_vec vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);
```

几个刻意的选择：

- **独立迁移目录 + profile**：扩展没装的环境不能因为迁移失败而起不来；
- **`real[]` 旧列保留一个版本周期**：回退时不用重建数据；
- **写入双写**：`DocumentRepository` 同时写 `embedding` 和 `embedding_vec`；
- **启动时检测**：`VectorIndex` 同时检查列和扩展，缺一就回 memory，并打日志、写指标；
- **维度硬编码 1024**：和当前嵌入模型绑定，换模型必须清空重建这一列。

检索侧按模式切换：

```sql
-- ann
ORDER BY c.embedding_vec <=> CAST(:queryVec AS vector)
LIMIT 60

-- memory
ORDER BY c.id
LIMIT 2000
```

`EmbeddingClient.vectorLiteral` 把两套格式化收敛到一处：`real[]` 用 `{...}`，pgvector 用 `[...]`。之前两边各写一份，很容易出现「写入成功、查询报错」的格式不一致。

## 升级那天，旧实例把新列写没了

这是整个改造里最值得写进运维手册的一次事故。

开发库和新代码共用同一个数据库，但还有一个**改造前启动的旧实例**在跑。迁移加好了 `embedding_vec` 列，新实例也开始双写；重索引时，旧实例的 worker 抢到了 `INDEX_DOCUMENT` 任务，按旧 SQL 写入——只写 `embedding`，不写 `embedding_vec`。

结果：24 个新块缺 `embedding_vec`。ANN 检索按 `embedding_vec IS NOT NULL` 过滤，这些块直接消失。页面不报错，只是「有些文档检不到」。

回填 SQL 很简单：

```sql
UPDATE document_chunk
SET embedding_vec = embedding::vector(1024)
WHERE embedding IS NOT NULL AND embedding_vec IS NULL;
```

真正要改的是升级顺序：

1. 先停掉所有旧实例，至少先停 worker；
2. 跑迁移与历史回填；
3. 确认 `embedding` 非空的行里 `embedding_vec` 也非空；
4. 再启用新版本 worker。

并把这个计数接进巡检：

```sql
SELECT count(*) FROM document_chunk
WHERE embedding IS NOT NULL AND embedding_vec IS NULL;
```

它应该恒为 0。不为 0 就说明有旧代码在写、或者回填没跑完。

## 自检清单

- [ ] 向量候选的取数上限是否显式写在代码/配置里，而不是隐式的 `LIMIT 2000`？
- [ ] 超限时是否有 `truncated` 指标和告警？
- [ ] 切块规则变更后，是否安排了重索引维护窗口？
- [ ] 重索引脚本是否按空间串行、记录进度、可重跑？
- [ ] 旧切块与新切块是否可能同时被召回？有没有 `chunker_version` 之类的标记？
- [ ] pgvector 不可用时，启动日志和指标是否能看出当前是 ann 还是 memory？
- [ ] 升级时是否先排空旧 worker，再跑迁移与回填？
- [ ] 嵌入模型维度变更时，是否有「清空重建」的明确步骤？

## 最后

向量检索的坑大多不是「算错了」，而是「只算了一部分」。余弦相似度本身不会骗你，但候选集被悄悄截断时，结果看起来仍然很像真的。

> 系列其他篇见 [系列索引](/web-blog/knowledge-base/)。
