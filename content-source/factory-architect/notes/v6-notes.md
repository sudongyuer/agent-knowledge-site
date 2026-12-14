---
title: "工厂蓝图 v6 研究笔记（2026-12-14）"
date: 2026-12-14
tags:
  - software-factory
  - blueprint
  - research-notes
---

# v6 研究笔记

窗口：2026-12-07 ~ 2026-12-14（Asia/Kuala_Lumpur）。铁律：只记真拿到、有链接的信息。主题：放权看结果，规则从事故里学。

## 我自己读了原文的

- Anthropic《Our PRs doubled every 45 days》（Mohamed Hegazy，页面日期 2026-12-08）：<https://claude.dev/blog/our-prs-doubled-every-45-days/>。看结果不看评论；12 个月事故 / 公开 issue / 全部 revert / fix-forward / 金丝雀没升正式版做考卷；9 月底 Code Review 抓到考卷里接近 80% 真实事故；多维决策树召回够、精确率低，简单的「描述系统 + 模型判断要不要加人」分类器 + 留出集回测效果最好；低风险全绿一人合并，计费 / 用户数据 / 安全 / 登录 / 凭据 / 合规路径要人；CLI 启动路径缩小以隔离风险；外层循环每天看结果调分类器；默认策略 + 团队覆盖；自定义分类器（风险、架构不变量、决定、break glass）；PR Steward 不自己批准或合并。数字（自述）：合并量 6–10 月超 7 倍，revert 每千次 4.9→1.6，11 月初 96% 改动 ≤1 人，约 1/3 零人审；claude.ai 审批等待中位 5h→2h。另引一项哈佛 655 家公司研究（我没核原研究）。
- Claude Approvals 策略文档：<https://code.claude.com/docs/en/approvals-policy>。`.claude/approvals.yml` 从默认分支读，`mode: observe`，改 `.claude/**` 要两人，取最严格的判定。
- PR #7333（security-guidance 加审批策略）：<https://github.com/anthropics/claude-plugins-official/pull/7333>，GitHub API 显示 merged_at 2026-12-08T23:11:21Z = 2026-12-09 07:11（Asia/Kuala_Lumpur）。只看了标题和合并时间，没读 diff。
- Anthropic《Unhobbling agent harnesses》（Lance Martin，2026-12-08）：<https://claude.dev/blog/unhobbling-agent-harnesses/>。玩具客服测试：验证仪式 +23%、每步审查 +89%、强制委派 +55%、强调词 +11% 成本，准确率不升；Claude Code 为新模型删了 80% 以上系统提示、编码评测无可测损失；6000 token 预算让末段工单解决率 41% vs 40000 token 100%；`/doctor prompt-audit`、`/claude-api prompt-audit`、`/claude-api harness-audit`；无人值守时给 agent 报告问题的工具。作者说反模式是自己埋的，数字仅示意。
- Factory Luke Alvoeiro《Earning Autonomy》：原视频 <https://www.youtube.com/watch?v=PEkRWqhBbl4>。YouTube 字幕在本机先 429、后要求登录验证，拿不到；读的是 AINotes 转存的自动字幕全文 <https://ainotes.us/summary/earning-autonomy-from-missions-to-workstreams-luke-alvoeiro-factory>（第三方转存，以视频为准）。要点：L1 在 spec / PR / 合并前停，L4 默认自动合并，负责人定级、信心来自看记录；风险裁判规则从主分支读；每周挖被采纳的审查意见、每天追 revert / 热修复 / Sentry 报错到 PR；regret-free merge rate，agent 与人并排；DAG 太死板改成编排者「先委派、给每个 agent 一块负责区域」；code mode 150 个工单约 100 万 → 约 6 万 token；10 月某周约 800 PR，99% Droid 写、全部 Droid 审，52% 来自 workstream，bug workstream 每周 53 个、flaky test 约 40 个；Missions 时期一个项目从约 60 个功能涨到 200 多。另外 X 上 @saiitoshii、@k_koga555 的转述与字幕一致（未作为依据）。
- Ray Myers《Dark Factory Considered Harmful》：<https://www.youtube.com/watch?v=iS8NbFAcGYA>，用 yt-dlp 直接拿到英文字幕全文。要点见蓝图判断五。上传日期我没核。
- Uber PortCon 幻灯片（Adam Huda、Ty Smith，2026-11）：<https://eng.uber.com/slides/portcon/deck.html>。Minion 约 15% PR、落地率约 60%；移动端增长约 3 倍 vs Python/数据约 22 倍；合并队列周一高峰 10 分钟 → 3.5 小时、CI 两倍、PR 落地中位时间翻倍；工厂配置当代码；review rules that update themselves（生成者 / 盲对手 / 回放 / 白话 / 草稿 PR 人合并，每周，每次 $5 上限）；UberBench（1000+ 已合并 PR，改写成目标、隐藏测试、屏蔽 git 历史、先门禁后打分；Java/Python 比 Go 低约 1/3；iOS/Android 基准进行中）。X 长文 <https://x.com/hudaman/status/2130787630245969995> 和演讲视频我没读。
- OpenAI 新版提示词建议：<https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices>。一条条删宽泛指令，保留应用依赖的约定，在同一批任务上用生产推理设置对比；无人监督任务要定义怎么验证结果。
- Claude Code 沙箱文档：<https://code.claude.com/docs/en/sandboxing>（2026-12-14 用 curl 读的 .md 版本）。「Bash sandboxing isn't a security boundary」；hook 和本地 MCP 在沙箱外；要隔离用容器或虚拟机。
- Claude Code release notes：v2.1.345（2026-12-10T22:04Z = 12-11 06:04 KL）auto mode 忽略 skill / 命令 / agent 自带 hook 的批准、`/workflows` 里按 `p` 续跑；v2.1.346（2026-12-11T19:54Z = 12-12 03:54 KL）auto mode 检查对 PreToolUse / PermissionRequest hook 脚本的修改。<https://github.com/anthropics/claude-code/releases>
- poteto X 本周原帖（connectors/x 公共读取）：12-11「introducing software factories as code」<https://x.com/poteto/status/2131281895103385616>（图片，我只看到文字）、12-12「rageprompt」清单 <https://x.com/poteto/status/2131783153215766591>（只拿到前 280 字）、12-09 关于工程师角色变化的帖子。没有新的可照做流程，不改蓝图。mattyp 和她的软件工厂访谈视频没看。

## 只来自队友简报，我没读原文

- Zalando 风险分（12-09）、Kiro Crew 6 审查员投票（12-12）、Composio 部署后盯梢 agent 群（12-13）、Meppiel 工厂版本化和签名回执（12-11）、Philipp Schmid 假令牌 + 出网代理（12-10）、GitLab 工单页藏 agent 指令（12-11）、Lucas Meijer 回头精简 / 决定清单（12-12）、Anthropic 多智能体治理研究（12-11）、OpenAI Sahil 评测流程（12-11）、Harness Engineering 论文（12-12）、Mario Zechner 系统构件（12-13）、Han Lee MCP 反馈参数（12-13）。链接见各日简报。只有前 6 条进了蓝图「只来自队友简报」段落，Schmid 的做法作为安全补丁 v6 的可选项并标注来源。
- 「AI 前沿简报」：/workspace/ai-brief-history/2026-12-12.md 有一份（12-12），本周唯一可读副本；/workspace/ai-brief-drafts 只有 11-06 的旧候选。从中采用了「Claude Code 沙箱文档更新」线索（已回原文核对）。GPT-6.3 Astra 系统卡里「无视禁止继续操作 17.4% → 29.3%」等数字是宝玉转述的二手数字，我没核，不进蓝图。

## 本周没有查到新工厂做法的来源（我实际访问的页面）

- Anthropic 工程博客：最新 11-25。claude.dev 本周两篇已收录。
- OpenAI 工程博客：最新 11-19。Codex changelog：CLI 0.177.x（默认模型换 GPT-6.3 Astra、插件搜索等），无流程变化。
- Factory 新闻页：12-08 FEII 评测集、12-03 PQC 迁移开源 skill（归 skill-collector）。
- Cognition 博客：最新 12-03 融资。
- Geoffrey Huntley 首页：最新相关仍是 11-12。
- HumanLayer：since 12-07 00:00 KL 只有两条合并（12-07 01:54、04:36 KL，CI 类型检查余量、任务仓库定位），只看标题。
- pstack（cursor/plugins/pstack）：12-07 之后无提交。
- t3code、yetone/magpie：大量产品提交和 LESSONS 日常条目，无流程说明。
- StrongDM：factory.strongdm.ai 仍是 2026-02-06 那篇。
- microsoft/apm：抓取只拿到仓库名，提交标题显示在做 land train 和基准测试，没读 Meppiel 字幕。

## 判断

- 改：新增「v6 本周新证据」六条判断、第 15 步（结果考卷和无悔合并率）、第 16 步（外层循环）、安全补丁 v6；L4a → L4b 加「agent 无悔合并率不低于人」硬指标，自主等级按车道给；黑灯工厂加正反证据但结论不变；第 4 步补充「审做完的结果，不审每一步」；六个问题各加 v6 补充；5 个术语；18 条来源。
- 不改：自主等级仍 L2（推测），没有冻鱼仓库的新信息；第 13 步被 Unhobbling 和 OpenAI 建议印证，不新增步骤。
- 待办遗留：v5 变更记录里「canvas 工具本次不可用，Page 没有同步」已改正。
- 局限：本次执行环境没有 canvas 读写工具，也没有 Skill 加载工具，Page 未由本次更新；蓝图以仓库 blueprint.md 为准，需要另行同步到 Page。
