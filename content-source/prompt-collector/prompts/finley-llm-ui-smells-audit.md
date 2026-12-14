---
title: 「LLM UI 异味」清单：把这份 gist 丢给 agent，对已生成的界面做一轮去 AI 味审查（眉标、假状态灯、紫色渐变、卡片套卡片、把需求说明写进文案）
category: 设计
tags:
- 设计
- 设计审查
- 视觉风格
- 界面文案
- UI
author: Taylor Finley（GitHub @birep；在 HN 评论区自认作者 taylorfinley），《LLM UI Smells & How to Avoid Them》; Simon Willison，2026-12-07 推荐并在自己项目上试过; Hacker News 讨论（约 1,160 分、370 条评论，2026-12-06）
source_url: https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb
date: '2026-12-14'
id: finley-llm-ui-smells-audit
additional_sources:
- https://simonwillison.net/2026/Dec/7/llm-ui-smells/
- https://news.ycombinator.com/item?id=50783703
status: active
---


## 解决什么问题
让 agent 做网页或工具界面，做出来总有一股说不清的「AI 味」时用。这份 gist 把常见破绽列成 8 种「异味」（smell，借用代码异味的说法：不一定是 bug，但一看就有问题），外加一张上线前自查表。作者在 HN 评论里说得很直白：它就是写给 agent 读的功能性文本，在 agent 生成了一个很 slop 的界面后丢给它用，不是给人看的文章。Simon Willison 在自己的一个项目上试了一轮审查，它找出了一处他还没清掉的问题。

核心一句（原文）：**If a design choice only exists to announce that the creator knew how to make it, delete it.**（一个设计选择如果只是为了显示「我会做这个」，就删掉。）

8 种异味（原文标题 + 本库大白话）：
1. Monospace "Eyebrows"：每个标题上面一行小号、全大写、等宽字体的装饰标签，比如 `// 02 — CONFIGURATION MODULE`。
2. Context Leakage：把你给它的需求、技术实现写进用户看的文案，比如工具页顶上写「所有文件都在浏览器本地处理」、把数据库字段直接当按钮文字。
3. Pulsing Badges & Fake Telemetry：静态页面上一闪一闪的绿点、LIVE / SYNCED / VERIFIED 徽章。
4. Purple / Aurora Monoculture：默认靛紫色按钮、135° 斜渐变、背景里大团模糊光斑。
5. "Fingernail" Cards & Card Inception：卡片顶上凸出一截彩色小标签，卡片里套卡片。
6. Emoji & Icon Over-Decoration：每个标题、按钮前都加 emoji（🚀 ✨ 💡）。
7. Performative Marketing Copy：满屏 Elevate / Supercharge / Unleash，「这不只是一个仪表盘——这是你的指挥中心」。
8. Second-Order "Tasteful AI" Trap：为了躲开紫色，又一致地跑去燕麦色底 + 编辑感衬线字 + 陶土色点缀——反潮流本身也成了平均值。

和库里几条的区别：[anthropic-frontend-aesthetics-prompt](anthropic-frontend-aesthetics-prompt.md) 是生成前贴进 CLAUDE.md 的审美约束；[expo-native-slop-tells](expo-native-slop-tells.md)、[impeccable-ios-slop-test](impeccable-ios-slop-test.md) 针对原生 App；本条是**生成后**对网页 / 工具界面做审查，特别抓「把需求说明漏进文案」和「假状态」这两类别处没写的问题。

## Prompt
**用法（原文做法）**：把 gist 全文（约 1 万字符，链接见来源）贴给 agent 或让它读这个链接，再让它审查当前界面。gist 末尾的自查表原文：
```text
Before shipping any UI screen or component, run it through this audit:

| Check | Pass Condition | Red Flag |
| Motivation | Every animation, gradient, and border exists to communicate state or hierarchy. | "It looked too plain without it." |
| Eyebrows | Monospace tags and numbers are only used for genuine terminal output or serial numbers. | 01 // OVERVIEW - ACTIVE above an H2. |
| Telemetry | Badges and status pills only appear for dynamic, critical, or non-default states. | Pulsing green dots on static things; Verified badges on internal apps. |
| Leakage | User-facing copy discusses the user's task, not the developer's tech stack or prompt history. | "Processed client-side in browser" or "Built with modern React hooks". |
| Copy Voice | Direct, plain-spoken, functional nouns and verbs. | Elevate, Unleash, Supercharge, Seamless, Intuitive, Empower. |
| Containers | Whitespace and type contrast structure the layout. | 12 identical rounded bordered cards on a rigid grid. |
| Iconography | Clean, monochrome or single-palette icons with dedicated functional meaning. | Emojis (✨, 🚀, 🔥) decorating headers and buttons. |
```

**审查指令（本库整理，非原文）**
```text
先读这份界面异味清单：https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb
（读不到就用我贴在下面的全文。）

然后审查 [页面/组件路径]，先不要改代码：
1. 按清单的 8 种异味逐条检查，每处问题给出：文件:行号或截图位置、属于哪一种、原样引用那段文案或样式、建议怎么改。
2. 特别检查文案：有没有把我给你的需求、技术实现、后端状态写进了用户看的文字？有没有标题或说明只是在复述一眼就看得出来的东西？
3. 每个动画、渐变、边框、徽章都回答一句：它在传达什么状态或层级？答不上来的列为候选删除。
4. 别为了躲开紫色又换成燕麦底 + 衬线字那一套；配色和字体要配这个产品本身的领域和用户。
5. 品牌、设计系统里明确规定要有的元素不算异味，标出来但不要动。
列完等我确认，再按优先级改；改完给前后截图。
```

## 已知坑 & 评论区改进
- **再加一条：别解释显而易见的东西。** HN 用户 [brookst](https://news.ycombinator.com/item?id=50784119) 说这份清单漏了他最烦的一类：图表、表格上方的说明在复述一眼就能看出来的事，甚至解释界面「没在做」什么，例如一张按收入降序排好的表上面写「产品组合，按收入排序」。增强版第 2 条已加入。
- **不是所有装饰都该删。** [myildirimdev](https://news.ycombinator.com/item?id=50784393)：不同意「每个视觉元素都必须有功能」，产品给人的感觉和功能一样重要，删光装饰不会自动变好看，还是需要品味。[flufluflufluffy](https://news.ycombinator.com/item?id=50784407) 也指出开头的电影比喻不严谨，没有跟着移动物体的镜头运动也可以有叙事目的。本库提醒：把它当「审查候选清单」，不是自动删除规则。
- **它本身就是 AI 写的。** HN 上多人说这份 gist 读起来就是 AI 文风（[exizt88](https://news.ycombinator.com/item?id=50784848) 用 Pangram 检测）。作者回应：本来就只是丢给 agent 的速记，没打算公开（[taylorfinley](https://news.ycombinator.com/item?id=50785228)）。给 agent 读没问题，给人看的设计规范别直接照抄。
- **没有配图。** 多条评论抱怨全文没有示意图（[lomlobon](https://news.ycombinator.com/item?id=50784057)）。用于审查时最好让 agent 先截图，再对着截图逐条判断，不要只 grep 代码。
- 评论区推荐的同类：[Impeccable](https://impeccable.style/)（本库已收 [impeccable-ios-slop-test](impeccable-ios-slop-test.md)）。

## 来源
- [Taylor Finley：LLM UI Smells & How to Avoid Them（gist，公有领域）](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)
- [Simon Willison 推荐](https://simonwillison.net/2026/Dec/7/llm-ui-smells/)，2026-12-07
- [Hacker News 讨论](https://news.ycombinator.com/item?id=50783703)，2026-12-06

## 标签
设计, 设计审查, 视觉风格, 界面文案, UI
