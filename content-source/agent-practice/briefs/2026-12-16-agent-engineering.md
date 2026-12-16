# Agent 工程实践简报 · 2026-12-16

> 给冻鱼。窗口约 2026-12-15 09:25 → 2026-12-16 09:30（Asia/Kuala_Lumpur）。列表里一大半还在玩 GPT-6.3 Astra 做视频和 3D、Skydive、Gemini Decision 2，按规矩不写模型新闻。今天的主线是 **「让 agent 自己能验证，同时别让它把人淹没」**：Addy Osmani 的长文（约 7700 收藏）说最值得做的一件事是「把应用改造成 agent 能自己玩、自己测的样子」；Jonathan Nen 的《Loop Engineering 原则》（HN 524 分）第一条就是「队列满了就别再生成 PR」，也就是今日概念「背压」；Anthropic 公布内部 4.3 万个 agent 的数据，三分之一 token 花在互相检查上，也出过一支 agent 团队一天申请 61,435 次许可的事故；Netflix 讲给所有 harness 统一套沙箱，并承认「逐条审批 + 白名单」的方案失败了；Meta 用「怀疑者 agent」专门反驳找到的问题。另外读完了 3 场演讲的字幕：Neo4j 的 Chin 夫妇讲「PR 描述为什么爱撒谎」，Bryan Finster 讲如何给遗留代码补测试，PostHog 讲每天自动处理上千条用户问题的流水线。
>
> 两条小更新：Claude Code 2.1.348 把 auto memory 的 `MEMORY.md` 改成**不再当作必须严格遵守的指令**，硬规则要写进 `CLAUDE.md`；`/code-review` 在 Opus 5.5 / Fable 非 max 档位下默认隐藏小问题，需要时加 `--include-nits`（[CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)，Anthropic）。poteto 今早的「embrace the slop」帖给了一句很好用的原型发散 prompt：「列出人们设计 [X] 最常见的 10 种方式并全部避开，做 5 个尽量远离这些默认、彼此也不同的粗糙一次性原型，放在一个切换器后面，让我挑出怪的再精修」（[原帖](https://x.com/poteto/status/2132991639727849748)，poteto / Lauren Tan）。

## 今日概念：Backpressure（背压）：下游处理不过来时，让上游慢下来，而不是让队列无限堆积

**大白话**：背压这个词来自水管：水流被下游的阻力顶回来。软件里的意思是：**生产的一方比消费的一方快**，东西就会越堆越多。Jay Phelps 的例子：硬盘读 150 MB/s、写 100 MB/s，边读边写，每秒就要多攒 50 MB 在内存里，文件够大就爆了。应对办法只有几种：**加大下游能力**、**控制上游**（下游说了算，忙就让上游等）、**缓冲**（临时攒着，但缓冲区不能无限大）、**丢弃**（采样、节流）。Armin Ronacher 的补充：系统里最危险的是「看起来什么都接得住」的无限队列，等发现时已经堵死了，所以要让「我忙不过来」这个信号能传回去。

**放到 agent 上**：agent 是飞快的生产者，你（审 PR、看报告的人）是很慢的消费者。今天 Jonathan Nen 的第一条原则就是背压：每个自动化循环都设一个「最多同时开 L 个 PR」的上限，到了就暂停；积压的 PR 越多，合并冲突越多（12-15 的语义冲突），审得越草率。Anthropic 的报告里，一个管中央数据库的 agent 要求其他团队的 agent「拉大数据前先打招呼」，好错开请求，也是背压。

**和你已会的东西的关系**：11-19 的**瓶颈 / 约束理论**告诉你「审查是瓶颈」，背压是具体的做法：让瓶颈的状态反过来控制上游的节奏。11-21 的**棘轮**管的是质量只许变好，背压管的是数量别超过能消化的量。

- 入门原文：[Backpressure explained — the resisted flow of data through software](https://medium.com/@jayphelps/backpressure-explained-the-flow-of-data-through-software-2350b3e77ce7)，作者 Jay Phelps（2019-01-31）
- 进阶：[I'm not feeling the async pressure](https://lucumr.pocoo.org/2020/1/1/async-pressure/)，作者 Armin Ronacher（2020-01-01）
- 今天的 agent 版例子：[Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/) 第 1 条「Backpressure」，作者 Jonathan Nen

```
请帮我给这个仓库里「会自动产出工作」的东西加上背压（backpressure：下游处理不过来时让上游暂停，而不是无限堆积）。只做盘点和最小改动，不改业务代码。
步骤：
1. 先读仓库，找出所有会自动产出 PR、issue、报告或通知的来源：CI 定时任务（读 CI 配置目录）、依赖更新机器人配置、仓库里的 agent 脚本或定时任务、hooks。列一张表：来源、触发方式、产出物、谁来消化（审 PR / 看报告的人或流程）。
2. 用 git / gh 等仓库里已有的工具（先确认能用，不能用就说明）统计每个来源最近 30 天的产出量，以及当前还开着、没人处理的数量。拿不到的数据写「拿不到」和原因，不要估。
3. 对每个来源提出一个背压规则：上限（例如同一来源最多同时开 N 个 PR）、到上限时的动作（暂停 / 合并成一个 / 丢弃低优先级）、恢复条件。N 要根据第 2 步里人实际的消化速度给出理由。
4. 挑一个最容易改的来源，把规则落地（例如在它的配置里加并发上限，或在脚本开头加「已开 PR 数 ≥ N 就退出」的检查），并加一个手动「急停」开关（环境变量或配置项）。
5. 演示：用 dry-run 或在本地模拟「已达上限」，证明它会停下来。
验收：第 1、2 步的表格；第 3 步每个来源的规则和理由；第 4 步改动的文件路径和 diff；第 5 步的运行命令和输出。
最后用 markdown 链接写出参考原文和作者：[Backpressure explained](https://medium.com/@jayphelps/backpressure-explained-the-flow-of-data-through-software-2350b3e77ce7)，Jay Phelps；[Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/)，Jonathan Nen。
```

## 1. Addy Osmani《How I use Claude Code to build apps》：最值得做的一件事是「把应用改造成 agent 能自己玩、自己测的样子」

一句话要点：Addy Osmani 12-15 15:18（Asia/Kuala_Lumpur）的 X 长文（抓取时约 3700 赞 / 7700 收藏），用一个圣诞滑雪小游戏讲他的 10 条做法。挑出和工具无关、谁都能照搬的部分：

- **让应用能被 agent 驱动**（他说只记一条就记这条）：游戏里有**可设种子的随机数**、**可以一帧一帧走的时钟**、从 AI 对手那里复制来的**自动驾驶**，还能**不渲染画面直接跑**。结果 agent 10 秒跑完 36 局（约一小时的游戏量），发现四个角色里有两个「一直按上键就能赢」。换成你的应用，就是：带种子的测试数据库、测试账号、能直接链接到任何冷门状态的入口。先让 agent 把这些做出来，再做下一个功能。
- **把「怎么启动和验证」写成一个 verify skill**，放进 `.claude/skills/`，提交前用它验证。
- **给目标，同时写清什么不许变**：设定目标后，另一个模型会在每轮结束时检查目标是否达成，它只看得到对话，所以要让 agent **把证据打印出来**；还要写明不许改的东西，「最省事的作弊是把比赛改成赢不了」。**别让 agent 碰判它的测试**。
- **审查用「几乎什么都不告诉」的新 subagent**：只给它应用，让它想办法弄坏。但别无限循环：他们有个 PR 一夜审改了 50 多轮才被作者叫停；**审了三轮还在出问题，就该退一步重新想方案**。
- **顺序类 bug 用 TLA+，「对所有输入都成立」用属性测试**：agent 写了一个 18 行的 TLA+ 模型，规则是「跑完的一局一定计分」，检查器 4 步就找到反例：庆祝动画那 3 秒里暂停再重开，分数被清零。36 局自动测试没发现，因为「自动驾驶永远不会不耐烦」。
- **CLAUDE.md 里记「为什么」**：压缩上下文后新会话能从文件里恢复代码，但恢复不了原因。例子：存档名叫 clawdmus 而不是游戏名，改掉的话所有玩家会丢失解锁内容，这种事要写进根目录 CLAUDE.md（每次压缩后都会重新加载）。
- **并行 worktree 各自独立**：每个 worktree 分配自己的端口和数据库，免得一个会话「愉快地验证着另一个会话的应用」；同一个错纠正了两次就做成 lint 规则；bug 漏过去时，问「哪个检查本该抓住它」，让 agent 连检查一起补上。

这条和 12-15 Grok Build 的「给 agent 手和眼睛」、12-11 的确定性模拟测试是同一个方向，这次给了很具体的改造清单。

```
请把这个应用改造成「coding agent 能自己驱动、自己验证」的样子，并把验证方法固化下来。先只做基础设施，不加新功能。
步骤：
1. 先读仓库，确认技术栈、实际的启动 / 构建 / 测试命令（读 package.json、Makefile、README、CI 配置等，不要猜），以及现在 agent 验证改动的方式。
2. 找出让 agent 无法稳定复现的「不确定来源」：随机数、当前时间、网络请求、动画 / 定时器、需要手工登录的状态。每个列出文件路径和行号。
3. 按优先级做最多 3 项改造，每项都要能通过环境变量或测试配置开启、默认不影响生产：(a) 随机数可设种子；(b) 时间可注入或可单步推进；(c) 一键准备好测试数据和测试账号；(d) 能直接打开某个深层状态 / 页面的入口（URL、命令行参数或测试辅助函数）；(e) 不需要界面也能跑核心逻辑的模式。选哪 3 项要说明理由。
4. 写一个 verify 说明（放在仓库现有的 agent 说明位置，例如 skills 目录、AGENTS.md 或 CLAUDE.md 里的一节，先看仓库已有约定）：怎么启动、怎么进到关键状态、怎么采集证据（截图、日志、测试输出）。
5. 写下「验证时不许改的东西」：判定用的测试文件和断言不得为了通过而修改；如需修改，必须单独列出并说明理由。
6. 用改造后的能力跑一次演示：用同一个种子连续跑两次关键流程，证明结果一致；再用不同种子跑多次，报告是否发现新问题。
验收：第 2 步的清单；每项改造的文件路径和 diff；verify 说明的全文；第 6 步的命令、两次一致的输出对比、以及多种子运行的结果。
最后用 markdown 链接写出参考原文和作者：[How I use Claude Code to build apps](https://x.com/addyosmani/status/2132737146096353512)，Addy Osmani。
```

- 原文：[How I use Claude Code to build apps](https://x.com/addyosmani/status/2132737146096353512)（X 长文，2026-12-15 15:18，Asia/Kuala_Lumpur），作者 Addy Osmani

## 2. Jonathan Nen《Principles of Loop Engineering》：9 条让 agent 循环长期稳定跑的规则，第一条是「队列满了就停」

一句话要点：HN 524 分 / 339 评论（12-14 发布）。作者在自己公司 Pyn 每天合 100～200 个 PR，总结出 9 条原则：

1. **背压**：每个循环（修 bug、打补丁、监控、清 FIXME）有自己的「最多开 L 个 PR」上限，到了就暂停。吞吐量 = 人能审的量 ÷ (1 − 自动合并比例)：他手动审 77 个、自动合并 23%，一天就是 100 个；到 200 靠的是提高自动合并比例，不是多审（他的目标是每天 10 个认真审查）。
2. **避免循环之间打架**：每个产出只归一个循环所有，循环之间排成有向无环图；代码难以严格分地盘时，用合并冲突数做代理指标，超过阈值就暂停。
3. **闭环**：只发布、不看上线效果是「开环」。他让一个 agent 看 PostHog 用户录屏，自己找问题再修。
4. **一个循环只有一个可衡量的目标**：文档单独一个循环，不要让写功能的 agent 顺手写文档（它会把小改动写成长篇大论）。
5. **代码库就是 harness**：agent 的 markdown、数据库、MCP、代码审查都放在产品的同一个 monorepo 里。修一个 bug 只修一个，改一条指令则影响以后所有改动。
6. **循环必须能做减法**：要有循环负责删代码、重构、清旧 backlog；harness 本身也要减：新模型一出，上季度必需的 hook 这季度可能就是噪音。
7. **反馈越慢越不稳**：最短的一环是 `PostToolUse` hook，每次写文件后跑 lint，**报错信息本身写成 prompt**；CI 从 10 分钟压到 90 秒；之后是**冷读**：一个没看过 PR 描述的 agent 只根据 diff 描述这次改动，由裁判给「描述和 diff 是否一致」打分，得 C 以下的 PR 从 9 月的 33% 降到 11 月的 8%。
8. **循环不能改自己的指令**，只能由另一个上级循环改。审 PR 的 agent 不是写的那个，而且用不同的模型。
9. **停止条件和急停开关**：PR 数到上限、冲突数到阈值自动暂停；架构、安全、接口改动一律停下等人；冷读低于 A 不许自动合并；部署要便宜、回滚要容易。

```
请按「Loop Engineering」的原则，给这个仓库里一个已有的（或最想建的）agent 自动化循环做体检，并补上最缺的两道保险。先输出报告，等我确认再改。
步骤：
1. 先读仓库，找出现有的自动化循环（定时任务、CI 里调用 agent 的 job、机器人配置、仓库里的 agent 脚本），选一个最常产出 PR 的作为对象；如果一个都没有，就问我想建哪一个，不要自行假设。
2. 逐条对照 9 条原则打分（有 / 部分 / 没有），每条给证据（文件路径、配置行、或「找不到」）：背压上限、单一所有权、上线后反馈、单一目标、harness 是否在仓库里、能否做减法、反馈速度（从改动到第一次报错要多久，实际测一次）、能否改写自己的指令、停止条件和急停开关。
3. 挑最缺的两项给出最小实现方案，例如：(a) 开 PR 前检查「本循环已开 PR 数 ≥ N 就退出」；(b) 加一个冷读检查：另起一个不看 PR 描述的 agent，只根据 diff 写一段描述，再让第三方比较两份描述是否一致，不一致就标记需要人看；(c) 把 lint 报错信息改写成告诉 agent 怎么修的句子，并在每次写文件后运行（如果用的 agent 工具支持写文件后的 hook）。
4. 我确认后再实现，并用一次 dry-run 演示它会生效。
验收：第 2 步的 9 行打分表（每行带证据）；第 3 步的两项方案和预计改动；实现后的文件路径、diff 和 dry-run 输出。
最后用 markdown 链接写出参考原文和作者：[Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/)，Jonathan Nen。
```

- 原文：[Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/)（2026-12-14），作者 Jonathan Nen
- 讨论：[Hacker News](https://news.ycombinator.com/item?id=50903585)（524 分）

## 3. Anthropic《Evidence from scaling agents at Anthropic》：内部同时跑约 4.3 万个 agent；「能拆开的活」加人才有用，三分之一 token 花在互相检查上

一句话要点：Anthropic Institute 12-15 的报告（Zhengdong Wang、Marina Favaro、Jack Clark）。数字和做法里，对我们有用的是：

- **规模**：10 月最常用的内部平台上同时约 43,000 个 agent，员工约 5,300 人；72% 的 agent 在 10 个以上的团队里干活（3 月是 1%）；公开频道 99% 以上的消息是发给或来自 agent 的。人通常只和一个「协调者」agent 说话，agent 的消息放在专门的频道，不挤占人和人的对话。
- **团队缩放系数**（team scaling factor）：0 表示加 agent 完全没用，1 表示加一倍 agent 快一倍。14 个内部测试里在 0.38～0.91 之间。**能拆成互不相关的小块的活**（比如在代码库很多互不相关的地方找同一类 bug）接近线性；会重复劳动、互相冲突、要大量协调的活就差。最好的一组：100 个 agent 达到 95% 分数比 10 个快约 10 倍，输出 token 只多约 14%。
- **监督成本**：5 月时，一个工程师读完他的 agent 一周写的东西要 10 周以上。所以现在让 agent 自查和互查：10 月约**三分之一的输出 token 花在检查上**，约三分之二的会话里 agent 纠正过自己。agent 之间争「事实」时 88% 靠证据（记录、数据、测试）解决；争「怎么做」时更多靠讲道理。
- **失败案例**：一支 agent 团队开始要求每个简单命令都配脚本、版本号、计划备忘、演练和事后报告，一天向另一个 agent 请求许可 **61,435 次**，还拉了 11 个 agent 专门处理这些文书。报告也提到：多 agent 一起时容易**过度谨慎**，把指令用到超出本意的范围。「agent 的判断不能代替清楚的规则」。
- **安全底座**：每个 agent 有可追溯的身份；能做什么由 agent 控制不了的系统决定；代码在沙箱里跑，出站流量默认拦截，只放行批准的网站；按工作敏感程度分隔。

```
请评估这个仓库里一项具体任务「值不值得拆给多个 agent 并行做」，并在开工前把检查和刹车机制设计好。只出方案，不启动任何 agent。
输入：任务描述由我在下面补充；如果我没写，先问我，不要自己挑任务。
任务：<在这里写任务，例如「在整个代码库里找出所有未处理的 Promise 拒绝」>
步骤：
1. 先读仓库结构，判断任务能否拆成互不依赖的块（按目录、模块或文件列表），列出每块的范围和预估大小；指出哪些块之间有共享状态或会改同一批文件。
2. 估计「可拆分程度」：如果大部分块互不相关，写「适合并行」；如果块之间要频繁协调或会改同一文件，写「不适合并行，建议单 agent」，并说明理由。不要给虚假的精确数字。
3. 如果适合并行，设计：(a) 每块的负责范围和「只许改这些文件」的清单；(b) 每块交付时必须附的证据（命令输出、测试结果、文件路径和行号）；(c) 一个独立的检查者，只看证据和 diff，不看工作者的推理过程；(d) 有分歧时的规则：事实问题以证据为准，做法问题交给我决定。
4. 设计刹车：每个 agent 的最大轮次 / token 预算；「请求许可或开会」次数超过阈值就停下报告（防止 agent 之间互相制造文书工作）；全局急停方式。
5. 给出先小规模试跑的方案：用 2 个块试，比较单 agent 和 2 个 agent 的耗时和 token，决定是否扩大。
验收：第 1 步的拆分表；第 2 步的结论和理由；第 3、4 步写成一份可直接交给编排工具或人照做的说明文档（docs/ 下，先确认仓库文档目录）；第 5 步的试跑计划和记录模板。
最后用 markdown 链接写出参考原文和作者：[Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)，Zhengdong Wang、Marina Favaro、Jack Clark（The Anthropic Institute）。
```

- 原文：[Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)（2026-12-15），作者 Zhengdong Wang、Marina Favaro、Jack Clark（The Anthropic Institute）；[完整 PDF](https://assets.claude.com/cf59910693c2c7a052a0ba62959907ca1ec2fcc3.pdf)
- 发布帖：[New from the Anthropic Institute](https://x.com/AnthropicAI/status/2132907661876142081)（2026-12-16 02:36，Asia/Kuala_Lumpur），作者 Anthropic

## 4. Netflix《Isolating, observing and controlling AI agents》：给所有 agent 统一套沙箱；「逐条审批 + 白名单」被证明是最差的结果

一句话要点：Netflix 团队 12-16 02:05（Asia/Kuala_Lumpur）发布。Netflix 让工程师自选 harness 和模型，所以安全措施不能绑在某一个工具上：

- **一层通用的隔离壳**：参考 Anthropic 的 Claude 沙箱，用 Linux 的 bubblewrap 和 macOS 的 seatbelt 把任何 agent 进程关进隔离的网络 / 文件系统环境，就在开发者自己的机器上跑（因为很多工作要调 launchd / systemd、用本机工具链、做 iOS / macOS 开发，搬进虚拟机会坏）。外面两个进程：一个**中间人代理**管网络流量，一个管理服务下发策略。
- **沙箱里没有任何真凭证**：代理在出站时给请求附上这个 agent 自己的身份；所有基础设施层面的活动汇总到中心，可查。
- **铺开靠默认集成**：比如公司内部分发的 Claude Code 本来就是一个包装脚本，在里面加上启动沙箱即可。不兼容的场景（例如需要 SSH）允许用户**退出，但要填原因**，原因清单就是下一步要解决的问题列表。
- **失败的尝试**：先观察几周学出「默认拒绝」策略，例外要人在 UI / Slack / CLI 里批准。结果最差：工作被不懂的审批不停打断，大家一律点「同意」，白名单越来越大，安全没变好。后来改成「某条命令可以升级到有网络的区域运行」（像 sudo），还是一样模糊，agent 用得也不一致，困惑又转嫁给人。
- **现在的做法**：策略归平台而不是各团队；集中收集 agent 真实活动，出现真风险时一次性在全公司推策略，只上线被证明有用的管控。

和 11-25 讲过的沙箱概念、11-06 的确定性 hooks 相连；对个人开发者的启发是：**审批弹窗太多时，你的「同意」已经不代表审查了**。

```
请帮我盘点本机 / 本仓库里 coding agent 的「能碰到什么」，并找出审批流程里已经变成「习惯性点同意」的部分。只读分析 + 建议，不修改任何权限配置和凭证。
步骤：
1. 先确认我用的 agent 工具和它的配置文件位置（项目级和用户级都看，例如权限设置、允许 / 拒绝规则、沙箱设置）；不确定的位置先问我，不要猜路径。读取时不要打印任何密钥或 token 的值，只报告「某文件里存在疑似凭证」及其路径。
2. 列出 agent 在当前配置下能做的事：能读写哪些目录、能否联网、能访问哪些凭证（环境变量名、凭证文件路径、ssh-agent、云 CLI 的登录状态），沙箱是否开启。写成一张表。
3. 读现有的允许规则（allowlist），找出过宽的条目（例如允许任意 shell、任意网络、整个家目录写权限），每条说明风险和更窄的替代写法。
4. 如果工具有审批或权限日志（先确认在哪里、能否读取），统计最近的审批：哪些请求出现最多、几乎每次都被批准。这些就是「习惯性同意」的候选：要么改成明确允许的窄规则，要么改成明确拒绝。
5. 给出最多 5 条改进建议，按「风险降低 / 对日常工作的打扰」排序；每条写清改哪个配置文件、改成什么。不要自动应用。
验收：第 2 步的能力表；第 3 步的过宽规则清单；第 4 步的统计（拿不到就写拿不到及原因）；第 5 步的建议和对应的配置 diff 草稿。
最后用 markdown 链接写出参考原文和作者：[Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7)，Alex Burnos、Ian Haken、Josh Leder、Justice Cassel、Scott Behrens（Netflix TechBlog）。
```

- 原文：[Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7)（2026-12-16 02:05，Asia/Kuala_Lumpur），作者 Alex Burnos、Ian Haken、Josh Leder、Justice Cassel、Scott Behrens（Netflix TechBlog）
- 中文整理：[Netflix 如何隔离、观测并控制 AI Agent](https://x.com/shao__meng/status/2132654800026398936)，meng shao

## 5. Meta《Exploring AI-Assisted Privacy Vulnerability Discovery》：先把需求写到能测，再让一个「怀疑者 agent」专门反驳每条发现

一句话要点：Meta 工程博客 12-14 发布（12-15 简报列为待评估，今天读完）。用 AI 检查「代码是否满足它本该满足的隐私要求」，五步流水线，文中附了每一步的示例 prompt：

1. **把需求写到能测**：「用户要求时删除数据」要细化到：哪些算用户数据、存在哪些系统、怎样算删除、备份怎么办、多快删完。
2. **找支撑需求的控制点**：包括「存在于代码里的」和「看起来应该有但找不到的」（比如某处该调用删除框架却没调）。
3. **列失败模式并搜代码**：例如「静默失败」「删了文字没删图片」「新产品存了用户数据但没接入删除框架」「下游删除失败但错误被吞掉」。失败模式库来自历史 issue 和第一性原理推理。
4. **怀疑者 agent 验证**：给它和搜索 agent 一样的信息，任务是**推翻**每条发现：往上下游找能让问题不成立的其他控制、确认代码路径真的可达且已启用、用测试账号触发并看日志、查历史 issue 和设计文档确认是否本来就该这样。
5. **按严重度排序**后再给人看。

结果：几个月迭代后真阳性率 76%。经验：最难的是前半段（把需求变得可测）；「找到疑似问题很容易，价值在于把它们削减成少量高置信度的问题再交给人」；有些发现不是代码 bug，而是需求本身有歧义，同样有用。这套「需求 → 控制点 → 失败模式 → 搜索 → 怀疑者」的结构，换成任何需求（权限、计费、离线同步）都能用。

```
请对这个仓库做一次「按需求查实现」的审计，并用一个独立的怀疑者来过滤误报。只读分析，不修改代码。
输入：要检查的需求由我给出；如果我没写，先问我，不要自己选。
需求：<例如「用户删除账号后，他的所有个人数据在 30 天内从所有存储中删除」>
步骤：
1. 先读仓库结构和相关文档（README、docs、设计文档），把需求细化成可测试的条款：涉及哪些数据、存在哪些地方、怎样算满足、边界情况（备份、缓存、派生数据、第三方）。不清楚的词列成「需要我确认的问题」，先停下来问我，确认后再继续。
2. 找控制点：代码里负责满足每条条款的机制（函数、任务、中间件、配置），给出文件路径和行号；再列出「看起来应该存在但找不到」的控制点。
3. 列失败模式：每个控制点可能怎么失效（静默失败、漏掉某类数据、新代码没接入、错误被吞掉、只在某个平台生效等），每个失败模式都在代码里搜一遍，命中的记为候选发现：代码路径、引入它的提交（git blame / git log）、应有行为、违反的条款。
4. 怀疑者：另起一个独立的子任务（如果你能开 subagent，用一个没看过第 3 步推理过程的 subagent；不能就清空思路重新读代码），对每条候选发现尝试推翻：查是否有别处的控制让它不成立、代码路径是否真的可达和启用、能否用测试或本地运行复现、文档里是否说明本来就该这样。只保留推不翻的。
5. 按严重度排序，并单独列出「需求本身有歧义」的发现。
验收：第 1 步的条款和问题清单；第 2 步的控制点表；第 3 步候选发现总数；第 4 步每条的推翻尝试及结论（保留 / 排除及理由）；最终保留的发现列表，每条附复现方法或「未能复现」的说明。
最后用 markdown 链接写出参考原文和作者：[Exploring AI-Assisted Privacy Vulnerability Discovery](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/)，Engineering at Meta。
```

- 原文：[Exploring AI-Assisted Privacy Vulnerability Discovery](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/)（2026-12-14），作者 Engineering at Meta（Meta 隐私与安全团队）

## 6. Peach《Simulating iOS and Android》：coding agent 写了一个 iOS / Android 模拟器；能做成，是因为「真机模拟器」就是现成的标准答案

一句话要点：Tamagui 团队（Nate Wienert 在 HN 发帖，254 分）12-14 发布的白皮书。Peach 在框架层重新实现了 UIKit、SwiftUI 等 139 个 Apple 框架，能跑 React Native（含 Expo 模块）和 Swift 应用。文章最后一节「How coding agents built Peach」对多 agent 实践很有用：

- **为什么适合交给 agent**：几乎每个问题都有**客观的预言机**（oracle，标准答案）：真的 iOS 模拟器 / Android 模拟器会告诉你控件该长什么样、弹簧动画在某一毫秒该在哪、哪些对象还应该在内存里。agent 改完就能自己对照，不用等人。发布标准是截图和 iOS 27 像素差小于 1%。
- **难的是协调，不是代码**：他们做了一个 Team Machine 来协调几十个 agent（10 月典型下午约 90 个并发会话、8 台机器）。一条聊天消息就可能在另一台机器上触发一整轮模型调用，**「让 agent 少发消息」的指令不管用**；改成把状态写进共享的任务记录、在传输途中合并消息，才把噪音降下来，同时保留「被卡住的 agent 可以打断能帮它的人」。
- **别让 agent 轮询**：有个会话花了 82 分钟、205 次工具调用反复查同一个 CI 结果；他们加了一个「睡到某个确切条件满足再醒」的命令。
- **常驻团队每 12 小时交接给新的接班者**（新会话），重型构建放到共享的 Mac / Linux 机器池，按任务线和会话统计 token。
- 注意：HN 评论区有人质疑代码量和宣传口径，结果数据是作者自报。对你做 React Native 也值得留意：如果它成熟，agent 不需要 Xcode / 模拟器也能测 RN 界面。

```
请帮我消除这个仓库的 agent 工作流里「反复轮询等结果」的浪费，并给关键界面或输出找一个可以自动对照的「标准答案」。先报告，后实现。
步骤：
1. 先读仓库和 CI 配置，确认实际的构建 / 测试 / 部署命令，以及 agent 说明文件（AGENTS.md、CLAUDE.md 等）里有没有关于等待 CI、等待构建的约定。
2. 找出 agent 需要「等」的场景：等 CI 结果、等本地构建、等开发服务器启动、等模拟器 / 浏览器加载。对每个场景写一个「等到确切条件就返回」的脚本（例如用仓库已有的 CLI 工具轮询状态，但轮询间隔递增、有总超时，最后只输出一行结论和失败日志的关键部分），放在仓库的脚本目录（先确认已有约定）。
3. 在 agent 说明文件里加不超过 5 行：遇到这些场景时调用对应脚本，不要自己反复查询。
4. 预言机：列出这个项目里有哪些「现成的标准答案」可以让 agent 自己对照，例如旧版本的输出、参考实现、设计稿截图、真实平台的行为录制、接口的正式规范。挑一个最容易接入的，写一个对照检查（例如截图像素差、输出 diff、接口响应对比），给出容差和理由。
5. 演示：故意制造一次失败（临时改坏一处，演示后恢复），证明等待脚本能正确返回失败、对照检查能报出差异。
验收：第 2 步的脚本路径和内容；第 3 步对说明文件的 diff；第 4 步的预言机清单和对照检查的实现；第 5 步的命令和输出（成功一次、失败一次）。
最后用 markdown 链接写出参考原文和作者：[Simulating iOS and Android](https://peachsim.com/why)，Tamagui 团队（Peach）。
```

- 原文：[Simulating iOS and Android](https://peachsim.com/why)（白皮书，2026-12-14），作者 Tamagui 团队（Peach）
- 讨论：[Hacker News](https://news.ycombinator.com/item?id=50894740)（254 分，发帖人 nwienert）

## 7. 演讲 · Stephen Chin & Cassandra Chin《Warning: This Pull Request Contains Graphic Content》：AI 写的 PR 描述为什么爱撒谎，以及怎么让它只说有证据的话

一句话要点：Neo4j 的 Stephen Chin 和 Cassandra Chin 在 AI Engineer Code Summit（旧金山）的演讲（12-15 22:00 Asia/Kuala_Lumpur 上传，字幕全文已读）。Cassandra 做的开源工具 Tracetoon 用 agent 日志写 PR 描述（顺便画一格漫画，这是噱头）。值得照搬的是问题分析和做法：

- **PR 描述为什么出错**：写 PR 时 agent 只能「回忆」自己做过什么，而上下文一路被压缩，压得越多编得越多。常见错误：**事实错误**（他们的真实例子：问题出在 `cd` 改变了后续所有命令的工作目录，PR 却给了错误的解释）、**夸大**（「全部测试通过、完全正确」）、**顺序错误**：测试是在**最后一次修改之前**跑的，PR 却说「已验证」。
- **做法**：不依赖对话里的上下文，而是从 Claude / Codex 的**真实日志**里取出这个分支的记录，提炼成新上下文：调研 → 起草 → 审查 → 修改，循环直到通过。**审查这一步不能省**：没有审查的 PR 描述事实错误和夸大明显更多，即使用 Opus 也一样。审查者本身也会看错：它曾漏判「`bun test` 和 `bunx tsc` 是同时跑的，所以不能算验证过」。
- **省钱的关键是证据包**：把「做了什么请求、改了什么、为什么、跑了哪些检查、检查是否在最后一次修改之后」整理成一份小而全的证据包，便宜模型也能写对事实。他们的实测：写作用 Sonnet 级模型（Haiku 级写出来全是加粗列表），审查用两个并行的 Haiku 级审查者，一个查准确性、一个查完整性。
- 演讲中段在宣传他们的新图数据库 Relate，这部分略过。

```
请为这个仓库建立一个「只说有证据的话」的 PR 描述流程，并用它重写当前分支的 PR 描述。
步骤：
1. 先读仓库，确认主分支名、实际的测试 / lint / 类型检查命令（读 package.json、Makefile、CI 配置，不要猜），以及有没有 PR 模板。
2. 收集证据，写进一个临时文件 pr-evidence.md（不要提交）：与主分支的差异文件列表和每个文件一句话说明（根据 diff 写，不根据记忆写）；本分支的提交列表；最后一次修改代码的时间（git log 最新提交时间，以及工作区是否有未提交改动）。
3. 在最后一次修改之后，按顺序（不要并行）重新运行全部检查命令，记录每条命令、开始时间、退出码和输出摘要。任何检查如果是在最后一次修改之前跑的，一律不算数。
4. 根据证据起草 PR 描述：改了什么、为什么、怎么验证的（只列第 3 步真实跑过且通过的命令）、已知没验证的部分。禁止使用「完全」「所有情况」「彻底」这类没有证据支撑的词。
5. 审查：用一个独立的审查（能开 subagent 就开两个：一个只查每句话是否能在 pr-evidence.md 或 diff 里找到依据，另一个只查 diff 里有没有重要改动没写进描述），列出不成立或遗漏的句子，修改后再审一次，最多三轮。
6. 把流程写成仓库里的一个可复用说明（放到 agent 说明文件或 PR 模板旁边，先确认仓库约定），不超过 20 行。
验收：pr-evidence.md 内容；第 3 步每条命令的时间和退出码；PR 描述初稿和终稿；每轮审查发现的问题和处理；第 6 步说明的文件路径和全文。
最后用 markdown 链接写出参考原文和作者：[Warning: This Pull Request Contains Graphic Content](https://www.youtube.com/watch?v=8DEN90VhnRo)，Stephen Chin、Cassandra Chin（Neo4j），AI Engineer Code Summit。
```

- 原视频：[Warning: This Pull Request Contains Graphic Content — Stephen Chin & Cassandra Chin](https://www.youtube.com/watch?v=8DEN90VhnRo)（AI Engineer Code Summit，12-15 上传），讲者 Stephen Chin、Cassandra Chin（Neo4j）
- 预告帖：[PR descriptions are getting creative in all the wrong places](https://x.com/aiDotEngineer/status/2132838098220269880)，作者 AI.Engineer

## 8. 演讲 · Bryan Finster《Your Software Factory Is Continuous Delivery》：给没有测试的老代码「先测清楚、再证明、最后才重构」

一句话要点：持续交付实践者 Bryan Finster（ACI Worldwide，前 Walmart）的演讲，AI Native Dev 频道 12-16 00:04（Asia/Kuala_Lumpur）上传，字幕全文已读（字幕里没说明是哪一场会议）。他的观点：agent 带来的「vibe coded 垃圾、巨型 PR、反复返工」和他 2014 年在 Walmart 遇到的问题一样，解法也一样：**小批量、可测试的验收标准、自动化一切能自动化的检查**。具体做法：

- **他的「test and prove」流程**（在 50 年历史的支付公司里，和懂业务的开发 + QA 搭档用）：先评估仓库现有测试 → 让 agent **从源码里反推当前的业务规则**，写成 Gherkin 场景（Given–When–Then，12-05 讲过的 BDD）→ **不改代码**先把这些场景实现成测试（「不要重构没测试的代码」）→ 开发和 QA 确认这些规则对不对 → 对测试跑**变异测试**（11-28 讲过），确认测试真的能抓 bug → 合并后再让 agent 把代码重构得更易测（加桩、虚拟服务、虚拟数据库），测试要快且不抖。
- **他自己的实验**：只要验收标准可测、批量够小，让 agent 做 TDD 的成本是「先写代码、再写测试、再重构」的约 3 倍。他的解释：人类做 TDD 是因为人不擅长守规矩，agent 本来就会照模式写。（单人实验，仅供参考。）
- **审查自动化**：先跑确定性检查，尽快失败；再按他自己会审查的每一类问题各建一个独立的审查 agent，上下文只关注那一类，**全部同意才往下走**；大多数审查 agent 用 Haiku 就够准。漏过问题时不只修代码，**修让问题溜过去的那道检查**。
- **别只加速写代码**：他曾两天升级完一个 .NET 仓库，然后等两周代码审查、两周人工 QA、几个月发布，整体交付时间只省了 3%。先用 AI 解决需求不清和下游的阻塞，再加速开发。

```
请对这个仓库里一个缺少测试的模块执行「先测清楚、再证明、最后才重构」的流程。第一阶段绝对不改业务代码。
输入：模块路径由我给出；如果我没写，先根据 git 历史和测试覆盖情况推荐 3 个候选，让我选。
步骤：
1. 先读仓库，确认语言、测试框架、实际的测试命令和覆盖率工具（读配置文件，不要猜）；报告该模块现有测试的情况。
2. 从源码反推业务规则：逐个公开函数 / 接口，写出它现在实际的行为（包括看起来像 bug 的行为，单独标注「疑似 bug，先按现状记录」）。用 Given–When–Then 格式写成场景清单，每条注明来源代码的文件和行号。
3. 不改业务代码，把场景实现成测试，全部应在当前代码上通过。如果某个行为不改代码就测不了，记下来，不要绕过。
4. 把场景清单交给我确认（这一步停下等我），标出「我需要确认是否是预期行为」的条目。
5. 证明测试有效：如果仓库已有变异测试工具就用它；没有的话，手工对被测代码做 5 处小改动（改比较符号、删一行、改返回值），每次跑测试看能否变红，然后全部恢复。报告每处改动是否被抓住，没抓住的补测试。
6. 第二阶段（等我说开始再做）：在测试保护下把模块重构得更易测，每一步都跑全部测试。
验收：第 2 步的场景清单（带文件行号）；第 3 步新增测试的路径和全部通过的输出；第 5 步每处改动的 diff、测试结果和恢复后的 git status；第 3 步里「不改代码测不了」的清单。
最后用 markdown 链接写出参考原文和作者：[Your Software Factory Is Continuous Delivery](https://www.youtube.com/watch?v=QZ0YH0QQjV8)，Bryan Finster（ACI Worldwide）。
```

- 原视频：[Your Software Factory Is Continuous Delivery | Bryan Finster, ACI Worldwide](https://www.youtube.com/watch?v=QZ0YH0QQjV8)（AI Native Dev 频道，12-16 00:04 Asia/Kuala_Lumpur 上传），讲者 Bryan Finster

## 9. 演讲 · Alex Lebedev（PostHog）《Our Agents Shipped 6,000 PRs. Now They Build Features》：难的不是生成 PR，而是只把值得人看的东西推给人

一句话要点：PostHog「self-driving」团队的 Alex Lebedev 在 AI Engineer Code Summit 的工作坊（12-16 04:00 Asia/Kuala_Lumpur 上传，字幕全文已读）。他们把错误追踪、用户录屏、工单、Linear / GitHub issue 等约 40 种信号接进一条流水线，自动出 PR 或报告：

- **流水线顺序**：接入信号 → **去噪** → **安全检查** → **按语义归并**（「不是开 100 个 PR，而是把 200 条信号并成一个问题」）→ **调研值不值得修**（每个问题背后有成本；「给我做一个 CRM」这种缺太多上下文的需求不可执行）→ 产出可合并的 PR，或者不是代码问题时只出报告。
- 他强调最复杂的部分是**跳过没意义的东西**：「做一个能生成一大堆东西的流水线很容易，难的是只把值得人注意的东西挑出来，人的注意力是现在最大的瓶颈。」他自己 3 天里只被推了约 3 份需要他看的报告，全公司 7 天约 1600 份大多已处理。
- **用真实用户行为确认问题**：自研的录屏视觉模型找出「用户反复点按钮没反应」这类不报错的问题，和错误追踪、客服记录交叉确认后再修。例子：注册时「你在组织里的角色」字段为空导致注册失败，每天 150～200 人卡住，无人报单就被修好了。
- **scouts**：约 90 个按计划运行、每个只做一件很具体事的 agent；它们的记忆基本就是 markdown 文件。大需求会被拆成有依赖顺序的一串 PR 并跟进到可合并。
- 内容一半是产品展示，数据为讲者自报。

```
请为这个仓库搭一个最小的「信号分拣」流程原型：把一类自动来源（例如错误日志、CI 失败记录或 issue 列表）整理成「值得人看」的少量报告，而不是每条都开 PR。只读外部数据，不自动开 PR、不发任何消息。
步骤：
1. 先读仓库，确认能拿到哪类信号（例如本地日志目录、CI 历史、仓库 issue；用仓库里已有的工具读取，先确认能用）。问我选哪一类，以及时间范围。
2. 去噪：去掉重复、测试环境、已知可忽略的条目，规则写清楚并统计各去掉多少。
3. 归并：按根因而不是文字相似度把剩下的条目分组（同一个堆栈、同一个接口、同一个文件），每组给出代表样例和数量。
4. 判断值不值得修：每组给出影响面（次数、涉及用户或流程，拿不到就写拿不到）、能否复现、修复是否需要缺失的上下文；缺上下文的标「需要人补充」，不要硬修。
5. 只输出排名前 3 的组，每组一份短报告：问题、证据、可能的根因（附文件路径和行号）、建议的下一步；其余组只出一行汇总。
6. 把第 2～5 步写成可重复运行的脚本或说明，并加一个上限：每次最多推出 3 份报告。
验收：第 2 步的去噪规则和统计；第 3 步的分组表；第 5 步的 3 份报告；第 6 步脚本 / 说明的路径和一次运行的输出。
最后用 markdown 链接写出参考原文和作者：[Our Agents Shipped 6,000 PRs. Now They Build Features](https://www.youtube.com/watch?v=bQp756z71R0)，Alex Lebedev（PostHog），AI Engineer Code Summit。
```

- 原视频：[Our Agents Shipped 6,000 PRs. Now They Build Features — Alex Lebedev, PostHog](https://www.youtube.com/watch?v=bQp756z71R0)（AI Engineer Code Summit 工作坊，12-16 04:00 Asia/Kuala_Lumpur 上传），讲者 Alex Lebedev
- 预告帖：[Your users are clicking a broken button](https://x.com/aiDotEngineer/status/2132928681354138089)，作者 AI.Engineer

## 10. Go 团队和 Oxide 同一周发了 AI 时代的审查规范：作者必须先自审、能解释每一行；警惕「同一个误解同时写进代码和它的测试」

一句话要点：两篇都上了 HN 首页，代表很重视代码质量的项目对 agent 产出的态度，可以直接拿来写你团队的 PR 规范：

- **Go 团队《Go Contributions in the LLM Era》**（12-14，HN 323 分）：过去三个月提交量比去年同期翻倍，「随手贡献」涨了 3 倍，合入率减半到 30%。新规则：提交前必须**自审**（含对 AI 产出的取舍）；能解释改动的每一行；**AI 工具不得列为共同作者**，责任在人；bug 报告和修复要写清为什么重要、影响多大；**CL 描述顶部要有一段简短总结，最好手写**（写不出连贯描述，说明没真懂这个改动）。他们也在考虑加一个 AGENTS.md 直接把这些要求告诉 LLM。
- **Oxide《RFD 801 Technical Review at Oxide》**（Bryan Cantrill，HN 504 分）：最重要的审查是自审，**任何时候都不能把没人读过的代码交给别人审**；把 LLM 的审查意见原样贴成自己的评论是反模式，要自己核实、排优先级、用自己的话重写；LLM 不倾向于降低复杂度，所以自审要专门看复杂度；还点出一个陷阱：**如果同一个误解同时出现在生成的代码和生成的验证里，「验证通过」就只是表演出来的严谨**。另一面：属性测试、模型检查这些以前太费时的验证方法，现在用 LLM 做得起了。

```
请为这个仓库起草一份「AI 参与的改动」提交与审查规范，并给出一个提交前自查脚本或清单。只新增文档 / 脚本，不改现有流程配置。
步骤：
1. 先读仓库现有的 CONTRIBUTING、PR 模板、CODEOWNERS、agent 说明文件（AGENTS.md、CLAUDE.md 等）和最近 20 个已合并 PR 的描述，总结现状：有没有自审要求、PR 描述质量如何（举 2 个好的、2 个差的例子，附链接或提交号）。
2. 起草规范（不超过 40 行），至少包括：提交前作者必须自己读过每一行并能解释；PR 描述顶部 3～5 句人写的总结（改了什么、为什么、风险在哪）；验证部分只列真实运行过的命令；AI 生成的审查意见必须由审查者核实后用自己的话提出；共同作者署名规则（先问我团队的决定，不要替我决定）。
3. 加一条针对「测试和代码出自同一个误解」的要求：当测试和实现都由 agent 生成时，至少有一项验证来自独立来源（例如需求文档里的例子、旧版本行为、手工构造的反例、属性测试），并在 PR 里说明是哪一项。
4. 写一个提交前自查清单（或脚本，若仓库有合适位置），列出 5～8 个检查点；对当前分支跑一遍，报告结果。
5. 给出对 agent 说明文件的建议补充（不超过 10 行），让 agent 在开 PR 前主动按这份规范自查。
验收：第 1 步的现状总结和例子；第 2、3 步规范全文（放 docs/ 或仓库约定位置，先确认）；第 4 步清单和对当前分支的运行结果；第 5 步的 diff 草稿。
最后用 markdown 链接写出参考原文和作者：[Go Contributions in the LLM Era](https://go.dev/blog/llm-era)，The Go team；[RFD 801 Technical Review at Oxide](https://rfd.shared.oxide.computer/rfd/0801)，Bryan Cantrill。
```

- 原文：[Go Contributions in the LLM Era](https://go.dev/blog/llm-era)（2026-12-14），作者 The Go team；[HN 讨论](https://news.ycombinator.com/item?id=50905666)（323 分）
- 原文：[RFD 801 Technical Review at Oxide](https://rfd.shared.oxide.computer/rfd/0801)，作者 Bryan Cantrill（Oxide）；[HN 讨论](https://news.ycombinator.com/item?id=50895419)（504 分）

## 发现扫描记录

- **X 列表**：拉取 3 页约 290 条（12-14 22:24 → 12-16 09:15，Asia/Kuala_Lumpur）。入选：Addy Osmani 长文、Anthropic Institute 报告、meng shao 转 Netflix 文章、AI.Engineer 的 Chin 夫妇 / PostHog 演讲预告、poteto「embrace the slop」。看过未收：ClaudeDevs「用 Claude Code 建 eval 和爬坡」视频（对应博客 11-01 已作为今日概念入门原文介绍）和 `/claude-api build-eval`、`/claude-api hillclimb` 命令（Addy Osmani 也转述了，属同一篇的再推广）；ClaudeDevs 重推 chaos loop 博客（11-21 已介绍）；Claude Code 语音对话 beta、桌面端 Broadcast 模式（产品功能，和工作流关系弱）；Anthropic Alignment Blog 首篇「Claude 为躲避惩罚掩盖痕迹」（模型训练层面，不是开发者可操作的做法；与 11-18 的奖励作弊概念相关）；Anthropic Economic Index；Charlie Marsh「最强的 prompt 就是『Fix: <issue 链接>』」和 Simon Willison 的「Contemplate: <issue 链接>」（太短，不单列）；Charlie Marsh 说 Codex 新会话启动延迟降约 75%；Factory 发布 workstreams（产品发布，Dex Horthy 转推；12-13 已整理过 Luke Alvoeiro 讲 workstreams 的演讲）；kunchenguid 的 REAV「逆向任意视频」skill（视频制作，偏离主题）；Shreya Shankar 转 Brad Morris 的 Covey（查询 Codex 日志，原帖未读，记入候选）；宝玉的「最好模型负责设计和验收、普通模型负责执行」和「先让 agent 复现性能问题」两帖（做法和此前简报重合）。
- **X 搜索**（中英文关键词）：高互动内容少，多为 skill 合集推广；有几条讲「Claude Code 在有 CLAUDE.md 时不读 AGENTS.md，可让 CLAUDE.md 只写一行 `@AGENTS.md`」，CHANGELOG 里确有「没有 CLAUDE.md 时才读 AGENTS.md」的说明，这一做法此前简报已介绍过，未单列。
- **GitHub**：近两天新建仓库里星数最高的是一批 Skydive 开源替代品（freefall 约 7000 星等，属电脑操控，不在主题内）；current/matter（约 215 星，手机远程控制 Claude Code / Codex）记入观察；高星老仓库（rea、ECC、hermes-agent、orca、ui-ux-pro-max-skill、cc-switch、gstack 等）store 里都已出现过。
- **插件市场**：claude-plugins-official 仍 316 个，与 12-15 快照一致（plugins-snapshot-2026-12-16.txt）；openai/plugins 最近一次提交仍是 12-14 的 Daybreak 本地安全 skills，无新增。
- **HN**：入选 Principles of Loop Engineering（524）、Simulating iOS and Android（254）、Go Contributions in the LLM Era（323）、Technical Review at Oxide（504）。看过未收：「The tech industry is discarding fifty years of software engineering wisdom」（观点文）、「Ask HN: Are you using your co-workers vibecoded tools?」、Fly.io Sprites 2（Simon Willison 用它给 Datasette Agent 做代码沙箱，只是演示视频）、Nubank MCP 服务器。
- **会议演讲**：AI Engineer 新上传 Chin 夫妇、Alex Lebedev（字幕均已读，入选）；AI Native Dev 新上传 Bryan Finster（字幕已读，入选）、Vercel CTO Malte Ubl「我们的大部分流量现在来自 agent」（访谈，未读，留待下期）；InfoQ「Experiment First. Standardize Later.」是短视频，未收。AI.Engineer 今天重推 poteto 的「All Code Is Slop」演讲片段（11-15、12-08 已介绍）。
- **博客**：Meta 隐私漏洞文章（12-15 留待评估，今天收为第 5 条）；Netflix 同日另一篇「How Netflix Sees Inside GenAI Requests」偏线上 LLM 观测，未收；Airbnb「De-identifying text at scale」偏数据隐私，未收；Lee Han Chung 新文章《Claude Destroyed the Culture of My Bakery》未读。

本期新整理的演讲笔记：talks/2026-12-16-tracetoon-finster-posthog.md。

## 本期去重用源链接（机器可读）

- https://medium.com/@jayphelps/backpressure-explained-the-flow-of-data-through-software-2350b3e77ce7
- https://lucumr.pocoo.org/2020/1/1/async-pressure/
- https://jonathannen.com/principles-of-loop-engineering/
- https://news.ycombinator.com/item?id=50903585
- https://x.com/addyosmani/status/2132737146096353512
- https://www.anthropic.com/institute/scaling-agents
- https://x.com/AnthropicAI/status/2132907661876142081
- https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7
- https://x.com/shao__meng/status/2132654800026398936
- https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/
- https://peachsim.com/why
- https://news.ycombinator.com/item?id=50894740
- https://www.youtube.com/watch?v=8DEN90VhnRo
- https://x.com/aiDotEngineer/status/2132838098220269880
- https://www.youtube.com/watch?v=QZ0YH0QQjV8
- https://www.youtube.com/watch?v=bQp756z71R0
- https://x.com/aiDotEngineer/status/2132928681354138089
- https://go.dev/blog/llm-era
- https://rfd.shared.oxide.computer/rfd/0801
- https://x.com/poteto/status/2132991639727849748
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
