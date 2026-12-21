---
title: 遇到「品味」问题（距离、大小、速度、颜色这类要亲眼看才知道的），让 agent 做一个带滑块的可交互页面，你自己调，再把选好的值复制成 prompt 交回去
category: 设计
tags:
- 设计
- 设计审查
- 需求对齐
- UI
author: Addy Osmani（@addyosmani，Anthropic Claude Code 团队），X 长文《How I use Claude Code to build apps》，2026-12-15
source_url: https://x.com/addyosmani/article/2132737146096353512
date: '2026-12-21'
id: addy-artifact-sliders-taste-decisions
status: active
---


## 解决什么问题
有些决定写计划也定不下来，要亲眼看、亲手调才知道。Addy 的原话：「A plan won't tell me if the camera should be 3.4 meters or seven meters behind Clawd. It takes me about five seconds on the board to find out.」（计划告诉不了我镜头该在角色身后 3.4 米还是 7 米，我上板滑五秒就知道了。）

做法是让 agent 做一个 artifact（大白话：agent 发布到一个私有链接的可交互网页），把拿不准的参数做成滑块，你自己拖着调，满意后点按钮把选择复制成一段 prompt，再交给 agent 去实现。

## Prompt
原文（Addy Osmani，英文；例子是游戏里的三个镜头）：
```text
Make an artifact with three cameras for Aurora Woods. Add sliders
for anything you had to guess, and a button that copies my choices
as a prompt.
```
中文大意：做一个 artifact，展示 Aurora Woods 的三种镜头。凡是你只能靠猜的参数都加上滑块，再加一个按钮，把我的选择复制成一段 prompt。

通用版（本库整理，非原文）：
```text
[要决定的设计/交互问题，例如：卡片圆角、列表间距、弹层动画时长、按压反馈强度]。
先不要改正式代码。做一个可交互的页面（artifact），并排放 [几个候选方案]，凡是你只能靠猜的参数（数值、时长、颜色、缓动）都加上滑块或开关，让我能直接拖着比较。
页面上放一个按钮，把我当前的选择复制成一段可以直接发给你的 prompt。
我调好并把结果发给你之后，再按这个结果改正式代码。
```

## 已知坑 & 评论区改进
- 作者提醒（原文）：你还是得自己上手试。Claude 能告诉你某个设定会让一个键跑赢雪崩，但「这算太容易，还是对圣诞节早上的五岁小孩刚刚好」，要你来判断。
- 作者建议（原文）：全新的应用，可以先让它做一个能点着走完主要页面的 UX 页面，改到满意，再让它照着做真正的版本。
- 作者提到（原文）：同事 Felix Rieseberg 重做自己的网站时试了大约 25 个原型，对喜欢的几个又要了 5 个变体。这和 [anthropic-remix-liked-options](anthropic-remix-liked-options.md) 是同一做法。
- 本库在这篇文章的回复区按相关度读了前 25 条，没有读到针对这条 prompt 的具体修正。

## 来源
- [Addy Osmani：How I use Claude Code to build apps（X 长文，第 4 节 Make decisions in artifacts）](https://x.com/addyosmani/article/2132737146096353512)

## 标签
设计、设计审查、需求对齐、UI
