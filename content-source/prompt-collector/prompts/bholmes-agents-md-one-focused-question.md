---
title: 一句 AGENTS.md 规则：每轮写完代码，发现具体的 UI/流程别扭处，就说清会困惑用户的点并只问一个问题
category: 需求对齐
tags:
- 需求对齐
- 验证/自审
- UI
author: '@BHolmesDev'
source_url: https://x.com/BHolmesDev/status/2126740368477618350
date: '2026-11-30'
id: bholmes-agents-md-one-focused-question
status: active
---


## 解决什么问题
agent 闷头按字面把需求做完，遇到「这样用户会困惑吧？」的地方也不吭声时用。作者说他发现 Opus 5.5 干活时很会追问，于是把这句加进 AGENTS.md，让 Codex 也学会，「Works well」。和 [kz-clarify-then-three-options](kz-clarify-then-three-options.md)（动手前先问）不同：这句是「每轮做完后」只针对具体的别扭处问一个问题。

## Prompt
原文（英文，原样，加进 AGENTS.md）：
```text
At the end of a coding pass, if you noticed a concrete, unresolved UI or workflow mismatch, briefly mention what may confuse the user and ask one focused question.
```
中文大意：每轮写完代码时，如果你注意到一个具体的、还没解决的界面或流程不一致，简短说明它可能让用户困惑的地方，并只问一个聚焦的问题。

增强版（本库整理，非原文：吸收评论区改进）：
```text
At the end of a coding pass, if you noticed a concrete, unresolved UI or workflow mismatch, briefly mention what may confuse the user and ask one focused question.
- Name the screen and the action in the question, so it can be answered without reopening the diff.
- If the spec already decides the behavior, just fix it; only ask when nobody has decided.
- If nothing concrete is wrong, do not ask.
- In unattended runs, also write the question into the PR description.
```

## 已知坑 & 评论区改进
- **问题里写清屏幕和动作。** [@boringstack](https://x.com/boringstack/status/2126776929399509017) 的例子：“After deleting a project, its settings page stays open. Should it return to the project list?”——具体到不用重开 diff 就能回答。
- **规格已经定了的就直接修，别问。** [@kalapowered](https://x.com/kalapowered/status/2126783924160606541)：「If the spec says Cancel discards unsaved edits, fix the button.」把问题留给没人决定过的地方。
- **误报：每轮都问。** [@Jayyun98_dev](https://x.com/Jayyun98_dev/status/2127016264694640982) 反映它可能「asks every pass even when nothing's wrong」，问是否限定在 UI 文件（作者未回复）。本库在增强版里加了「没有具体问题就不问」。
- **无人值守时问题会丢。** [@koltrenai](https://x.com/koltrenai/status/2126868958183575677) 建议把问题同时写进 PR 描述，让审查的人能看到。
- **问题要成为停顿点。** [@0xffff_ffff](https://x.com/0xffff_ffff/status/2126790192178852142)：在 diff 之后才附一句很容易被忽略，最好让问题成为下一次改动前的停止点。

## 来源
- [@BHolmesDev：I added this to my AGENTS.md to teach Codex to do the same](https://x.com/BHolmesDev/status/2126740368477618350)，2026-11-29

## 标签
需求对齐、验证/自审、UI
