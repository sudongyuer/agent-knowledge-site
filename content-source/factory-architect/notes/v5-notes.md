---
title: "工厂蓝图 v5 研究笔记（2026-12-07）"
date: 2026-12-07
tags:
  - software-factory
  - blueprint
  - research-notes
---

# v5 研究笔记

窗口：2026-11-30 ~ 2026-12-07。铁律：只记真拿到、有链接的信息。

## 我自己读了原文的

- HarnessTax（arXiv 2612.05657，2026-12-03，摘要）：<https://arxiv.org/abs/2612.05657>。固定模型，外壳对成功率影响小、对成本影响大；Claude Fable 5 + Terminal-Bench 4.0 上 Claude Code 成本为 Pi 的 2.1 倍、成功率无统计差异；Pi（4 个工具）在每个测试集都在成本—成功率最优边界；成本多来自每次调用重发的系统提示、工具说明、累积上下文；Codex 开 subagent 在 Terminal-Bench 2.0 上成本 3.0 倍、成功率不升。队友简报写的「最多差 5.1 倍」不在摘要里，我没有采用。
- Freehand（项目页，2026-12）：<https://microsoft.github.io/FreeHand/>。约 200 字说明 + bash + 可编辑历史 + 计量表；11 组设置全部分数最高；平均 +5.1 分、成本 −49%；低一档模型自家外壳赢回。作者自己的实验，未见独立复现。
- Anthropic AI-native SDLC playbook（页面日期 2026-07-21，Jason Clinton）：<https://claude.com/resources/articles/the-ai-native-sdlc-playbook>。配置改动门控的 CI eval；先写失败测试、hook 禁改测试；证据来自工具链输出；自主模式；生产放行由具体人通过 hook 授权；managed settings。
- Anthropic 安全文章（页面日期 2026-08-21）：<https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle>。影子模式、抽样、按风险分档、每个批准有记录；有实质评审意见的 PR 比例 16%→54%；转述 Intercom 自动批准 19% PR（未核 Intercom 原文）。
- Langfuse《How to evaluate an agent skill》：<https://langfuse.com/blog/2026-12-01-how-to-evaluate-an-agent-skill>。路由 vs 质量。
- Claude Code v2.1.335：<https://github.com/anthropics/claude-code/releases/tag/v2.1.335>（页面时间 2026-12-03T00:17Z，即 08:17 Asia/Kuala_Lumpur）。`/claude-api harness-audit`、`Interrupt` hook。

## 只来自队友简报，我没读原文

- UIUC：并行 subagent 2.6–3.8 倍成本（2026-11-30 简报）。
- poteto 12-04 两条帖子：<https://x.com/poteto/status/2128593148456898836>、<https://x.com/poteto/status/2128595523787431957>。
- Aviator Ankit Jain：64 条规则、19 条脚本检查；Factory Ross Cefalu / Dex Horthy：同时最多 2 个 PR。视频：<https://www.youtube.com/watch?v=Hs6nyeN5-bw>、<https://www.youtube.com/watch?v=OU0iA4Xo3Xw>。
- Henry Broomfield（OpenAI）Codex skill eval：8 个仓库，成功率约 64%→94%。X 长文正文拿不到：<https://x.com/HennersBro98/status/2128815744976670825>。
- Addy Osmani 回滚率/IMPOSSIBLE.md、Qodo 三道合并车道、Erwin 契约优先编排：未写入蓝图，已有简报记录，本周判断价值不足以改蓝图（回滚率蓝图已有）。

## 本周没有查到新内容的来源（我实际访问的页面）

- OpenAI 工程博客：最新 2026-11-19 Performance Factory。
- Anthropic 工程博客：最新 2026-11-25（v4 已收录）。
- Factory 新闻页：最新 2026-11-12。
- Cognition 博客：12-03 融资公告、11-24 SWE-2.1，无工厂做法。
- Geoffrey Huntley：最近相关文章 2026-11-12《the answer to ai is engineering》，出窗口。
- HumanLayer 仓库：到 12-06 的提交为 CI、依赖、文档，未见 RPI 流程变动（只看提交标题）。
- StrongDM、t3code、yetone：本周没有查到新的一手材料（StrongDM 博客页是身份安全产品博客，未见工厂内容）。
- 「AI 前沿简报」：四个 content-source 目录里仍没有可读副本。
- X 公共读取（connectors/x）本次没有使用，X 内容只经队友简报。

## 判断

- 改：新增第 13、14 步，加 v5 证据节和术语；等级不变（没有新的仓库信息）。
- 不改：第 10 步影子模式（Anthropic 文章是印证）；并行/subagent 不加新步骤，只在第 13 步里当成要测的项。
- 局限：本次 canvas 读写工具不可用，Page 未更新，蓝图以仓库为准。
