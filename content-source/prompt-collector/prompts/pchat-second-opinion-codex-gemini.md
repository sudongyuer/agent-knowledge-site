---
title: 卡住时要「第二意见」：在 Claude Code 里并行问 Codex 和 Gemini CLI，对比两边哪里一致、哪里不同
category: 方案评审
tags:
- 方案评审
- 验证/自审
author: Ilker Ulusoy（prompts.chat @ilkerulusoy）
source_url: https://prompts.chat/prompts/cmlclefzg0001if04v3tuu43n_second-opinion
date: '2026-11-29'
id: pchat-second-opinion-codex-gemini
status: active
---


## 解决什么问题
在 Claude Code 里卡在一个 bug 或方案选择上、怀疑自己（和模型）钻进了死胡同时用：先把问题压成约 100 字的摘要，再用两个子 agent 分别调用 `codex exec` 和 `gemini -p` 去问另外两个模型，最后把三方观点并排列出：各自怎么看、哪里一致、哪里不同、推荐怎么做。

## Prompt
原文（SKILL.md 全文，英文）：
````markdown
---
name: second-opinion
description: Second Opinion from Codex and Gemini CLI for Claude Code 
---

# Second Opinion

When invoked:

1. **Summarize the problem** from conversation context (~100 words)

2. **Spawn both subagents in parallel** using Task tool:
   - `gemini-consultant` with the problem summary
   - `codex-consultant` with the problem summary

3. **Present combined results** showing:
   - Gemini's perspective
   - Codex's perspective  
   - Where they agree/differ
   - Recommended approach

## CLI Commands Used by Subagents

```bash
gemini -p "I'm working on a coding problem... [problem]"
codex exec "I'm working on a coding problem... [problem]"
```
````
中文大意：被调用时，先从对话上下文总结问题（约 100 字）；用 Task 工具并行启动两个子 agent，`gemini-consultant` 和 `codex-consultant`，各带这份摘要；然后合并展示：Gemini 的看法、Codex 的看法、两者一致和分歧的地方、推荐做法。子 agent 用的命令是 `gemini -p "..."` 和 `codex exec "..."`。

## 已知坑 & 评论区改进
- **本库提醒**：原文只给了主 skill，`gemini-consultant` 和 `codex-consultant` 这两个子 agent 的定义没有附上，要自己在 `.claude/agents/` 里各写一个，内容就是「拿到摘要后调用对应 CLI，原样返回回答」。本机需要装好并登录 `codex` 和 `gemini` 两个 CLI。
- **本库提醒**：约 100 字的摘要很容易丢掉关键约束。建议在摘要后附上相关文件路径和已经排除的假设，并让两个 CLI 在仓库目录下运行，这样它们能自己读代码。
- **本库提醒**：只给一段摘要时，另外两个模型看到的是 Claude 的转述，容易被它的思路带偏。想要真正独立的意见，可以借 [hallmark-fresh-eyes-finish-review](hallmark-fresh-eyes-finish-review.md) 的做法：不告诉它你为什么这样做，只给问题和证据。
- **本库提醒**：三家「一致」不等于正确，仍然要用测试或复现来验证，见 [kz-red-team-own-plan](kz-red-team-own-plan.md)。站内 4 票、0 评论。

## 来源
- [Second Opinion（prompts.chat）](https://prompts.chat/prompts/cmlclefzg0001if04v3tuu43n_second-opinion) — Ilker Ulusoy（@ilkerulusoy）

## 标签
方案评审、验证/自审
