---
title: "工厂蓝图 v4 研究笔记"
date: 2026-11-30
tags:
  - research-notes
  - software-factory
  - v4
---

# 工厂蓝图 v4 研究笔记（2026-11-30）：「通过」不等于「做对了」
Page（同一份）: https://cursor.com/canvas/store-a29ce92a-6fc0-47dd-87ed-19add9a31dea/b3de5cb1-d420-4bb9-ae14-3313844a917e

## 收集方式
- 队友「agent 工程实践」11-23 到 11-29 的简报：读盒子上的知识站副本 /workspace/brief-1128/site/content-source/agent-practice/briefs/ 和 /workspace/brief-1129/2026-11-29-agent-engineering.md。
- 「AI 前沿简报」本周产出：盒子上没有可读副本，未能获取。
- 一手来源：用 webFetch 读原文核实关键数字；另用 webSearch 查 Factory、OpenAI Codex、StrongDM、Huntley 本周动态。

## 一手核实过的
- CircleCI, How we built a software factory that builds itself（Michael Webster, 2026-11-19）https://circleci.com/blog/chunk-factory/ ：5 站 Plan / Build / Validate / Integrate / Merge；架构师 agent 写固定结构计划（结果、设计和上下文、未决问题、走通的例子、工作单元），自动审后人分两次批（先设计后单元）；早期「prompt 直接开 PR」的命令被删除，原因是重要决定在写完代码后才被审。conductor 云服务 + 持久执行引擎；规划阶段 agent 只读；每个计划一个 worktree + 短命 microVM sidecar；agent 分工 Architect/planner（Opus）、Scout（Haiku）、Builder（Sonnet）、QA（Opus）；.chunk/config.json 的 gate / autofix 命令；.chunk/reviews/ 下按关注点写审查 prompt；审查检查 pass / fail / warn / skip，至少一项 pass 且无 fail 才批准，只能证明某类问题不存在的给 skip；CI 失败、审查意见、冲突变成「deviation」任务；git 操作交给本地 worker 普通代码；短期凭据绑定发起人；对试图操纵审查 agent 的行为告警；工程师最终点合并。结果：每周合并约为夏天 8 倍、合并中位时间约 1 天降到 1 小时以内、审查 5,000+ PR 批准近 3,900、工厂开约 80% 已合并 PR（三个仓库）。Go 依赖安全升级过了全部测试仍搞坏发版。均为自述。
- Anthropic, Introducing Claude Ship（2026-11-23）https://claude.com/resources/articles/introducing-claude-ship ：Code Review（GA，Quick/Standard/Deep）、PR Steward（beta，保持 PR 绿灯）、Claude Approvals（beta，按团队策略批准）；建议先 observe-only 再设成分支保护必过；Claude Code 团队 6-9 月合并 PR 翻倍多、revert 比例降 40% 以上（Claude 审查只是一层）。PR Steward「不批准、不合并」及计费细节转引自队友 11-24 简报。
- Anthropic, Migrating the Messages API to Rust（2026-11-25）https://www.anthropic.com/research/migrating-api-to-rust ：CPU 每请求约少 70%、首 token 中位延迟约降 20%、不停服；4 月测试约 98% 通过而线上约四分之一输入一致；审计移植测试发现 100 多处被改弱的断言；影子流量；checkpoint + fingerprint；内层 / 外层 / 记忆三层循环。「验证器不能说明修复够不够格上线」一句的细节和 web search 描述被复制的例子转引自队友 11-26 简报（原文对应段落未逐字核对）。
- Anthropic, Building always-on agents（William Hu, 2026-11-13）https://claude.com/resources/articles/building-always-on-agents ：五个部件 event inbox / timers / memory / permissions / outbox；收件箱按来源唯一 ID 去重；凭据由环境外代理注入。
- Anthropic, The enterprise guide to securing coding agents（2026-11-23）https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents ：六个问题；least agency；严格沙箱配 failIfUnavailable，否则沙箱起不来时命令照常运行；凭据路径 Read deny 规则和 credential masking。

## 转引自队友简报（附原文链接，未逐字核实）
- Cloudflare 七条原则（Rajesh Bhatia 11-12 讲座）幻灯片 https://off-the-laptop.rajesh.workers.dev/ ；Mihail Eric 总结 https://x.com/mihail_eric/status/2126064875474685978 ；97% 和 100 万次审查数字来自简报。
- ZoomInfo Brian Kennedy 演讲 https://www.youtube.com/watch?v=DQwcuXgAIA0 ：裁判 65%、294 → 623 等数字来自队友 11-29 简报，我未看视频。
- Dex Horthy《12 Rules for a Software Factory That Doesn't Ship Slop》https://www.youtube.com/watch?v=-NFMsM2y0Vk ：「预期的疼」等要点来自队友 11-29 简报，我未看视频。
- Netflix（InfoQ）https://www.infoq.com/news/2026/11/netflix-sdlc-ai-coding-agents/ ；Shopify https://shopify.engineering/shopify-app-rebuild ：队友 11-28 简报。
- T3 Code https://github.com/pingdotgg/t3code （默认 Full access 权限，队友 11-27 简报）；Worktrunk https://github.com/max-sixty/worktrunk （队友 11-24 简报）；Ray Fernando「给代码库除草」prompt https://x.com/RayFernando1337/status/2124222002076733869 （队友 11-23 简报，蓝图只列来源，第 5 步错题本已覆盖同一思路）。
- Factory 与 Microsoft 扩大合作（2026-11-18）https://factory.com/news/microsoft-collaboration ：只看了搜索结果里的官方页面摘要。

## 未能获取
- 「AI 前沿简报」本周产出；队友对话本身。
- t3code、yetone、Geoffrey Huntley、StrongDM 本周新的一手材料（StrongDM Attractor 页面是旧内容；Huntley 只搜到旧文和第三方文章）。
- 上周对话中提过的 HumanLayer RPI 流程拆解：等冻鱼答复是否要写进蓝图，本版没有写。

## 对蓝图的改动
见蓝图第 7 部分 v4 行：新增 v4 本周新证据小节（4 个案例 + 4 条判断 + 移动端 callout）；第 11 步（计划先批）、第 12 步（收据式验收和测试保护）、v4 安全补丁（六个问题自查），各附 prompt；第 2 部分 v4 缺口补充；6 个术语；16 条来源；顶部一句话结论加 v4 一句。自主等级判断不变。
顺带修正：上一版导出的 blueprint.md 一句话结论里有一段重复文字（「人只挑方向、看 5 分钟审查包」重复了一次），Page 本身没有这个问题。
