---
title: "技术选型不靠嘴聊：让 agent 拿项目里最棘手的问题做草稿 PR 验证，并按 6 维（含 agent 友好度）打分"
category: 调研
tags:
- 调研
- 方案评审
author: "Matt Pocock（@mattpocockuk，Total TypeScript / AI Hero 作者）"
source_url: https://x.com/mattpocockuk/status/2122618527840354327
date: '2026-12-28'
id: mattpocock-tech-poc-assessment
status: active
---


## 解决什么问题
团队纠结要不要引入一个新库、新框架或新版本（比如状态管理库、UI 动画库、构建工具），光看官网宣传和让 AI 空谈「A 和 B 哪个好」根本看不出真实坑点时用。

Matt Pocock 这条 prompt 直接让 agent 去**找你当前项目里最棘手、最容易出坑的真实场景**，开一个草稿 PR（draft PR）做最小可行验证（PoC），实测跑通后再按 6 个硬指标打分——其中最亮眼的一条是 **5a：API 有多少细枝末节的弯弯绕（越多越扣分，因为 coding agent 在选择越少的 API 上表现越好）**。

## Prompt
原文（Matt Pocock，英文；把 `XState v6 beta` 换成你要评估的技术）：
```text
Let's assess the XState v6 beta.

1. Research what it does and the problem it solves.
2. Find the gnarliest problem in our application that it might assist with
3. Create a proof-of-concept implementation in a draft PR
4. Fully verify the results
5. Grade it on:
  5a. How much nuance there is in the API (more is worse, agents perform better with fewer choices)
  5b. How typesafe it is
  5c. How easy-to-test it is
  5d. How much cyclomatic complexity it introduces
  5e. The quality of docs provided
  5f. What changes to deployment will be needed
6. Give me your overall recommendation
```

中文通用版（本库整理，非原文）：
```text
我们来评估是否引入 [某项新技术/库/新版本]：
1. 先调研它做什么、核心解决什么问题。
2. 在我们当前项目里，找出一个它最可能帮上忙、而且最棘手（最复杂/最容易踩坑）的真实场景。
3. 开一个草稿 PR（或独立实验分支），在这个真实场景里做一版最小可行实现（PoC）。
4. 完整验证结果（编译、类型、测试、真实运行表现），如实记录踩到的坑。
5. 按以下 6 个维度逐项打分并给代码证据：
   5a. API 的弯弯绕/细微选择有多少（越多越差——coding agent 在规则清晰、选择少的 API 上表现更稳）
   5b. 类型安全程度（typesafe）
   5c. 好不好写测试
   5d. 引入了多少额外分支复杂度（cyclomatic complexity，圈复杂度：大白话就是代码里 if/else 和嵌套分支变多了还是变少了）
   5e. 官方文档质量
   5f. 对构建、打包或部署流程需要做什么改动
6. 给出最终结论：建议引入、暂不引入，还是仅限局部场景使用。
```

## 已知坑 & 评论区改进
- 本库提醒：如果仓库比较大，第 2 步最好先限定在某个目录或模块范围内，或者你直接点出 1–2 个备选痛点，避免 agent 挑了一个太偏或太简单的 Demo 场景导致评估失真。
- 本库提醒：5a 非常贴合 agent 编程时代——有些库对人类老手很灵活（条条大路通罗马），但给 Claude Code / Codex 用时因为写法不唯一反而容易出 bug；把「agent 友好度」纳入选型打分很实用。

## 来源
- [Matt Pocock 原帖（Prompt of the day）](https://x.com/mattpocockuk/status/2122618527840354327)（@mattpocockuk，2026-11-17，约 907 赞 / 1.2 千收藏）

## 标签
调研、方案评审
