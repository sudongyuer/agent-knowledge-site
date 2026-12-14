---
title: 先别改，读相关文件后告诉我要改什么、有疑问就问
category: 需求对齐
tags:
- 需求对齐
- 执行/交付
author: 陈成 (@chenchengpro)
source_url: https://x.com/chenchengpro/status/2122321666898538758
date: '2026-11-17'
id: cc-analyze-before-implement
variants:
- '@xxxxxyy313：动手前先答三问——有没有现成实现、最少改哪些文件、会影响哪些已有功能（2026-12-14 加入）'
status: active
---


## 解决什么问题
怕 agent 一上来就“闷头改一堆文件”时用：先只分析、列出需要的改动、提问，你确认后再让它实现。和 [kz-clarify-then-three-options](kz-clarify-then-three-options.md) 是一家，但这条更偏“读代码后出改动清单”，不要求出多版方案，日常改需求更轻量。

## Prompt
原文（陈成第 1 条，英文）：
```text
dont implement or fix directly, analyze related files first if needed, tell me what changes are needed and ask questions if unclear.
```
中文大意：不要直接实现或修复；需要的话先分析相关文件，告诉我需要做哪些改动，不清楚的地方就问我。

**变体：动手前先答三个问题（@xxxxxyy313 原文，2026-12-12）**
```text
暂时不要修改任何文件。先阅读相关代码，列出现有可复用的实现、最小改动方案、可能受影响的调用方及验证方式。涉及新增依赖或抽象层的地方，单独说明理由。等我确认后再开始修改。
```
同串首帖的三问版：1. 现有代码里有没有已经实现了类似功能的地方？2. 如果只允许你修改最少的文件，你准备怎么改？3. 这个改动最有可能影响到哪些已有功能？作者的理由：「一个项目里已经有三套日期处理工具类，真没必要再来第四套了」。比陈成原版多了「找现成实现」「影响面」「新增依赖要说理由」三个约束，复杂需求推荐用这版。来源：[@xxxxxyy313 首帖](https://x.com/xxxxxyy313/status/2131621595747864940)、[可复制版回复](https://x.com/xxxxxyy313/status/2131621601468969217)

## 已知坑 & 评论区改进
- 陈成那条帖子的评论区没有针对第 1 条的修正。
- 卡兹克评论区有相近经验：“flash先列改动范围再改更稳”—— [@Rk1ngggg](https://x.com/Rk1ngggg/status/2122384639184802023)；“以前最怕Agent一言不合直接闷头改一堆文件，现在学乖了，先让它反问对齐需求再动手”—— [@LuJia8988](https://x.com/LuJia8988/status/2122305320840306752)
- （三问变体）**影响面别只靠它自己估。** [@OliveHayes_0](https://x.com/OliveHayes_0/status/2131628274044567927)：让每个改动先跑一遍全量测试，比让它自己评估影响面靠谱得多，老项目里的隐式依赖根本说不清；他也说第三问最容易被忽略，尤其改公共函数时调用方一堆。[@sunsanchao](https://x.com/sunsanchao/status/2131622904425230769)：第三问最值钱，改动范围先说清，回归测试才知道盯哪里。[@Arthurupct](https://x.com/Arthurupct/status/2131733559362937075)：先让它报「已有实现在哪」，之后新增工具类基本一票否决，除非它能说清旧的为什么不够用。

## 来源
- [陈成 @chenchengpro 转发卡兹克并分享的常用 Prompt，第 1 条](https://x.com/chenchengpro/status/2122321666898538758)

## 标签
需求对齐、执行/交付
