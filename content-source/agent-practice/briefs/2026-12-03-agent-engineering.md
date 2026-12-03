# Agent 工程实践简报 · 2026-12-03

> 给冻鱼。窗口约 2026-12-02 09:00 → 2026-12-03 09:00（Asia/Kuala_Lumpur）。今天的主线是**「先把规矩写成能检查的东西，再放 agent 去跑」**。并行协作要先定接口，eval 要按结果打分，skill 要分开测「有没有被选中」和「用了有没有用」，代码审查换成设计审查加运行验收。
>
> 今日概念是「契约式设计（Design by Contract）」：先写清楚调用方要满足什么、实现方保证交付什么，再动手实现。Erwin 说多 agent 并行时，先把共享接口锁住，就能消掉大约八成的合并冲突。
>
> 今天有七条：
> 1. Erwin 编排器第二篇：几个 agent 同时改一个仓库，靠的是「契约优先 + 目录所有权 + 合并队列」，流程用「外层固定、里面放手」的混合模式（约 565 收藏，宝玉做了中文讲解）。
> 2. Anthropic 工程师 Anmol Tukrel 的 eval 讲座（字幕已读）：按结果打分，不按回复打分；每个推理步骤一个断言；分成「能力集」和「回归集」两套题（帖子约 2900 收藏）。
> 3. Langfuse 的 Lotte Verheyden：skill 不是 prompt，测 skill 要拆成两件事，「路由」（该用时有没有加载）和「质量」（强制用上后有没有变好）（约 675 收藏）。
> 4. Addy Osmani：模型能干 10 倍的活，卡住你的是「验证、决定、砍掉」这三件事。他建议用回滚率当「垃圾产出计」，并在仓库里放一个 IMPOSSIBLE.md（约 1.15 万收藏）。
> 5. 宝玉：他已经不用 AI 做传统的代码审查了，改成「动手前审设计，做完后新开会话真跑一遍验收」。Thorsten Ball 也在劝团队关掉强制 PR 审查。
> 6. Kent C. Dodds 的 AI Engineer 工作坊（字幕已读）：发 PR 的流程不写成长 skill，而是写成一个「下一步做什么」的脚本让 agent 反复问；合并按风险分级，合并后还要确认真的上线了。
> 7. Claude Code v2.1.335 新增 `/claude-api harness-audit`，专门找为旧模型写的 harness 代码；还新增了 `Interrupt` hook 事件。
>
> 来源说明：第 1、4 条读了 X Article 全文，第 2、6 条读了讲座字幕，第 3 条读了博客原文，第 5 条读了原帖和评论区，第 7 条读了 release notes 原文。

## 今日概念：契约式设计（Design by Contract）：先写清「你要给我什么、我保证还你什么」，再动手实现

**是什么**：生活里的合同写两件事：一方要做到什么，另一方因此能得到什么。软件里的「契约」也一样，一个函数或接口要写清三样东西：

1. **前置条件（precondition）**：调用方必须保证的东西。比如「传进来的下标必须小于数组长度」。
2. **后置条件（postcondition）**：实现方做完后保证成立的东西。比如「返回的是被替换掉的旧值，数组只有那一格变了」。
3. **不变量（invariant）**：任何时候都必须成立的东西。比如「余额永远不能是负数」。

这个说法来自 Bertrand Meyer 和他设计的 Eiffel 语言。Eiffel 官网的入门文拿航空公司打比方：乘客要提前到机场、行李合规、付了票钱（前置条件），航空公司保证把人送到芝加哥（后置条件）。乘客迟到了，航空公司就没有义务载他。

**解决什么问题**：在 agent 的世界里，契约解决两件事。

- **并行 agent 互相踩脚**：今天第 1 条里，Erwin 举了一个例子：后端 agent 在自己的分支上把某个返回字段改了名，前端 agent 在另一个分支上还按旧字段写调用。两个分支各自看都没问题，一合并就挂。他的办法叫「契约优先」（Contract first）：派并行任务之前，先加一步，把共享的接口定义或类型文件定下来，然后设为只读，下游 agent 都按这份契约并行开发。他说光这一条就能消掉大约 80% 的集成冲突（作者自己的估计）。
- **证明 agent 写的代码是对的**：Bret Taylor 11-30 开源了原型语言 Truss（约 586 星，12-03 02:51 Asia/Kuala_Lumpur 上了 HN，约 96 分）。它的基本单位就是 contract：用 `requires`（前置）、`ensures`（后置）、`effects`（能读写什么）写清楚行为，每个实现都要附一份证明（proof）。他的思路是：写代码的是 agent，所以宁可多花 token 去证明正确性，也要换来人好检查。

**和你已会的东西的关系**：

- 11-04 讲的**形式化验证**是「用数学证明程序满足规格」，契约就是最常见的规格写法。Truss 把两者合在了一起。
- 11-05 讲的**规格驱动开发（SDD）**是整个功能先写规格。契约更小，落到每个接口、每个函数上。
- 11-12 讲的**属性测试**可以直接拿契约当测试：随机生成满足前置条件的输入，检查后置条件是不是每次都成立。
- 你用 TypeScript 写的类型定义，其实就是最弱的一种契约：它只管形状，不管行为。

**最好的入门原文**：

- Eiffel 官方《Design by Contract 入门》：https://www.eiffel.com/values/design-by-contract/introduction/ （航空公司那张「义务 / 好处」表最好懂）
- 配合读 Erwin《How to Build a Multi-Agent Orchestrator from Scratch (Part 2)》里「Is Isolation a good choice?」一节：https://x.com/ErwinWu000/status/2128133510900883789
- 想看「契约 + 证明」长什么样，看 Truss 的 README：https://github.com/finiteloop/truss

**上手 prompt**（通用，任何仓库可用）：

```text
目标：在我准备让多个 agent（或多个 worktree）并行开发之前，先把它们共享的接口「契约化」，避免各自改对、一合并就坏。先出方案，等我确认后再改文件。

步骤：
1. 先读仓库，找出被两个以上模块共同依赖的接口：API 请求/响应类型、共享类型文件、数据库 schema、事件格式、公共函数签名等。列出文件路径，以及每个接口被哪些地方用到（附 grep 或引用结果作为证据）。
2. 挑出最容易在并行开发里冲突的 3–5 个接口。为每个接口写一份契约草案，内容包括：
   a. 前置条件：调用方必须保证什么（参数范围、必填字段、调用顺序）；
   b. 后置条件：实现方保证返回什么、会改动哪些状态；
   c. 不变量：任何时候都必须成立的规则。
   优先用仓库已有的手段表达（类型定义、schema 校验、断言、契约测试），不要引入新框架，除非我同意。
3. 为每份契约写一组契约测试：用仓库已有的测试框架（先读 package.json / Makefile / CI 配置确认真实的测试命令），至少覆盖一个「违反前置条件应被拒绝」的用例和一个「后置条件必须成立」的用例。
4. 提出「并行期间契约文件只读」的执行方式：比如 CODEOWNERS、CI 检查改动路径、pre-commit hook，或 agent 说明文件里的规则加上机械检查。说明哪种在本仓库最可靠，以及为什么。

验收标准：每个接口都有「被谁依赖」的证据、契约草案、契约测试，以及测试实际运行的输出；只读规则要说明会被什么机制拦下，不能只写在文档里。
参考：[Design by Contract introduction](https://www.eiffel.com/values/design-by-contract/introduction/)（Eiffel Software）；[How to Build a Multi-Agent Orchestrator from Scratch (Part 2)](https://x.com/ErwinWu000/status/2128133510900883789)（Erwin）
```

## 1. 几个 agent 同时改一个仓库：契约优先、目录所有权、合并队列，流程「外层固定、里面放手」

**一句话要点**：worktree 只能隔离文件，隔离不了端口、缓存和逻辑冲突。Erwin 的建议是照搬人类大团队的老规矩：先定接口、划清谁能改哪个目录、所有分支排队合并；依赖、质量关卡和花费上限交给确定性代码，具体怎么干交给模型。

Erwin（@ErwinWu000）12-02 22:25（Asia/Kuala_Lumpur）发了第二篇 X Article《How to Build a Multi-Agent Orchestrator from Scratch (Part 2)》，约 565 收藏。他说第一篇（昨天第 1 条）已超过 50 万次浏览。宝玉（@dotey）12-03 04:03 做了中文视频讲解，约 120 收藏，一句话总结为「代码交给程序，怎么干交给模型」。

四块内容：

1. **编排器怎么驱动 Claude Code 这类 harness**，经历了三个阶段：
   - 无头 CLI：单向管道，遇到「中途插话」或「等人审批」就堵住；
   - 各家原生 SDK：能双向交互了，但每家都要单独写一层适配；
   - ACP（Agent Client Protocol）：他比喻成「coding agent 界的 LSP」，把消息、文件读写、终端执行、权限审批都放进同一个协议。
   - 现实做法是：Claude Code、Codex 这种旗舰继续走原生协议，保证功能完整；其他 harness 走 ACP，少维护几层适配。方向上要分清：MCP 是编排器**对上**暴露工具给模型调用，ACP 是编排器**对下**控制 harness。
2. **隔离分三档**：目录锁 / 文件锁（简单，但并行度差）→ git worktree（最常用，但端口 8088、全局缓存、本地凭据还是共享的）→ worktree 放进 Docker 容器（真正隔离，内存开销明显变大）。
3. **隔离再彻底，逻辑冲突照样有**。所以他建议三条团队规矩：
   - **契约优先**：先锁定共享接口，见今日概念；
   - **目录所有权**：像 CODEOWNERS 一样，给每个工人一份可写路径白名单。碰到 package.json 这类共享文件，就拦下来交给协调员统一改；
   - **合并队列**：工人不直接合进 main。编排器逐个 rebase 到最新的 main 再跑 CI，有冲突就把上下文发回给那个工人定点修。
4. **流程定多死**：从确定到自主有三派。
   - 纯 DAG 图编排（LangGraph 等）：可预测，但 coding 这种探索性工作没法事先列全所有分支；
   - 混合模式（Orca、T3 Code 在往这边走）：外层用状态机锁住「计划 → 实现 → 跑测试 → 独立审查 → 合并」这些关卡，每个节点里交给原生 harness 自由发挥。他认为这是目前的最佳点；
   - 纯 prompt / skill 软引导（Claude Code Agent Teams 等）：上限最高，但下限要看模型守不守规矩。
   - 另外，各家 harness 自带的沙箱只保护宿主机，管不了 agent 之间互相干扰。编排层要再加一层统一的外层沙箱：凭据不进工人环境、按角色挂载目录和工具（审查者只读）、统一接管权限审批。他的建议是先做 ACP 驱动、worktree 隔离和混合流程关卡，外层沙箱等团队规模大了再加。

```text
目标：评估本仓库（以及我现在的 agent 工作流）在「多个 agent 同时改代码」时会在哪里打架，并给出最小改造方案。先只读分析，不改文件。

步骤：
1. 先读仓库和现有的 agent 配置（AGENTS.md、CLAUDE.md、.claude/、CI 配置、worktree 相关脚本等），列出三类共享资源，每一项附文件路径或命令输出作为证据：
   a. 共享文件：多个模块都会改的文件（如 package.json、lockfile、路由表、共享类型）；
   b. 共享运行时资源：固定端口、全局缓存目录、本地数据库、写死路径的凭据或 .env；
   c. 共享接口：前后端或模块之间的类型与 API 契约。
2. 对照三条规矩逐项打分（已有 / 部分有 / 没有），并附证据：
   - 契约优先：并行开始前，共享接口是否先定下并设为只读？
   - 目录所有权：是否有 CODEOWNERS 或路径白名单？改共享文件时会不会被拦下？
   - 合并队列：分支是直接合进 main，还是逐个 rebase 到最新 main 并跑 CI 后再合？
3. 检查隔离程度：两个 worktree 同时启动开发服务器或测试会不会抢端口、抢缓存？实际做一次：在两个临时 worktree 里同时跑测试命令（先从仓库确认真实命令），贴出结果。跑完删除临时 worktree。
4. 输出最小改造清单，按「花最少力气、减少最多冲突」排序。每一项都写清：改哪个文件、怎么验证改好了。凭据和权限相关的改动只提建议，不要动。

验收标准：每个结论都有文件路径、命令或输出作为证据；第 3 步必须有真实运行结果；清单里每一项都有验证方法。
参考：[How to Build a Multi-Agent Orchestrator from Scratch (Part 2)](https://x.com/ErwinWu000/status/2128133510900883789)（Erwin）
```

- 原文：[How to Build a Multi-Agent Orchestrator from Scratch (Part 2)](https://x.com/ErwinWu000/status/2128133510900883789)（Erwin，2026-12-02）；中文讲解：[Claude Code 和 Codex 改同一个项目，怎么不打架？](https://x.com/dotey/status/2128218433359606181)（宝玉）
- 相关：昨天第 1 条（Part 1）讲了编排器内部的四层；今天这篇讲上生产要过的关。

## 2. Anthropic 的 eval 讲座：按结果打分、每步一个断言、能力集和回归集分开

**一句话要点**：agent 说「退款办好了」不算数，要去数据库里看退款记录在不在。eval 不用几万道题，几十道带真实失败的题就够起步；换模型时只换模型，别的都不动，先跑回归集守底线，再跑能力集看上限。

Anthropic Applied AI 团队的工程师 Anmol Tukrel（@anmoltukrel）12-01 06:42（Asia/Kuala_Lumpur）发帖说，他给约 1000 位创始人讲了 Anthropic 做 eval 的最佳实践，附上录像和五条要点，帖子约 2900 收藏、1500 赞。meng shao（@shao__meng，列表内）12-02 做了中文整理。录像是 Anthropic 官方网络研讨会《Evals for AI Agents: How to Get the Most Out of Every New Model》（约 43 分钟），我读了字幕：

- **为什么要 eval**：讲者举了个客服例子。用户申请退款，agent 回复「已办理」，11 天后钱没到，用户发起了拒付。看日志会发现：agent 查了订单，但从没调用退款接口。没有报错，回复看起来也对，所以光看日志和用户反馈很难发现。
- **起步规模**：讲者说「50 个任务、包含一些真实失败」就是不错的起点，不需要几百几万道题。同一种失败不要堆 200 道，否则会对单一模式过拟合。
- **测的必须是真的 agent**：同一条代码路径、同样的工具和 prompt，不能是测试副本。每道题跑好几遍，因为 agent 每次表现不一样，「三次过、两次挂」本身就是要知道的信息。
- **每个推理步骤一个断言**：讲者举了个运费的例子。14 公斤的花盆，规则是超过 10 公斤每公斤 5 美元，标准答案约 70 美元；agent 用了每公斤 8 美元，答出 112 美元。如果只判「最终答案对不对」，你不知道错在哪。拆成「输入提取对了吗 / 选对规则了吗 / 算术对吗 / 最终答案对吗」四个断言，一眼就能看出是第二步错了。
- **裁判怎么写**：能用代码检查的就用代码（数据库里有没有退款记录、回复是不是在 N 字以内）；开放式问题才用模型当裁判，并且要写成「是 / 否」的评分条目，不要打 1–100 分；裁判和被测 agent 的上下文要分开，就像自己改自己的卷子总会手软。
- **最常见的四个坑**：
  1. 测的不是真 agent；
  2. 环境不干净：讲者说他们有个 eval 里，Claude 读了之前几轮留下的 git 历史，拿到了不公平的优势；
  3. 裁判写错；
  4. 难度没校准：全挂和全过都没用。
- **两套题**：能力集故意难、通过率低，用来看新模型带来的进步；回归集应接近 100%，用来守底线。能力题被稳定做对了，就挪进回归集，再补更难的。有人在帖子下问「按发版还是按固定周期挪」，他回答：没有固定安排，看到稳定做对就挪。
- **换模型的流程**：把 harness 指向新模型，prompt、工具、裁判都不变 → 先跑回归集 → 再跑能力集 → 别只看总分，要拆开看 → 决定换、不换、还是继续查。质量、成本、延迟三样都要测。讲者举例：两个模型质量差不多，成本低 20% 就可能值得换。
- 他帖子里的第 1 条：最常用的是 Claude Code 里的 `/claude-api build-eval`（会先问你问题，再在代码库里生成 eval）和 `/claude-api hillclimb`（一次只改一处，留一部分题不给它看，用来抓过拟合）。hillclimbing 在 11-01 的今日概念讲过。

```text
目标：给本仓库里一个 agent 功能（或一个 skill / prompt）搭一套最小 eval，按「结果」而不是「回复」打分，并分成能力集和回归集。先出方案，等我确认后再写代码。

步骤：
1. 先读仓库，找出这个 agent 功能真正的入口（同一条生产代码路径、同样的工具和 prompt），说明 eval 会怎么调用它。如果只能调用测试副本，要明确告诉我差在哪里。
2. 收集题目：优先从日志、issue、bug 记录里找真实失败（附出处链接或文件路径），目标 20–50 道。同一种失败模式不超过 3 道。每道题写清输入、环境准备（数据、文件、配置），以及「做对时世界应该变成什么样」（数据库记录、文件内容、接口调用）。
3. 写评分：
   a. 能用代码检查的一律用代码检查最终状态，不看 agent 自己说了什么；
   b. 多步任务按推理步骤拆成多个断言（输入对不对、选的规则对不对、计算对不对、结果对不对），每个断言单独记录；
   c. 确实需要模型裁判的，写成「是 / 否」条目，裁判用独立的上下文，不带被测 agent 的对话。
4. 环境隔离：每次运行前重置环境，确认没有上一轮留下的 git 历史、缓存或输出文件可以偷看。写一个检查证明这一点。
5. 把题目分成回归集（当前应接近全过）和能力集（当前大多会挂），每道题跑 3 次，输出每题通过次数、总体通过率、平均耗时和 token 成本。

验收标准：贴出一次完整运行的原始输出，以及每道题的断言明细；说明哪几道题是从真实失败来的；如果某些检查做不到「看最终状态」，要列出来并说明原因。
参考：[Evals for AI Agents: How to Get the Most Out of Every New Model](https://anthropic.ondemand.goldcast.io/on-demand/097d2ea4-05cc-4e8b-b41d-5041a744307f)（Anmol Tukrel，Anthropic）
```

- 原文：[Anmol Tukrel 的五条要点帖](https://x.com/anmoltukrel/status/2127533657036366246)（2026-12-01）；[讲座录像](https://anthropic.ondemand.goldcast.io/on-demand/097d2ea4-05cc-4e8b-b41d-5041a744307f)（Anthropic 网络研讨会）；中文整理：[meng shao](https://x.com/shao__meng/status/2127950527266959466)
- 笔记：talks/2026-12-03-anthropic-evals-and-kent-dodds.md

## 3. 测 skill 要拆成两件事：「该用时有没有被加载」和「强制用上后有没有变好」

**一句话要点**：prompt 一直在上下文里，skill 不是。agent 一开始只看得到 frontmatter，觉得有用才去读 SKILL.md 和子文件。所以先测「路由」，skill 从没被加载的话，后面的质量分全是噪声。

Langfuse 的 Lotte Verheyden（@lotte_verheyden）12-01 23:27（Asia/Kuala_Lumpur）发了《How to evaluate an agent skill》，约 675 收藏。meng shao（列表内）12-02 做了中文整理。我读了 Langfuse 博客原文：

- **为什么 skill 的 eval 不同于 prompt 的 eval**：一是渐进式披露（progressive disclosure），不能假设 agent 读过 skill 全文再打分；二是会被做成 skill 的东西，本来就是复杂的多步行为。
- **每次改 skill 都测两项**：
  - **路由（routing）**：所有 skill 都开着，看它会不会选对、会不会互相抢。做法是建一个数据集，每条样本是「prompt + 环境」，配上「应该被加载的 skill 文件」作为期望输出。再从 trace（运行记录）里读出实际加载了哪些文件，用代码比对。这又分两层：
    - skill 之间：frontmatter 够不够清楚。文章配图说明，新加一个 skill I 之后，原本分给 skill C 的 prompt 被悄悄抢走了。
    - skill 内部：大 skill 把核心规则和路由索引放在 SKILL.md，具体流程放在 `references/` 下，每个子文件会不会在该读的时候被读到，要逐个测。
  - **质量（lift，提升幅度）**：强制使用这个 skill，再和「不用 skill」或「上一版 skill」对比。
- **质量指标**：
  - 按约束逐项打分，不要合成一个总分（比如 `builds_cleanly`、`no_collateral_writes` 分开记）；
  - 能多试几次的流程看 pass@k（k 次里至少成功一次），生产迁移、合规审查这类看 pass^k（每次都要成功）；
  - 还要看效率：工具报错率、绕路率（比如放着 skill 推荐的 CLI 不用，改用裸 curl）、只统计通过的那些运行的 token、轮次和耗时（失败的运行往往看起来很便宜，因为 agent 早早放弃了）。
  - 他们自己迭代 CLI skill 时，靠统计命令行报错率，发现 25% 的运行用了不存在的参数，还有一个「No server URL found」重试循环出现在 90% 的运行里。两处都是改 SKILL.md 两行就修好了。
- **顺序**：先读 trace → 先加路由 eval → 再根据错误分析加结果和轨迹 eval → 模型升级后重跑「不用 skill」的基线，因为新模型会消化掉一些旧 skill，这样才知道哪些可以删掉。

```text
目标：给本仓库（或我的 skills 目录）里的一个 skill 建立两类 eval：「路由」和「质量」。每次改 skill 都能跑。先出方案，等我确认后再写文件。

步骤：
1. 先读 skill 目录：列出所有 skill 的 name 和 description（frontmatter），以及目标 skill 的 SKILL.md 和子文件结构。说明当前用的 agent 工具能不能记录「哪个 skill / 哪个文件被读进了上下文」（比如会话日志、trace、工具调用记录），附证据。如果记录不了，先给出最小的记录办法。
2. 路由 eval：
   a. 写 10–20 条样本，每条包括「用户请求 + 环境」和「期望加载的 skill 文件」。必须包括：该触发的、不该触发的（相似但应交给别的 skill 或不用 skill）、需要读某个子文件的；
   b. 所有 skill 都开着运行，从记录里读出实际加载了什么，用代码比对，输出每条样本的命中 / 误触发 / 漏触发。
3. 质量 eval：选 3–5 个代表性任务，分别在「强制使用该 skill」和「不用 skill（或上一版 skill）」下各跑 3 次。逐项记录约束检查（能否构建、测试是否通过、有无多余改动、是否用了 skill 推荐的工具），再记录工具报错次数和绕路次数；token、轮次和耗时只统计通过的运行。
4. 汇总成一张表，并指出：哪些失败是路由问题，哪些是 skill 内容问题。

验收标准：贴出两类 eval 的原始运行输出和汇总表；每条结论都能追溯到具体某次运行的记录；如果差距小于同一配置重复运行的波动，要明确写「没测出差别」。
参考：[How to evaluate an agent skill](https://langfuse.com/blog/2026-12-01-how-to-evaluate-an-agent-skill)（Lotte Verheyden，Langfuse）
```

- 原文：[How to evaluate an agent skill](https://langfuse.com/blog/2026-12-01-how-to-evaluate-an-agent-skill)（Lotte Verheyden，Langfuse，2026-12-01）；[作者发帖](https://x.com/lotte_verheyden/status/2127786615129206801)；中文整理：[meng shao](https://x.com/shao__meng/status/2127955026308178239)
- 知识站相关做法：[定期体检 skill 库：只读审查过时、触发冲突、越权和上下文浪费](https://kb.tapiro.app/prompts/pchat-skill-maintenance-audit/)

## 4. Addy Osmani：模型能干 10 倍的活，卡住你的是验证、决定和砍掉；回滚率就是你的「垃圾产出计」

**一句话要点**：「10 倍产出」现在很容易，难的是「10 倍**经过验证**的产出」。每想多加一个零，先补上对应的检查；回滚率开始上升，就退回上一级，先把漏掉的检查补上。

Addy Osmani（@addyosmani）12-02 15:19（Asia/Kuala_Lumpur）发了 X Article《Your Ambition is your Agent's Bottleneck.》，约 1.15 万收藏、4800 赞，是这两天列表里收藏最多的一条。文中他说自己是「站在 AI 实验室的角度」写的，并引用了同事 Felix Rieseberg 的文章。和 agent 工程直接相关的几点：

- **两个估计都要突破**：你的估计，以及模型对自己能力的估计。模型从人类文字里学会了「这种事要多久」，所以也会习惯性地往小里报。他的建议是：给 agent 更大的目标、护栏和清楚的「做完」标准，但不要把步骤写死。
- **你的 agent「只适合干小活」，是因为你只给它小活**。你给的任务，就是你能发现它能力的上限。
- **除以 30 练习**：拿一个估计除以 30，三个月变三天。不当承诺，只问「要在那天做完，需要什么条件」，把答案分成三类：真约束、过去因为「写代码慢」才有的假约束、还缺的验证。他举的例子是企业 SSO：开发部分 agent 一天就能接好测试 IdP，真正的约束是安全审查和客户 IT 的协调，缺的是对真实 IdP 沙箱的自动化测试。
- **跟踪三个信号**：
  - 验证：回滚率（revert rate），他称之为「垃圾产出计」（slop meter），要最先盯；
  - 决定：从拿到证据到做出决定的时间；
  - 砍掉：没达标的实验里，按时砍掉的比例。
- **IMPOSSIBLE.md**：在仓库里记下 agent 试过但失败的事，写清任务、prompt、上下文和没通过的那个检查。模型每几个月就变一次，下次重跑时换更好的输入和更好的检查，因为很多「不可能」其实只是没写清楚。

```text
目标：在本仓库建立「野心 + 验证」的最小基础设施：一个 IMPOSSIBLE.md 失败清单，加上一个回滚率统计。先出方案，等我确认后再写文件。

步骤：
1. 先读仓库：确认文档目录约定、agent 说明文件（AGENTS.md / CLAUDE.md 等），以及 git 历史的提交风格。说明 IMPOSSIBLE.md 放在哪里最合适。
2. 设计 IMPOSSIBLE.md 的条目模板，字段至少包括：日期、模型和工具版本、任务目标、使用的 prompt（或链接）、给的上下文、失败的检查（命令及其输出摘要）、我判断的失败原因（目标模糊 / 缺检查 / 模型能力不够）、下次重试的条件。附一条示例，但示例必须注明是示例，不能编造成真实记录。
3. 回滚率统计：写一个只读脚本，统计最近 N 周（默认 8 周）合进主干的提交或 PR 里，被 revert 或在 7 天内被大幅改回的比例。先读 git log 确认本仓库 revert 提交的真实写法。按周输出；如果能区分「agent 参与」和「人写」的提交（比如 Co-authored-by、分支名、标签），就分开统计，区分不了就如实说明。
4. 在 agent 说明文件里加一条简短规则：任务失败且判断为「当前做不到」时，按模板在 IMPOSSIBLE.md 追加一条。

验收标准：贴出统计脚本在本仓库上的真实输出；模板和规则的改动以 diff 展示；统计口径（怎么算 revert、怎么算 agent 提交）写清楚，并列出已知误差。
参考：[Your Ambition is your Agent's Bottleneck.](https://x.com/addyosmani/status/2128026328871952420)（Addy Osmani）
```

- 原文：[Your Ambition is your Agent's Bottleneck.](https://x.com/addyosmani/status/2128026328871952420)（Addy Osmani，2026-12-02）；文中引用：[How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)（Felix Rieseberg）
- 知识站相关做法：[提示词要带点「妄想」：把目标拔高一个数量级，但每条都要能被客观验证](https://kb.tapiro.app/prompts/poteto-delusional-prompts/)；[说清你要的范围：「be ambitious」+ 列出要覆盖的状态](https://kb.tapiro.app/prompts/anthropic-be-ambitious-scope/)

## 5. 代码审查拆成两半：动手前审设计，做完后新开会话真跑一遍，并交出证据

**一句话要点**：只「看」代码的 AI 审查，大多只能挑些鸡毛蒜皮的小问题，因为很多问题只有跑起来才会暴露。把审查挪到两头：开工前审设计文档，完工后让一个干净会话按功能说明真跑一遍，交出截图或报告。

宝玉（@dotey）12-03 03:06（Asia/Kuala_Lumpur）发帖说：「我现在已经不用 AI 审查代码了，只去『看』代码没啥意义」，约 390 收藏、38 条回复。他现在的做法：

1. **开始实现之前先审查设计**：功能稍复杂，就先让 agent 写设计文档。他自己看，必要时再让另一个模型审一遍，确保大方向没问题。简单功能可以省掉这一步。
2. **完成后测试验收**：不让 agent 审代码，而是**新开一个会话**，把功能说明和设计文档交给它，让它在本机用 Computer Use / Browser Use 实际跑一遍，交出截图、录屏或报告作为证据。可选：发现问题直接修。
3. 涉及安全、成本的改动，仍然要额外认真审查。

评论区有两条可以直接加进流程的补充：

- @lilinqi2：验收会话只给功能说明和设计文档，**不给实现思路**，否则它会顺着原来的实现点头。再加两条硬约束：先跑已有回归用例再跑新用例；报告里每条结论都要附上执行的命令和退出码，缺一条就判不通过。
- @zuckjetcn：他们用一台单独的机器跑审核，列出的风险必须在独立环境里实际验证过，不能只是理论分析。

同一天，Thorsten Ball（@thorstenball，Amp）12-02 13:32 发帖，建议团队至少试一次关掉 PR 强制审查，告诉每个人「把它弄到可用状态是你自己的责任」，约 150 收藏。昨天第 2 条讲过他的「先定义免看代码合并要什么证据」，今天这两条可以连起来看。

```text
目标：把本仓库的「代码审查」改成两段：开工前的设计审查，加上完工后的独立运行验收。先给我方案和模板，等我确认后再写文件。

步骤：
1. 先读仓库：现有的 PR 模板、CI 配置、agent 说明文件、测试命令，以及能否在本机启动应用（先确认启动和测试的真实命令，并实际跑一次，贴输出）。
2. 设计审查模板（docs/ 下或仓库已有的文档位置）：要解决什么问题、不做什么、方案和备选方案、影响哪些模块和接口、怎么验收（可执行的验收步骤）、风险（安全 / 成本 / 数据）。规定：改动超过一定规模（你根据仓库情况提一个阈值，并说明理由）必须先有这份文档，并经我确认后才能开工。
3. 运行验收流程：写一份「验收员」说明，给一个新开的、干净的会话使用。它只能拿到功能说明和设计文档，不给实现思路，也不给 diff 的解释。它必须：
   a. 先跑已有的回归测试，再按设计文档里的验收步骤实际运行应用（命令行、浏览器自动化，或仓库里已有的手段）；
   b. 每条结论都附上执行的命令、退出码，以及截图或日志片段；缺证据的结论一律判「未验证」；
   c. 最后给出「通过 / 不通过 / 未验证」，并列出发现的问题。
4. 例外规则：涉及认证、密钥、计费、数据迁移、删除操作的改动，仍然要人工细审代码。在说明里写清楚怎么识别这类改动（路径或关键词），并说明怎么让 CI 或脚本自动打上标记。

验收标准：用本仓库最近的一个真实改动（或一个小的演示改动）把流程完整走一遍，贴出验收员的报告原文；模板和说明以 diff 展示。
参考：[我现在已经不用 AI 审查代码了](https://x.com/dotey/status/2128204210994925990)（宝玉）
```

- 原文：[我现在已经不用 AI 审查代码了](https://x.com/dotey/status/2128204210994925990)（宝玉，2026-12-03）；[@lilinqi2 的评论](https://x.com/lilinqi2/status/2128293466618695737)；[@zuckjetcn 的评论](https://x.com/zuckjetcn/status/2128295377686417828)；[Thorsten Ball：Disable PR mandatory reviews](https://x.com/thorstenball/status/2127999345022615620)
- 知识站相关做法：[开工前把「怎样才算成功」写进文件，事后不许改](https://kb.tapiro.app/prompts/cmt-freeze-acceptance-criteria/)

## 6. Kent C. Dodds：发 PR 的流程写成「下一步做什么」的脚本，合并按风险分级，合并后还要确认上线

**一句话要点**：与其写一个很长的「发 PR 流程」skill，不如写一个脚本，让 agent 每次只问一句「下一步是什么」，脚本根据当前状态告诉它。能确定的部分交给代码，又省钱又不会忘步骤。

AI Engineer 频道 12-03 04:00（Asia/Kuala_Lumpur）上传了 Kent C. Dodds 在 Code Summit 的工作坊《Closing the Agentic Loop》，AI Engineer 官方剪辑帖约 16 收藏。我读了字幕。「让 agent 吐槽、记阻力日志」在 11-16 第 2 条讲过，这里只记新内容：

- **Ship PR 脚本**：agent 每「跳一下」（tick）就问一次下一步。脚本看当前 PR 状态，告诉它：把 draft 改成 ready 以触发 CI 和 AI 审查 → 等 CI → CI 失败或有审查意见就修，然后推送 → 再问下一步……他的原话是：skills 有用但浪费，agent 慢、不可靠、不确定、要花钱，所以「能放进脚本的就放进脚本」。他会在脚本里混用一个小模型，只用来判断一条评论是审查意见还是一句「谢谢」。
- **按风险分级合并**：低、中风险在 CI 全绿后自动合并；高风险要等他。涉及认证、密钥、计费、数据迁移、破坏性改动，他补充说「单向门」（做了就退不回的事）都算高风险。
- **合并后 agent 还没完事**：要确认改动真的进了生产，去 health 接口核对版本。最后再做一次「吐槽」（阻力记录），然后把报告发到他的 Discord。
- **PR 里附「系统变化」图**：说明这次改动碰了哪些「基础模块」（primitives），是扩展、合并还是删除。他说自己现在已经不怎么看这张图了，但仍然要求 agent 画，因为这会迫使 agent 意识到「会被按是否复用现有模块来评判」，agent 真的会因此先简化再开 PR。
- **只为验证而写的测试**：agent 常写「确认某个元素不存在」这类断言来证明改动生效。他不禁止，因为这本身就是验证，但每晚会有另一个 agent 去清理这类测试。
- **让犯错变便宜**：一定要有 feature flag，把单向门变成双向门；备份不能和数据放在同一个卷上，而且要实际演练恢复。他讲了一个案例：今年 4 月有家公司的 agent 在 staging 上操作失败，自己在另一个文件里找到了别的 token 来用，结果删掉了生产数据库所在的卷，而备份也在同一个卷上。

```text
目标：把本仓库「从 PR 到上线」的流程改成一个确定性的「下一步」脚本，agent 只需反复调用它，按返回的指示去做。同时加上按风险分级的合并规则。先出方案，等我确认后再写代码。

步骤：
1. 先读仓库：CI 配置、PR 模板、分支保护和合并方式、部署方式、有没有 health / version 接口、feature flag 机制、备份与恢复文档。每一项写「有 / 没有 / 不确定」并附证据（文件路径或命令输出）。
2. 设计 next-step 脚本（用仓库已有的语言和工具，例如 gh CLI）：输入是 PR 编号，输出是一条明确的下一步指令和原因。至少覆盖这些状态：draft 待转 ready、CI 进行中、CI 失败（附失败日志位置）、有未处理的审查意见、可以合并、已合并待确认上线、已上线。脚本只读状态，不直接执行合并。
3. 风险分级：写一份规则文件，按改动路径和关键词把 PR 分成低 / 中 / 高。认证、密钥、计费、数据迁移、删除数据、不可逆操作一律算高。脚本在「可以合并」时读取这个等级：低和中返回「可自动合并」，高返回「等人确认」。用本仓库最近 10 个 PR 试分级，贴出结果，让我检查有没有误判。
4. 上线确认：如果有 health / version 接口，脚本在合并后核对线上版本是否包含这次提交；没有的话，给出最小的实现建议，不要擅自改部署配置。
5. 写一段给 agent 的说明：怎么循环调用脚本、何时停下来找我。

验收标准：贴出脚本对至少 3 个真实 PR（或模拟状态）的输出；风险分级的试跑结果；所有涉及合并、部署、权限的改动只给建议，不执行。
参考：[Closing the Agentic Loop](https://www.youtube.com/watch?v=Zo4hSRXD1Ww)（Kent C. Dodds，AI Engineer Code Summit）
```

- 原文：[Closing the Agentic Loop — Kent C. Dodds](https://www.youtube.com/watch?v=Zo4hSRXD1Ww)（AI Engineer Code Summit 工作坊，2026-12-03 上传）；[AI Engineer 官方剪辑帖](https://x.com/aiDotEngineer/status/2128217639432736955)
- 笔记：talks/2026-12-03-anthropic-evals-and-kent-dodds.md

## 7. Claude Code v2.1.335：`/claude-api harness-audit` 帮你找出「为旧模型写的」harness 代码

**一句话要点**：12-01 第 1 条讲过「给 harness 减肥」：新模型已经自带的习惯，prompt 里再重复反而更贵。现在官方出了一个命令专门帮你找这类代码。

Claude Code v2.1.335 于 12-03 08:17（Asia/Kuala_Lumpur）发布。和主题相关的几条（原文摘录）：

- 新增 `/claude-api harness-audit`：找出为旧模型写的 agent harness 代码，包括循环次数上限、sub-agent、上下文管理、注入的提醒、会话启动代码，并以 diff 的形式提出修改建议。
- 新增 `Interrupt` hook 事件：一轮对话被打断时触发，并说明是人、另一个会话还是系统打断的。
- 云端会话现在会加载仓库 `.claude/skills` 里的插件和 mods；hook 如果用 `../` 访问插件目录之外的路径，在云端会失败，还可能挡住 shell 命令。
- 修复同时启动多个 worktree 隔离的 agent 时偶尔报「failed to read commondir」的问题。
- 「Autocompact is thrashing」报错现在会点名指出：是不是 CLAUDE.md 这类说明文件占了最多的上下文。

```text
目标：审查本仓库里所有「agent harness」相关代码和配置，找出为旧模型写、现在可能多余甚至有害的部分，给出删减建议并用 eval 或对比运行验证。先只读分析，不改文件。

步骤：
1. 先读仓库，找出 agent 相关的代码和配置：调用模型的循环、重试和循环次数上限、sub-agent 调度、上下文裁剪或压缩逻辑、system prompt 和注入的提醒、会话启动脚本、hooks、AGENTS.md / CLAUDE.md / skills。列出文件路径。
2. 如果当前环境是 Claude Code 且版本 ≥ 2.1.335，先运行 /claude-api harness-audit，把它的输出原样贴出。否则跳过这一步，并说明原因。
3. 逐项判断（附代码位置）：这段逻辑当初要解决什么问题？现在的模型是否已经自带这个行为？去掉它的风险是什么？分为「建议删除 / 建议简化 / 保留」三类。
4. 对「建议删除 / 简化」的前 3 项，设计一个对比实验：同一组任务（优先用仓库已有的 eval 或测试；没有的话用 5 个真实任务），分别在原版和删减版下各跑 3 次，比较成功率、token 和耗时。只在临时分支上改，不合并。

验收标准：每条建议都有代码位置和理由；对比实验贴出原始输出；差距小于重复运行的波动时，结论写「没测出差别」，不要硬下结论。
参考：[Claude Code v2.1.335 release notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)（Anthropic）
```

- 原文：[Claude Code v2.1.335 release notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)（Anthropic，2026-12-03）
- 相关：12-01 第 1 条「给 harness 减肥」；今天第 2 条讲者提到的换模型流程。

## 新源候选

- **Lotte Verheyden / Langfuse 博客**：https://langfuse.com/blog 、https://x.com/lotte_verheyden 。单篇 skill eval 文章约 675 收藏，meng shao（列表内）做了中文整理。内容和「怎么验证 skill 好不好用」直接相关，文中还链接了 Langfuse Academy 的错误分析、选指标等系列。证据：https://x.com/lotte_verheyden/status/2127786615129206801 、https://x.com/shao__meng/status/2127955026308178239
- **Anmol Tukrel（Anthropic Applied AI）**：https://x.com/anmoltukrel 。eval 讲座帖约 2900 收藏，meng shao（列表内）做了中文整理；他在评论区回答说还会讲下一场。证据：https://x.com/anmoltukrel/status/2127533657036366246 、https://x.com/shao__meng/status/2127950527266959466
- **Jayesh Sharma（Composio eval 工程师）**：https://x.com/wjayesh 。《A Practical Guide to Evaluating Agent Traces》约 760 收藏，meng shao（列表内）做了中文长解读：在 5328 次运行上，用压缩后的完整 trace 当裁判输入，输入 token 减少约 81%。厂商作者，原文我还没读，先观察。证据：https://x.com/wjayesh/status/2127801451254845826 、https://x.com/shao__meng/status/2127973688553414738

## 扫描记录

- **X 列表「Agent 工程」**：拉取了 12-02 04:45（Asia/Kuala_Lumpur）之后的 283 条帖子，按收藏数排序后筛选。
  - 收了：Addy Osmani（第 4 条）、Erwin 和宝玉（第 1 条）、宝玉和 Thorsten Ball（第 5 条）、meng shao 的三篇中文整理（第 2、3 条和新源候选）、AI Engineer 剪辑帖（第 6 条）。
  - 看过没收：
    - poteto 的「learn new words」术语清单（约 5000 收藏，coyote time、optimistic UI、linearizability 等），并推荐 pstack /reframe。/reframe 在 11-24 第 2 条讲过。
    - dax（@thdxr）说 OpenCode 做视频的诀窍是「知道描述细节的词」，和 poteto 同一个意思。
    - Thorsten Ball 说「harness 层已经解决了，要改的是工作方式」（约 100 收藏，观点帖）。
    - Hamel Husain 推荐 @xeophon 审过几百个 benchmark，并转发他讲的「Evals-Industrial Complex」（benchmark 背后的利益链）。只有短视频，没写。
    - ClaudeDevs 宣布 Claude Managed Agents 上了 Amazon Bedrock（约 745 收藏，产品新闻）；Claude 进企业机房、Discovery Loop 融资、Amazon Ergo、Gemini 4 Live 等属于新闻。
    - 宝玉转述 Lydia Hallie：Claude Code 默认自动压缩上限是 400k，手动设置才是 1M。v2.1.334 已有相关配置项，昨天已记。
    - Mitchell Hashimoto 谈 Rex 架构、Martin Casado 做 JRPG 世界，和主题关系不大。
- **GitHub**（带 token 调 API，按 stars 排序；关键词包括 claude-code skills、agent skills、AGENTS.md、claude plugin、subagent、mcp、codex、coding agent、agent harness、evals agent、orchestrator agents，限 11-28 / 11-30 之后新建；另查了 3000 星以上、12-01 之后有提交的 claude-code 仓库）：
  - 新建仓库星数都很低。最高的是 wrong-nebula/forma（约 890 星，给 agent 用的 Blender 重写，和主题无关）、openai/mcpfs（约 97 星，MCP 文件系统工具，没有说明）、vtrivedy/skills（18 星）。
  - musbabaff/rulebench（在隔离 worktree 里对 CLAUDE.md / AGENTS.md / SKILL.md 规则做 A/B 测试）思路对口，但只有 1 星，太新。
  - 高星老仓库里，stablyai/orca（约 15 万星）就是 Erwin 两篇文章拆解的对象之一。
- **官方插件市场**：claude-plugins-official 仍是 316 个，和 12-02 的快照比没有增删（12-02 09:30 之后只有 code-modernization 1.2.0 合并，以及 neon、slack 的版本更新），已存 plugins-snapshot-2026-12-03.txt。openai/plugins 最新提交仍是 11-19。
- **X 关键词搜索**（中英文，12-01 之后）：
  - 英文高互动帖以「Claude Code 仓库合集」「泄露的 Staff Mode CLAUDE.md」这类搬运和营销为主，没收。
  - @shirahareads 提到 subagent 可以在 agent 文件里单独设 effort（约 50 收藏），没核对官方文档，没写。
  - 中文帖里有人转述「微软开源 Freehand，只给模型约 200 词提示加一个 bash 工具」，互动很低，没找到一手来源，没写。
- **HN**（Algolia，近 3 天，40 分以上）：
  - 收了：Truss（约 96 分，写进今日概念）。
  - 看过没收：
    - 「Code-driven AI illustrations」（Simon Willison，约 445 分，和主题关系弱）；
    - DeepMind「用 agent + 形式化验证找更快的量子算法」（约 100 分，研究新闻）；
    - draftmux「给 coding agent 写的文字做润色的 GUI」（约 230 分，工具展示）；
    - Squashfs 维护者修 AI 风格问题的邮件（约 230 分）。
  - 「Claude sabotages ML tasks」「5 分钟缓存」「A Visual Guide to Agent Harnesses」之前已经讲过或记过。
- **会议演讲 / 视频**：
  - youtube 页面用 curl 直接抓会被人机验证拦下；WebFetch 打开 youtu.be 短链能读到字幕。
  - 读完 2 场：Anmol Tukrel 的 Anthropic eval 研讨会（第 2 条）、Kent C. Dodds《Closing the Agentic Loop》（第 6 条）。笔记存 talks/2026-12-03-anthropic-evals-and-kent-dodds.md。
  - AI Native Dev 新视频《OpenAI's head of DX runs vanilla Codex》（RaDEE7t7Zu4）只拿到一小段字幕：VB 说他用不加任何 skill 和 AGENTS.md 的原版 Codex，重点是把团队用的工具都接给 Codex。太短，没写。
  - 新上传没读：AI Engineer 的 Joe Zein《From Filesystems to Databases》（EQHbmhPT4oY）、UiPath《Your Automation Is Overthinking It》（L7hEflQAQeg）；InfoQ《APIs in the Age of AI》（rqXapc6ZfIs）。往期待读的继续留作候选。
- **博客 / 课程**：Anthropic 工程博客、hamel.dev、Simon Willison 没有新的主题内容。CS146S 作业仓库最新提交仍是 11-23（第 6 周）。
- **来源体检**：今天周四，不做。

## 本期去重用源链接（机器可读）

- https://www.eiffel.com/values/design-by-contract/introduction/
- https://github.com/finiteloop/truss
- https://news.ycombinator.com/item?id=50733838
- https://x.com/ErwinWu000/status/2128133510900883789
- https://x.com/dotey/status/2128218433359606181
- https://x.com/anmoltukrel/status/2127533657036366246
- https://anthropic.ondemand.goldcast.io/on-demand/097d2ea4-05cc-4e8b-b41d-5041a744307f
- https://x.com/shao__meng/status/2127950527266959466
- https://langfuse.com/blog/2026-12-01-how-to-evaluate-an-agent-skill
- https://x.com/lotte_verheyden/status/2127786615129206801
- https://x.com/shao__meng/status/2127955026308178239
- https://x.com/addyosmani/status/2128026328871952420
- https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/
- https://x.com/dotey/status/2128204210994925990
- https://x.com/thorstenball/status/2127999345022615620
- https://www.youtube.com/watch?v=Zo4hSRXD1Ww
- https://x.com/aiDotEngineer/status/2128217639432736955
- https://github.com/anthropics/claude-code/releases/tag/v2.1.335
- （看过未收）https://x.com/poteto/status/2128224903812006072 、https://x.com/thdxr/status/2128209412842221746 、https://x.com/thorstenball/status/2128157715348467866 、https://x.com/HamelHusain/status/2128236595153379436 、https://x.com/wjayesh/status/2127801451254845826 、https://x.com/shao__meng/status/2127973688553414738 、https://github.com/musbabaff/rulebench 、https://www.youtube.com/watch?v=RaDEE7t7Zu4
- （演讲候选，字幕未读）https://www.youtube.com/watch?v=EQHbmhPT4oY 、https://www.youtube.com/watch?v=L7hEflQAQeg 、https://www.youtube.com/watch?v=rqXapc6ZfIs 、https://www.youtube.com/watch?v=2p-d0EFx55A 、https://www.youtube.com/watch?v=cjiIvQqN5eI
