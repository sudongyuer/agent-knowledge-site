# Agent 工程实践简报 · 2026-12-15

> 给冻鱼。窗口约 2026-12-14 09:20 → 2026-12-15 09:25（Asia/Kuala_Lumpur）。列表里大半还在聊 GPT-6.3 Astra、Skydive、Gemini Agent 和 DeepSeek 新模型，按规矩不写模型新闻。今天的主线是 **「写在纸上的规则管不住 agent，要靠能跑的检查」**：Claude Code 新出的 `/eval-builder` 拿你自己仓库里修过的 bug 给代码审查打分；Randal Olson 的 42 题实测发现 Superpowers 让最强模型解题率反而掉了约 11 个百分点、成本接近三倍，Ajay Chavda 的日志显示 Opus / Sonnet 七周里违反 skill 里写明的规则 3787 次（HN 296 分）；Grok Build 的长文《围绕超级智能重做开发流程》给出「约束倒金字塔」：同一个错反复纠正，就该往代码、类型、CI 里推，而不是再加一条文字规则。另外读完了 Patrick Debois（Tessl）在 AI Engineer Code Summit 的演讲字幕：很多人一起用 agent 往同一个 main 合代码时，两个各自测试都通过的 PR 合在一起会出错。这就是今日概念「语义冲突」。顺带一条小更新：Claude Code 本地会话的自动压缩（auto-compact）改成在后台提前生成摘要，等待时间少了很多，可在 `/config` 关闭（[ClaudeDevs](https://x.com/ClaudeDevs/status/2132513194094846332)）。

## 今日概念：Semantic Conflict（语义冲突）：两份改动在文本上能干净合并、各自测试也都通过，合在一起程序却不对了

**大白话**：git 的「合并冲突」只管**文本**：两个人改了同一行，git 会停下来让你选。**语义冲突**是更阴险的一种：两个人改的地方根本不挨着，git 自动合并得很顺利，各自的测试也都是绿的，但合在一起，程序的**意思**变了。Martin Fowler 2011 年的例子：我把 `calculateBill` 里「顺便给会计系统发记账」的副作用拆出去，变成单独的 `notifyAccounting`，并给所有现有调用方补上了这一调用；同事在他的分支里新加了几处 `calculateBill` 调用，他不知道副作用已经没了，合并后这些新调用就悄悄漏了记账。今天 Patrick Debois 讲的 agent 版本：一个 agent 把 `total` 函数从「美元」改成「美分」，测试全过、合进去了；另一个 agent 同时在做发票页，用的还是旧理解，它的测试也全过。结果发票上显示的金额是美分数字。

**解决什么问题**：一个人一台电脑时，你自己就是「决定者」，脑子里知道两处改动的关系。多个 agent、多个人同时往一个 main 合代码，PR 数量翻倍，每个 PR 只验证「自己对不对」，没人验证「合起来对不对」。Fowler 给的两招现在仍然是基础：**自测代码**（调用方用测试写清它对被调用代码的期待，被改了测试就会红）和**更频繁地合并**（几小时内发现别人的改动，而不是几天后）。Debois 补充了 agent 时代的做法：合并前检查「意图是否仍然成立」，以及**推测式合并队列**（speculative merge queue：提前把排队中的几个 PR 组合起来一起跑测试，而不是每个 PR 单独跑）。

**和你已会的东西的关系**：10-30 讲的**主干开发**就是「更频繁合并」这一招；12-03 讲的**契约式设计**（先锁定共享接口）是从源头减少语义冲突；12-02 的**栅栏令牌**处理的是「过期的工人交回旧结果」，语义冲突处理的是「两份都新、但互相不知道」。11-01、12-03 简报里提到过的**合并队列**只保证每个 PR 基于最新 main 测过，推测式队列再往前一步测组合。

- 入门原文：[Semantic Conflict](https://martinfowler.com/bliki/SemanticConflict.html)，作者 Martin Fowler（2011-08-04）
- 延伸：[Multiplayer Software Factories](https://www.youtube.com/watch?v=jff02Et8VvA)（10:14「测试改动的组合意图」、11:41「合并列车和推测式队列」），讲者 Patrick Debois（Tessl），AI Engineer Code Summit

```
请帮我检查这个仓库里「语义冲突」（semantic conflict，Martin Fowler 的定义：两份改动在文本上能干净合并、各自测试也通过，合在一起程序行为却变了）的风险，并补上最小的防护。只读分析 + 新增测试，不改业务逻辑。
步骤：
1. 先读仓库，确认主分支名、实际的测试命令和 CI 配置（读 package.json / Makefile / CI 配置等，不要猜），以及合并方式（直接推主干、PR、合并队列）。
2. 找出最近 30 天主分支上「改了共享函数 / 类型 / 常量的语义，但签名没变」的提交（例如单位、默认值、返回值含义、副作用被移走），每条给出提交哈希、文件路径和一句话说明。可以用 git log -p 结合 grep 搜索单位、默认值、副作用相关的改动。
3. 对每个这样的共享点，列出所有调用方，检查调用方是否有测试写明了它依赖的语义（例如「金额单位是分」）。没有的，补一条调用方视角的测试，把这个假设写成断言。
4. 挑一个真实的共享点做演示：在一个临时分支上模拟一次语义改动（例如换单位），跑全部测试，看补的测试能不能变红；演示完删掉临时分支。
5. 给出一条合并流程建议：基于现状，最小的一步是什么（例如合并前用最新 main 重跑测试、开启合并队列、给共享模块指定 CODEOWNERS）。
验收：贴出第 2 步的清单、新增测试的文件路径和代码、第 4 步红 / 绿两次运行的命令和输出、第 5 步的建议及理由。
最后用 markdown 链接写出参考原文和作者：[Semantic Conflict](https://martinfowler.com/bliki/SemanticConflict.html)，Martin Fowler；[Multiplayer Software Factories](https://www.youtube.com/watch?v=jff02Et8VvA)，Patrick Debois。
```

## 1. Claude Code `/eval-builder`：把你仓库里「引入过 bug、后来被修掉」的 PR 变成代码审查的考题，用召回率和噪声给 `/code-review` 和 `REVIEW.md` 规则打分

一句话要点：ClaudeDevs 12-15 08:34（Asia/Kuala_Lumpur）发布 `/eval-builder`（公开测试版，抓取时约 1085 赞 / 828 收藏）。文档写得很具体，核心做法不依赖 Claude Code 本身，任何 AI 审查器都能照搬：

- **找考题**：从 git 历史（或你的事故记录）里找「引入了 bug、后来被修掉」的 PR，再配上类似的**健康 PR**（没有已知 bug）。存进 `.claude/code-review/eval/`，提交后全队共用。
- **两个分数**：**召回率**（已知 bug 抓到了几个；某个 bug 在同一 PR 的多次审查里超过一半被标为「重要」才算抓到），**噪声**（审查健康 PR 时平均发几条评论、其中几条标成重要）。默认每个 PR 审 3 次。
- **调规则前先测抖动**：至少攒 20 个有 bug 的 PR；关掉自动更新、固定模型和题集；改 `REVIEW.md` 之前**先把同一套评测跑两遍**，看看什么都不改时分数会差多少；改完再跑，工具会告诉你变化是否「超过偶然」。约三分之一题目留作**只看总分的留出集**，检查规则对没见过的 bug 是否也有效。
- **噪声下降要追问**：如果改规则后噪声变少，问一下消失的评论是哪些，因为有些可能是真 bug。
- 限制：需要 Claude 订阅（不支持 API key）、v2.1.346 以上、开着遥测；也能测 Claude Approvals 的自定义分类器（`/eval-builder classifier <名字>`）。

这和 11-01 的留出集、11-29 的误差线、12-10 的精确率 / 召回率是同一套思路，第一次有了官方开箱工具。

```
请为这个仓库搭一个「代码审查评测」：用我们自己修过的历史 bug 检验 AI 代码审查（任何审查器都可以，例如 Claude Code /code-review、Codex review 或仓库已有的审查 prompt）能抓住多少，并用它来判断审查规则文件（REVIEW.md 或仓库已有的同类文件）的改动是否真的有用。如果你本身是 Claude Code 且满足条件（Claude 订阅、v2.1.346+），先告诉我可以直接用内置 /eval-builder，并等我决定。
步骤：
1. 先读仓库，确认主分支名、审查规则文件的位置、实际的测试命令；确认 git 历史是完整克隆（git rev-parse --is-shallow-repository）。
2. 找考题：从 git log 里找修 bug 的提交（关键词 fix / revert / hotfix，或问我事故记录在哪），追溯出引入该 bug 的提交或 PR，每条写清：引入提交、修复提交、bug 一句话描述、出问题的文件和行。再挑同等数量、改动规模相近、没有已知 bug 的健康提交。先给我 3 + 3 条让我核对，我确认后扩到至少 20 条有 bug 的和 20 条健康的。存到 evals/code-review/cases.jsonl（目录不存在就新建）。
3. 写一个评测脚本：对每条考题，把仓库检出到该提交合并时的状态，对那次改动跑审查 3 次；判定「抓到」= 超过一半的审查明确指出了这个 bug 且标为重要。输出两个分数：召回率（抓到的 bug / 全部已知 bug）和噪声（每次审查健康改动的平均评论数，以及其中被标为重要的条数）。
4. 先不改任何规则，把评测完整跑两遍，报告两次分数的差距，作为「抖动基线」。
5. 随机留出约三分之一的考题，只看它们的总分，不看单条结果。
6. 针对漏掉的 bug，起草最多 2 条审查规则，加进规则文件后重跑；只有当分数提升超过第 4 步的抖动、且留出集也没变差时，才建议保留。如果噪声下降，列出消失的评论，标出其中可能是真 bug 的。
验收：考题文件路径和条数；评测脚本路径和运行命令；两次基线运行的分数；加规则前后的分数对比表（含留出集）；保留 / 放弃每条规则的结论和理由。整个过程的 token 或费用估算先告诉我，超过 10 美元先停下来问我。
最后用 markdown 链接写出参考原文和作者：[Test and tune code review with /eval-builder](https://code.claude.com/docs/en/eval-builder)，Anthropic（Claude Code Docs）；[发布帖](https://x.com/ClaudeDevs/status/2132635379463537078)，ClaudeDevs。
```

- 原文：[Test and tune code review with /eval-builder](https://code.claude.com/docs/en/eval-builder)，作者 Anthropic（Claude Code Docs）
- 发布帖：[We're making it easier to build your own code review evals](https://x.com/ClaudeDevs/status/2132635379463537078)（2026-12-15 08:34，Asia/Kuala_Lumpur），作者 ClaudeDevs

## 2. 换了强模型，先测你的 skills：Superpowers 让 Sol 解题率从 65.5% 掉到 54.8%、成本接近三倍；七周日志里，模型违反 skill 里写明的规则 3787 次

一句话要点：OpenAI 的应用 AI 工程师 Randal Olson（做 evals）12-12 发文：他把 Superpowers（obra/superpowers，我们 11-17 补课介绍过）当最爱插件用了很久，这次在 Codex 里用 42 个真实 issue（30 个 Longtail-SWE 难题 + 12 个 SWE-bench-Live）测了 Sol / Terra / Luna 三个模型、装和不装各跑一遍，补丁要通过全部检查才算解决。结果：**最强的 Sol 从 65.5% 掉到 54.8%，中位成本从 0.75 美元涨到 2.19 美元**；Terra 56.0% → 53.6%；只有最弱的 Luna 从 27.4% 涨到 34.5%；三个模型的中位耗时和成本都上升。他的猜测：插件在告诉强模型「**怎么做**」它本来自己能决定的事；指令写「**要做成什么、什么算好**」，会比写「怎么做」更耐用。结论是：**每次换模型，都要重新测你依赖的指令和 skills**。测试和重跑脚本都开源了。

Ajay Chavda 12-13 跟进（HN 296 分 / 226 评论）：他自己的一套类似 Superpowers 的 skills + shell 脚本，从 10-26 到 12-13 记录了被拦下的工具调用，共 **3787 次**，每一次都是模型违反了 skill 里写明的规则，例如只读的审查者试图改代码、编排者自己推了本该交给关卡的分支。真正靠得住的是脚本：**发布关卡只看退出码**（测试全绿、有审查文件、没有未关闭的 P0/P1、截图和约定的设计稿一致），它在无人签字的情况下批准了 869 次发布。HN 高赞评论一句话总结：「AGENTS.md、skills、prompt 里的东西都只是建议。规则要是真的不能破，就得用沙箱权限和循环里的确定性关卡来强制。」

注意边界：Olson 的测试只有 42 题、只测了 Codex + OpenAI 模型，没有测 Claude；Chavda 的 3787 次是自报日志。所以结论应该是**在你自己的任务上测**，而不是直接卸载。这和 12-04 的消融实验、12-09 的松绑是一回事。

```
请帮我测一下这个仓库里的 agent 指令和 skills 在当前模型上到底有没有用，并把其中「必须遵守」的规则改成能自动检查的关卡。分两部分，先做 A，做完给我看结果再做 B。
A. 消融对比（只读 + 新增评测文件，不改指令本身）：
1. 列出仓库里所有 agent 指令来源（AGENTS.md、CLAUDE.md、.cursor/rules、.claude/skills、插件配置等，以实际存在的为准），每条给路径和行数，并标出它是「要做成什么」（目标 / 验收标准）还是「必须按某种步骤做」（流程 / 方法）。
2. 从 git 历史里挑 6–10 个已完成、有明确验收方式的小任务（有对应测试或可复现的检查），写成任务清单，存到 evals/instructions/tasks.md。
3. 设计两组对比：全部指令开启 vs 只保留「目标 / 验收」类指令（流程类关掉）。每个任务每组至少跑 2 次，在全新的会话和干净的检出里跑，记录：是否通过验收、耗时、token 或费用、工具调用次数。如果你没法自己开新会话跑，就写出可以让我照着跑的脚本和记录表。
4. 汇总成表格，标明两组差距是否大于同组两次运行之间的抖动。
B. 规则变关卡：
5. 从指令里找出「必须遵守、违反了会出事」的规则（例如某角色只读、不许直接推主分支、合并前必须有测试和审查记录），每条判断能否用确定性方式强制：git hook、CI 检查、权限 / 沙箱设置、脚本退出码。
6. 为最重要的 1–3 条实现检查（以仓库已有的 hook / CI 机制为准，不新增依赖除非先问我），并用一次故意违规的操作证明它会被拦下、一次正常操作证明能通过。
验收：A 的指令清单、任务清单、对比表和结论（建议删掉 / 改写 / 保留哪些指令及理由）；B 的检查文件 diff、违规被拦和正常通过两次运行的命令与输出。
最后用 markdown 链接写出参考原文和作者：[The Superpowers plugin is probably making your AI coding agent worse](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/)，Randal S. Olson；[Opus & Sonnet keep breaking written rules in skills](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)，Ajay Chavda。
```

- 原文：[The Superpowers plugin is probably making your AI coding agent worse](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/)（2026-12-12），作者 Randal S. Olson；测试仓库 [rhiever/superpowers-benchmark](https://github.com/rhiever/superpowers-benchmark)
- 跟进：[Opus & Sonnet keep breaking written rules in skills](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)（2026-12-13），作者 Ajay Chavda；[HN 讨论](https://news.ycombinator.com/item?id=50872677)（296 分 / 226 评论）

## 3. Grok Build《围绕超级智能重做开发流程》：代码库就是 agent 的记忆；同一个错纠正第二次时，先找到 agent 照抄的那个旧例子

一句话要点：Grok Build 12-14 发布的长文（meng shao 12-15 做了中文整理）。和第 2 条是同一个结论的正面版本：

- **代码库是 agent 的记忆**：agent 会照着它读到的写法往下写。文中例子：2021 年留下的一处 `eslint-disable-next-line @typescript-eslint/no-explicit-any`（Rust 里是 `#[allow(clippy::unwrap_used)]`），被 agent 原样抄进了新文件，例外像病毒一样扩散。
- **找出 agent 抄的是什么**：挑一个最近被你纠正过的 agent 改动，看它读过哪些文件，找到误导它的那个例子，**先修例子，再考虑加指令**。要消灭某种写法时，先写 lint 规则，把违规清单交给 agent 清理，清完再在 CI 里强制执行；不要用抑制注释把旧代码留着，agent 会连注释一起抄。
- **给 agent 手和眼睛**：为常改的功能做**一条**验证路径，比如一个能驱动应用、采集证据的小 CLI，比几页「点哪里」的说明更有用。**动手修之前先说好要交什么证据**（录屏、性能 trace）。
- **约束倒金字塔**（约束力从强到弱）：代码库（API 设计、架构）> 静态分析（lint、类型、编译器、测试、CI）> 验证（形式化、运行时）> 文字（规则、skills、AGENTS.md，只是建议）> 只存在于某人审查评论里的纠正。越依赖下层，同一个纠正就要重复越多次。规则多到互相矛盾时就「清零」，用消融判断哪条真有用。
- 同一天 Mihail Eric 转述 poteto 对软件工厂的建议（195 收藏）：「让正确的做法成为最省事的做法」——让非法状态无法表示的类型、边界清晰的深模块、全仓库改动用 codemod。

```
请帮我找出这个仓库里 agent 最容易照抄的「坏例子」，按「约束倒金字塔」把最常见的一个问题从文字规则推到代码或 CI 里。先做第 1–3 步并把结果给我看，等我确认要处理哪一个再做第 4–6 步。
1. 先读仓库，确认语言、lint / 类型检查 / 测试的实际命令和 CI 配置（不要猜）。
2. 统计所有抑制注释和绕过写法：例如 eslint-disable、@ts-ignore、@ts-expect-error、# noqa、# type: ignore、#[allow(...)]、nolint，以及仓库语言对应的同类写法。按规则名分组，给出每组的数量、最早和最近出现的提交（git log -S 或 git blame），并标出最近 60 天新增的那些是否由 agent 提交（看提交作者 / Co-authored-by / 提交信息，判断不了就写「未知」）。
3. 读 AGENTS.md / CLAUDE.md / 规则文件，列出其中描述「不要这样写」的条目，对每条判断它能不能改成：API / 类型层面的限制、lint 规则、测试或 CI 检查、或者只能保留为文字。
4. 选定一个问题后：先修掉 agent 最可能抄的那个原始例子（给出文件路径和理由），再写或开启对应的 lint 规则，列出全部违规点，分批清理，每批跑一次测试。
5. 清理完后把这条规则在 CI 里设为报错，并删掉对应的文字规则或改成一句指向检查的说明。
6. 用一次故意写出坏写法的改动证明 CI / lint 会报错。
验收：第 2 步的统计表；第 3 步的分类表；第 4–6 步的 diff、清理前后违规数量、lint / 测试 / CI 运行命令和输出。
最后用 markdown 链接写出参考原文和作者：[Reinventing the SDLC around superintelligence](https://grok.com/news/reinvent-the-sdlc-around-superintelligence)，Grok Build。
```

- 原文：[Reinventing the SDLC around superintelligence](https://grok.com/news/reinvent-the-sdlc-around-superintelligence)（2026-12-14），作者 Grok Build 团队
- 中文整理：[Grok Build 讲围绕超级智能重构软件开发生命周期](https://x.com/shao__meng/status/2132645588974055640)，作者 meng shao；相关：[poteto 的软件工厂建议](https://x.com/mihail_eric/status/2132534991389409446)，Mihail Eric 转述

## 4. 演讲 · Patrick Debois《Multiplayer Software Factories》：一队人各自开 agent 往同一个 main 合代码时，要管的不只是代码冲突，还有「意图冲突」

一句话要点：DevOps 一词的提出者 Patrick Debois（现在 Tessl）在 AI Engineer Code Summit 的演讲（32 分钟，12-15 04:00 Asia/Kuala_Lumpur 上传，字幕全文已读）。他说多数人讲的「软件工厂」是单人版（自己电脑上一堆 agent），他讲的是「多人版」：销售、产品、工程都往同一个看板提需求，所有 agent 都在往同一个 main 推。要点：

- **新问题**：PR 数量翻倍、合并冲突变多；「agent 地盘之争」（你提的需求和我提的冲突，两边 agent 都在努力调和）；CI 变成新瓶颈，又慢又贵（很多人低估了：开工厂不只是付 agent 的钱，还要付更多测试的钱）；新出现一类「agent 事故」工单；工厂本身也要维护，「我们内部一下子有 5 张关于工厂本身的工单，谁负责？」
- **拆分所有权**：按目录 / 领域（billing、auth）、按文件、甚至按函数分给不同 agent；agent 认领任务时先声明「我要动哪些文件」。
- **不只隔离代码，还要冻结世界**：测试数据、上下文、API 版本也要给 agent 一份固定快照，否则它跑到一半，看到的东西被别人改了。
- **测「组合意图」**：美元改美分的例子（见今日概念）。合并前不只看「这个 PR 代码对不对、测试过没过」，还要看「合进来后原来的意图还成立吗」；以及**推测式合并队列**：提前测试排队 PR 的组合，减少昂贵的反复 rebase。
- **问选项，不问开放问题**：agent 需要人时给 A / B / C 选项；需要深度介入时直接给人打开一个配好环境的 IDE。
- **决策账本**：每个决定记在一个可搜索的地方（谁、为什么），比散在工单里好。
- **按风险分层，而不是一律「暗灯工厂」**：先问「最坏会怎样」——博客挂了和银行挂了不是一回事；改 docs 目录和改 authentication 目录，从路径和 CODEOWNERS 就能分出风险；低风险自动上线，中风险金丝雀 + 可回滚，高风险仍要人。
- **工厂工程师**：维护工厂本身（上下文冲突、agent 版本更新）会变成一个像平台团队的新岗位。他把收集到的做法整理在 [concurrent.cd](https://concurrent.cd/)。

```
我们团队有多人同时用 coding agent 往同一个仓库提 PR。请帮我做一次「多人 agent 并发」体检并给出最小改进方案。只读分析 + 产出文档，不改 CI 和业务代码；需要改配置的地方写成建议 diff 给我。
步骤：
1. 先读仓库和 CI 配置，确认主分支、合并方式（直接推、PR、合并队列）、CODEOWNERS、CI 平均时长（如果能从 CI 配置或最近运行记录里看到）。
2. 统计最近 30 天：合并的 PR 数、被 rebase / 重跑 CI 的次数（能拿到就算）、因冲突被关闭或重做的 PR。拿不到的数据写明「拿不到」和原因，不要估。
3. 所有权：按顶层目录列出最近 30 天的改动热度，以及哪些目录同时被 3 个以上不同分支改过（潜在冲突区）。对每个冲突区建议一种拆分方式（按目录 / 文件 / 接口先行），并说明理由。
4. 组合意图：找出被多个并行分支同时依赖的共享模块（公共函数、类型、配置、数据库 schema），建议合并前额外跑哪些「组合」测试。
5. 风险分层：按目录把改动分成低 / 中 / 高风险三档（例如文档、测试为低，鉴权、支付、数据迁移为高），给出每档建议的合并方式（自动合并 / 合并后金丝雀 + 回滚 / 人工审查），写成一张表。
6. 人机交接：检查 agent 说明文件里有没有「需要人时给出选项而不是开放问题」「决定写到哪里」的约定；没有就起草不超过 10 行的补充。
验收：一份 docs/agent-concurrency-review.md，包含以上 6 部分的数据、表格和建议，每条建议标注优先级和预计改动量。
最后用 markdown 链接写出参考原文和作者：[Multiplayer Software Factories](https://www.youtube.com/watch?v=jff02Et8VvA)，Patrick Debois（Tessl），AI Engineer Code Summit。
```

- 原视频：[Multiplayer Software Factories — Patrick Debois, Tessl](https://www.youtube.com/watch?v=jff02Et8VvA)（AI Engineer Code Summit，32:19），讲者 Patrick Debois
- 预告帖：[One agent changes dollars to cents…](https://x.com/aiDotEngineer/status/2132566303822975473)，作者 AI.Engineer；讲者整理站：[concurrent.cd](https://concurrent.cd/)

## 5. Erwin：多数「多 agent」只是更贵的单 agent，开工前先过三个条件

一句话要点：列表里的 Erwin（@ErwinWu000，写过两篇从零做多 agent 编排器的长文，12-02、12-03 简报介绍过）12-14 23:20（Asia/Kuala_Lumpur）发长文《Why Your Multi-Agent System Loses to a Single Agent?》（抓取时约 151 收藏）。他自己的结论：市面上约 80% 的多 agent 框架只是在同一个模型上套几个角色（规划者、写代码的、审查者）互相传话。这会丢掉 KV 缓存复用（同一个模型多轮对话本来能复用前缀缓存），每次交接都是一次有损压缩；他引用的研究说，把思考 token 预算拉平后，单 agent 持平或胜过多 agent。**动手做多 agent 前，至少满足一条**：① 不同阶段确实需要**不同的基础模型**；② 需要隔离**权限、工具或上下文**（例如只读的审查者和能写的执行者）；③ 真的要**并行**推进多条互不阻塞的路径。三条都不满足，就去打磨单 agent。真要做，记住一条底线：**调度器在规划阶段能拆清楚的职责，不要留给模型运行时临场发挥**；agent 之间别自由聊天，用带版本的状态更新、强类型 schema、事件日志通信。这和 12-01 讲的蜂群「买速度不省钱」、Thariq 昨天说的「拆单个任务没用，分出独立工作线才有用」是一致的。

```
请评估这个仓库里的多 agent / subagent 用法是否值得，给出保留、合并或拆分的建议。只读分析，不改配置。
步骤：
1. 找出仓库里所有多 agent 相关配置和说明（例如 .claude/agents、subagent 定义、编排脚本、AGENTS.md 里的角色分工、CI 里的 agent 任务；以实际存在的为准），列出每个角色：名称、用的模型、能用的工具和权限、输入从哪来、输出交给谁。
2. 对每个角色或每次拆分，逐条检查三个条件是否满足：A）这一步确实需要和其他步骤不同的基础模型；B）它需要隔离的权限、工具或上下文（例如只读审查 vs 可写执行）；C）它和其他步骤可以真正并行、互不阻塞。每条给出证据（配置文件路径和行号）。
3. 三条都不满足的拆分，标为「建议合并回单 agent」，说明合并后怎么用一份提示词或一个 skill 替代。
4. 检查 agent 之间怎么传信息：是自由文本对话，还是结构化的状态文件 / schema / 事件日志。对自由文本交接的地方，起草一个最小的结构化格式（字段、类型、版本号），并说明哪些职责应该在规划阶段由调度器拆好，而不是留给模型临场决定。
5. 如果仓库里有运行日志或成本记录，统计每个角色的 token / 耗时占比；没有就写「没有数据」，并建议最小的记录方式。
验收：角色清单表、三条件判定表（含证据路径）、合并 / 保留 / 拆分建议及理由、结构化交接格式草案。
最后用 markdown 链接写出参考原文和作者：[Why Your Multi-Agent System Loses to a Single Agent?](https://x.com/ErwinWu000/status/2132495996567572641)，Erwin（@ErwinWu000）。
```

- 原文：[Why Your Multi-Agent System Loses to a Single Agent?](https://x.com/ErwinWu000/status/2132495996567572641)（2026-12-14 23:20，Asia/Kuala_Lumpur），作者 Erwin（@ErwinWu000）

## 发现扫描记录

- **X 列表**：拉取 3 页约 280 条（12-14 09:15 → 12-15 09:22）。入选：ClaudeDevs `/eval-builder`、meng shao 转 Grok Build 长文、Mihail Eric 转 poteto、Erwin 长文、AI.Engineer 的 Patrick Debois 演讲预告。看过未收：ClaudeDevs 重推 chaos loop 博客（11-21 已介绍）；Thorsten Ball 端到端验证提示词的新版本（12-14 已介绍）；Hamel 转 Lotte Verheyden「按用户隐式信号抽样做错误分析」视频（X 原生视频，拿不到字幕，不写细节）；dotey「不用 ADE」帖；thdxr「我们不用网上大多数 prompt 建议」；poteto 直播做游戏；ArtificialAnalysis ATLAS-Finance 评测（偏模型评测）。
- **X 搜索**（中英文）：高互动的有 @aChow_hz 转介绍 poteto 的 /reframe + /sharpen（11-24 已介绍）、Stanford CS193T《Thinking with AI》（面向大众的通识课，不在主题内）、OpenAI 开源仓库清单（营销向）。
- **GitHub**：近两天新建的 skills / AGENTS.md / harness 仓库最高只有约 50 星，没有达到收录线；高星仓库（ECC、ponytail、gstack、taste-skill、orca、hermes-agent、cc-switch 等）store 里都已出现过。
- **插件市场**：claude-plugins-official 仍是 316 个，和 12-14 快照一致（plugins-snapshot-2026-12-15.txt）；openai/plugins 12-14 新增 Daybreak 本地安全 skills（API-key 目录），属于安全厂商插件，不收。
- **HN**：入选「Opus and Sonnet keep breaking written rules in skills」（296 分）。看过未收：「Ask HN: Has anyone written a complex software system with Claude?」（45 分 / 84 评论，没有成型做法）、Gemini Agent、AI Hulud（12-14 已介绍）。
- **会议演讲**：AI Engineer 新上传 Patrick Debois（字幕全文已读，入选）、Cognition「Do it All with Devin」工作坊（产品演示，未收）；AI Native Dev 新上传「Code Review That Teaches Your Coding Agents」（Tessl 的 Amy Heineike、Simon Maple，43 分钟，字幕已拿到，但内容主要是 Tessl 产品演示，和第 1 条重合，未收）、「Better Context, Better Agents」（未读）；InfoQ「Prompt Engineering Is Dead」是短视频，未收。Armin Ronacher「暂停和恢复 agent 沙箱」演讲（JNexz3Tbiu8）11-29 已列为候选，今天被 AI.Engineer 重推，字幕仍未读。
- **博客**：ghuntley.com 新文章仍是 12-14 已介绍的 agony；Meta 工程博客「Exploring AI-Assisted Privacy Vulnerability Discovery」、AWS 开源 Tokenomics（InfoQ）留待下期评估。

## 来源变动

- **加入 X 列表「Agent 工程」：@lotte_verheyden（Lotte Verheyden，Langfuse）**。理由：做 evals 的一线工程师，持续产出和主题直接相关的内容。已有 2 个不同的高信号来源提到她：12-03 meng shao（列表内）中文整理她的《How to evaluate an agent skill》（约 675 收藏）；12-15 Hamel Husain（列表内）推荐她讲错误分析抽样的视频（44 收藏）。12-04 我们定的「再出 1 篇高质量内容就加」条件已满足。证据：[Hamel 推荐帖](https://x.com/HamelHusain/status/2132555575276028092)、[Lotte 原帖](https://x.com/lotte_verheyden/status/2132553225635336285)、[How to evaluate an agent skill](https://langfuse.com/blog/2026-12-01-how-to-evaluate-an-agent-skill)。已用 add_lists_member 加入，返回 is_member: true。
- 新记入候选（继续观察）：Randal Olson（randalolson.com，OpenAI 应用 AI 工程师，写 evals）、Ajay Chavda（ajaychavda.com）、Patrick Debois / concurrent.cd。

## 本期去重用源链接（机器可读）

- https://martinfowler.com/bliki/SemanticConflict.html
- https://code.claude.com/docs/en/eval-builder
- https://x.com/ClaudeDevs/status/2132635379463537078
- https://x.com/ClaudeDevs/status/2132513194094846332
- https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/
- https://github.com/rhiever/superpowers-benchmark
- https://ajaychavda.com/blog/turn-off-superpowers-frontier-models
- https://news.ycombinator.com/item?id=50872677
- https://grok.com/news/reinvent-the-sdlc-around-superintelligence
- https://x.com/shao__meng/status/2132645588974055640
- https://x.com/mihail_eric/status/2132534991389409446
- https://www.youtube.com/watch?v=jff02Et8VvA
- https://x.com/aiDotEngineer/status/2132566303822975473
- https://concurrent.cd/
- https://x.com/ErwinWu000/status/2132495996567572641
- https://x.com/HamelHusain/status/2132555575276028092
- https://x.com/lotte_verheyden/status/2132553225635336285
- （看过未收）https://www.youtube.com/watch?v=ULZY5IooSOg 、https://www.youtube.com/watch?v=G5HSZdJKzCQ 、https://www.youtube.com/watch?v=1TP_zediSK0 、https://x.com/dotey/status/2132331712168210781 、https://x.com/thdxr/status/2132492769230729640 、https://x.com/aChow_hz/status/2132352887602786717 、https://x.com/Tao100086/status/2132444339955794310 、https://news.ycombinator.com/item?id=50876719 、https://lelouch.dev/blog/you-are-probably-not-dumb/
