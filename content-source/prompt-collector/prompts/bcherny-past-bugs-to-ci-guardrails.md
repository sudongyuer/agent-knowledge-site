---
title: "老项目（brownfield）提质量：翻历史所有 bug 和回归，用类型/lint/CI 护栏爬坡覆盖 90% 的过去故障"
category: 测试
tags:
- 测试
- 复盘沉淀
- 验证/自审
author: "Boris Cherny（@bcherny，Claude Code 创始人）"
source_url: https://x.com/bcherny/status/2136639215517786301
date: '2026-12-28'
id: bcherny-past-bugs-to-ci-guardrails
additional_sources:
- https://x.com/bcherny/status/2136982002243101156
variants:
- "@kyleryan（2026-12-27）：迁移到数据/dbt 项目，喂给它历史上所有「为什么这个数字不对」的工单和 Slack 道歉记录，让它写成测试集。"
status: active
---


## 解决什么问题
接手或长期维护一个已经跑了很久的老项目（**brownfield codebase**，棕地代码库；大白话就是已有历史包袱、不是从零新建的项目），不知道该先补哪些测试和规范时用。与其凭空猜要写什么测试，不如直接让 agent 翻仓库的 Git 历史、回归记录和过往 bug，把「踩过的坑」批量变成廉价、永久生效的 CI 护栏（优先用类型和 lint 规则）。

这里有个词 **hill climb（爬山/爬坡优化）**：大白话就是一轮一轮迭代改进——先加一批最简单、收益最高的护栏，统计能拦住多少比例的历史 bug，再针对漏网的继续补，直到接近目标覆盖率。

## Prompt
原文（Boris Cherny，英文）：
```text
Look at every past bug and regression, and implement the ci checks that would have prevented them. Prefer simple checks like using types and lint rules where possible. Make sure your fixes are robust and won’t quickly regress as the codebase evolves. Hill climb until you find the guardrails that would have prevented 90% of past breakages.
```

中文大意：查看过去每一次 bug 和回归记录，实现原本可以阻止它们的 CI 检查。尽量优先用简单的检查（比如类型约束和 lint 规则）。确保这些检查足够稳健，不会随着代码库演进而很快失效。持续迭代优化（hill climb），直到找到能阻止 90% 历史故障的护栏组合。

通用增强版（本库整理，非原文）：
```text
请分析本仓库过去一段时间的 bug 修复和回滚历史（git log 中的 fix:/revert 提交、issue 或回归记录），为反复出现或高代价的故障补齐 CI 护栏：
1. 优先顺序：静态类型约束 > lint 规则 > 快速单元/集成测试，尽量保持检查简单、运行快、不会随代码演进轻易误报或失效。
2. 逐条说明：这条护栏对应哪个具体历史 commit/PR 的故障，以及为什么它能在故障合入前就拦住。
3. 持续迭代（hill climb），尽量覆盖尽可能高比例的历史故障（目标 90%，如果某类故障无法做成静态检查，单独列出来说明原因）。
4. 对每条新增护栏，验证在还原对应历史 bug 时它确实会失败，且在当前主分支全部通过。
```

## 已知坑 & 评论区改进
- 作者实测数据（Boris Cherny 原文）：Claude 很难真跑到 90%，但在 Claude Code 自己的代码库上跑了一整晚，很轻松就覆盖了 **30%–40%** 的历史故障——把目标设高（90%）能逼着它往深里挖，但心里要有合理预期。
- 评论区（[@Momentwright](https://x.com/Momentwright/status/2137315838910697611)）：跑完拿到 30%–40% 之后，最有价值的追问其实是看「**剩下 60% 没法做成 CI 检查的回归都是哪类问题**」，那往往暴露了架构或观测盲区。
- 评论区（[@kyleryan](https://x.com/kyleryan/status/2137218489483993457)）：这个思路不仅适合业务代码，也很适合数据工程 / dbt 项目——把以前「为什么这个指标数字不对」的工单和 Slack 道歉记录喂给它，每条都能变成一条数据校验测试。
- 评论区（[@WeiWang_AI](https://x.com/WeiWang_AI/status/2137332736251814107)）：把旧 bug 账本转化成低成本永久检查，本质上是在补齐团队一直没写的评估集（eval suite）。
- 本库提醒：在大仓库上全量扫历史很耗 token 和时间，建议先限定时间范围（如最近 6 个月或最近 200 个 fix/revert 提交）试跑一轮，确认产出质量再放开。

## 来源
- [Boris Cherny 原帖（1b 提示词）](https://x.com/bcherny/status/2136639215517786301)（@bcherny，2026-12-26，约 2.1 千赞 / 6 千收藏）
- [Boris Cherny 次日转发推荐](https://x.com/bcherny/status/2136982002243101156)（@bcherny，2026-12-27，约 1.8 千赞 / 2.6 千收藏）

## 标签
测试、复盘沉淀、验证/自审
