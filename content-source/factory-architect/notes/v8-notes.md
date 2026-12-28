---
title: "工厂蓝图 v8 研究笔记（2026-12-28）"
date: '2026-12-28'
tags:
  - software-factory
  - blueprint
  - research-notes
---

# v8 研究笔记

窗口：2026-12-21 ~ 2026-12-28（Asia/Kuala_Lumpur）。铁律：只记真拿到、有链接的信息。主题：把纠正变成会失败的检查，让人只审 agent 拍板的决定。结论：有实质更新，但不新增编号步骤，做中等细化更新。

## 队友材料

- 「agent 工程实践」简报：仓库 /workspace/agent-knowledge-site 已是最新（git pull --rebase 显示 Already up to date），读了 2026-12-21 到 12-27 七份的标题和相关段落（调研目录里存了一份去掉代码块的副本 briefs-nocode.md）。简报只当线索，下面分开记哪些回原文核实了。
- 「AI 前沿简报」：本周没有可读成稿，只见 12-25 的线索笔记。

## 我自己读了原文的

调研结果存在 /workspace/factory-v8-research/。下面的链接都来自这次调研保存的原文或 Page 上已同步的 v8 来源卡片。

- Addy Osmani「Fix this and shift left」（2026-12-27T06:21Z = 12-27 14:21 KL）：<https://x.com/addyosmani/status/2137071457217786299>。要点见蓝图 v8 判断一。prompt-collector 同日收录了这条 prompt。
- Addy Osmani 长文《How to hand Claude Code bigger work》（2026-12-26T07:18Z = 12-26 15:18 KL）：<https://x.com/addyosmani/status/2136723307953262903>。审查前四问、Stop hook 连续拦 8 次后放行、auto mode 的 soft_deny 在云端不生效、/ship 只按文件名查密钥，都出自这篇。
- Boris Cherny 回复 viviancromwell 的「1b」玩法（2026-12-26T01:44Z = 12-26 09:44 KL）：<https://x.com/bcherny/status/2136639215517786301>。原文：翻每个历史 bug 和回归，补上本可拦住它们的 CI 检查，优先用类型和 lint；目标是拦住 90% 历史故障，Claude 很难到 90%，但在 Claude Code 仓库跑一整晚比较容易补出能拦住 30%–40% 的护栏（自述）。
- Boris Cherny 再次推荐（2026-12-27T00:26Z = 12-27 08:26 KL）：<https://x.com/bcherny/status/2136982002243101156>，正文只有一句「A fun prompt to try on large brownfield codebases」，引用上一条。
- viviancromwell 源头帖（2026-12-26T01:26Z = 12-26 09:26 KL）：<https://x.com/viviancromwell/status/2136634784550093103>。列了三个大目标：所有检查保持绿、全站页面一秒内加载、逐行修正过时文档。
- Boris Cherny《This is how I use Claude Code today》（2026-12-23T19:36Z = 12-24 03:36 KL）：<https://x.com/bcherny/status/2135821781680509089>。第 8 条建议维护 docs/PRODUCT.md、docs/DESIGN.md、docs/SECURITY.md，用于问题 4 的 v8 补充。
- Thariq Shihipar 防 slop 提示词（2026-12-26T20:34Z = 12-27 04:34 KL）：<https://x.com/trq212/status/2136923689232855137>。原文要求 agent 边实现边记下提示词里没写、自己做的品味和设计决定，最后连同考虑过的其他选项一起交出来。
- Mikkel Malmberg / GitHub Next 的 Superego Decisions（2026-12-26T23:13Z = 12-27 07:13 KL）：<https://x.com/mikker/status/2136963557854220719>；仓库：<https://github.com/githubnext/superego>。仓库提交记录显示 12-26 把「会长期成立、定义产品的决定」和实现细节（以开发端口为例）分开，并有一份 decisions eval。
- GitHub《Qubot Season Two》（Tobias Tschuemperlin，2026-12-22）：<https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/>。每周复盘会话日志，筛选标准是 Actionable、Generalizable、Non-obvious，对照仓库现状只开一个 PR。「难题准确率提高约 20 个百分点」属于每晚生成的示例库，不是每周复盘。
- JFrog《LeaderboardCoup》（Yair Benamou、David Cohen，2026-12-21 发布）：<https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/>。Update #3（2026-12-23 07:30 UTC = 12-23 15:30 KL）：OrbitWalrusWeb8/agent-skills-kit 在 12-22 先发布 17 个干净 skill，18:01 UTC（12-23 02:01 KL）给全部 17 个加上加载器，约两小时后；改动两个半小时后 skills.sh 仍显示三项审计通过；README 徽章是作者自己写的静态图片；下架后 GitHub 仓库仍可安装。
- MiniMax ShiJie Xie 长文《面向人类注意力的 Harness 工程：拆解 MiniMax Bunny 的核心机制》（2026-12-24T04:37Z = 12-24 12:37 KL）：<https://x.com/Shijie_MiniMax/status/2135958034560291222>。调研目录里 src-minimax.md 是网页抓取失败（403）的记录，长文全文在 x-byids.json 的 article 字段里，读的是这份。原文：写死「必挑一错」在批量测试中把 8 道做对的题改坏了 7 道；每单另起重型复核吃掉 41% 算力；两步验收是零 Token 代码检查加对照原话验实物；打扰分 L0 静默、L1 知悉、L2 打断。
- OpenAIDevs 发布公告（2026-12-23T19:46Z = 12-24 03:46 KL）：<https://x.com/OpenAIDevs/status/2135824420178682339>。三个预置 agent 文档：<https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/code-review.md>、<https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/ci-diagnosis.md>、<https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/security-review.md>。安全审查文档原文：A report with no findings covers only the changes and paths the agent inspected. CI 诊断文档原文：跳过的测试或缓存命中不算通过，只重试成功一次不能证明测试不稳定。
- 阿里 Open Code Review：<https://github.com/alibaba/open-code-review>。委托模式说明要求每个文件标 reviewed，或 skipped 并写原因，汇总里给出 total_files、reviewed_files、skipped_files 和 coverage_rate。
- GitHub Next 与 Microsoft Research 的 PDD Kit：<https://github.com/githubnext/pdd-kit>。README 标明是研究原型；规则计划经人审到 Status: ready to prove 后才证明；原文：A proof covers only the rules you approve. 报告分 Proven、Tested、Trusted、Not applicable。
- Simon Willison 摘录 Sholto Douglas（2026-12-26）：<https://simonwillison.net/2026/Dec/26/sholto-douglas/>。原文建议定期清理模型自己立的规则，并让它检查自己有没有过度服从随口提到的限制。
- Claude Code CHANGELOG v2.1.354（2026-12-22）：<https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md>。
- Codex rust-v0.180.0（2026-12-23）：<https://github.com/openai/codex/releases/tag/rust-v0.180.0>。

## 只来自队友简报，或视频字幕未读原文

- 视频/播客：Geert Bevin（12-21 简报）、Lex Fridman 对话 Boris Cherny 与 Katelyn Lesse（12-22 简报）、Tessl（12-23 简报）、This Dot Labs（12-23 简报）。字幕未读原文，不作为改蓝图依据。
- 队友简报里的其他条目（Kun Chen 每周架构体检、ytimesy 只留 bash、Eugene Matsyuk 单元测试、Kanbanestrator、OpenCode Code Mode、Uber 内部应用等）读了简报整理，判断不改变本周蓝图的五条主线，没有单独补进蓝图。

## 本周没有查到新工厂做法的来源

按 Page 上 v8 的记录：Anthropic 工程博客（最新仍 11-25）、Cognition 博客（最新仍 12-16）、HumanLayer、cursor/plugins pstack、Geoffrey Huntley（最新仍 12-14）、StrongDM、t3code、yetone/magpie 与 cumora。调研目录里的 magpie、cumora 提交列表看标题是产品修复和性能优化；X 抓取里 ghuntley、humanlayer_dev、strongdm 在窗口内没有帖子，Cognition 的帖子是 Devin 产品和促销。

## 取舍

- 不新增编号步骤：本周材料没有改变工厂骨架，而是把已有步骤里的做法落成细则。
- 新增 3 个术语：左移（shift left）、决策日志（decision log）、延迟投毒 / 供应链投毒（rug pull）。
- 新增「v8 本周新证据」五条判断：左移落成硬流程；人审对象转向 agent 自己拍板的决定；外层循环纳入成功但中途绕过坑的会话日志；审查交代覆盖范围、不逼评审必须挑错；第三方 skill 的延迟投毒和工具环境差异。
- 补充位置：第 2 步、第 10 步、安全补丁 v3、第 12 步、第 13 步、第 14 步、第 16 步、安全补丁 v6、第 17 步、RPI 参考实现旁并列 PDD Kit、问题 4、第 5 部分「人审」。
- 新增 21 条一手来源。写入 sources.md 前检查了四个 content-source/ 目录：这 21 个链接都不在 factory-architect/sources.md 里；其中一部分已被 agent-practice 简报或 prompt-collector 的 prompt 引用，在「出现于」一栏注明。
- 自主等级：仍 L2（推测，待确认）。本周没有冻鱼仓库的新信息。

## 局限

- MiniMax 长文的网页抓取返回 403，改读 X 接口保存的 article 全文。
- 视频和播客没有读字幕。
- 笔记写于同步阶段；Page 已先同步 v8，本次把同样的内容写进知识库仓库和研究笔记。
