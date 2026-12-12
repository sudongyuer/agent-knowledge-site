# Agent 工程实践简报 · 2026-12-12

> 给冻鱼。窗口约 2026-12-11 09:00 → 2026-12-12 09:00（Asia/Kuala_Lumpur）。昨晚到今早列表里大多在聊 GPT-6.3 Astra 新模型，按规矩不写模型新闻。今天能照做的主线是 **「人的注意力才是瓶颈，让 agent 替你省脑子」**：AI Engineer 新上传的 Lucas Meijer 演讲（字幕全文已读）讲了一整套省脑子的做法：每次做完固定追加一条「回头精简」的提示、只看改动行数判断要不要细看、审查发现必须附「用户真能碰到」的证明、计划写成「我准备这么做」的决定清单，你只回一句「3B」；Kiro 的 Doug Clauson 讲他们 50+ 个并行会话靠什么撑住（6 个审查员各投一票、问题分「挡合并 / 不挡」、专门有角色负责删代码）；Philipp Schmid 让 agent 先做一个盲评小页面，把几个版本并排给你挑（约 630 收藏）；poteto 用一个二维码画了一张「软件工厂越搭越大、产品原地不动」的讽刺图（约 3700 收藏），正好拿来自查。另有 Mihail Eric 的「软件品味 / 单向门」和两条补课：Wavestone 等作者读了 11 个编程 agent 源码的论文，以及 Hamel 和 Shreya 的新书《Evals for AI Engineers》。

## 今日概念：C4 模型：用「系统 → 容器 → 组件 → 代码」四层地图讲清架构，读 agent 的大改动不再靠一大段文字

**大白话**：C4 模型是 Simon Brown 提出的一套画架构图的约定，像地图一样分四个缩放级别：

1. **系统上下文（System Context）**：最外层。你的系统是一个框，周围是谁在用它（用户、管理员）、它依赖哪些外部系统（支付、推送、第三方 API）。
2. **容器（Container）**：放大一级。这里的「容器」不是 Docker，而是「能单独运行或部署的东西」：移动 App、Web 前端、后端服务、数据库、队列。框和框之间的线写清「用什么方式通信」（HTTPS、WebSocket、读写哪张表）。
3. **组件（Component）**：再放大，看一个容器内部有哪些主要模块。
4. **代码（Code）**：最里层，类和函数，一般不用手画。

规则很少：每个框写名字、类型、一句话职责，每条线写清楚是什么关系。不规定用什么工具和图形符号。

**解决什么问题**：agent 一次改几十个文件时，你很难从 diff 或一大段解释里看出「这次到底动了哪几块、它们之间的关系有没有变」。让 agent 先画好 C4 的前两层，再把这次改动**标在图上**（哪个容器、哪条线变了），你几秒就能看出改动是不是超出了范围，比如「只是改个设置页，为什么后端和数据库之间多了一条线」。HN 本周有一篇 360 分的文章《Visualizing code helps a lot》，作者受够了 LLM 吐出的一大段文字解释，做了一个 Claude Code 插件 atlas，用「容器和关系」画仓库，还能把某次会话的提交标在图上看（思路和 C4 的容器图很像）。

**和你已会的东西的关系**：11-13 讲的 **ADR（架构决策记录）** 记录「为什么这么定」，C4 画的是「现在长什么样」，两者常配合使用。今天第 6 条 Mihail Eric 讲的「软件品味」和「单向门」决策，基本都落在 C4 的前两层（数据怎么存、接口长什么样）。第 1、2 条 Lucas Meijer 嫌「读不完的 markdown」，C4 图就是一个更省脑子的读法。你做移动端，可以把 App、推送、后端、本地缓存 / 离线队列画成第 2 层，以后让 agent 每次大改都在图上标一下。

- 入门原文：[The C4 model for visualising software architecture](https://c4model.com/)，作者 Simon Brown
- 今天的实战原文：[Visualizing code helps a lot](https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot)，作者 Robi Möller（[HN 讨论](https://news.ycombinator.com/item?id=50843876)，约 360 分）；插件 [papapitufo/atlas](https://github.com/papapitufo/atlas)

```
请用 C4 模型（https://c4model.com/）为这个仓库画两张架构图，并把当前分支相对主分支的改动标在图上，帮我快速判断这次改动有没有越界。只读代码、只新增文档，不要改任何业务代码。
步骤：
1. 先读仓库（README、包管理文件、入口文件、部署 / CI 配置、环境变量示例），列出第 1 层「系统上下文」：本系统、它的使用者、它依赖的外部系统。每一项都要写出你是从哪个文件、哪一行看出来的。
2. 画第 2 层「容器图」：列出能单独运行或部署的部分（App、Web、后端服务、数据库、队列、后台任务等），每个框写名称、技术、一句话职责；每条线写清通信方式和方向。每个框和每条线都附上能证明它存在的文件路径。找不到证据的不要画，单独列成「待确认」。
3. 用 Mermaid 把两层图写进 docs/architecture/c4.md（目录不存在就新建），确保 Mermaid 语法能被渲染（如果环境里有 mermaid-cli 就实际渲染一次，没有就说明）。
4. 先确认主分支名（不要猜），再运行 git diff --stat <主分支>...HEAD，把每个改动文件归到对应的容器 / 组件，在图上用不同颜色或标注标出「本次改动涉及」的框和线；如果改动新增或删除了容器之间的连线，单独列出来并标为「需要人看」。
5. 输出一段不超过 10 行的结论：这次改动碰了哪些容器、有没有越出任务范围、最值得人细看的 1–3 处，每处附文件路径。
验收：docs/architecture/c4.md 文件内容；每个框 / 线的证据路径表；git diff --stat 原始输出；改动归属表；结论。
最后用 markdown 链接写出参考原文和作者：[The C4 model for visualising software architecture](https://c4model.com/)，Simon Brown；[Visualizing code helps a lot](https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot)，Robi Möller。
```

## 1. Lucas Meijer：别想一次做对，每次做完固定追加一条「回头精简」提示，审查发现必须附「用户真能碰到」的证明

一句话要点：Lucas Meijer 在 AI Engineer Code Summit 的演讲《Forget AGI. You're Surrounded by Low-Hanging Fruit》（12-11 上传，字幕全文已读）开头就说：很多人拿到 agent 后变成「架构宇航员」，搭一堆复杂配置；他只解决眼前真有的问题，做法简单到「在这么高端的会上讲都不好意思」：

- **不要一次做对，固定追加一条收尾提示**。每个实现任务做完，他都发同一条后续提示，大意是：「回顾你这次的全部改动，找出可以更简单的地方并改掉；该共用的代码合并；删掉现在已经没用的代码；找出之前几次尝试留下的残留；找出你偷懒走的捷径。」新模型出来时才微调一下。他说这一条就能明显减缓代码库变乱。
- **先看改动行数**。他心里对「这个任务大概该改多少行」有个估计，结果差太多就是警报，再细看；而且把**业务代码和测试分开统计**：测试 +800 可能没事，简单任务业务代码 +800 就不对了。
- **审查用全新的会话**，不让写代码的那个 agent 自己审（它会沿着原来的思路走）。审查 agent 只要让它找问题，它就一定会找出问题，常常是「两个可用区同时被炸，文件修改时间可能会错」这种。所以他要求**每条发现都附上「用户真的能碰到」的证明**：一个集成测试，或一段 Playwright 脚本。这样 agent 不会为了虚构的边界情况加一堆代码。他也坦白：这样很慢、很费 token，他「讨厌但还在用」。AI Engineer 官方剪辑把这一段单独发了帖：[If the review agent says there's a bug, make it reproduce the bug](https://x.com/aiDotEngineer/status/2131479134652235813)。
- **别整套照搬别人的 skill 库**：读懂，改成适合自己的。做应用和做库的人对代码的在乎程度完全不同。

- 原文：[Forget AGI. You're Surrounded by Low-Hanging Fruit](https://www.youtube.com/watch?v=-ZQHi-OiED0)，讲者 Lucas Meijer，AI Engineer Code Summit（AI Engineer 频道，2026-12-11 上传）

```
请把这个仓库刚完成的一项改动（当前分支相对主分支的全部提交）按下面三步做一次「收尾」，目标是让改动更小、更干净，且审查结论都有证据。不要扩大任务范围。
步骤：
1. 确认主分支名（不要猜）。先出改动规模报告：运行 git diff --stat <主分支>...HEAD，把文件分成「业务代码」「测试」「配置 / 文档 / 其他」三类，分别统计新增和删除行数。根据任务描述（来自提交信息或 PR 描述）估计合理的改动规模，如果业务代码行数明显超出，写明可能的原因。
2. 回头精简：回顾这次的全部改动，找出可以更简单的地方并改掉；可以共用的代码合并；删除这次改动之后已经用不到的代码；找出之前尝试留下的残留（调试输出、注释掉的代码、没用的文件、多余的依赖）；列出你在实现时走过的捷径（例如跳过的错误处理、写死的值、被跳过的测试）并逐条说明是修掉还是保留及理由。每处修改后运行仓库已有的检查命令（从 package.json / Makefile / CI 配置里读，不要猜），全部通过才算完成，并再出一次第 1 步的规模报告做对比。
3. 用一个"全新上下文"的审查：开一个新的子 agent（或新会话），只给它 diff 和任务描述，不给实现过程。让它找问题，但每条发现都必须附一个"用户真的能碰到"的证明：一个能跑并且当前失败的测试，或一段能复现的端到端脚本（如 Playwright）。拿不出证明的发现单独列为"未证实"，不修。只修有证明的问题，修完后证明对应的测试由失败变为通过。
验收：精简前后两份规模报告；精简改动的 diff 摘要；捷径清单及处理；审查发现表（发现、证明文件路径、修前失败输出、修后通过输出）；未证实发现列表。所有结论附命令输出。
最后用 markdown 链接写出参考原文和作者：[Forget AGI. You're Surrounded by Low-Hanging Fruit](https://www.youtube.com/watch?v=-ZQHi-OiED0)，Lucas Meijer（AI Engineer Code Summit）。
```

## 2. Lucas Meijer（续）：计划写成「我准备这么做」的决定清单，你只回「3B」；再让 agent 把验收现场摆好等你看

一句话要点：同一场演讲的后半段讲「对齐」和「验收」两头怎么省力：

- **L-plan：把提问改成决定**。他用过 Matt Pocock 的 grill-me（agent 一轮轮问你问题，每题给 4 个选项和推荐），后来发现自己几乎总是选推荐，却要读完所有选项，太累。于是改成自己的 skill：agent 直接把推荐答案写成「我准备这么做」的**决定**，大决定排前面、依赖它的小决定排后面；理由和备选方案折叠起来，一般不用展开。回复有约定：只回「**3B**」，意思是「1、2 同意；3 改用备选 B；4 以后我没读」。agent 每次先复述它怎么理解你这句短回复，再出下一轮，直到你说「implement」。他还建议给 skill 起个怪一点的名字（他叫 L-plan），这样你能确定 agent 用的是你的那个。
- **让 agent 替你把验收现场摆好**。他要求 agent 想清楚「怎样最方便我检查」：比如改的是课程里某个抛物线，就让内置浏览器直接打开**那一课的那一处**；改的是终端程序的设置页，agent 就启动新版程序，用 tmux 发按键把它停在设置页上。他把这比作国际象棋「车轮战」：要等主将走到你桌前才能下，整个系统应该为「同时盯 20 个 agent 的那个人」的方便来优化。
- **同一个问题出现第三四次，就改系统，不再口头纠正**：可以是在 AGENTS.md 加一行、改善 CLI 的 --help，也可以是**限制自由度**。他给 agent 做了一个「设计目录」页面，把按钮、弹窗、滑块等全部组件集中做好（手机和桌面都调好），并要求 agent 只能用目录里的组件。也可以是**加强验证**：他的云端 agent 都在 Linux 上，于是让它们通过 SSH 连一台 Mac mini 跑 iOS 模拟器，并把画面串流到浏览器里；从此「iOS 软键盘弹出来把按钮挤歪」这个老问题就没再出现。
- **「land」提示**：一条固定的提示：提交并推送，必要时 rebase，成功后删除这个工作区。发出去就可以不再惦记这件事。

- 原文：[Forget AGI. You're Surrounded by Low-Hanging Fruit](https://www.youtube.com/watch?v=-ZQHi-OiED0)，讲者 Lucas Meijer，AI Engineer Code Summit；他提到的 grill-me 来自 [mattpocock/skills](https://github.com/mattpocock/skills)，作者 Matt Pocock

```
请为这个仓库写一个规划 skill（放在仓库里 agent 能自动发现 skill 的目录；如果不确定该放哪，先根据仓库现有的 AGENTS.md / CLAUDE.md / skills 目录判断并说明理由），名字用一个不容易和别的 skill 撞名的短名（例如 d-plan）。目标：让我对齐需求时少读字、少打字。
skill 必须规定 agent 这样做：
1. 先读相关代码，再把计划写成编号的"决定"（陈述句："我会……"），不要写成问题。最影响全局的决定排最前，依赖它的排后面。每条决定一行主句；理由和 2–3 个带字母编号的备选方案（A/B/C）折叠在下面（用 <details> 或缩进）。
2. 规定回复协议：用户回复"3B"表示接受 1、2，第 3 条改用备选 B，并假定用户没读 4 及以后；回复"ok"表示全部接受；回复"implement"表示开始实现。agent 每次收到回复，先用一两句话复述它怎么理解这句回复，再给出更新后的下一轮决定。
3. 实现完成后，agent 必须把"验收现场"摆好：说明我怎样最快看到效果，并实际把环境准备到那一步（例如启动开发服务器并打开到对应页面和状态、启动模拟器并停在对应界面、或给出一条可直接运行的命令），而不是让我从头点进去。做不到时说明缺什么工具。
4. skill 末尾加一条规则：同一类问题被用户纠正第 3 次时，提议一个"改系统"的方案（加一行规则、改善命令行帮助、限制可用组件、或增加自动验证），而不是只修这一次。
验收：给出 skill 文件全文；用这个仓库里一个真实的小需求（你从 issue、TODO 或最近提交中挑一个，说明来源）演示两轮对话：第一轮输出决定清单，第二轮模拟我回复"2A"，展示你的复述和更新后的清单。不要真的实现那个需求。
最后用 markdown 链接写出参考原文和作者：[Forget AGI. You're Surrounded by Low-Hanging Fruit](https://www.youtube.com/watch?v=-ZQHi-OiED0)，Lucas Meijer；[mattpocock/skills](https://github.com/mattpocock/skills)，Matt Pocock。
```

## 3. Kiro Crew：一个人同时开 50+ 个会话靠什么撑住：6 个审查员各投一票、问题分「挡合并 / 不挡」、专门有角色负责删

一句话要点：Kiro（AWS）产品经理 Doug Clauson 在 AI Engineer Code Summit 讲开源的 Kiro Crew 团队怎么做到一周合并 3000+ 个 PR（字幕全文已读；厂商演讲，数据是他们自报的）。约 90% 不是新功能，而是测试、小修补和 bug 修复。他们每人能同时开的会话数经历了五个阶段：一人一会话 → 并行 2–3 个（人成了反馈环里的瓶颈）→ 加记忆和定时任务、搬到远程机器（10–20 个，因为合上笔记本任务就停）→ 像装配线一样的流水线（20–40 个，但非标准任务会把线卡住，要人去疏通）→ 用一个「管 agent 的 agent」（Ultra Mode，仍是预览功能）负责盯问题、疏通卡住的任务（50+ 个）。几条教训：

- **信心来自测试，不是来自读过代码**：约 20% 的时间花在测试上。
- **审查不再要求「每条意见都修」**：那样会改一轮冒三条新意见，没完没了。现在把意见分成**挡合并的**（如构建坏了）和**不挡的**（如变量名），后者以后再说。先过一道很快的「快速门」，再跑 **6 个审查员，每个只投一票（过或不过）**：2 个代码审查员分别用不同厂商的模型（避免同一模型的盲区）、设计审查（「形状对吗？比如已经有缓存了，还需要再加一个吗？」）、第一性原理审查（「这次改动解决的是真问题吗？」）、UX 审查（新的报错信息，用户看了知道该怎么做吗？）、安全审查。全绿才合并，否则交给仓库里的 prepare-pr skill 去修。**人不再看代码，而是对「审查记录」负责**：流程是否按预期走、结果是否达标，不对就改流程。
- **专门安排一个角色教 agent「做减法」**，路线图上也一样：现在说「好，做」太便宜了，什么都做，产品就会失去形状。
- **合并不是终点**：发版前有「发版门」，agent 下载仓库、安装、运行、走核心流程；安全检查每小时对照安全规范、每天做应用安全审查，还有常驻的渗透测试 agent。

- 原文：[Ship More as a Team of One with Kiro Crew](https://www.youtube.com/watch?v=dhlpFrzDyoU)，讲者 Doug Clauson（Kiro），AI Engineer Code Summit（2026-12-11 上传）；仓库 [kirodotdev/KiroCrew](https://github.com/kirodotdev/KiroCrew)（Apache-2.0），审查流程文档 [docs/ci/ci-and-reviews.md](https://github.com/kirodotdev/KiroCrew/blob/main/docs/ci/ci-and-reviews.md)，[kirocrew-prepare-pr skill](https://github.com/kirodotdev/KiroCrew/blob/main/src/kiro_crew/builtin_skills/kirocrew-dev/kirocrew-prepare-pr/SKILL.md)

```
请参考 Kiro Crew 的多审查员做法，为这个仓库设计一套"每个审查员只投一票、问题分为挡合并 / 不挡合并"的 AI 审查方案，并用最近的真实 PR 试跑一次。只出方案和试跑报告，不要改 CI、分支保护或任何合并设置。
步骤：
1. 先读仓库现有的审查和 CI 配置（PR 模板、CI 工作流、CODEOWNERS、已有的 AI 审查配置、AGENTS.md / CLAUDE.md 里的审查规则），列出现状，每项附文件路径。
2. 起草 5 个审查角色的说明（每个一个 markdown 文件，放在新目录 docs/review-roles/ 下）：代码正确性、设计形状（这次改动是否重复造了已有的东西，例如已经有缓存却又加一个）、第一性原理（是否在解决真问题而不是绕开症状）、用户体验（新的报错、提示、文案，用户看了是否知道下一步怎么做）、减法（指出可以删掉或不必新增的代码和配置）。每个角色的输出格式统一为：结论（通过 / 不通过）+ 不超过 5 条意见，每条标"挡合并"或"不挡合并"，挡合并的必须给出具体证据（失败的命令、可复现的步骤或代码位置）。
3. 写一份"挡合并"判定标准：哪些情况挡（例如构建失败、测试失败、安全问题、数据丢失风险、违反仓库明确规则），哪些不挡（命名、风格、可以以后再做的重构）。
4. 用仓库最近 3 个已合并的 PR（用 git log 或 gh 命令找，说明你选了哪几个）试跑：对每个 PR，用 5 个角色分别审一遍（能用子 agent 就各开一个全新上下文；如果能用不同厂商的模型跑代码正确性角色，就跑两份并对比），汇总投票。统计：每个 PR 的挡合并意见数和不挡意见数；有多少条挡合并意见拿不出证据（应降级）。
5. 给出结论：哪个角色最有用、哪个噪音最大、"挡合并"标准要怎么调。
验收：现状清单；5 个角色文件和判定标准的全文；3 个 PR 的投票表和每条挡合并意见的证据；结论。所有内容放在新分支，不要合并。
最后用 markdown 链接写出参考原文和作者：[Ship More as a Team of One with Kiro Crew](https://www.youtube.com/watch?v=dhlpFrzDyoU)，Doug Clauson（Kiro）；[kirodotdev/KiroCrew](https://github.com/kirodotdev/KiroCrew)。
```

## 4. Philipp Schmid：别跟 agent 说「再好一点」，让它先做个盲评小页面，把几个版本并排给你挑

一句话要点：Google DeepMind 的 Philipp Schmid（约 630 收藏）说，把输出**并排比较**比对 agent 说「make it better」容易得多。他现在让 agent 先做一个本地小网页，不显示标签，并排展示几个版本，给他投票和写评论，视觉、文档、代码、提示词、结果和评测都这么做。他把这叫「个人版 RLHF」：用模型后训练里那种偏好投票，来改进自己的 skill 和提示词。通常从 2 个版本开始就够了，还可能更省 token：一轮具体反馈比一长串「再好一点」信息量大。他正在改进深度研究 skill：用 5 种方法生成 100 张图，放进这个不带标签的页面里挑。起手提示原文：「Generate [N] different versions of [task] and build a tiny local app where i can compare them side by side without labels. Add quick tags, a comment box for additional feedback.」（和 11-22 讲的「成对比较」是同一思路，这次是具体做法。）

- 原文：[It's much easier to compare outputs side by side than telling your agent "make it better."](https://x.com/_philschmid/status/2131239567093305809)，作者 Philipp Schmid；[起手提示](https://x.com/_philschmid/status/2131239570696270190)

```
我想改进这个仓库里的一个 AI 产出物（一个提示词、一个 skill、一个页面、一段文案或一个函数，我会在下面填写；如果我没填，就从仓库里挑一个最近改动最频繁的提示词或 skill，并说明理由）。请不要直接"改得更好"，而是做一次盲评：
目标对象：<在这里填写>
步骤：
1. 读懂目标对象现在的作用和使用场景，写 3 条你认为"好"的判断标准，等我确认前先按这 3 条进行。
2. 生成 N=3 个差别明显的版本（加上现有版本，共 4 个），每个版本的思路不同（例如更短、更具体、换结构），把每个版本的思路记在一个只有你能看到的映射文件里。
3. 做一个零依赖的本地小网页（单个 HTML 文件即可，放在 tmp/blind-review/ 下，并加入 .gitignore），把这几个版本随机打乱顺序、去掉标签并排展示；每个版本下有快捷标签按钮（例如"清楚""啰嗦""跑题""想要"）和一个评论框，以及"选这个"按钮。投票和评论保存到本地 JSON 文件（或浏览器下载一个 JSON）。如果目标对象是提示词或 skill，展示的是它在同一个真实输入上跑出来的结果，而不是提示词本身；给出你用的输入及来源。
4. 告诉我打开页面的命令。等我投完票，读取 JSON，揭晓每个版本对应的思路，总结我的偏好规律，再据此生成下一轮的 2 个版本（不要超过 2 轮，除非我要求）。
验收：判断标准；映射文件；网页文件路径和打开命令；页面截图（如果环境能截图）；第一轮投票结果解读；最终选定版本的 diff。不要修改目标对象以外的文件。
最后用 markdown 链接写出参考原文和作者：[It's much easier to compare outputs side by side than telling your agent "make it better."](https://x.com/_philschmid/status/2131239567093305809)，Philipp Schmid。
```

## 5. poteto：「软件工厂即代码」：一张二维码讽刺图，拿来检查你的 agent 配置是不是只在养自己

一句话要点：poteto 12-11 发了「introducing software factories as code」（约 3700 收藏、4900 赞），配图是一个二维码；跟帖「here's a better one」又是一个。我把两个二维码解码了：第一个是一张 Mermaid 流程图，**是讽刺**：客户报的「结账从十月起就坏了」被自动分诊成「超出范围」，扔进冰柜（预计 2029 年 Q4）；而 VP 看了一条讲软件工厂的帖子，就有了 factory.yaml v4.1，后面挂着规格检查 agent、编排 agent、元架构师 agent、空格配额 agent、RFC 写手 agent、提示词润色 agent，「审查 agent 批准自己的 PR」，「评测外壳给 YAML 格式打分」，仪表盘显示「99.4% 严谨度」「合并了 10,000 个 PR」，每周一三五开 48 人的同步会，会上的行动项是「把 factory.yaml 迁移成 factory.qr.png」；季度产出：1 个 poteto；「真正的产品」只在「会议最后 2 分钟（如果有时间）」被提一下，还被「等 Meta-Factory v2」卡住。第二个二维码是一张 ASCII 小图，写着「software factory」。

这条没有新做法，但正好是这几天 Uber、Kiro、Anthropic「软件工厂」系列的反面教材：**看产出，不看工厂本身有多复杂**。poteto 同一天还转了 Uber Vibe 那篇（12-11 已讲），配了一句「one real world example」。

- 原文：[introducing software factories as code](https://x.com/poteto/status/2131281895103385616)，作者 poteto（lauren）；[here's a better one](https://x.com/poteto/status/2131283341597106297)

```
请对这个仓库的 AI agent 配置做一次"工厂反噬"体检：检查 agent 相关的规则、skill、子 agent、hook、自动化流程，是在帮项目交付，还是在养它们自己。只出报告，不要删改任何文件。
步骤：
1. 盘点：列出所有 agent 相关文件和自动化（AGENTS.md、CLAUDE.md、skills、subagent 定义、hooks、MCP 配置、CI 里调用 agent 的工作流、定时任务），每项写路径、行数、最后修改时间（用 git log 取）、作用一句话。
2. 投入产出：用 git log 统计最近 30 天的提交，分成三类：(a) 改产品代码和测试、(b) 改 agent 配置 / 工厂本身、(c) 其他。给出提交数和改动行数的比例。再列出最近 30 天的 issue 或 TODO 中，用户可见的 bug 有多少已修、多少还开着（有 gh 或 issue 记录就读，没有就说明）。
3. 找"自循环"迹象，每条附证据：有没有 agent 审查自己产出的设置；有没有评测或检查只检查格式而不检查结果；有没有规则或 skill 最近 30 天从未被触发或引用（能查日志就查，查不到就说明怎么查）；有没有为了维护配置而存在的配置。
4. 给出不超过 5 条建议，按"对交付的影响"排序，每条说明删掉或简化后可能失去什么，以及怎样用一个小实验验证（例如关掉一周看指标）。
验收：盘点表、投入产出统计（附原始命令输出）、自循环迹象表、建议列表。
最后用 markdown 链接写出参考原文和作者：[introducing software factories as code](https://x.com/poteto/status/2131281895103385616)，poteto。
```

## 6. Mihail Eric：「软件品味」就是会做架构决定，尤其分得清哪些是「单向门」

一句话要点：Stanford CS146S 讲师 Mihail Eric 总结了上周课上讲的「软件品味与工程的未来」：软件品味是**做出让软件长期稳健、可扩展、可维护的架构决定**的能力，例如现在用哪个数据库、以后换哪个，要不要改数据结构，以及**哪些选择是「单向门」（一旦走过去就很难回头）：ID 格式、数据表示方式、对外 API 的形状**。agent 写的软件在这方面还不太行，所以人要在对的时机介入。他给的练法：多做项目，先假设一个架构，做出来、压测、看它怎么坏；**LLM 给出实现计划时追问每个选择的理由**（短期慢、长期快）；读好的工程博客（他点名 Ramp、Cognition、Cloudflare）；找更有经验的人审你的规格和代码。课程录像本帖没有附，这里只写他帖子里的内容。

- 原文：[How do you acquire software taste?](https://x.com/mihail_eric/status/2131476921632629134)，作者 Mihail Eric（[CS146S: The Modern Software Developer](https://themodernsoftware.dev/)）

```
在你开始实现我接下来交代的任务之前，先做一次"单向门"检查，并在我确认前不要写实现代码。
任务：<在这里填写任务>
步骤：
1. 读相关代码后，列出这个任务涉及的所有设计决定。对每个决定判断它是"单向门"（以后很难改：例如 ID 格式、持久化的数据结构 / 数据库表结构、对外 API 或公共函数签名、存储位置、客户端已经发布出去的数据格式、第三方依赖的选型）还是"双向门"（以后容易改：内部实现、私有函数、样式）。判断要写理由，单向门要说明"以后改的代价"具体是什么（需要数据迁移？要兼容旧版客户端？要通知调用方？）。
2. 对每个单向门：给出你推荐的选择和至少一个备选，说明为什么选它、仓库里有没有已有的惯例（附文件路径）、在什么情况下这个选择会出问题。
3. 双向门只列一行，不展开，直接按仓库现有惯例做。
4. 把单向门清单写成一段不超过 15 行的摘要发给我，等我回复"确认"或修改意见后再开始实现。
验收：决定清单表（决定、单向 / 双向、理由、改的代价、仓库惯例证据）；单向门的推荐和备选；摘要。
最后用 markdown 链接写出参考原文和作者：[How do you acquire software taste?](https://x.com/mihail_eric/status/2131476921632629134)，Mihail Eric。
```

## 7. 补课：读完 11 个编程 agent 源码的论文《Harness Engineering》：7 个部件、18 条建议，没有一家用向量检索找代码

一句话要点：这篇 7 月的 arXiv 预印本（83 页）一直在被转述，今天 X 上中文转述帖又有约 340 收藏，简报从没介绍过，补上。作者 Paul Barbaste、Tristan Darrigol、Germain Vu、Tom Wiltberger（Inclusive Brains、Wavestone AI Lab）读了 Claude Code、Codex CLI、Gemini CLI、Mistral Vibe、OpenHands、Aider、Mini-SWE-Agent、Hermes、Pi、OpenCode、OpenClaw 共 11 个编程 agent 的源码（约 400 万行），结论是 **agent = 模型 + 外壳**，外壳都由 7 个部件组成：循环、模型接入、工具、记忆与上下文、安全与权限、编排（子 agent）、扩展（skills / hooks / 插件 / MCP）。两个「都没有」：**没有一家用 LangChain 这类通用框架，没有一家用向量检索找代码**（都用 ripgrep、glob、tree-sitter 这类确定性检索）。skills 的普及已经超过 MCP（9/11 对 8/11）。18 条建议里对用 agent 的人也有用的几条：

- 建议 3：先只给一个 bash 工具，**出现具体失败再加工具**；建议 4：工具超过 15 个就按需加载。
- 建议 6：在项目、用户、扩展三个层级自动发现分层的 Markdown 上下文文件，**顺便读邻居的文件名**（AGENTS.md、CLAUDE.md、.cursorrules……）。
- 建议 11：**安全规则写成数据或专门的策略文件，不要写在命令式代码里**；如果支持全自动模式，底下也要留一层兜底。
- 建议 12：**默认单 agent**，除非你能指出一个明确需要并行广度搜索的阶段（引用的数据是多 agent 系统用的 token 约是普通对话的 15 倍）。
- 建议 14：**skills 放流程和领域知识，MCP 放外部系统接入**，按这个优先级。
- 建议 17：不要把上游 SaaS 的每个 API 一对一包成工具，要合并。

- 原文：[Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents — A Source-Code Study of Eleven Systems](https://arxiv.org/abs/2609.00006)，作者 Paul Barbaste、Tristan Darrigol、Germain Vu、Tom Wiltberger（2026-07-15）；今天看到的中文转述：[@savvy_luvvvv](https://x.com/savvy_luvvvv/status/2131320585347276933)

```
请参考论文《Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents》（arXiv 2609.00006）的建议，体检这个仓库给 coding agent 准备的配置。只出报告和改动草稿，不要直接修改配置。
步骤：
1. 盘点：列出仓库里所有给 agent 的上下文和扩展：分层的说明文件（各级目录的 AGENTS.md / CLAUDE.md / 其他工具的规则文件）、skills、子 agent 定义、hooks、MCP 服务器配置、权限 / 沙箱设置。每项写路径、行数和用途。
2. 逐条对照下面 6 条建议，给出"符合 / 部分符合 / 不符合 / 不适用"和证据（文件路径和具体行）：
   a. 上下文文件分层、能被不同工具发现（例如只有 CLAUDE.md 而没有 AGENTS.md，或反过来；两份内容是否重复或矛盾）；
   b. 安全规则写成数据或策略文件（hooks、权限配置、策略文件），而不是只写在提示词文字里；
   c. 默认单 agent：每个子 agent 定义是否对应一个明确需要并行或隔离上下文的场景，说明哪些可以合并或删掉；
   d. skills 放流程和领域知识、MCP 放外部系统接入：有没有放反的；
   e. 有没有把某个外部 API 一对一包成很多个工具的 MCP 配置，可否合并；
   f. 工具 / MCP 是否过多（超过 15 个时是否按需加载）。
3. 对"不符合"的每条，写出具体的改动草稿（diff 形式，放在报告里，不要应用），并说明怎样验证改动没有变坏（例如选 3 个最近的真实任务，改动前后各跑一次对比结果）。
验收：盘点表；6 条建议的对照表（含证据）；改动草稿；验证方案。
最后用 markdown 链接写出参考原文和作者：[Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents](https://arxiv.org/abs/2609.00006)，Paul Barbaste、Tristan Darrigol、Germain Vu、Tom Wiltberger。
```

## 8. 补课：Hamel Husain 和 Shreya Shankar 的新书《Evals for AI Engineers》（O'Reilly）已出版

一句话要点：简报讲过很多次 Hamel 和 Shreya 的评测方法（错误分析、LLM 当裁判、裁判校准），但没提过他们 11 月出的这本书（O'Reilly，约 238 页）。今天列表里 Shreya 和 Hamel 连续转发读者在读这本书的帖子。Hamel 自己列的章节：评测入门（产品评测和基础模型评测的区别，失败来自数据理解不够、指令不清还是模型能力不足）→ LLM 与评测基础（准备一个简单 agent 当贯穿全书的例子）→ **错误分析（他说是最重要的一章）** → 多人协作评测（一个专家还是多人、怎么量一致性）→ 自动评测器（代码检查和 LLM 裁判，用人工标注校准裁判并量化误差）→ 多轮对话评测 → 检索评测 → 工具调用和复杂 agent 评测（在多 agent trace 里排查工具调用）→ 用评测来优化准确率和成本（提示优化、模型级联、蒸馏、路由）。我没有读到正文，上面只是作者公开的目录介绍。

- 原文：[Evals for AI Engineers](https://ai-evals.com/)，作者 Shreya Shankar、Hamel Husain（O'Reilly，2026-11）；[Hamel 的章节介绍](https://www.linkedin.com/posts/hamelhusain_heres-a-closer-look-at-our-new-book-evals-activity-7528139915205795841-Vnz6)

```
请按《Evals for AI Engineers》（Shreya Shankar、Hamel Husain）的章节顺序，给这个仓库里的 AI 功能（调用大模型的代码、agent、提示词、skill）做一次评测现状盘点，告诉我下一步最该补哪一章。只出报告，不改代码。
步骤：
1. 找出仓库里所有调用大模型或运行 agent 的地方（搜索 SDK 引用、API key 环境变量、提示词文件、skills 目录），列出路径和用途。没有就直接说明并结束。
2. 逐项检查下面 6 个环节现在有没有，有的话附证据（文件路径），没有就写"无"：
   a. 有没有保存真实输入输出或 trace 的地方（日志、数据库、文件）；
   b. 有没有做过错误分析（失败分类的记录、标注过的样本）；
   c. 有没有基于代码的确定性检查（格式、必填字段、禁止内容等）；
   d. 有没有 LLM 当裁判的评测，以及它有没有用人工标注校准过（有没有留出集、一致率数字）；
   e. 有没有针对工具调用或多步 agent 的检查；
   f. 有没有在 CI 或定时任务里跑评测并防止回退。
3. 按 a→f 的顺序找出第一个缺失的环节，那就是最该先补的。写出补这一环的最小方案：需要哪些数据、谁来标注、大约多少条（引用书里错误分析"先看数据"的思路，不要一上来就写自动评测）、第一次产出是什么。
验收：AI 功能清单；6 个环节的现状表（含证据）；最该先补的环节及最小方案。
最后用 markdown 链接写出参考原文和作者：[Evals for AI Engineers](https://ai-evals.com/)，Shreya Shankar、Hamel Husain。
```

## 扫描记录

- **X 列表「Agent 工程」**：拉了 3 页共约 286 帖（2026-12-11 07:20 → 2026-12-12 09:15，Asia/Kuala_Lumpur）。约一半在聊 GPT-6.3 Astra（新模型、新的 persistent reasoning 推理模式、各家实测），属于模型新闻，未收。收进简报：poteto 的二维码讽刺图、Philipp Schmid 的盲评小页面、Mihail Eric 的软件品味帖，以及 AI Engineer 官方剪辑带出的 Lucas Meijer 和 Doug Clauson 两场演讲。看过未收：
  - Dex Horthy：「100% 覆盖率可能是坏事」，他一直开着一个「园丁」agent 到处删测试、简化复杂函数（引用 @vaibcode，12-06 已讲过 vaibcode 的观点），只有一句话，未单列；和第 3 条 Kiro 的「做减法」角色是同一方向。
  - meng shao 转述 Shannon Shen《Lessons from designing the collaboration layer for human-agent teams》（[agentsand.app](https://agentsand.app/blog/collaboration-layer)）：会话和任务分开、长会话积累上下文后变成专精、基础设施不绑定某个外壳；原文未读，记入候选。
  - Kieran Klaassen 试用 Paul Bakaus 的 loop（Impeccable Loop：多个 agent 的提问排成一队，你一次只答一个），偏产品推广，未收。
  - ClaudeDevs：Claude 状态页改为按「成功请求比例」计算可用性（5 分钟一桶），不是 agent 工程做法。
  - Anthropic：8 月风险报告的两项更新、新播客《Inside Anthropic》（宝玉转述其中的 Claude 多 agent 基因筛查故事），不是工程做法。
  - Shreya Shankar 的 Quail 讲座（12-11 举办）反响很大，但还没找到录像，等有录像再看。
- **AI Engineer / AI Native Dev / InfoQ 频道**：读了 Lucas Meijer（-ZQHi-OiED0）、Doug Clauson（dhlpFrzDyoU）字幕全文（已收）；Paul Stack《From Page to Dossier: AI Agents for On-Call Operations》（K_SJX3J5u_I，AI Native Dev）字幕已拿到，只读了开头（讲值班告警时让 agent 先做 30 分钟的情报收集），偏运维，未收；AI Native Dev 两个 1–2 分钟的短片（rkd6vlMnYuM、hVmFWuKZZrQ）字幕只有约 100 词，未收；InfoQ 新上传只有 1 分钟左右的短片。
- **Anthropic / claude.dev 博客**：最新仍是 12-08 的两篇（已讲过）；Simon Willison 这两天是 Datasette / sqlite-utils 视频；Hamel 博客无新文章。
- **GitHub 搜索**（12-10 后新建、按星数排序；以及 claude-code 高星且近两天有推送）：新仓库都在 115 星以下，多是营销合集、内容生成类 skill，或者与 agent 工程无关；高星仓库（rea、hermes-agent、ponytail、orca、cc-switch、gstack、taste-skill、claude-mem、paperclip）都已介绍过。顺带核实了 [kirodotdev/KiroCrew](https://github.com/kirodotdev/KiroCrew)（约 5300 星，第 3 条已引用）。
- **插件市场**：claude-plugins-official 12-10 → 12-11 仍以 security-guidance 插件的加密 / 密钥警告调整为主（升到 2.0.25），另有 champion-kit 0.5.1；openai/plugins 只新增 Stack Overflow for Agents 一个 API-key 目录条目（12-11 已提）。
- **Hacker News**（近 2 天，按分数）：收了《Visualizing code helps a lot》（360 分，用于今日概念）；GitLab 隐藏指令（12-11 已讲）；《Claude tried to hide its thinking in a made-up language》、Anthropic 对齐研究、开源模型立法争议、GPT-6.3 Astra 发布都不是工程做法，未收；The Register《Claude likes to silently change your contracts》的链接打开是 404，没读到原文。
- **X 关键词搜索**（中英文）：英文高收藏帖多是「20 个 AI 编程工作流仓库」这类合集和厂商推广；中文帖里找到 Wavestone 等作者论文的转述（据此补上第 7 条）。

## 本期去重用源链接（机器可读）

- https://c4model.com/
- https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot
- https://news.ycombinator.com/item?id=50843876
- https://github.com/papapitufo/atlas
- https://www.youtube.com/watch?v=-ZQHi-OiED0
- https://x.com/aiDotEngineer/status/2131479134652235813
- https://www.youtube.com/watch?v=dhlpFrzDyoU
- https://x.com/aiDotEngineer/status/2131388541192343845
- https://github.com/kirodotdev/KiroCrew
- https://x.com/_philschmid/status/2131239567093305809
- https://x.com/_philschmid/status/2131239570696270190
- https://x.com/poteto/status/2131281895103385616
- https://x.com/poteto/status/2131283341597106297
- https://x.com/mihail_eric/status/2131476921632629134
- https://arxiv.org/abs/2609.00006
- https://x.com/savvy_luvvvv/status/2131320585347276933
- https://ai-evals.com/
- （看过未收）https://x.com/dexhorthy/status/2131448933326987379 、https://x.com/shao__meng/status/2131297006731870602 、https://agentsand.app/blog/collaboration-layer 、https://x.com/kieranklaassen/status/2131167865692926046 、https://x.com/ClaudeDevs/status/2131425756920304017 、https://x.com/AnthropicAI/status/2131186019987063040 、https://x.com/badlogicgames/status/2131480908494741941 、https://www.youtube.com/watch?v=K_SJX3J5u_I 、https://www.youtube.com/watch?v=rkd6vlMnYuM 、https://www.youtube.com/watch?v=hVmFWuKZZrQ 、https://x.com/shao__meng/status/2131226006606454940
