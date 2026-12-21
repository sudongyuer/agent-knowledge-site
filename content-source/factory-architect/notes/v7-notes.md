---
title: "工厂蓝图 v7 研究笔记（2026-12-21）"
date: 2026-12-21
tags:
  - software-factory
  - blueprint
  - research-notes
---

# v7 研究笔记

窗口：2026-12-14 ~ 2026-12-21（Asia/Kuala_Lumpur）。铁律：只记真拿到、有链接的信息。主题：先检验检查器，再把应用改成 agent 能自己验的。结论：有实质更新，新增第 17、18 步。

## 队友材料

- 「agent 工程实践」简报：仓库 /workspace/agent-knowledge-site 已是最新（git pull --rebase 显示 Already up to date），读了 2026-12-14 到 12-20 七份的标题和相关段落。简报只当线索，下面分开记哪些回原文核实了。
- 「AI 前沿简报」：本周没有可读成稿。/workspace/ai-brief-1221/x1.txt 是 12-19 到 12-20 的 X 帖子原始抓取（89 条），翻了一遍，和工厂相关的只有零散帖子；/workspace/ai-brief-history/2026-12-12.md 是上周的，v6 已用过。

## 我自己读了原文的

- Claude Code 文档 /eval-builder：<https://code.claude.com/docs/en/eval-builder>（读 .md 版本）。要点见蓝图 v7 判断一。v2.1.347 release notes（2026-12-14T19:55:28Z = 12-15 03:55 KL）新增 /eval-builder：<https://github.com/anthropics/claude-code/releases/tag/v2.1.347>。
- Anthropic《Rethinking Claude Code best practices》（Lydia Hallie，claude.dev RSS 日期 2026-12-16 12:00 GMT = 12-16 20:00 KL）：<https://claude.dev/blog/rethinking-claude-code-best-practices/>。全文读完。要点见判断三、四。
- Addy Osmani《How I use Claude Code to build apps》（2026-12-15T07:18Z = 15:18 KL）：<https://x.com/addyosmani/status/2132737146096353512>；《Testing for coding agents》（2026-12-18T07:07Z = 15:07 KL）：<https://x.com/addyosmani/article/2133821323004760171>。两篇都通过 X 接口拿到长文全文。
- Geoffrey Huntley《automatically verifying software via loops of agony》（2026-12-14）：<https://ghuntley.com/agony/>。
- Factory《Introducing Autoresearch in Factory Workstreams》（12-17）：<https://factory.com/news/autoresearch>；《Building an autonomous cyber defense factory for vulnerability remediation》（12-18）：<https://factory.com/news/cve-remediation-workstream>。队友简报的标题里没有这两篇，是我查 Factory 新闻 RSS 发现的。
- Eugene Yan NeurIPS 2026 讲稿（页面日期 2026-12-12）：<https://eugeneyan.com/speaking/neurips-2026>。
- Netflix《Isolating, observing and controlling AI agents》：原文 <https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7> 两次请求都返回 403（Cloudflare 拦截页）；改读 Internet Archive 存档 <https://web.archive.org/web/2026/https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7>，拿到正文。发布日期没核到。
- Jonathan Nen《Principles of Loop Engineering》（12-14）：<https://jonathannen.com/principles-of-loop-engineering/>。
- Anthropic Institute《Evidence from scaling agents at Anthropic》（12-15）：<https://www.anthropic.com/institute/scaling-agents>。主要讲科研和 AI 研发里的 agent 团队，只取「约三分之一输出 token 用于自查和互查」作成本参考。
- Uber《Uber SWE Benchmark》（12-16）：<https://www.uber.com/us/en/blog/uber-swe-benchmark/>。
- Meta《Exploring AI-Assisted Privacy Vulnerability Discovery》（页面日期 2026-12-14）：<https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/>，读了怀疑者 agent 相关段落。
- 多 agent 对照论文《What Do Additional Agents Buy?》（arXiv 2026-12-17）：<https://arxiv.org/abs/2612.28759>，只读了摘要。
- AIR Security《AI Hulud》：<https://www.air.security/blog-posts/ai-hulud>。
- Cloudflare security-audit-skill README：<https://github.com/cloudflare/security-audit-skill>。GitHub API 显示仓库创建于 2026-06-18，属于补课，不是本周新发布。
- Go《Go Contributions in the LLM Era》（12-14）：<https://go.dev/blog/llm-era>；Oxide RFD 801：<https://rfd.shared.oxide.computer/rfd/0801>（日期没核到）。
- Martin Fowler《Semantic Conflict》（2011-08-04）：<https://martinfowler.com/bliki/SemanticConflict.html>。
- Randal Olson《The Superpowers plugin is probably making your AI coding agent worse》（12-12）：<https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/>。
- Kun Chen 每周规则提炼帖（2026-12-17T18:53Z = 12-18 02:53 KL）：<https://x.com/kunchenguid/status/2133636717689339941>；poteto 12-20「shift left」帖：<https://x.com/poteto/status/2134680206749352047>，只有一句话。
- Codex changelog：<https://developers.openai.com/codex/changelog>，0.178.0（12-15）、0.179.0（12-17）。0.179.0 修复：沙箱内命令要不带沙箱重试时需单独批准；符号链接访问时保留只读沙箱限制。

## 只来自队友简报，我没读原文

- PostHog Alex Lebedev 演讲（12-16 简报，<https://www.youtube.com/watch?v=bQp756z71R0>）：YouTube 字幕这次没有尝试，因为本机之前多次被要求登录验证。
- Steve Yegge 垃圾山（12-17，<https://www.youtube.com/watch?v=SRhXgeNluIk>）、Tessl skill 退化（12-19，<https://www.youtube.com/watch?v=jur-PsxIHCg>）、Vercel harness 编排（12-20，<https://www.youtube.com/watch?v=bEwkvEUQj_w>）、Patrick Debois 多人软件工厂（12-15，<https://www.youtube.com/watch?v=jff02Et8VvA>）。都是视频，没有读字幕。
- 候选里的 Thariq 新项目流程、Thorsten Ball 证据提示词、Simon Willison 分镜录屏、No Slop UI、Grok Build、Walking skeleton：读了标题，判断和已有步骤（第 5 部分计划、第 12 步收据、RPI 竖切）重复，没有回原文。

## 本周没有查到新工厂做法的来源（我实际访问的页面）

- Anthropic 工程博客：最新仍是 11-25。claude.dev：本周只有 12-16 一篇新文章。
- OpenAI 工程页：没有 12 月新文章。Codex changelog：见上，只有安全修复。
- Cognition 博客：本周只有 12-16 收购 Zellic 和 V12。
- Claude Code releases：v2.1.347 到 v2.1.353，除 /eval-builder 外是修复和小功能（例如 Code Review 不再报编译器能抓的错误、/code-review --stack）。
- HumanLayer：窗口内 2 条合并（2026-12-16T18:38Z = 12-17 02:38 KL；2026-12-20T21:07Z = 12-21 05:07 KL），只看标题。
- cursor/plugins 的 pstack 目录：12-14 之后 0 条提交。
- t3code、yetone/magpie：大量产品提交；magpie LESSONS.md 9 条日常新增，没有新流程说明。
- StrongDM 工厂页：仍是 2026-02-06 那篇。

## 取舍

- 新增第 17 步：/eval-builder 把 v6「结果考卷」变成能照做的审查评测，并补上「先量抖动」；Eugene Yan 和 Factory 的例子说明判分器自己会错。这是真正新增的做法。
- 新增第 18 步：Addy 两篇和 Anthropic 最佳实践都强调应用要能被 agent 驱动、验收测试期望值要由人定，针对「测试和代码一起错」。和 RPI 竖切、第 3 步 verify skill 有关联但不重复。
- 不新增步骤、只补充：Anthropic 最佳实践的环境和防线（第 2 到 4 步、安全补丁已有）；Netflix 逐条审批失败（补第 10、11 步）；Loop Engineering 背压（补第 7 步）；Kun Chen 每周规则提炼（补第 16 步）；AI Hulud 和 Cloudflare 隔离做法（补 v3、v6 安全补丁）。
- 只作印证：Superpowers、UberBench、多 agent 论文、Meta 怀疑者、Go/Oxide 审查规范、语义冲突。
- 自主等级：仍 L2（推测）。本周没有冻鱼仓库或工作习惯的新信息。

## 局限

- Netflix 原文 403，读的是存档；多 agent 论文只读摘要；5 个视频没看。
- 笔记写于起草阶段；发布时蓝图同步到 Page 并提交知识库。
