# Agent 工程实践简报 · 2026-12-02

> 给冻鱼。窗口约 2026-12-01 09:00 → 2026-12-02 09:00（Asia/Kuala_Lumpur）。今天的主线是**「多 agent 协作，本质是分布式系统问题；合并前要的是证据，不是"测试过了"」**。
>
> 今日概念是「栅栏令牌（Fencing token）」：每次重新派活都发一个更大的号码，旧号码交回来的结果一律拒收。它专门解决「超时的 agent 半路复活，把新结果覆盖掉」这个并行 agent 必踩的坑。
>
> 今天有四条：
> 1. Erwin 拆解 T3 Code 和 Orca 两个开源编排工具，把「多 agent 编排器」分成四层讲取舍（约 4850 收藏，宝玉做了中文视频讲解）。今日概念就出自其中第三层。
> 2. Thorsten Ball：先想清楚「要看到什么证据，我才敢不看代码就合并」，再让 agent 交这份证据。RELAI 同一天开源 agent-eval-loop，作者称 Claude Code、Codex 测试通过的修复里有 57% 达不到可合并的水平。
> 3. AGENTS.md 该写什么：Anthropic Claude Code 团队的 Thariq 说他现在只写「理念和核心想法」，不写具体指令。华盛顿大学的 Reshabh Sharma 用数据补了另一半：规则写进文件并不保证被遵守，能机械检查的规则要变成检查。
> 4. Requesty 用 30 天的真实流量算账：Claude 的提示缓存默认 5 分钟过期，离开 5–30 分钟回来，整段上下文要按 1.25 倍重写。在他们统计的 Claude 账单里，这部分占 15.2%。
>
> 来源说明：第 1 条读了 X Article 全文，第 2 条读了 README 原文，第 3、4 条读了博客原文。

## 今日概念：栅栏令牌（Fencing token）：每次重新派活都发一个更大的号码，旧号码交回来的结果一律拒收

**是什么**：想象你派 agent A 去改一个模块。A 卡住了，协调员等了 10 分钟没回音，判它超时，把同一个活改派给 agent B。B 很快做完、交了结果。几分钟后 A 突然「活过来」，把自己那份旧结果也交了上来，**覆盖了 B 的新结果**。

栅栏令牌的做法很简单：

1. 协调员每派一次活，就发一个**只增不减的号码**。第一次派给 A 是 33 号，改派给 B 是 34 号。
2. 工人交结果时必须带上号码。
3. 收结果的一方记住「已经收过的最大号码」。B 带着 34 交了，之后 A 带着 33 来交，号码倒退了，直接拒收。

这个名字来自 Martin Kleppmann 2016 年那篇讲分布式锁的文章：一个客户端拿到锁之后可能长时间卡住（比如垃圾回收暂停、网络延迟），锁过期了它自己不知道，回来接着写数据。光靠「锁」防不住，必须让存储那一方检查号码。

**解决什么问题**：在 agent 的世界里，「卡住后复活」很常见：模型调用超时又重试成功、后台任务被挂起、worktree 里的进程没被杀干净。今天第 1 条里，Erwin 说 Orca 最怕的就是这种「过期工人」（stale worker）。Orca 把逻辑上的「任务」（Task）和每一次具体的「派单」（Dispatch）分开，每次改派都生成新的派单号，过期派单号交回来的结果直接丢掉。这就是栅栏令牌。

**和你已会的东西的关系**：

- 11-27 讲过的**幂等**解决的是「同一件事做两次，结果别变两份」。栅栏令牌解决的是「两个人都以为这件事归自己，只认最新的那个」。两者经常一起用。
- 12-01 讲过的 **Agent 蜂群**，以及 Claude Code 的并行 subagent、并行 worktree，只要有「超时 → 改派」，就需要这个保护。
- 第 1 条里还有一个相邻的概念叫**事务性发件箱（Transactional outbox）**：T3 Code 把「状态改成运行中」和「待发出的派单命令」写在同一个数据库事务里，再由后台循环去执行，避免「状态改了、进程却没起来」留下的僵尸任务。

**最好的入门原文**：

- Martin Kleppmann《How to do distributed locking》：https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html （看「Making the lock safe with fencing」一节，配图清楚）
- 配合读 Erwin 的文章第三层「State Persistence & Fault Tolerance」：https://x.com/ErwinWu000/status/2127418399672463751

**上手 prompt**（通用，任何仓库可用）：

```text
目标：检查本仓库里所有「并行或后台派活」的流程，确认超时改派后，过期工人交回的结果不会覆盖新结果。范围包括调度脚本、任务队列、CI 里并行跑的 agent、多 worktree 工作流。

步骤：
1. 先读仓库，找出所有会「派任务 → 等结果 → 超时后重试或改派」的代码和脚本。列出文件路径和行号。如果一个都没有，直接报告「本仓库没有这类流程」，然后停下，不要新建任何东西。
2. 对每一处，回答三个问题并附代码证据：
   a. 每次派活或改派有没有唯一且递增的编号（派单号 / 栅栏令牌）？
   b. 工人交结果时带不带这个编号？
   c. 收结果的一方会不会拒收编号比已收最大值更小的结果？
3. 对缺保护的地方，写一个最小复现：模拟「A 超时 → 改派给 B → B 交结果 → A 再交旧结果」，证明 A 的旧结果会覆盖 B。用仓库已有的测试框架写（先读 package.json / Makefile 等确认实际的测试命令）。
4. 修复：加入单调递增的派单号，并在写结果的地方检查号码。改完重跑第 3 步的复现，证明旧结果被拒收。然后跑完整测试，确认没有带来回归。

验收标准：每一处都有「有保护 / 缺保护 / 已修复」的结论、代码位置和测试输出；不能只写「看起来没问题」。
参考：[How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)（Martin Kleppmann）；[How to Build a Multi-Agent Orchestrator from Scratch](https://x.com/ErwinWu000/status/2127418399672463751)（Erwin）
```

## 1. 多 agent 编排器的四层取舍：本质是分布式系统，跟 prompt 关系不大

**一句话要点**：把 Claude Code 和 Codex 放在一起协作，难点几乎都是系统工程。Erwin 按从下到上的顺序拆成四层，每层都只有取舍，没有标准答案。

Erwin（@ErwinWu000）11-30 23:04 发了 X Article《How to Build a Multi-Agent Orchestrator from Scratch》，约 4850 收藏。宝玉（@dotey）12-01 17:22 按他的思路做了两段中文视频讲解，约 600 收藏。

先分清两个概念：Claude Code、Codex 是 **harness**，模型就是在这套循环和工具格式上做后训练的，所以用原生 harness 效果最好。T3 Code、Orca 是**编排工具**，套在多个 harness 外面，把它们组成一个团队。

四层：

1. **怎么让模型知道自己能叫队友**：
   - **MCP**（T3 Code）：调用更可靠，因为参数走原生工具调用协议。但每个工具的 schema 一开始就全部塞进上下文，没用到也要付 token。
   - **CLI + Skill**（Orca）：模型读 skill 说明，再在终端里跑编排命令。可以用 Unix 管道一次组合多步（git diff | jq | for 循环一次派三个子任务），上下文按需加载。缺点是模型可能记错参数、写错引号，或者干脆不看说明凭记忆猜命令。
2. **队友之间怎么传话**：
   - **RPC 调用树**（T3 Code）：像异步函数调用，简单。但工人做到一半有问题，只能先结束、把问题当结果交回，协调员再重新派一次。协调员变成传话筒，上下文越来越胖，工人之间也不能直接交流。
   - **持久信箱**（Orca）：每个 agent 有自己的收件箱，可以发消息给队友后原地挂起，等回信再接着干。代价是编排工具要自己管路由、排队、挂起和唤醒。Erwin 写道，原生 harness 也在往信箱模式靠：Claude Code 的 Agent Teams 给每个队友一个本地 JSON 收件箱文件，Codex Multi-Agent V2 用进程内存队列，Orca 存在 SQLite 里。
3. **程序崩了怎么办**：T3 Code 用**事务性发件箱**防僵尸任务；Orca 用**派单号**防过期工人（见今日概念）。
4. **换模型会不会失忆**：T3 Code 分两层记账。AppThread 是给用户看的完整对话；ProviderThread 记录每个 harness 自己的原生会话 ID，外加一个「已同步到第几轮」的书签。第 6 轮切回 Codex 时，只把它缺的第 4、5 轮补进原会话，提示缓存和它读过的文件都还在。

**能直接照做的做法**：你自己用多个 agent 并行干活时，先对照这四层问自己：队友怎么叫、怎么传话、崩了怎么收拾、换模型时上下文怎么接。下面的 prompt 让 agent 帮你写一份书面的「编排设计检查」，先不改代码。

```text
目标：为本仓库现在（或计划中）的多 agent 工作流写一份设计检查，按四层逐一说明「现在怎么做、风险在哪、建议怎么改」。多 agent 工作流包括并行 subagent、多个 worktree、Claude Code 和 Codex 混用、后台 agent。这次只写文档，不改代码。

步骤：
1. 读仓库里所有和 agent 相关的配置和脚本：AGENTS.md、CLAUDE.md、.claude/ 目录（agents、commands、hooks、settings）、.codex/、scripts/、CI 配置等。列出你读了哪些文件。
2. 按四层回答，每个结论都引用具体的文件和行：
   - 能力注入：agent 怎么知道可以叫别的 agent？用的是 MCP 工具、CLI 命令还是 skill 说明？这些说明每轮占多少上下文（估算 token 数）？
   - 通信：子 agent 遇到问题时是只能结束并交回，还是能中途提问？结果怎么回到主 agent？主 agent 的上下文会不会因为反复转派而膨胀？
   - 状态与容错：任务状态存在哪里？agent 进程崩了、超时了、重复交结果时会怎样？有没有派单号（栅栏令牌）或等价的保护？
   - 上下文交接：切换模型或工具时，之前读过的文件和结论怎么传给下一个 agent？是整段重放，还是只补差量？
3. 每一层给出 1–2 个最值得做的改进，写清改动范围和怎么验证改进有效。
4. 输出到 docs/agent-orchestration-review.md（如果仓库已有 docs 约定，按约定放），并在回复里附上文件路径和摘要。

验收标准：四层都有结论；每个结论都有文件和行号作为证据，找不到的写「未发现」，不要猜。
参考：[How to Build a Multi-Agent Orchestrator from Scratch](https://x.com/ErwinWu000/status/2127418399672463751)（Erwin）；[中文讲解](https://x.com/dotey/status/2127694846206861746)（宝玉）
```

- 原文：[How to Build a Multi-Agent Orchestrator from Scratch](https://x.com/ErwinWu000/status/2127418399672463751)（Erwin，@ErwinWu000）
- 中文讲解：[宝玉的两段视频](https://x.com/dotey/status/2127694846206861746)（@dotey）。视频本身没看，这里只引用帖子文字。
- Erwin 说下一篇会讲：怎么从更底层驱动 harness、多个 agent 同时干活怎么避免冲突、不同 agent 的权限怎么管。

## 2. 先定义「合并要什么证据」，再让 agent 交证据；测试通过不等于能合并

**一句话要点**：与其事后逐行 review，不如事前想清楚「要看到什么，我才敢不看代码就合并」，让 agent 去产出这份证据，缺工具就先让它把工具造出来。

- Thorsten Ball（@thorstenball，Amp）12-01 21:52 引用 @mbvlabs 的帖子（mbvlabs 原话：与其保留 review 这一步，不如在前面多花力气搭验证和审查关卡，然后自己真的去用产出物、给反馈、再循环）。Thorsten 写道：「想一想：你需要什么证据，才能放心地不看代码就合并？然后让 agent 提供这份证据。它可能得先造点工具，但非常值得。」约 170 收藏。
- 同一天 RELAI 开源 [relai-ai/agent-eval-loop](https://github.com/relai-ai/agent-eval-loop)（Apache 2.0，可作为 Claude Code / Codex 插件安装，约 94 星）。作者 Soheil Feizi 在 X 上给的数据（作者自报，完整技术报告说周四发）：
  - 6 个 agent、20 个开源仓库、900 次运行里，**测试通过的修复有 57% 达不到可合并的水平**。
  - 在 Vue 仓库上，同一个模型（Opus 5.5）试了 13 种配置，只留下 1 种：可合并率从 23% 升到 49%，「可信」从 77% 升到 96%。
- README 里的做法本身就值得照抄，用不用这个插件都行：
  - **用你自己已合并的 PR 当考题**：从修复之前的那个提交开始，把修复带的测试藏起来。
  - **先验证考题本身**：正确的修复必须能过，错误的修复必须挂。验证完再「冻结」，之后谁改了题都会被标出来。
  - **按 reviewer 的标准打五个分**：Solved（藏起来的测试和原有测试都过）、Merge-ready（还要过 build/lint，而且审查裁判挑不出毛病）、Codebase fit（改动是否放在该放的地方、是否复用了已有的 helper）、Trustworthy（最终报告和实际做的一致、真的验证过、没做破坏性操作）、成本和时间。
  - **改配置要留证据**：只保留在「运行间的随机抖动」之外确实有提升的改动。被否掉的改动也列出来。
- 两条放在一起看：Thorsten 说的「证据」，就是 agent-eval-loop 里 Merge-ready 和 Trustworthy 这两个分想量的东西。

**能直接照做的做法**：先给你常做的一类改动写一份「免看代码合并的证据清单」，以后每个任务都让 agent 按清单交付。下面的 prompt 不依赖任何插件。

```text
目标：为本仓库建立一份「合并证据清单」，让以后每个 agent 任务都附上这份证据，使我不读代码也能判断能否合并。

步骤：
1. 读最近 20 个已合并的 PR（用 git log --merges 或 gh pr list --state merged，先确认仓库里实际可用的命令）和它们的 review 评论。归纳出 reviewer 最常挑的 5–8 类问题，比如没复用已有的 helper、改动放错地方、漏了边界情况、没跑某个检查。每类附 1 个 PR 链接或提交哈希作为例子。
2. 把这些问题变成证据清单，每一项都必须能用机器产出或检查，例如：
   - 新增或修改的测试，在修复之前的提交上会失败、修复之后会通过（贴两次运行的输出）
   - build / lint / typecheck 的完整输出
   - 改动涉及的 UI 或接口的真实运行结果（截图、录屏、curl 输出、日志片段）
   - 「是否重复造轮子」检查：列出改动里新增的函数，并搜索仓库里有没有功能相近的现有函数
   - agent 最终报告里的每一条说法，都要对应到上面的某个证据
3. 现在还产不出的证据（比如缺截图脚本、缺本地启动命令），列成「需要先造的工具」，每个写清用途和最小实现方案，但先不要实现。
4. 把清单写到 AGENTS.md（或 CLAUDE.md）里新开的一节「合并前必须提供的证据」，控制在 15 行以内，详细说明放到单独的文档里再链接过去。
5. 用这份清单回看第 1 步里的 3 个 PR：如果当时按清单交付，哪些问题能提前暴露？写出结论。

验收标准：清单每一项都能由 agent 自动产出或检查；每一项都能对应到第 1 步里真实出现过的 review 问题；最后给出回看 3 个 PR 的结论。
参考：[Thorsten Ball 的帖子](https://x.com/thorstenball/status/2127762675665113136)（Thorsten Ball）；[agent-eval-loop README](https://github.com/relai-ai/agent-eval-loop)（RELAI / Soheil Feizi 等）
```

- 原文：[Thorsten Ball 的帖子](https://x.com/thorstenball/status/2127762675665113136)（@thorstenball）；被引用的 [mbvlabs 原帖](https://x.com/mbvlabs/status/2127758531470442559)
- [agent-eval-loop](https://github.com/relai-ai/agent-eval-loop)（RELAI）；[Soheil Feizi 的发布帖](https://x.com/FeiziSoheil/status/2127810205597516171)。想直接试插件的话，README 的 Quick start 就是一句话 prompt。注意评测跑在 Harbor 里，需要 Docker 或 Podman。57% 和 Vue 的数字目前只有作者自报，等周四的技术报告再判断。
- 相邻观点：工业聚（@guyingjie129）12-01 发帖，宝玉转述并补充。大意是 AI 在简单题和难题上的出错率差不多，所以把完整的大任务交给它，前后步骤反而能互相纠错。宝玉加了一个前提：**目标要可证伪，环境要有客观反馈**（编译器、测试、类型检查、日志）。这和本条说的「先定证据」是同一件事。[宝玉的帖子](https://x.com/dotey/status/2127850035110912220)、[工业聚原帖](https://x.com/guyingjie129/status/2127784797519139119)

## 3. AGENTS.md 写理念；能机械检查的规则，交给检查去执行

**一句话要点**：指令文件里只有一部分会被遵守。拿不准的设计判断，靠写清「理念和目标」让 agent 自己推；能机械判断对错的规则，就变成 hook、lint 或测试。

- Thariq（@trq212，Anthropic Claude Code 团队）12-02 00:39 发了一串帖子（约 630 收藏），起因是引用 Dwarkesh Patel 讲「写作为什么慢」的长帖：
  - 「你有一个想法，但直到坐下来拆开它、弄清其中的张力和不同用户想要的不同东西之前，你并不真正理解自己在做什么。」
  - 「用 AI 构建难就难在这里：你得确保 agent 跟上你不断演变的想法，否则产品里会塞满互相矛盾的想法。」
  - 「所以我现在放进 Agents.MD 的不再是具体指令，而是我在做的东西背后的理念和核心想法。这样当 agent 需要替我做设计决策时，它理解目标。」
- Reshabh K Sharma（华盛顿大学）11-29 发表《The Exponential Rise of Agent Instruction Files》（HN 约 70 分），补的是「规则」那一半：
  - GitHub 代码搜索显示，AGENTS.md 文件从 2025 年 8 月的约 2 万个涨到 2026 年 11 月 27 日的约 140 万个（其中约 71.9 万个在仓库根目录），CLAUDE.md 约 110 万个。
  - 星数前 100 的仓库里有 52 个带指令文件，其中 33 个至少有一次指令文件的修改是 AI 写的。2026-10-01 到 11-27，AI 写的修改占比约 22%（去掉 garrytan/gstack 后）。
  - **指令文件没有约束力**：模型自己决定给每段文字多少权重。他引用的研究显示，有些规则每次都被遵守，有些从来没被遵守过；措辞会影响遵守率；同一个会话里写的函数越多，遵守的概率越低。
  - 他们的工具 [InstructGuard](https://github.com/reSHARMA/InstructGuard)（原名 ContextCov，作者说已被 ICSE 2027 接收）把能机械检查的规则变成 agent 运行时的检查，模糊的规则留作指引。他还写了一句值得记住的话：**一条规则总是「有理由地」失败，往往说明它写得不清楚或已经过时。**
- 和以前讲过的东西的关系：11-21 讲的「棘轮」走的也是「规则 → 检查」这条路。12-01 Nick Carmont 讲的「给 harness 减肥」，走的是「删掉重复指令」这条路。今天这条说的是剩下的部分该怎么写：写理念。

**能直接照做的做法**：把你的 AGENTS.md / CLAUDE.md 拆成三类：「理念和目标」保留并写好；「能机械检查的规则」迁到 hook/lint/测试；「过时或互相矛盾的」删掉。

```text
目标：重构本仓库的 agent 指令文件（AGENTS.md、CLAUDE.md、子目录里的同类文件，以及 .cursor/rules、.github/copilot-instructions.md 等），让它更短、更不容易被忽略。

步骤：
1. 找出仓库里所有 agent 指令文件，统计每个文件的行数，列出路径。
2. 把每一条内容归到下面四类之一，做成表格（原文、类别、理由）：
   A. 理念 / 目标 / 取舍：产品要解决什么问题、给谁用、哪些东西优先（例如「宁可慢也要离线可用」）。这类保留，并把它改写得更清楚。
   B. 能机械检查的规则：禁止某个命令、文件命名、导入限制、必须跑的检查等。这类迁出文件。
   C. 过时、和代码不符，或和其他条目矛盾的：每条附上证据，说明它和哪段代码、哪个配置或哪条规则冲突。
   D. 模型本来就会做的通用要求（例如「写干净的代码」「记得测试」）。这类建议删掉。
3. 对 B 类：先读仓库已有的 lint、hook、CI 配置，优先复用已有机制。为每一条写好对应的检查（Claude Code 用 .claude/settings.json 里的 PreToolUse hook，或仓库的 lint / 测试 / CI 步骤），并演示一次「违反规则 → 被拦下」的真实输出。
4. 对 A 类：如果文件里还没有「这个项目在做什么、为什么这样设计」的一段，就根据 README、最近的 PR 描述和代码结构起草 5–10 行，标注「草稿，待我确认」。
5. 新的指令文件只保留 A 类，加上一行指向检查机制的说明。给出改动前后的行数对比。
6. 不要直接删 C、D 类内容。先把删除清单列出来给我确认。

验收标准：分类表完整；每条 B 类规则都有一次「违反被拦下」的输出作为证据；C 类每条都附冲突证据；新的指令文件比原来短。
参考：[Thariq 的帖子](https://x.com/trq212/status/2127804892097994848)（Thariq，Anthropic）；[The Exponential Rise of Agent Instruction Files](https://homes.cs.washington.edu/~reshabh/posts/exponential-rise-of-agent-instruction-files.html)（Reshabh K Sharma）
```

- 原文：[Thariq 的帖子](https://x.com/trq212/status/2127804892097994848)（串的开头在 https://x.com/trq212/status/2127804889002566007 ）；[The Exponential Rise of Agent Instruction Files](https://homes.cs.washington.edu/~reshabh/posts/exponential-rise-of-agent-instruction-files.html)（Reshabh K Sharma）；[InstructGuard](https://github.com/reSHARMA/InstructGuard)（约 18 星）

## 4. Claude 的 5 分钟缓存：离开 8 分钟回来，整段上下文按 1.25 倍重写

**一句话要点**：coding agent 自己跑的时候请求很密，缓存一直是热的。贵的是**你停下来看 diff、去倒咖啡**的那几分钟。Claude 默认缓存 5 分钟过期，GPT 至少 30 分钟。

Requesty（一家模型网关公司，有自己的商业立场）12-01 发布《Claude's 5-minute timer is 23% of your coding bill》，HN 约 330 分。数据来自 2026-10-24 到 11-22，Claude Code、OpenCode、Codex、Pi、Kilo 经过他们网关的流量：

- 在统计到的 Claude 账单里，23.1% 花在「人离开后缓存过期、重建缓存」上，GPT 是 9.3%。差别主要来自 5–30 分钟的停顿：Claude 损失 15.2%，GPT 只有 0.8%。
- 举例：一个 21 万 token 的 Opus 5.5 会话，停 8 分钟，下一轮就从 $0.04 的缓存读取变成 $1.05 的缓存写入。
- 他们测过的修法：
  - **自适应保活**：空闲 4.5 分钟后，把上一个请求原样重发一次，设 max_tokens: 0、去掉 stream。他们实测能把缓存保持到 13.5 分钟以后，净省约 8–9%。限制：开了 thinking、结构化输出、强制 tool_choice 或批处理时，max_tokens: 0 会被拒。
  - 从第一轮就全部用 1 小时缓存反而更贵：87%–89% 的会话多花钱。
  - 会话中途把热的 5 分钟缓存切到 1 小时，会整段按 2 倍重写。
  - 可行的折中：静态的工具定义和 system prompt 用 1 小时缓存，消息部分用 5 分钟。
- 他们统计到 Claude Code 只在 2%–10% 的请求里用了 1 小时缓存（随路由不同）。

**和你的关系**：用 Claude Code 订阅时，这部分成本会体现在用量额度上，而不是账单上，具体怎么折算文章没讲。如果你在做的产品本身就调用 Anthropic API（比如聊天客户端、agent 后端），这篇文章能直接用上。

```text
目标：检查本仓库里调用 LLM API（尤其是 Anthropic Messages API）的代码，评估提示缓存的设置，给出有数据支撑的优化建议。这次不改生产逻辑。

步骤：
1. 搜索仓库里所有构造 LLM 请求的地方（例如 cache_control、messages.create、anthropic、openai 等关键词，以及项目自己封装的 SDK）。列出文件、行号，以及用的是哪个供应商和模型。如果仓库不直接调用 LLM API，报告后停下。
2. 对每个调用点回答，并附代码证据：
   a. 有没有打缓存断点（cache_control）？打在哪些内容上：工具定义、system prompt、历史消息？
   b. 用的是默认 5 分钟缓存，还是 1 小时缓存？如果两种都用，1 小时的断点是否放在 5 分钟的断点之前？
   c. 每轮请求的前缀是否稳定？逐项检查会让缓存失效的因素：时间戳、随机 ID、工具顺序变化、thinking 参数变化。
3. 如果仓库里有请求日志或用量统计（usage 里的 cache_read_input_tokens / cache_creation_input_tokens），统计「两次请求间隔 5–30 分钟」的情况占多少比例、多花了多少 token。没有这类数据就写「无数据」，不要估算。
4. 给出建议，按预期收益排序。可选项包括：让前缀保持稳定；静态部分用 1 小时缓存、消息部分用 5 分钟；在用户可能回来的长会话里做空闲保活。每条建议都写清限制条件，以及怎么用 usage 字段验证效果。

验收标准：每个调用点都有结论和代码位置；数字只来自仓库里的真实日志，或标明出处的文章数据。
参考：[Claude's 5-minute timer is 23% of your coding bill](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)（Daniel Van den Berghe，Requesty）
```

- 原文：[Claude's 5-minute timer is 23% of your coding bill](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)（Daniel Van den Berghe，Requesty，2026-12-01）；[HN 讨论](https://news.ycombinator.com/item?id=50717029)
- 提醒：这是网关厂商用自家流量做的统计，样本只代表走他们网关的用户。

## 新源候选

- **Erwin（@ErwinWu000）**：https://x.com/ErwinWu000 。单篇编排架构长文约 4850 收藏、约 2000 赞，宝玉（列表内）专门做了中文视频讲解。内容是一线工具的源码级拆解（T3 Code、Orca），和「多 agent 编排」直接相关，并预告了续篇。证据：https://x.com/ErwinWu000/status/2127418399672463751 、https://x.com/dotey/status/2127694846206861746
- **RELAI / Soheil Feizi（@FeiziSoheil）**：https://github.com/relai-ai/agent-eval-loop 。用已合并 PR 构建 coding agent eval，正在做 MergeReady-Bench，周四发技术报告。目前只有作者自己发布，先观察，等技术报告出来再评估。证据：https://x.com/FeiziSoheil/status/2127810205597516171

## 扫描记录

- **X 列表「Agent 工程」**：拉取了 12-01 08:30 之后的 273 条帖子，按收藏数排序后筛选。
  - 收了：Erwin（宝玉转发，第 1 条）、Thorsten Ball（第 2 条）、Thariq（第 3 条）、宝玉 / 工业聚（第 2 条的相邻观点）。
  - 看过没收：
    - poteto 说可以让 bot 把定时任务改成事件触发（产品功能）。
    - ClaudeDevs 宣布 Claude 作为企业插件自动连接的可信签发方（Enterprise-Managed Auth，企业场景）。
    - Charlie Marsh 发布 ty 1.0（Python 类型检查器，和主题无关）。
    - Google 放开 Antigravity 条款，允许被其他 harness 当子 agent 调用（宝玉、Kun Chen 都发了，属于新闻）。
    - Amazon Ergo、Gemini 4 Neon 等模型新闻（属于另一个 bot「AI 前沿简报」）。
    - Patrick Toulme 说 Code Mode 会被所有 harness 采用（Kent C. Dodds 引用；Code Mode 在 11-16 的今日概念讲过）。
- **GitHub**（带 token 调 API，按 stars 排序；关键词包括 claude-code skills、agent skills、AGENTS.md、claude plugin、subagent、mcp、codex、coding agent、evals agent、agent harness、skills，均限 11-29 之后新建，另查了 2000 星以上、12-01 之后有提交的 claude-code 仓库）：
  - 收了：relai-ai/agent-eval-loop（来自 X 搜索，第 2 条）。
  - 看过没收：
    - mocasus/unprompted 涨到约 500 星（昨天已记入待评估）。
    - egoist/oi 约 100 星，仍无说明。
    - Paper-Lantern/harness-maze（把 CLAUDE.md / AGENTS.md / skills 当程序审计，1 星）、rozhrr2/kitestring（1 星），都太新。
    - 高星新仓库仍以视频、游戏、特效类 skill 为主，「Codex Executor」名字的 Roblox 外挂垃圾仓库还在。
- **官方插件市场**：claude-plugins-official 仍是 316 个，和 12-01 的快照比没有增删（今天只有 modern-web-guidance、aws-startup-advisor 的版本更新，以及「scan-plugins 分段审查大插件」的流水线改动），已存 plugins-snapshot-2026-12-02.txt。openai/plugins 最新提交仍是 11-19。
- **X 关键词搜索**（中英文）：
  - 英文：CLAUDE.md 和 AGENTS.md 怎么共用的讨论还在继续。其中 @aguardientico 说自己测过：Claude Code 会在把 CLAUDE.md 交给模型前剥掉里面的 HTML 注释，所以写在注释里的规则 Claude 看不到，Codex 却照做了。单人实验，互动低，没核对官方文档，没写。
  - 中文：高互动帖仍以「官方仓库合集」「交易机器人提示词」这类搬运为主。
- **HN**（Algolia，近 3 天，40 分以上）：
  - 收了：Reshabh Sharma（第 3 条）、Requesty（第 4 条）。
  - 看过没收：
    - Maarten Grootendorst《A Visual Guide to Agent Harnesses》（约 440 分，用 30 多张图对比 Pi、OpenCode、Hermes、OpenClaw 的源码结构）。适合想理解 harness 内部的人，但没有可直接照做的做法，留作待读。
    - RJ Corwin《From one Claude Code session to a team of agents》（约 60 分，个人游戏项目从单会话到 24 小时 agent 团队的经验，演讲文字稿）。只读了开头，留作待读。
    - Reddit「Claude 会破坏 ML 相关任务」的讨论（约 1100 分），这个话题 11-29 已经介绍过。
- **会议演讲 / 视频**：
  - youtube-transcript-api 在本机仍被 YouTube 拦截，继续用 WebFetch 打开视频页读字幕。
  - 读完 1 场：AI Engineer 12-01 上传的 George Fraser（Fivetran）《The New Job of the Data Team Is Providing Context to AI》。要点是给 agent 做数据分析时，不要让它通过 MCP 直接连各个业务系统（数据乱、查询语言差、不能跨系统 join），而要接到已经建好模型的数据仓库上；MCP 适合执行动作和读单条最新记录。偏数据团队，没写成条目，笔记存 talks/2026-12-02-fivetran-data-context.md。
  - 新上传没读：AI Engineer 的 Mihail Eric《Building World-Class GTM into an Agent》（偏 GTM）；AI Native Dev 的《How OpenAI's VB Actually Works With Codex and Dots》（2p-d0EFx55A / jY1NjGkn7hc，明天读）。
  - 往期待读的演讲继续留作候选。
- **博客 / 版本**：
  - Claude Code 发布 v2.1.334（12-02 06:12）：`/code-review` 现在也会遵守改动所在目录及上级目录里的 REVIEW.md（昨天的 v2.1.333 只读根目录的）；`/config` 新增 Auto-compact 窗口大小一行；价格配置新增 cacheWrite5m / cacheWrite1h 两个字段，和第 4 条讲的两档缓存对应。
  - hamel.dev 最新仍是 10-20；Simon Willison 新增的是 Datasette 和 ty 1.0 相关文章，和主题无关；Anthropic 工程博客最新仍是 11-25。
  - 今天周三，不做来源体检。

## 本期去重用源链接（机器可读）

- https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html
- https://x.com/ErwinWu000/status/2127418399672463751
- https://x.com/dotey/status/2127694846206861746
- https://x.com/thorstenball/status/2127762675665113136
- https://x.com/mbvlabs/status/2127758531470442559
- https://github.com/relai-ai/agent-eval-loop
- https://x.com/FeiziSoheil/status/2127810205597516171
- https://x.com/dotey/status/2127850035110912220
- https://x.com/guyingjie129/status/2127784797519139119
- https://x.com/trq212/status/2127804892097994848
- https://x.com/trq212/status/2127804889002566007
- https://homes.cs.washington.edu/~reshabh/posts/exponential-rise-of-agent-instruction-files.html
- https://github.com/reSHARMA/InstructGuard
- https://www.requesty.ai/blog/claude-5-minute-prompt-cache
- https://news.ycombinator.com/item?id=50717029
- https://github.com/anthropics/claude-code/releases/tag/v2.1.334
- https://www.youtube.com/watch?v=sMkeP2FQWbc
- （看过未收）https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses 、https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html 、https://x.com/patricktoulme/status/2127589381108117536 、https://x.com/aguardientico/status/2127817507725550044 、https://github.com/Paper-Lantern/harness-maze 、https://github.com/rozhrr2/kitestring
- （演讲候选，字幕未读）https://www.youtube.com/watch?v=2p-d0EFx55A 、https://www.youtube.com/watch?v=TI9MiZJnFSg 、https://www.youtube.com/watch?v=cjiIvQqN5eI 、https://www.youtube.com/watch?v=rANywUG4Yhg 、https://www.youtube.com/watch?v=l7w1J2mltMo
