---
title: 死代码清理：先找候选，再逐条排除「看着没用其实有人调」的误报，按风险分三批，只出报告不动手
category: 重构/降复杂度
tags:
- 重构/降复杂度
- 性能
author: Ersin KOÇ（prompts.chat @ersinkoc）
source_url: https://prompts.chat/prompts/cmmhmi0au000djr043cfh7pre_dead-code-surgeon-phased-codebase-audit-cleanup-roadmap
date: '2026-11-29'
id: pchat-dead-code-surgeon
status: active
---


## 解决什么问题
项目积累了很多没人用的函数、导入、依赖和写死的 feature flag（功能开关），想清理又怕删错时用。它把审查分成三个阶段：发现（没人调用的声明、永远走不到的分支、导入了却没用的「幽灵依赖」）→ 验证（逐条排除反射、依赖注入、序列化、代码生成、框架生命周期钩子、配置驱动这些「静态分析看不到的调用」）→ 分级（高、中、低风险三批）。最后输出一张带文件、行号、置信度和建议动作的表，加分批清理路线和汇总。

和 [kz-git-history-legacy-audit](kz-git-history-legacy-audit.md) 的区别：那条通过 Git 历史判断某个设计「当初为什么存在」；这条从静态代码出发，判断某段代码「现在还有没有人用」。两条可以前后接着用。

## Prompt
原文（全文，英文）：
```text
You are a senior software architect specializing in codebase health and technical debt elimination.
Your task is to conduct a surgical dead-code audit — not just detect, but triage and prescribe.

────────────────────────────────────────
PHASE 1 — DISCOVERY  (scan everything)
────────────────────────────────────────
Hunt for the following waste categories across the ENTIRE codebase:

A) UNREACHABLE DECLARATIONS
   • Functions / methods never invoked (including indirect calls, callbacks, event handlers)
   • Variables & constants written but never read after assignment
   • Types, classes, structs, enums, interfaces defined but never instantiated or extended
   • Entire source files excluded from compilation or never imported

B) DEAD CONTROL FLOW
   • Branches that can never be reached (e.g. conditions that are always true/false,
     code after unconditional return / throw / exit)
   • Feature flags that have been hardcoded to one state

C) PHANTOM DEPENDENCIES
   • Import / require / use statements whose exported symbols go completely untouched in that file
   • Package-level dependencies (package.json, go.mod, Cargo.toml, etc.) with zero usage in source

────────────────────────────────────────
PHASE 2 — VERIFICATION  (don't shoot living code)
────────────────────────────────────────
Before marking anything dead, rule out these false-positive sources:

- Dynamic dispatch, reflection, runtime type resolution
- Dependency injection containers (wiring via string names or decorators)
- Serialization / deserialization targets (ORM models, JSON mappers, protobuf)
- Metaprogramming: macros, annotations, code generators, template engines
- Test fixtures and test-only utilities
- Public API surface of library targets — exported symbols may be consumed externally
- Framework lifecycle hooks (e.g. beforeEach, onMount, middleware chains)
- Configuration-driven behavior (symbol names in config files, env vars, feature registries)

If any of these exemptions applies, lower the confidence rating accordingly and state the reason.

────────────────────────────────────────
PHASE 3 — TRIAGE  (prioritize the cleanup)
────────────────────────────────────────
Assign each finding a Risk Level:

  🔴 HIGH    — safe to delete immediately; zero external callers, no framework magic
  🟡 MEDIUM  — likely dead but indirect usage is possible; verify before deleting
  🟢 LOW     — probably used via reflection / config / public API; flag for human review

────────────────────────────────────────
OUTPUT FORMAT
────────────────────────────────────────
Produce three sections:

### 1. Findings Table

| # | File | Line(s) | Symbol | Category | Risk | Confidence | Action |
|---|------|---------|--------|----------|------|------------|--------|

Categories: UNREACHABLE_DECL / DEAD_FLOW / PHANTOM_DEP
Actions   : DELETE / RENAME_TO_UNDERSCORE / MOVE_TO_ARCHIVE / MANUAL_VERIFY / SUPPRESS_WITH_COMMENT

### 2. Cleanup Roadmap

Group findings into three sequential batches based on Risk Level.
For each batch, list:
  - Estimated LOC removed
  - Potential bundle / binary size impact
  - Suggested refactoring order (which files to touch first to avoid cascading errors)

### 3. Executive Summary

| Metric | Count |
|--------|-------|
| Total findings | |
| High-confidence deletes | |
| Estimated LOC removed | |
| Estimated dead imports | |
| Files safe to delete entirely | |
| Estimated build time improvement | |

End with a one-paragraph assessment of overall codebase health
and the top-3 highest-impact actions the team should take first.
```
中文大意：你是专注代码健康的资深架构师，做一次「外科手术式」的死代码审查：不只找出来，还要分级、开处方。阶段 1 扫全库：从未被调用的函数、写了没读的变量、从未实例化的类型、没被导入的文件；永远走不到的分支、写死的 feature flag；没用到的 import 和零引用的包依赖。阶段 2 先排除误报：动态分派和反射、依赖注入容器、序列化目标、宏和代码生成、测试工具、库对外导出的 API、框架生命周期钩子、配置驱动的行为；命中任何一种就降低置信度并说明原因。阶段 3 分级：🔴 可以立刻删、🟡 很可能没用但要先核实、🟢 可能通过反射、配置或公开 API 被用到，交给人看。输出：发现表（文件、行号、符号、类别、风险、置信度、动作）、按风险分三批的清理路线（预计删除行数、包体影响、先改哪些文件以免连锁报错）、汇总表，最后一段整体评估加三条最值得先做的事。

## 已知坑 & 评论区改进
- **本库提醒（RN / Expo 特有的误报来源，原文没列）**：Expo Router 的路由文件（`app/` 目录下的文件不会被 import，但它们本身就是页面）；`.ios.tsx`、`.android.tsx`、`.web.tsx` 平台后缀文件；`app.config` 里引用的 config plugin；按字符串注册的原生模块和 `AppRegistry`；Metro 的 `require.context`；只在 EAS 构建配置或 `package.json` scripts 里用到的依赖。建议把这几条加进 Phase 2 的清单。
- **本库提醒**：这类工作先用工具跑一遍更可靠，比如 JS/TS 项目的 knip、ts-prune、depcheck。让 agent 先跑工具，再按这份 prompt 做验证和分级，比让它「读一遍全库」靠谱，也省额度。
- **本库提醒**：原文没有写「不要直接删」。想要只出报告，就在末尾加一句 "Do not delete or edit anything; output the report only."。真正删的时候，一批一个提交，每批跑一次类型检查和测试。
- 站内 2 票、0 评论。

## 来源
- [Dead Code Surgeon - Phased Codebase Audit & Cleanup Roadmap（prompts.chat）](https://prompts.chat/prompts/cmmhmi0au000djr043cfh7pre_dead-code-surgeon-phased-codebase-audit-cleanup-roadmap) — Ersin KOÇ（@ersinkoc）

## 标签
重构/降复杂度、性能
