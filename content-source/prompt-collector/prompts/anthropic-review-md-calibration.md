---
title: 用 REVIEW.md 校准 AI 代码审查：什么算“重要”、最多几条小毛病、哪些别报、哪些必查
category: 代码审查
tags:
- 代码审查
- 范围控制
- 验证/自审
author: Anthropic Claude Code 官方文档（Customize Code Review）; Anthropic（Morgan Westlee
  Lunt，Claude Code PM，网络研讨会）
source_url: https://code.claude.com/docs/en/code-review-customize
date: '2026-11-23'
id: anthropic-review-md-calibration
additional_sources:
- https://claude.com/resources/webinars/how-the-claude-code-team-does-code-review
status: active
---


## 解决什么问题
让 AI 审 PR（拉取请求，就是别人提交、等你审的代码改动）时，常见抱怨是：小毛病（nit，比如命名、格式）刷屏，真正的大问题被淹没；或者对自动生成的文件、CI 已经检查过的东西也一顿评论。Anthropic 的 Code Review 服务会读仓库根目录的 `REVIEW.md`（只给审查用的指令文件；`CLAUDE.md` 则是所有任务通用的项目说明），你在里面写清标准即可。

## Prompt
原文（官方文档里的示例 REVIEW.md，英文）。大意：只有会弄坏行为、泄露数据、阻碍回滚的才算 Important；小毛病最多报 5 条；CI 已管的和生成文件不报；三条每个 PR 必查。

```markdown
# Review instructions

## What Important means here

Reserve Important for findings that would break behavior, leak data,
or block a rollback: incorrect logic, unscoped database queries, PII
in logs or error messages, and migrations that aren't backward
compatible. Style, naming, and refactoring suggestions are Nit at
most.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors
- Generated files under `src/gen/` and any `*.lock` file
- Test-only code that intentionally violates production rules

## Always check

- New API routes have an integration test
- Log lines don't include email addresses, user IDs, or request bodies
- Database queries are scoped to the caller's tenant
```

同一页文档还给了几句可单独加的话（原文，英文）：
```text
in `scripts/`, only report if near-certain and severe.
behavior claims need a `file:line` citation in the source, not an inference from naming
```
前一句用于“要审但不必太严”的目录；后一句用于压制误报：要求给出 `文件:行号` 证据，不能靠名字猜。

## 已知坑 & 评论区改进
- 官方文档说明：Code Review 服务读 `CLAUDE.md` 和 `REVIEW.md`，但你本机跑的 `/code-review` 命令只读 `CLAUDE.md`、不读 `REVIEW.md`。两边都要生效的规则放进 `CLAUDE.md`。
- 子目录里的 `REVIEW.md` 需要默认分支受保护才生效；写在 `test`/`vendor`/`generated` 等名字的目录里的 `REVIEW.md` 不生效；`@文件名` 引入最多 8 个文件、合计 150,000 字节。详见官方页面。
- 官方文档强调：排除路径、压低严重度、限制 nit 数量这类写在 `REVIEW.md` 里，不要写在被引入的 skill 里。
- Anthropic 并不公开它内部的审查 prompt（9to5AI 转述：“Anthropic doesn't publish the review prompt”）；本条只是“怎么给它写标准”，不是它的内部 prompt。
- 研讨会里讲到的做法（不是 prompt）：他们用公司自己历史事故及其对应 PR 做评测集来迭代审查（原话大意；见研讨会转录 https://anthropic.ondemand.goldcast.io/on-demand/469060fe-0d95-4f43-8c9d-789fd12392c9 ）。
- 本库提醒：没有 Anthropic Code Review 服务时，也可把这几段（Important 的定义、nit 上限、不报清单、必查清单）原样贴给任何审查 agent，效果未实测。与 [anthropic-review-against-spec](anthropic-review-against-spec.md) 互补：那条对着规格审，这条是校准审查的严重度与噪音。
- 本周中文转述：[@dotey 2026-11-19](https://x.com/dotey/status/2123555597387813050)（介绍 Claude Code 团队如何做代码审查）。

## 来源
- [Customize Code Review — Claude Code Docs](https://code.claude.com/docs/en/code-review-customize)（Anthropic，2026-11-23 核实）
- [How the Claude Code team does code review](https://claude.com/resources/webinars/how-the-claude-code-team-does-code-review)（Anthropic）

## 标签
代码审查, 范围控制, 验证/自审
