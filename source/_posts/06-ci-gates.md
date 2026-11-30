---
title: "CI 绿了，产物却没上传：分支保护与 main/master 的连环坑"
date: 2026-11-30 14:00:00
categories: "知识库"
description: "私有仓库无分支保护；required check 是 job 名；改名后产物条件失效。CI 门禁的连环坑。"
tags: ["CI/CD", "GitHub Actions", "工程实践", "不报错的坑"]
copyright: true
---

> 「不报错的坑」系列第 6 篇。项目背景：政策问答知识库的代码仓库。前五篇在代码里，这篇在流程里：CI 门禁不是打开一个开关，而是仓库权限、分支保护、工作流三者对齐。

## 先说结论

给一个单人维护的仓库接 GitHub Actions，最容易犯的错是「以为配了 workflow 就有门禁」。实际要过三层：

1. 仓库套餐是否支持分支保护；
2. required checks 的名字是否和 job 对得上；
3. 工作流里的分支名是否和默认分支一致。

我们在这三层各踩了一次。最后一次最安静：**CI 全绿，构建也成功，产物却没有上传**。

## 坑一：私有仓库不支持分支保护

仓库一开始是 private。想开「合并前必须通过检查」，结果分支保护和 Rulesets 两种 API 都返回 403（当时的 GitHub Free 套餐）：

```
Upgrade to GitHub Pro or make this repository public
```

按当时的套餐规则，GitHub Free 的私有仓库不提供分支保护。要拿到门禁能力，只有两条路：升级套餐，或把仓库转为 public。

我们选了后者。公开前做了一轮 HEAD 级脱敏：

- 文档里的本机数据库用户名改成 `your_db_user`；
- E2E 证据里的绝对路径改成 `<repo>`，逐行保持合法 JSON；
- 原型 mock 里的真实姓名、邮箱改成虚构示例；
- `git grep` 复核，确认当前树里没有真实姓名、本机用户名和 `/Users/` 路径。

无论如何，更稳妥的做法是从第一次提交起就不把密钥、真实数据、本机路径写进仓库；「以后开源再清理」的代价比想象中大。

## 坑二：required checks 的 ID 是 job 名

分支保护里勾选的状态检查，context 就是 workflow 里的 job `name`：

```yaml
jobs:
  quality:
    name: 质量门禁 + 打包
```

保护规则里填的是 `质量门禁 + 打包`、`质量门禁 + 构建`。这两个字符串一旦改名，PR 会永远停在「等待未出现的检查」——不是失败，是**一直等**。

我们后来把这条写进了维护说明：**改 job 名必须同步改分支保护规则。** 反过来，新增 job 如果也想作为门禁，要先把名字加进 required checks，否则它红了也不拦合并。

另外，单人仓库没有开「必须人工 review」：自己给自己 review 会卡死合并。门禁只依赖状态检查，这是有意的取舍，不是漏配。

## 坑三：`enforce_admins` 之后，直推也会被拒

保护规则默认可能允许管理员绕过。我们打开了 `enforce_admins=true`，然后拿一个探针提交直推 `master`：

```
remote: error: GH006: Protected branch update failed for refs/heads/master.
remote: - 2 of 2 required status checks are expected.
! [remote rejected] HEAD -> master (protected branch hook declined)
```

这正是想要的效果：管理员也必须走 PR。流程固定为：

```sh
git checkout -b feat/xxx
git commit -am "feat: ..."
git push -u origin feat/xxx
gh pr create --fill
# 等两条检查变绿
gh pr merge --squash --delete-branch
```

应急直推只能临时把 `enforce_admins` 置回 false，推完恢复，并记录原因。这个口子必须写清楚，否则下次有人为了快，会悄悄关掉保护。

## 坑四：首跑红灯，是用例落后于实现

CI 第一次跑，后端红在 `PublishingAndWithdrawalIT:312`：

- 用例期望：撤掉管理员的空间成员关系后，引用详情返回 404；
- 实际：返回 200。

第一反应是「代码有 bug」。只读核对后发现，`QuestionRepository.paragraphStillAuthorized` 里对 `SYSTEM_ADMIN` 有显式放行，用例自己的注释也写着「检索已按管理员口径放开」，而且这个已知失败早就记录在变更文档里。

也就是说：**是用例断言落后于实现，不是代码 bug。**

CI 作为门禁，必须让用例反映当前语义。处理方式是：

1. 管理员段落改为按「放行」断言：撤权/加回两种状态下，引用预览、原件、空间检索都应为 200；
2. 新增普通成员对照场景：成员在时 200，删除成员关系后预览/原件 404，段落变 `MASKED`；
3. 补两个测试辅助方法 `grantMembership` / `revokeMembership`，满足 `granted_by` 非空约束。

当时改完 128 项全过。这件事的价值不是「修了一个红灯」，而是逼团队明确：**这条用例到底在保护哪个产品语义。** 如果语义要改，代码和用例一起改；如果语义不改，用例必须跟上。

## 坑五：Actions 版本与 E2E 的边界

首跑日志提示 Node 20 已弃用，于是统一升级到当时的最新主版本：

- `actions/checkout@v7`
- `actions/setup-java@v6`
- `actions/setup-node@v7`
- `actions/upload-artifact@v7`

升级后后端 CI 1 分 30 秒、前端 1 分 12 秒，日志里不再有弃用提示。

E2E 没有进流水线，原因是硬依赖：

- 本机 `initdb` / `postgres` / `psql`；
- 本机 Chrome；
- 隔离栈里用 `mvn -o` 离线构建后端。

直接搬到托管 runner 上会失败。要纳入，得先把离线构建改成带缓存，再另开一个 workflow。**不是所有本地能跑的测试都该塞进 CI；先解决环境依赖，再谈门禁。**

## 彩蛋：工作流还在找 `main`

这是写这篇文章时重新核对代码发现的，也是标题的由来。

默认分支从 `main` 改成了 `master`，workflow 的触发已经改了：

```yaml
on:
  push:
    branches: [master]
```

但产物上传的条件当时还是旧的：

```yaml
- name: 上传 jar（仅 main）
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  uses: actions/upload-artifact@v7
```

push 到 `master` 时，`github.ref` 是 `refs/heads/master`，条件永远为 false。于是：

- CI 绿；
- 构建成功；
- 产物**静默不上传**；
- 没有任何报错，因为「跳过上传」是合法结果。

注释和 step 名也还写着「仅 main」。之前验证过的 `backend-jar-8dcc048`、`frontend-dist-8dcc048` 是在改名之前跑出来的，改名之后没有新的产物。

写完这篇后，这个条件已经改成按仓库默认分支判断，并补了变更记录；下面保留当时的写法与修复。修复本身只是一行：

```yaml
# 当时
if: github.event_name == 'push' && github.ref == 'refs/heads/main'

# 修复后：不再写死分支名
if: github.event_name == 'push' && github.ref_name == github.event.repository.default_branch
```

但它说明了一件事：**CI 的「绿」只代表跑过的步骤成功，不代表你以为会发生的步骤真的发生了。** 产物、缓存、部署这类「成功时才有副作用」的步骤，要有独立的验收：下载一次 artifact，或者检查它的存在。

## 上线检查清单

- [ ] 仓库套餐是否支持分支保护？不支持时，是升级还是转 public？
- [ ] 转 public 前是否做了全历史扫描？只清 HEAD 不够。
- [ ] required checks 的 context 是否与 job 名完全一致？
- [ ] 改 job 名/默认分支后，是否同步改了保护规则和工作流条件？
- [ ] `enforce_admins` 是否开启？应急直推的口子是否有记录？
- [ ] 首跑红灯时，先判断「用例落后」还是「代码 bug」，不要直接改实现。
- [ ] Actions 是否还有 Node 20 弃用提示？
- [ ] E2E 进 CI 的前置依赖是否真的能在 runner 上满足？
- [ ] 产物/缓存/部署步骤是否有独立的「存在性」验收？

## 最后

CI 门禁的价值不是「多跑几条命令」，而是把「我们认为的规则」变成「合并时必须满足的条件」。规则写错时，它不会报错，只会安静地放行——和这个系列前面几篇的坑一样。

> 系列其他篇见 [系列索引](/web-blog/knowledge-base/)。
