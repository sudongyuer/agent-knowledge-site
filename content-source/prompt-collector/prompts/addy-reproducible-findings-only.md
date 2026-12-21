---
title: 让 agent 大规模找问题（压测、扫 bug）时，每条发现交给一个新 agent 去反驳，只输出能复现的，免得下午都花在核实「看起来像 bug」的报告上
category: 验证/自审
tags:
- 验证/自审
- 找根因
- 代码审查
author: Addy Osmani（@addyosmani，Anthropic Claude Code 团队），X 长文《How I use Claude Code to build apps》，2026-12-15
source_url: https://x.com/addyosmani/article/2132737146096353512
date: '2026-12-21'
id: addy-reproducible-findings-only
status: active
---


## 解决什么问题
让 agent 大范围找 bug 或压测时，它常报出一堆「看着像问题」的发现，人得一条条核实。Addy 的办法：每个发现交给一个新的 agent 去尝试推翻它，最后只输出能复现的。

「Use a workflow」（大白话：让 Claude 写一个脚本去调度多个 agent）适合大范围扫查，让每个角落都被照顾到。

## Prompt
原文（Addy Osmani，英文；例子是他的滑雪游戏，用时替换成你的功能）：
```text
Use a workflow to stress test all nine zones of the mountain: land
upside down, hit rails sideways, pause in midair. Delegate each finding
to a new agent that attempts to disprove it. Output only findings that
can be reproduced.
```
中文大意：用一个 workflow 对山上九个区域做压力测试：倒着落地、侧着撞栏杆、在半空中暂停。把每个发现交给一个新的 agent，让它尝试推翻这个发现。只输出能复现的发现。

作者强调（原文）：「Keep those last two sentences or you'll spend your afternoon validating a bunch of plausible bug reports.」（保留最后两句，否则你会把一下午花在核实一堆看着合理的 bug 报告上。）

通用版（本库整理，非原文）：
```text
对 [功能/页面/模块] 做一轮压力测试，覆盖正常流程和这些异常操作：[列出极端操作，例如中途退出、重复点击、断网、切换状态]。
把每个发现交给一个没参与测试的新 agent，让它尝试推翻这个发现。
只输出能复现的发现。每条写清：复现步骤、实际结果、预期结果、复现证据（日志、截图或失败的测试）。先不要修。
```

## 已知坑 & 评论区改进
- 作者提醒（原文）：审查类的子 agent 如果三轮之后还在不断找出问题，就停下来重新考虑做法。他提到他们自己有一个 PR 一夜之间审查和修复循环了五十多轮，直到作者叫停。
- 作者提醒（原文）：做审查时，给子 agent 的信息越少越好。一个没看过开发对话的 Claude 会直接拿应用去试着弄坏它。
- 本库在这篇文章的回复区按相关度读了前 25 条，没有读到针对这条 prompt 的具体修正。

## 来源
- [Addy Osmani：How I use Claude Code to build apps（X 长文，第 5 节 Have subagents argue）](https://x.com/addyosmani/article/2132737146096353512)

## 标签
验证/自审、找根因、代码审查
