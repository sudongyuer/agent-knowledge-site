---
title: "把难回滚的「单向门 PR」一拆为二：先合可随时回滚的双向门 PR，再叠一个正式切换 PR"
category: 执行/交付
tags:
- 执行/交付
- 方案评审
- 重构/降复杂度
author: "Matt Pocock（@mattpocockuk，Total TypeScript / AI Hero 作者）"
source_url: https://x.com/mattpocockuk/status/2114749427889979405
date: '2026-12-28'
id: mattpocock-split-one-way-door-pr
status: active
---


## 解决什么问题
让 coding agent 做了个大重构、数据库结构变更、核心交互改版，最后产出一个巨型 PR，一旦合上去出问题很难一键回滚时用。

术语大白话：
- **one-way door（单向门）**：合进去就很难撤回的改动（比如删旧表字段、切不可逆的新协议、大面积替换旧入口）。
- **two-way door（双向门）**：随时可以安全回滚的改动（比如先并存新代码但默认走旧路径，用 feature flag 开关控制）。
- **expand/contract（先扩后缩）**：先把新东西加进来跑稳，确认线上没问题再把旧东西删掉。

这条 prompt 让 agent 自动把一个高风险大 PR 拆成两个叠在一起的 PR，先在线上低风险验证大部分代码，再走最后一步切换。

## Prompt
原文（Matt Pocock，英文）：
```text
Split this "one-way door" PR into two:

1. A PR that implements everything, except it can be easily reverted (a two-way door)
2. A followup PR (stacked on top) that actually goes through the one-way door

AKA expand/contract. Use feature flags as needed.
```

中文大意：把这个「单向门」PR 拆成两个：
1. 第一个 PR：实现全部核心代码，但必须能轻松回滚（双向门）。
2. 第二个 PR（叠在第一个 PR 之上）：真正跨过单向门、完成切换或清理。
也就是先扩后缩（expand/contract），按需使用特性开关（feature flags）。

通用增强版（本库整理，非原文）：
```text
这个改动风险偏高、难以直接回滚（属于单向门改动）。请按「先扩后缩（expand/contract）」拆成两个递进的 PR / 分支：
1. PR 1（双向门，可随时安全回滚）：落齐新实现，但保持默认行为不变或用 feature flag 开关隔离；不删旧代码、不做不可逆的数据/配置破坏，保证合入后可以先在生产环境灰度或小流量验证。
2. PR 2（叠在 PR 1 之上，单向门切换）：正式切到新路径，并清理旧分支/旧开关/废弃代码。
请先列出两个 PR 各自包含哪些文件改动、回滚方式和验证步骤，确认后再拆。
```

## 已知坑 & 评论区改进
- 作者说明（Matt Pocock 原文）：这样做最大的好处是「Lets you de-risk a huge PR by testing large chunks of it in production first」（先把大块新代码安全合进线上验证，极大降低大 PR 的爆炸半径）。
- 本库提醒：如果团队用 GitHub 普通分支而不是 Graphite / Stacked PR 工具，拆完后记得让 agent 明确说明 PR 2 的 base 分支（先指 PR 1，等 PR 1 合进 main 后再改回 main），否则 diff 会把两个 PR 混在一起不好 review。

## 来源
- [Matt Pocock 原帖（Prompt of the day）](https://x.com/mattpocockuk/status/2114749427889979405)（@mattpocockuk，2026-10-26，约 911 赞 / 864 收藏）

## 标签
执行/交付、方案评审、重构/降复杂度
