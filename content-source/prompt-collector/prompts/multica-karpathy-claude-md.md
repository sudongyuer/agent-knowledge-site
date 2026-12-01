---
title: 一份 CLAUDE.md 管四件事：先想清楚、保持简单、只动该动的、用可验证目标驱动
category: 范围控制
tags:
- 范围控制
- 需求对齐
- 验证/自审
author: multica-ai（仓库作者；内容依据 Andrej Karpathy 对 LLM 写代码毛病的描述整理，并非 Karpathy 本人所写）; multica-ai
  / forrestchang（同一文件的原始仓库路径）
source_url: https://github.com/multica-ai/andrej-karpathy-skills
date: '2026-11-23'
id: multica-karpathy-claude-md
additional_sources:
- https://github.com/forrestchang/andrej-karpathy-skills/blob/main/CLAUDE.md
status: active
---


## 解决什么问题
agent 常见的四种毛病：偷偷选一种理解就开干、把代码写得过度复杂、顺手改了不相干的地方、只说“做好了”没有验证。把下面这份文件放进项目根目录的 `CLAUDE.md`（Claude Code 每次启动都会读的项目说明文件；Codex 对应的是 `AGENTS.md`），就等于每次任务都自动带上这四条。本周 X 上有帖子称它已超 23 万 star；我 2026-11-23 搜到的 GitHub 页面快照是约 23.5 万 star（数字会变）。

## Prompt
原文（GitHub 仓库 CLAUDE.md，英文）。大意：1 动手前先说假设、有歧义就问；2 只写最少的代码；3 只改请求要求的，只清理自己造成的残留；4 把任务变成可验证的目标，循环到验证通过。

```markdown
# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
```

## 已知坑 & 评论区改进
- 别写错作者：仓库名带 “andrej-karpathy”，但文件是 multica-ai 依据 Karpathy 的观察写的，不是 Karpathy 做的。—— devpik 的解读文章：“Andrej Karpathy did not make this.”（[Muhammad Tayyab，2026-11-04](https://www.devpik.com/open-source/andrej-karpathy-skills)）
- 它只是写在文档里的要求，模型可以无视：GithubTrends 的评价是 “a rules file shapes behavior, it cannot force it”（[githubtrends.app](https://githubtrends.app/repos/multica-ai/andrej-karpathy-skills/)）。必须遵守的规则要做成 hook/lint，见 [kz-retro-to-rules](kz-retro-to-rules.md)。
- 本库提醒：文件自己写了“偏谨慎、慢一点”，小改动（改个文案）不必上全套；和库里单句版互补：第 3 条 ≈ [cmt-only-change-what-i-point](cmt-only-change-what-i-point.md)，第 1 条 ≈ [cc-analyze-before-implement](cc-analyze-before-implement.md)，第 4 条 ≈ [cc-prove-it-works-html](cc-prove-it-works-html.md)。它的价值是“一次性常驻”，不用每次念。
- 本库未在 X 上读到有价值的评论区修正（本周相关帖多为转推式宣传，只带出 star 数）。

## 来源
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)（作者 multica-ai；2026-11-23 核实文件内容）
- 本周 X 热度来源之一：[帖子 2123896959878717909](https://x.com/i/status/2123896959878717909)（作者账号未在本次读取中取得，仅作热度参考）

## 标签
范围控制, 需求对齐, 验证/自审
