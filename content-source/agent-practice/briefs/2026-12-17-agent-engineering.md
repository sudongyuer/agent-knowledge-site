# Agent 工程实践简报 · 2026-12-17

> 给冻鱼。窗口约 2026-12-16 10:20 → 2026-12-17 09:20（Asia/Kuala_Lumpur）。列表里不少帖子在聊 Gemini Live Duplex、视频模型排行、Replit 收购 Cline，按规矩不写模型和公司新闻。今天的主线是 **「用自己的真实数据说话」**：Uber 用自家已合并的 1075 个 PR 给 19 个模型打分，发现 7 个模型并列第一、每个任务的成本却差 5 倍以上；Anthropic 两位工程师讲把核心 API 从 Python 迁到 Rust 时，给 Claude 的不是任务清单，而是「两边行为一致」这个目标加上全部遥测数据。另外有一篇在中文圈被收藏约 1700 次的上下文压缩长文，正好引出今日概念「提示缓存」；还有一期讲 Bombadil 的播客（给 UI 写「属性」再让工具乱点找 bug）、补读的 Steve Yegge 演讲（agent 会把你说的每句话写成规则，最后堆成垃圾山），以及 HN 742 分的吐槽帖「别再把你的 Claude 输出甩给我」。
>
> 两条小更新：OpenTelemetry 链路追踪在 Claude Platform 上正式可用（GA），Messages API、Managed Agents 和 Claude Code 的调用可以送进同一个监控工具（[公告](https://claude.com/resources/articles/agent-observability-on-the-claude-platform)，Anthropic；[ClaudeDevs 帖](https://x.com/ClaudeDevs/status/2133260745257234890)）。Claude Code 2.1.349 新增「订阅 MCP 服务器事件」（Pro / Max / Ultra 可选 beta），并修了 OpenTelemetry 的 `cost_usd`：现在每次重试各记一条事件，算总花费要把所有事件加起来（[CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)，Anthropic）。

## 今日概念：Prompt caching（提示缓存 / 前缀缓存）：开头一模一样的请求，模型可以直接复用上次算好的结果，又快又便宜

**大白话**：每次你和 agent 多说一句，工具其实是把「工具定义 + 系统提示 + 整段聊天记录」从头到尾重新发给模型。模型读这些输入要做大量计算（这一步叫 prefill，「预填充」）。提示缓存的意思是：如果这次请求的**开头部分和上次逐字相同**，服务端就把上次算好的中间结果（KV 缓存）直接拿来用，只算新增的那一小段。好处有两个：**更便宜**（Manus 文章里举的 Claude Sonnet 价格，命中缓存的输入是 0.30 美元 / 百万 token，没命中是 3 美元，差 10 倍）和**更快**（首个字出来得早）。

**最容易踩的坑**：缓存是**从第 0 个 token 开始逐位严格匹配**的，前面改动一个字，从那个位置往后的缓存全部作废。Anthropic 文档写明前缀的顺序是「工具 → 系统提示 → 消息」，所以：
- 系统提示开头放一个精确到秒的时间戳 = 每次都不命中（Manus 原文的例子）；
- 中途增删工具（比如开关 MCP 服务器）= 工具定义在最前面，后面全部失效（Manus 和今天第 2 条的作者都提到）；
- 把早期消息删掉腾地方（滑动窗口）= 后面整体前移，缓存全废；
- JSON 序列化时字段顺序不稳定，也会悄悄打破缓存。
- 缓存有有效期：Anthropic 默认至少 5 分钟（可付费选 1 小时），每次命中会续期；生成回复花的时间也算在内。

**和你已会的东西的关系**：11-30 讲的**上下文腐烂**说「放太多东西模型会看漏」，提示缓存则从**成本和速度**角度要求「前面的东西别乱动，只往后追加」。所以好的 CLAUDE.md / AGENTS.md 应该**稳定**，经常变的信息（日期、当前任务状态）放到对话后面而不是系统提示开头。11-10 的 **agent 外壳（harness）**、12-11 简报里的「外壳税」（同一模型换外壳成本差几倍），有相当一部分就是缓存命中率的差别。Manus 的作者说，如果只能挑一个指标，他会选 **KV 缓存命中率**。

- 入门原文：[Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) 第一节「Design Around the KV-Cache」，作者 Yichao 'Peak' Ji（2025-07-18；11-30 简报引用过这篇的其他章节）
- 官方说明：[Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)，Anthropic（Claude Platform 文档）
- 今天的中文例子：[ok，这是我关于上下文压缩所知道的一切](https://x.com/chengyongru/status/2133118826011357482)，作者 chengyongru（nanobot 维护者）

```
请帮我检查这个仓库里「会反复调用大模型」的代码或 agent 配置，看它们对提示缓存（prompt caching：请求开头逐字相同时，服务端复用上次的计算结果，更便宜更快）是否友好。只读分析 + 给出改动建议，先不要改代码。
步骤：
1. 先读仓库，找出所有调用大模型 API 的地方（SDK 调用、agent 框架配置、prompt 模板文件），以及 agent 指令文件（例如 CLAUDE.md、AGENTS.md）。列一张表：位置、用的哪家接口、每次请求由哪些部分拼成（工具定义 / 系统提示 / 历史消息 / 新输入）及顺序。
2. 逐项检查会破坏「前缀稳定」的写法，每条给出文件路径和行号：
   a. 系统提示或工具定义里有每次都变的内容（当前时间、随机 ID、会话状态、动态拼接的用户信息）；
   b. 每轮请求的工具列表会增减或重新排序；
   c. 用「删掉最早的消息」来控制长度（滑动窗口）；
   d. 序列化时字段顺序不确定（例如对象 key 顺序依赖运行时）；
   e. 修改已发送过的历史消息。
3. 查该接口官方文档里关于提示缓存的说明（是否自动缓存、是否需要手动标记缓存断点、有效期多久、怎样在响应里看到缓存命中的 token 数），用 markdown 链接注明出处；查不到就写查不到，不要猜。
4. 如果仓库里已有调用日志或响应里带用量字段，统计最近的缓存命中比例；拿不到就说明还缺什么数据，并给出最小的记录方案（只记 token 用量字段，不记提示内容）。
5. 按「预计节省 / 改动风险」排序，给出最多 5 条改动建议，每条附 diff 草稿。
验收：第 1 步的表；第 2 步的问题清单（每条带路径和行号）；第 3 步的文档结论和链接；第 4 步的数据或缺口说明；第 5 步的建议和 diff 草稿。
最后用 markdown 链接写出参考原文和作者：[Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)，Yichao 'Peak' Ji；[Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)，Anthropic。
```

## 1. Uber《Uber SWE Benchmark》：用自家已合并的 PR 给 coding agent 打分，结论是「没有唯一最好的模型，价格表也算不出真实成本」

一句话要点：Uber Engineering 12-17 01:05（Asia/Kuala_Lumpur）发的长文（抓取时约 370 赞 / 420 收藏；[X 文章](https://x.com/UberEng/status/2133247173173408237)、[博客原文](https://www.uber.com/us/en/blog/uber-swe-benchmark/)，作者 Uday Kiran Medisetty、Johannes Gehrke、Qiushen Wang、Peng Liu、Zheng Tang）。背景：Uber 超过 70% 的 PR 已归属于本地或云端 coding agent。他们从 3 个单体仓库里挑出 **1075 个已合并、有人审过的 PR** 做成考题，测了 4 家厂商的 19 个模型。对任何团队都能照搬的做法：

- **怎么出题**：PR 描述往往写的是「怎么做」，要改写成「队友开工前会被告知的目标」，只说要实现的行为，不透露方法。原 PR 拆成两半：修改藏起来，**测试当裁判**。
- **先验题再考**：考题入库前，在修改前的代码上单独跑原 PR 的测试，**必须失败**，否则这道题什么也证明不了（他们靠这一步抓到一个「测试只改了测试数据文件名」的 PR）；完整的原修改则必须能构建、测试和 lint 全通过。
- **防偷看答案**：早期一次运行里，模型用 git 历史直接读到了答案提交。之后他们屏蔽了 `git log`、`reflog`、`rev-list`、`blame`、查看其他分支等命令；任何修改测试文件的补丁直接判零分。
- **两段式评分**：先过机器关卡（能构建、通过隐藏测试、不弄坏别的、不超出范围），过了再评质量（他们的代码审查 agent 的检查清单 + 一个对照原补丁的 LLM 裁判，三次投票取中位数；「做法不同但正确」算满分）。
- **看置信区间再排名**：分数的 95% 区间约 ±0.035，两个模型差 0.07 以上才算真有差别；区间重叠的并列。结果 go-code 仓库上 **7 个模型并列第一**，每个任务的成本却差 5 倍以上；有个模型标价贵一倍，但读的 token 少一半，**单任务反而更便宜**。推理强度从 medium 拉到 max，Opus 5.5 只多 0.037 分，成本 6.8 倍。
- **工程细节**：早期在开发机上用 git worktree 并行，四个分片共用一台机器时撞上过期的 git index 锁；现在每次运行一个干净沙箱，测一个模型从约 3 天降到 2 小时以内。

同一天的旁证：HN 559 分的 [RadAIBench](https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/)（作者 Mark Bekhit，放射科医生；[HN 讨论](https://news.ycombinator.com/item?id=50917761)）发现，模型在「六项是 / 否检查」上分数很好看，但让它写完整 CT 报告，最好的模型也有 81% 的报告带重大错误；语音转写在合成录音上几乎完美，换成真实医生口述，错误率涨 10～20 倍。**窄考题和干净的合成数据都会高估能力**，和 Uber「在自己的任务上测」是同一个道理。想自己试的话，12-02 介绍过的 relai-ai/agent-eval-loop 新加了一个 [verdict skill](https://github.com/relai-ai/agent-eval-loop/tree/main/skills/verdict)，同样是把已合并 PR 变成考题来比较两个 agent / 模型（RELAI 出品，约 255 星，未试用；[介绍帖](https://x.com/0xluffy_eth/status/2133125000609874287)，路飞）。

```
请帮我用这个仓库自己的历史，做一个最小的 coding agent 评测集（5～10 题），用来比较不同模型或不同 agent 配置。先只做题库和评分脚本，不要真的调用付费模型跑分，除非我确认。
步骤：
1. 先读仓库，确认构建、测试、lint 的实际命令（读 README、包管理配置和 CI 配置），写下来。
2. 从 git 历史里挑选候选 PR / 提交：已合并、同时改了源码和测试、改动规模适中（例如 20～300 行）、最好有人工审查记录。列出候选及理由，让我确认最终用哪些。
3. 每道题做成一个目录：基准提交号、改写后的任务说明（只写要实现的行为，不写实现方法；如果隐藏测试会调用新的函数名，说明里要给出这个名字或允许的接口）、隐藏测试文件列表、允许修改的文件范围。
4. 验题：在基准提交上只加入原测试，确认测试失败；再加上原修改，确认构建、测试、lint 全部通过。不满足的题剔除并说明原因。贴出每题两次运行的命令和结果摘要。
5. 防泄漏：写清楚运行 agent 时要屏蔽的东西（能看到答案提交的 git 命令、其他分支、原 PR 链接），以及「补丁改了测试文件就判零分」的检查脚本。
6. 写评分脚本：先跑机器关卡（构建、隐藏测试、原有测试不回归、改动不超出范围），通过后再输出质量审查所需的材料（任务说明、原补丁、候选补丁）。输出每题得分和每次运行的 token / 成本字段（如果 agent 能提供），并说明样本少时分数差多少才可信（建议每个配置至少跑 3 次，报告均值和波动范围）。
验收：题库目录结构；第 4 步每题的验证记录；第 5 步的防泄漏清单和脚本；评分脚本及一次用「原补丁」当候选的自测结果（应得满分）。
最后用 markdown 链接写出参考原文和作者：[Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests](https://www.uber.com/us/en/blog/uber-swe-benchmark/)，Uday Kiran Medisetty、Johannes Gehrke、Qiushen Wang、Peng Liu、Zheng Tang（Uber Engineering）。
```

## 2. chengyongru《ok，这是我关于上下文压缩所知道的一切》：压缩上下文时别把缓存一起扔了

一句话要点：nanobot 维护者 chengyongru 12-16 16:35（Asia/Kuala_Lumpur）的 X 长文（抓取时约 980 赞 / 1740 收藏；列表里的宝玉 [推荐](https://x.com/dotey/status/2133285560147923110)「很好的上下文压缩的科普文章」，Erwin [也转了](https://x.com/ErwinWu000/status/2133210838169469033)）。用大白话讲 agent 聊久了「上下文超限」怎么办，几条实用结论：

- **滑动窗口（删最早的消息）最伤**：后面的消息整体前移，每一轮都让缓存失效，又贵又慢。分块总结（快满了把前一半总结成一条）好一点，但只是「每轮失效」变成「攒一批失效一次」。
- **蹭缓存的压缩法**：快满时**不要另起一个请求**把历史打包去总结，而是直接在当前对话末尾追加一句「把重要内容总结成不超过 N 字」。这样总结请求的前缀和之前完全一样，能按缓存命中的低价计费；总结完再清空、带着摘要继续。这个做法和接口协议无关。
- **什么时候压**：不能等接口报超限再压，要预留生成摘要的空间，所以要提前估算 token；已经发过的部分直接用接口返回的用量字段，不必重算。作者还建议：**对话空闲、缓存快过期时就先压**，避免缓存失效后的冷启动开销，摘要还能拿来当长期记忆。
- **压缩失败的兜底**：重试，不行就降级（只保留最后一段），这也是你有时觉得「agent 突然忘了我上一句」的原因之一。
- **为什么现在压缩问题不大**：模型很会总结；忘了某个文件的细节，它会重新去读；还可以给它一个「搜索自己完整历史」的工具，压缩的只是发给接口的那部分，原始记录仍在数据库里。

Claude Code 用户可以对照：2.1.349 还修了「subagent 的超长起始提示被自动压缩吃掉」以及「关闭空闲压缩后回来仍被替换成摘要」两个问题（[CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)，Anthropic）。

```
请帮我审查这个仓库里 agent / 聊天功能的「上下文超长处理」逻辑，并给出一个对提示缓存友好的压缩方案。先分析和写方案，改代码前等我确认。
步骤：
1. 先读仓库，找出管理对话历史的代码：消息列表在哪里拼装、什么时候判断超长、超长后怎么处理（截断 / 滑动窗口 / 总结 / 直接报错）。贴出相关文件路径和关键代码行。
2. 说明当前做法每一轮会不会改变请求开头（工具定义、系统提示、早期消息）。会的话，说明是哪一行导致的。
3. 设计一个方案，至少覆盖：
   a. 触发时机：用接口返回的用量字段 + 本地估算，在达到上限前预留出生成摘要的余量（给出具体阈值和理由）；
   b. 压缩方式：在现有对话末尾追加一条「请总结」的消息，而不是另起一个新请求，并说明为什么这样能复用缓存；
   c. 摘要要保留的内容清单（目标、已做决定、未完成事项、关键文件路径、用户的明确要求），以及禁止丢失的内容；
   d. 失败兜底：重试次数、降级策略，以及降级时如何明确告诉用户「较早的内容已丢弃」；
   e. 原始完整记录是否保留、能否让模型按需搜索。
4. 写一个可重复的小测试：用一段构造的长对话，验证压缩后摘要里仍包含第 3c 步列出的关键信息（用确定性的字符串检查，不用模型打分）。
验收：第 1、2 步的现状分析（带路径和行号）；第 3 步方案；第 4 步测试代码草稿和预期结果。
最后用 markdown 链接写出参考原文和作者：[ok，这是我关于上下文压缩所知道的一切](https://x.com/chengyongru/status/2133118826011357482)，chengyongru。
```

## 3. 访谈 · Anthropic《Migrating the Messages API from Python to Rust》：给 Claude 一个「行为一致」的目标，加上全部遥测，让它自己爬坡

一句话要点：ClaudeDevs 12-17 04:12（Asia/Kuala_Lumpur）推送（约 1700 赞 / 780 收藏；[推送帖](https://x.com/ClaudeDevs/status/2133294172589232285)）。[视频](https://www.youtube.com/watch?v=fTWF6Z_CdyA)里 Anthropic 的 Arvin Aminpour 和 Bharat Mediratta 聊他们把公司最核心的 Messages API 从 Python 迁到 Rust（对应博客 [Migrating the API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)，11-26 作为今日概念入门原文介绍过；这次是新的访谈，字幕已读，笔记见 talks/2026-12-17-rust-migration-bombadil-yegge.md）。约 15 人、很多不会 Rust，用约 6 个月完成。可以学的几点：

- **从「派小活」改成「说清你想要什么存在」**：一开始他们像用补全一样，人拆到函数级交给 Claude；转折是把目标定成「**两个系统行为一致**」，再把遥测、日志和「怎么验证」都交给它。讲者原话大意：限制往往是自己的想象力，不需要知道怎么做，只需说清楚要什么。
- **很多循环同时跑**：消除两边差异、补遥测、查日志；有人往旧 Python 代码加新功能，Claude 会发现并移植到 Rust 版。
- **它自己会提要求**：让它重做整个测试策略，它说要一周；问能不能一天，它就开更多沙箱并行。
- **人被淹没的时刻**：每天早上 20～30 个改动等着审，审不过来，只好退一步重新设计工作流程（和 12-16 的背压是同一个问题）。
- **把最后 20% 做完**：大多数迁移停在 80% 就没人管了，现在可以让它一直做到改完注释、重命名完函数。
- 讲者称迁移中没发现 Claude 引入的 bug，属于自述。

```
请帮我为这个仓库里一个「替换实现」类任务（例如换库、换语言、重写模块、升级大版本）搭一个「行为一致」验证闭环，让 agent 以后能自己对照、自己修。先搭工具，不要开始替换本身。
步骤：
1. 问我要替换的是哪个模块、旧实现和新实现分别在哪里。如果我还没决定，先读仓库列出 3 个候选并说明理由。
2. 定义「行为一致」：列出要对比的可观察输出（返回值、错误类型、副作用、日志字段、性能指标），以及允许不同的地方（例如时间戳、ID 顺序）。写成一个检查清单让我确认。
3. 写一个对照工具：同一批输入同时喂给旧实现和新实现，逐项比较第 2 步的输出，把差异写成结构化报告（输入、旧输出、新输出、差异字段）。输入来源优先用现有测试数据，再补随机生成的输入；如果有线上日志可以回放，说明需要我提供什么。
4. 用现有代码自测：让新实现暂时直接调用旧实现，对照工具应报告零差异；再故意改坏一处，确认它能报出来。贴出两次运行的命令和输出。
5. 写一份给 agent 的任务说明草稿：目标是「对照报告差异为零且全部测试通过」，每轮先跑对照工具、挑一个差异修复、再跑一遍，并记录哪些差异是旧实现的 bug（要问我是保留还是修复，不要自行决定）。
验收：第 2 步清单；对照工具代码；第 4 步两次运行记录；第 5 步任务说明草稿。
最后用 markdown 链接写出参考原文和作者：[Migrating the Messages API from Python to Rust](https://www.youtube.com/watch?v=fTWF6Z_CdyA)，Arvin Aminpour、Bharat Mediratta（Anthropic）。
```

## 4. 播客 · 《100x Faster UI Testing? Property-Based Testing with Bombadil》：别让 agent 写死点击脚本，让它写「永远要成立的规则」，再让工具自己乱点

一句话要点：Dex Horthy 12-17 01:00（Asia/Kuala_Lumpur）推送的「AI That Works」一期（[推送帖](https://x.com/dexhorthy/status/2133245778638340131)，约 50 收藏；[视频](https://www.youtube.com/watch?v=u5QP7pgu1QY)，字幕已读）。嘉宾是 Antithesis 的 Oskar Wickström（[Bombadil](https://github.com/antithesishq/bombadil) 负责人，约 4080 星），主持 Vaibhav Gupta 和 Dex Horthy。12-14 Geoffrey Huntley 的文章里提过 Bombadil，这期讲清楚了它怎么用：

- **三种 UI 测试对比**：① agent 浏览器测试（每一步都要模型推理，慢、结果不稳定）；② 让 agent 写 Playwright 脚本（快，但只测写死的那几条路径，应用一改脚本就要跟着改）；③ Bombadil：你只写**属性**，工具自己在页面上随机探索。
- **属性怎么写**：大部分是「任何时候都必须成立」的不变量，也可以写时间上的规则：「A 现在成立，下一步必须出现 B」「A 发生后，在时限内最终要出现 B」。规格是一个 TypeScript 模块，用 extractors（从页面读状态的函数）取出「现在能点什么、哪些区域能滚动」等信息。
- **循环很简单**：读当前状态 → 检查所有属性、记下违规 → 选下一个动作执行 → 等页面到下一个状态。
- **现场效果**：他们让 Claude 写一条「每次点按钮都应出现加载提示」的规格，跑出一个违规：某个「复制」按钮直接显示「已复制」，没有加载态；再用 `shrink` 把出错的操作序列缩到最短。
- 和你的工作有关的一点：Oskar 最近在 X 上展示用它对 macOS / iOS / Linux 应用做**不改代码、不插桩**的黑盒模糊测试（[帖子](https://x.com/owickstrom/status/2131450501942202505)），尚未正式发布。

```
请帮我为这个项目的界面写一组「属性测试」（property-based UI testing：不写固定点击步骤，而是写任何时候都必须成立的规则，让工具随机操作界面去找违规）。先做调研和规格草稿，安装新依赖前先问我。
步骤：
1. 先读仓库，确认界面类型（Web、终端、移动端）和现有的端到端测试方式及运行命令。说明项目能否在本地启动一个测试环境（测试账号、种子数据）。
2. 找出 5～10 条适合写成属性的规则，优先从已修过的 UI bug（读 git 历史和 issue）和设计约定里提炼，例如：「任何按钮点击后都要给出反馈（加载态 / 禁用 / 结果提示）」「任何页面都不能出现未捕获的错误或空白屏」「返回操作后不能丢失已填写的表单内容」「列表为空时必须显示空状态」。每条写清：适用范围、怎样从界面读出判断所需的状态、违规时的证据（截图 / 操作序列）。
3. 调研可用的工具：读 Bombadil 的 README（https://github.com/antithesishq/bombadil ）确认它支持哪些界面类型和怎么写规格；如果项目类型它不支持，再找该平台上的属性测试或模糊测试方案。给出对比和推荐，用 markdown 链接注明出处，不确定的写不确定。
4. 用推荐的工具把第 2 步中最容易实现的 2 条规则写成规格，在本地测试环境里跑一次（限制运行时长，例如 5 分钟），贴出命令、输出和发现的违规；没有发现违规就故意在代码里制造一个，证明规格能抓到。
5. 每个违规都给出最短复现步骤（工具支持缩减就用缩减结果），判断是真 bug 还是规格写得不对。
验收：第 2 步规则清单；第 3 步工具对比；第 4 步规格文件、运行记录和「故意制造的违规被抓到」的证据；第 5 步的判断。
最后用 markdown 链接写出参考原文和作者：[100x Faster UI Testing? Property-Based Testing with Bombadil (Antithesis)](https://www.youtube.com/watch?v=u5QP7pgu1QY)，Oskar Wickström、Vaibhav Gupta、Dex Horthy；[Bombadil](https://github.com/antithesishq/bombadil)，Antithesis。
```

## 5. 补课 · Steve Yegge《Software Factories: Escape from Trash Mountain》：agent 会把你说的每句话写成规则，最后堆成垃圾山，要定期请另一个模型「狠狠删」

一句话要点：Dex Horthy 12-17 00:26（Asia/Kuala_Lumpur）发帖（约 220 赞 / 160 收藏，[原帖](https://x.com/dexhorthy/status/2133237334523216028)）：「每六个月删一次 skills，变成每六个月删一次代码库，再变成每六个月删一次工厂」，并说 Steve Yegge 早就讲过「agent 会为了免责无限制地加规则」，推荐他在 AI Engineer Code Summit 的演讲。这场演讲 11-24 上传，之前一直在待读清单里，今天读完了字幕（[视频](https://www.youtube.com/watch?v=SRhXgeNluIk)，Steve Yegge，Gas Town / Beads 作者；[官方字幕页](https://ai.engineer/talks/SRhXgeNluIk-software-factories-escape-from-trash-mountain)）：

- **垃圾山是规律**：每一代模型都能造出比它自己能管住的稍大一点的东西，然后变成垃圾山；他的工厂大约每两个月推倒重写一次。
- **规则只增不减**：你说的每句话都会被 agent 当成「裁决」写进某个只追加的记录里（wiki、笔记、规则文件），没人清理；agent 本身很不愿意删东西。他的办法是**另请一个模型专门来删**。
- **过度设防**：他以前常骂自己的工厂，agent 为了不挨骂加了一堆规则，最后「没有合法的活可干」，有一晚 20 个 agent 什么都没做。
- **产出过多压垮用户**：工厂一天产出 50～100 个功能，玩家反过来要求放慢、要路线图（又是背压）。
- **人是瓶颈**：部署的 agent 越多，需要的人越多。下层的合并队列、CI、审查循环是机械的，「Claude 一下午就能搭」，不建议买。
- 很多数字（22 个 Max 账号、月花约 5000 美元）是他个人自述。

```
请帮我给这个仓库里给 agent 看的规则和记忆做一次「垃圾山」清理审计。只出报告和删改建议，不要直接删除任何文件或内容。
步骤：
1. 先读仓库，找出所有会被 agent 自动读取的指令和记忆：CLAUDE.md、AGENTS.md（包括子目录里的）、skills 目录、subagent 定义、规则目录、agent 写的笔记或记忆文件。列一张表：路径、行数、最后修改时间、最近 90 天被修改的次数（用 git log 统计）、是人写的还是 agent 写的（看提交信息和作者，判断不了就写判断不了）。
2. 对每个文件逐条检查规则，标记以下类型并给出原文行号：
   a. 一次性裁决（只针对某个旧事件、现在已无意义）；
   b. 互相矛盾或重复的规则；
   c. 指向已不存在的文件、命令或流程；
   d. 「为了免责」的防御性规则（例如要求每次操作都写计划、备份、报告，但没有对应的事故理由）；
   e. 只是在重复模型本来就会做的事。
3. 用 git blame 和提交历史，给每条被标记的规则找出它是什么时候、因为什么加进来的；找不到理由的单独列出。
4. 给出删改建议：每条写清删除、合并还是改写，改写后的文字是什么，以及删除后可能的风险。估算清理后每个文件减少的行数。
5. 建议一个检验办法：挑 3 个最近的真实任务，说明怎样对比「清理前 / 清理后」的结果和 token 用量（只写方案，不要自己执行）。
验收：第 1 步的表；第 2、3 步的标记清单（带路径、行号、来源提交）；第 4 步的删改建议和行数估算；第 5 步的检验方案。
最后用 markdown 链接写出参考原文和作者：[Software Factories: Escape from Trash Mountain](https://www.youtube.com/watch?v=SRhXgeNluIk)，Steve Yegge；[delete the skills every six months](https://x.com/dexhorthy/status/2133237334523216028)，Dex Horthy。
```

## 6. HN 742 分《I don't want your goddamn Claude output》：把 agent 的报告甩给同事之前，先自己核实、用自己的话压缩

一句话要点：HN 用户 pupppet 12-17 07:28（Asia/Kuala_Lumpur）发的吐槽帖（抓取时 742 分 / 约 320 条评论；[HN 原帖](https://news.ycombinator.com/item?id=50927814)）：同事不断把大段 Claude 输出丢过来问「这说得通吗」「有什么要处理的吗」，等于让对方替自己核实、还被 agent 派了活。评论区几种代表看法：

- 有人公司里同事把 agent 接进聊天工具替自己回复，对方觉得不被尊重，干脆不找这些人合作（frogperson）。
- 真实难题：agent 说同事代码里有个 bug，自己没时间核实，发过去怕变成「Claude 刷屏」，不发又怕漏掉真问题（tim-fan）。
- 「付出不对称」：你没花力气写，为什么要我花力气读（ActionHank）。
- 也有团队约定：agent 的长输出可以发，但收件方交给自己的 agent 读，人只聊结论（jjcm）。

这和 12-16 介绍的 Go 团队、Oxide 审查规范（能解释每一行、LLM 意见先核实再用自己的话提）是一回事，只是从代码扩展到了日常沟通。

```
我要把一份 agent 生成的报告（分析、审查意见或 bug 报告）转给同事。请帮我把它变成一条值得对方花时间读的消息。不要发送任何东西，只给我草稿。
步骤：
1. 先问我：报告原文、收件人是谁、我希望对方做什么（知悉 / 决定 / 修改）。
2. 逐条核实报告里的事实性说法：涉及代码的，读对应文件并给出路径和行号；涉及命令结果的，重新运行或说明无法运行；能复现的问题给出最短复现步骤。每条标记为「已证实 / 已证伪 / 无法核实」。
3. 删掉已证伪的内容；无法核实的内容要么删掉，要么明确写成「未核实的疑点」。
4. 写成不超过 5 句话的消息：第一句说结论和希望对方做什么；后面只放已证实的关键证据（路径、行号、复现步骤）；明确说明哪些部分是 agent 生成、我已核实过哪些。不要附上原始长报告，除非对方要求。
5. 列出我在发送前还需要亲自确认的 1～3 件事。
验收：第 2 步的核实表；第 4 步的消息草稿；第 5 步的确认清单。
最后用 markdown 链接写出参考原文和作者：[I don't want your goddamn Claude output](https://news.ycombinator.com/item?id=50927814)，pupppet（Hacker News）。
```

## 发现扫描记录

- **X 列表**：拉取 2 页约 190 条（12-16 10:22 → 12-17 09:16，Asia/Kuala_Lumpur；第 2 页最早一条与昨天窗口末尾之间约有 50 分钟未覆盖）。入选：Uber Engineering 的 UberBench 长文、宝玉 / Erwin 推荐的 chengyongru 上下文压缩长文、ClaudeDevs 的 Rust 迁移访谈、Dex Horthy 的 Bombadil 播客和「删 skills」帖。看过未收：ClaudeDevs 发布 Rust SDK 公测、插件可用「Claude 账号」注册（产品发布）；OpenTelemetry GA（写进开头小更新）；thdxr「所有 CLI 类工具都做成库 + 一层薄 CLI，方便嵌入」（一句话，未展开）；Thorsten Ball 试用 Astra 6.3 的感想（模型体验）；Jean-Michel Lemieux 晒 Shopify「PR 数上升、每万个 PR 严重事故下降」的图（约 6900 赞，只有一张图、没有方法说明）；choblin29 的「Anthropic agent 自建官僚体系」爆款帖（约 2.4 万赞，是 12-16 已介绍的 Anthropic 报告里 61,435 次许可请求事故的转述）；Thariq「agent 应该带来新的创作流程」；Gemini Live Duplex 1、视频模型排行、Replit 收购 Cline（新闻）。
- **X 搜索**（中英文关键词）：英文高互动内容少，多为 AGENTS.md / CLAUDE.md 同步技巧（「Claude Code 只在没有 CLAUDE.md 时读 AGENTS.md」此前已介绍）和 AI Hulud 转述；「harness tax（外壳税）」论文讨论 12-11、12-13 已介绍。中文侧入选 chengyongru 长文；verdict skill 作为第 1 条的延伸附上；其余多为课程 / 仓库合集推广。
- **GitHub**（created/pushed 近 2 天，claude-code skills、agent skills、AGENTS.md、claude plugin、subagent、mcp、codex 等关键词）：新仓库星数都不高，最多的是 blender-anything（约 260 星，3D 建模 skill，偏离主题）、AI-IAM（约 230 星，身份网关）、一批 Skydive 开源替代（opensky 上了 HN 428 分，电脑操控，不在主题内）；高星老仓库（rea、ECC、hermes-agent、orca、ui-ux-pro-max-skill、graphify、gstack、taste-skill、caveman）store 里都已出现过。whitecircle/board-authority-spoofing（聊天频道权威冒充实验，约 8 星）记入观察。
- **插件市场**：claude-plugins-official 仍 316 个，与 12-16 快照一致（plugins-snapshot-2026-12-17.txt）；openai/plugins 最近一次提交仍是 12-14 的 Daybreak 本地安全 skills，无新增。
- **HN**：入选「I don't want your goddamn Claude output」（742）、RadAIBench（559，作为第 1 条旁证）。看过未收：Krebs《AI attack tools are making margin calls on tech debt》（500，安全新闻：自动化攻击工具专找边缘系统和泄漏密钥，和 agent 开发实践关系弱）；fast.ai《AI undermines decades of research on effective problem solving》（366，观点文，未细读）；「Ask HN: Are you using your co-workers vibecoded tools?」（412）；SDK 让 Go 二进制大 75 MB（245）；Perplexity Browser in the Agent API（98）。
- **会议演讲**：AI Engineer 新上传 Sonar「Hands-on Gitar」工作坊（字幕已读，产品演示为主，未收）、AWS Kiro Crew 工作坊（12-12 已整理同类内容）；AI Native Dev 新上传「Vercel Gave Its Agents a Message Board」和 Malte Ubl 两段都是预告短片（字幕各约 700 字），完整访谈未找到；Meta × ChartHop「From Hard-Coded Intents to AI Agents」（字幕已拿到，偏产品内聊天机器人，未收）；InfoQ Venkat Subramaniam 谈责任与编程范式（字幕已拿到，观点为主，未收）。补读 Steve Yegge 演讲（第 5 条）。今天后段 YouTube 字幕接口返回 403，Yegge 一场改用 WebFetch 视频页拿到字幕。
- **博客**：Uber（第 1 条）；Meta 新文《A Framework for Anonymizing Unstructured Data》（数据隐私，未收）；Netflix、Airbnb、Shopify 无新的 agent 工程文章；Simon Willison 12-16 主要是 Datasette 降临节系列（Sprites 沙箱给 Datasette Agent 执行代码，12-16 已看过）；Han Lee（列表内）《Claude Destroyed the Culture of My Bakery》已读：用 Claude Code 经营模拟面包店比赛，两次因为「后台监控任务结束后没重启」漏掉决策，换 GPT-6.3 Astra 接手会话后照样漏，属于有趣的个人复盘，未单列。

本期新整理的演讲笔记：talks/2026-12-17-rust-migration-bombadil-yegge.md。

## 来源变动

- **加入 X 列表「Agent 工程」：Oskar Wickström（[@owickstrom](https://x.com/owickstrom)，Antithesis，Bombadil 负责人）**。理由：做 UI 属性测试 / 模糊测试工具的一线实践者，和「自动验证闭环」主题直接相关；近 30 天持续发 Bombadil 实测（12-10 至 12-16 有多条，如[黑盒模糊测试 Linux 应用](https://x.com/owickstrom/status/2131450501942202505)、[targeted fuzzing 进展](https://x.com/owickstrom/status/2132223282371797195)）；被两个不同的高信号来源提到：Geoffrey Huntley 12-14 的 [loops of agony](https://ghuntley.com/agony/) 推荐 Bombadil，Dex Horthy 12-11 / 12-17 两次推他的[播客](https://x.com/dexhorthy/status/2133245778638340131)。已先用 get_users_by_usernames 拿到 user_id 326332967，再用 add_lists_member 加入，返回 is_member: true。
- 移出：无。
- 新记入候选（sources/candidates.md）：chengyongru（宝玉、Erwin 两位列表成员都推荐了同一篇长文，按「单条爆款」规则先观察）、Vaibhav Gupta / AI That Works 播客、Mark Bekhit / RadAIBench、whitecircle 权威冒充实验。

## 本期去重用源链接（机器可读）

- https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
- https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- https://x.com/chengyongru/status/2133118826011357482
- https://x.com/dotey/status/2133285560147923110
- https://x.com/UberEng/status/2133247173173408237
- https://www.uber.com/us/en/blog/uber-swe-benchmark/
- https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/
- https://news.ycombinator.com/item?id=50917761
- https://github.com/relai-ai/agent-eval-loop/tree/main/skills/verdict
- https://x.com/0xluffy_eth/status/2133125000609874287
- https://x.com/ClaudeDevs/status/2133294172589232285
- https://www.youtube.com/watch?v=fTWF6Z_CdyA
- https://x.com/dexhorthy/status/2133245778638340131
- https://www.youtube.com/watch?v=u5QP7pgu1QY
- https://github.com/antithesishq/bombadil
- https://x.com/dexhorthy/status/2133237334523216028
- https://www.youtube.com/watch?v=SRhXgeNluIk
- https://news.ycombinator.com/item?id=50927814
- https://claude.com/resources/articles/agent-observability-on-the-claude-platform
- https://x.com/ClaudeDevs/status/2133260745257234890
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
