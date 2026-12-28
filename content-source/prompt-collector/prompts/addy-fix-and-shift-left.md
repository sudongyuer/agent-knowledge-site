---
title: "纠正 agent 时别只修这一次：让它「左移」把检查前置成类型/lint/测试，并证明不带修复时检查会失败"
category: 复盘沉淀
tags:
- 复盘沉淀
- 验证/自审
- 测试
author: "Addy Osmani（@addyosmani，Anthropic Claude Code 团队）; lauren（@poteto）; 宝玉（@dotey）"
source_url: https://x.com/addyosmani/status/2137071457217786299
date: '2026-12-28'
id: addy-fix-and-shift-left
additional_sources:
- https://x.com/poteto/status/2134680206749352047
- https://x.com/dotey/status/2137109582929449404
variants:
- "lauren（@poteto）极简口令版：whenever you find yourself correcting your agent, tell it to \"shift left\""
status: active
---


## 解决什么问题
你在审代码（review）时抓到 agent 犯了一个低级错（比如新增接口忘了加权限校验），如果只让它把这一处补上，下周它写别的接口还会再犯。

这里有个工程术语 **shift left（左移 / 前置）**：大白话就是把「发现错误的关卡」尽量往开发流程前面挪——别等人审代码甚至上线后才发现，尽量在写代码当下（类型检查、lint 规则）或自动测试里就自动拦住。Addy Osmani 把 Lauren（@poteto）的「shift left」口令扩展成了一条可直接复制的纠正 prompt，核心是**不仅修 bug，还要修「让 bug 漏过去的流程」，并且亲眼验证这个新检查真的能拦住错误**。

## Prompt
原文（Addy Osmani，英文）：
```text
Fix this and shift left. What could have caught this before I did? Add that, and show me that it fails without your fix.
```

中文大意：修好这个问题并做「左移（前置）」。有什么检查本来可以在我之前就抓住它？把这个检查加上，并展示给我看：在不带你的修复时，这个检查确实会失败。

通用增强版（本库整理，非原文）：
```text
请修好这个问题，并把防线前置（shift left）：
1. 分析什么自动化检查本可以在我人工 review 之前就拦住这类错误，优先顺序：类型约束 / 静态 lint 规则 > 自动化测试 > CI 检查（能用代码硬拦住的，就不要只写进 CLAUDE.md / AGENTS.md 靠文字提醒）。
2. 把这个检查加上；如果 CLAUDE.md 里有已被这个检查覆盖的旧文字规则，顺手删掉。
3. 必须向我证明：在不带本次修复（或临时还原修复）的情况下，新加的检查真的会报错失败；加上修复后才通过。
```

## 已知坑 & 评论区改进
- 作者原话强调（Addy Osmani）：**千万别漏掉最后一句**——「A check is only a check when you've seen it fail」（只有亲眼见过它报红，才算真正的检查）。很多 agent 写的测试或规则其实是「永远通过的空壳」。
- 作者原话补充（Addy Osmani）：优先级是 **类型 / lint > 测试 > CI > CLAUDE.md**，「A line in CLAUDE.md is a request. A failing build is a check.」（CLAUDE.md 里的一句话只是请求，跑不过的构建才是真正的检查）。一旦有了自动检查，就该把 CLAUDE.md 里对应的文字规则删掉，别白占上下文。
- 评论区（[@Nika_D_Red](https://x.com/Nika_D_Red/status/2136485515037979042)）：同一个错纠正两次，说明少了一个自动化检查；第一次口头说，第二次就该变成 lint 或测试，因为 agent 会忘掉一句话，但绕不过红灯构建。
- 评论区（[@kevtunis](https://x.com/kevtunis/status/2136324653060608013)）：多 agent 协作环境里把规则左移到共享 skill 或门禁时，要注意同步，避免不同专用 bot 的规则互相打架。
- 宝玉（[@dotey](https://x.com/dotey/status/2137109582929449404)）补充：在中文语境下理解 shift left 直接记成「前置」就好——软件生命周期从左到右是「需求 → 设计 → 编码 → 测试与审查 → 上线」，越往左越早、改错成本越低。

## 来源
- [Addy Osmani 原帖](https://x.com/addyosmani/status/2137071457217786299)（@addyosmani，2026-12-27，约 2.3 千赞 / 2.6 千收藏）
- [lauren 原帖](https://x.com/poteto/status/2134680206749352047)（@poteto，2026-12-20，约 1.77 万赞 / 6.5 千收藏）
- [宝玉中文解读](https://x.com/dotey/status/2137109582929449404)（@dotey，2026-12-27）

## 标签
复盘沉淀、验证/自审、测试
