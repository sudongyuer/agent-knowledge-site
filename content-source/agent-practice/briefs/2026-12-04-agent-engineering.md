# Agent 工程实践简报 · 2026-12-04

> 给冻鱼。窗口约 2026-12-03 09:00 → 2026-12-04 09:00（Asia/Kuala_Lumpur）。今天的主线是**「别靠感觉，拿掉试试」**：仓库里写给 agent 的说明、skill、记忆系统，都要用「有它 / 没它」对照跑一遍，证明它真有用才留下。
>
> 今日概念是「消融实验（Ablation）」：把系统里的一个部件拿掉，看效果掉多少，就知道这个部件到底值不值。今天第 1、2、3 条用的都是这个办法。
>
> 今天有五条：
> 1. poteto（lauren）：代码库里给 agent 看的大段说明文字是「负债」，能写成代码、类型、lint、测试的就改写掉，剩下的用盲测消融证明有用才留。她附了一条完整 prompt（约 8500 收藏）。
> 2. Anthropic 的 Dan Fein：让 Claude 从你反复给的修改意见里归纳「品味原则」，盲测通过后再写进 skill，每周跑一次，他叫它「Van Dyck 循环」（约 1370 收藏）。
> 3. Hatchery 的 Arjun Kumar：让 agent 直接用 SQL 和全文搜索查自己的原始事件日志，在几大记忆 benchmark 上追平或超过专门的记忆系统；模型越强，「做梦整理」带来的提升越小（约 7800 收藏）。Mario Zechner 的建议：给 agent 一个历史查询工具，用交接（handoff）代替压缩。
> 4. Qodo 的 Itamar Friedman 在 AI Engineer 的演讲（字幕已读）：判断「这个 PR 能不能合」，要把合并风险拆成影响范围、行为复杂度、潜在损失三项，再分成自动合并、人审、重审三条道。
> 5. Phil Schmid 的「先量基线再优化」prompt 模板，配上 Hamel Husain 转述 xeophon 审 benchmark 时最常见的错误：评分器没和模型隔开，模型能直接改评分器。
>
> 来源说明：第 1、2、3 条读了原帖或原文全文，第 1 条还读了评论区；第 4 条读了演讲字幕；第 5 条读了两条原帖。

## 今日概念：消融实验（Ablation）：拿掉一个部件，看效果掉多少，才知道它值不值

**是什么**：「消融」本来是医学词，指把一小块组织切掉。在 AI 里，消融实验（ablation study）就是：**把系统里的某个部件去掉，其他都不动，再跑同一套测试，看分数变化**。分数掉了很多，说明这个部件有用；分数不变甚至变好，说明它是累赘。

放到你每天的工作里：你的 AGENTS.md 有 10 段规则、仓库里装了 8 个 skill。哪段规则真的让 agent 干得更好？哪个 skill 根本没被打开过？光看是看不出来的。消融的做法是：

1. 准备几个真实任务和一个客观的打分办法（测试是否通过、构建产物是否正确）；
2. 跑几组对照，每组只差「被测的那段文字」，比如 A 组全量规则、B 组只留领域规则、C 组只留最少的根规则；
3. 每组跑好几遍（agent 每次表现不一样），比较分数；
4. 掉分的留下，不掉分的删掉。

**解决什么问题**：说明文字会越写越多，但多写一段，就多占一点上下文，还可能把 agent 带偏。poteto 今天说：「你可能会惊讶地发现，这些文字反而拉低了模型表现。」Uber 也做过同样的实验（11-28 讲过）：拿真实 prompt 分别跑「装了 skill」和「没装 skill」，由盲评裁判挑更好的那个，也会测「删掉 skill 的一部分」会怎样。消融就是把「我觉得有用」换成「数据证明有用」。

**两个要注意的细节**：

- **先定规则再跑**（预注册，pre-registration）：跑之前就写下「什么情况下删」，比如「全量组的中位数不比精简组高 2 分以上，就删掉多出来的文字」。不然跑完看到结果，很容易找理由留下自己喜欢的那段。
- **盲评**：评分的人或模型不能知道哪份结果来自哪一组。分支名、提交号、备注都要去掉。

**和你已会的东西的关系**：

- 11-01 讲的**爬坡迭代 / 留出集**：爬坡是「加东西看分数涨没涨」，消融是「减东西看分数掉没掉」，正好反过来。
- 11-22 讲的**成对比较**：消融的结果常常用成对比较来评，只问「有它和没它，哪份更好」。
- 11-29 讲的**误差线**：每组只跑一两遍时，分差可能只是随机抖动。差距小于抖动，就不能下结论。
- 11-30 讲的**上下文腐烂**：说明文字越多、越长，模型越容易看漏，这正是要消融的原因之一。

**最好的入门原文**：

- 维基百科「Ablation (artificial intelligence)」，一段话讲清定义：https://en.wikipedia.org/wiki/Ablation_(artificial_intelligence)
- 直接看实战版：poteto 今天发的 prompt（第 1 条），第 3 步就是一个完整的盲测消融流程：https://x.com/poteto/status/2128595523787431957

**上手 prompt**（通用，任何仓库可用）：

```text
目标：用一次小规模「消融实验」检验本仓库里给 coding agent 看的说明文字（AGENTS.md / CLAUDE.md / skills / rules）到底有没有用。先出方案，等我确认后再执行实验，执行期间不改主分支。

步骤：
1. 先读仓库，列出所有给 agent 看的说明文件（AGENTS.md、CLAUDE.md、.claude/、.cursor/rules、skills 目录、架构/规范 markdown 等），给出每个文件的路径和字节数。
2. 从最近合并的 PR 或 issue 里挑 2 个有代表性的真实小任务。为每个任务写客观的验收办法：优先用仓库已有的测试、类型检查、lint、构建命令（先读 package.json / Makefile / CI 配置确认真实命令，不要猜）。
3. 动手前先写下删减规则并给我看，例如：「如果全量说明组的中位分数不比精简组高出至少 X 分，就建议删掉多出来的文字」。规则定下后不能再改。
4. 设计两到三个对照组，每组只差被测的说明文字，其他（模型、任务、起始提交）完全相同：
   - A：现有全部说明；
   - B：只保留根目录的最小说明（例如删掉 skills 和额外文档）；
   - （可选）C：只保留和任务领域相关的说明。
   每组在独立的 git worktree 或干净副本里各跑至少 3 次，每次都是全新会话。
5. 记录每次运行：是否通过验收、用了多少轮/多少 token（拿得到的话）、实际打开过哪些说明文件（从会话记录里核对，不要猜）。
6. 评分时把分支名、提交号、备注都去掉，只看改动和测试结果。
7. 输出一张表：各组分数、波动范围、哪些说明文件从没被打开过、哪些文字帮了忙或拖了后腿；按第 3 步的规则给出「保留 / 删除 / 改写成测试或 lint」的建议。

验收标准：第 3 步的规则在实验前已写下；每组至少 3 次真实运行，每次都有命令输出或日志作为证据；结论里注明样本小、分差在波动范围内的项目只能算「待观察」，不能直接下结论；实验用的 worktree 用完后清理掉。
```

## 1. poteto：代码库里给 agent 看的大段说明是负债，能变成代码就别留成文字

**一句话要点**：先把每条说明分三类：复述代码的（删）、能机器检查的（改成 lint / 类型 / 测试后删）、真正需要判断力的（精简后留）；剩下的再用盲测消融证明它值得占上下文。

lauren（@poteto，列表内）12-04 04:52（Asia/Kuala_Lumpur）发帖说，她越来越觉得代码库里大部分「非结构化文字」都是负债：认真的话应该跑 eval，你会发现这些文字有时反而拉低模型表现；更好的办法是让代码本身就讲清楚，不需要文字（约 2570 收藏、3400 赞）。9 分钟后她在回复里贴了一条完整 prompt（约 8500 收藏、3800 赞），四步：

1. **盘点**：列出每个文档、规则、skill 文件和大小，把里面每条说法分成三类：复述了代码或类型的（删）；能机械执行的（改成 linter、编译检查、带类型的 API 或测试，然后删掉文字）；真正需要判断的（简洁的才留）。
2. **精简并强制执行**：能强制的规则先挪进 CI / lint / 测试，删掉死文字，根目录说明只保留自动检查抓不到的东西。
3. **盲测消融**（见今日概念）：挑 1–2 个有客观评分标准的真实任务；先定删减规则（例如「多出来的文字组中位数没高出至少 2 分就删」）；A 全量 / B 只留领域说明 / C 只留最少根说明，每组 3 次全新隔离运行，起始提交只差被测文字；检查会话记录，看哪些文件真的被打开过、哪些只是放在系统提示里；用另一个裁判模型加自动探测测试，只看去掉标识的改动和构建产物来打分。
4. **出成绩单**：哪些文档 / skill 从没被打开、哪些文字有害或有用，删掉没通过规则的部分；反复出现的失败模式改写成测试或 lint，**不要再补新的文字**。

评论区两条补充值得记：@RodMorehead 说「为什么这么写」的注释还是要留，否则 agent 会把罕见但正确的写法「修」坏；@milhouscc 说任务少、次数少时，消融结果只适合用来**标出待审的候选**，尤其是专门防「罕见但代价大」故障的规则，不要因为没测出差别就直接删。

同一天，CS146S 老师 Mihail Eric（列表内）转述了 Uber 的 skill 评测做法作为佐证：装 / 不装 skill 各跑一遍让盲评裁判挑，「模型变强后，多余的说明可能有害，所以也测删掉 skill 的一部分」。Uber 原文 11-28 讲过。

```text
目标：审计本仓库所有「写给 agent 看的非结构化文字」（AGENTS.md、CLAUDE.md、skills、编辑器规则、架构/规范 markdown），尽量把它们换成可执行的代码、类型、lint 和测试，并用证据说明剩下的文字为什么值得保留。分两阶段：第一阶段只读、出报告；我确认后再进入第二阶段改文件。

第一阶段（只读）：
1. 盘点：列出所有相关文件，给出路径和字节数。
2. 逐条分类：把每个文件里的每条说法归入三类之一，并给出理由：
   a. 复述代码或类型（代码里已经写明的事）→ 建议删除，附上对应代码位置作为证据；
   b. 可机械执行（例如「不要从 X 目录直接导入」「所有 API 必须带超时」）→ 写出准备改成哪种检查（lint 规则、类型约束、测试、CI 步骤），以及在哪个文件实现；
   c. 需要判断力（取舍、品味、业务背景）→ 候选保留，给出精简后的写法。
   注意：解释「为什么这样写」的注释和规则（尤其是防罕见但代价大的故障的）默认保留，单独列出来。
3. 先读 package.json / Makefile / CI 配置，确认仓库真实的 lint、类型检查和测试命令，写进报告。
4. 输出报告：三类各有多少条、预计能删掉多少字节、b 类每条的落地方案。

第二阶段（我确认后）：
5. 先实现 b 类检查，每加一条检查，故意写一个违反它的小改动，证明检查会报错，再撤回这个改动。
6. 检查全部生效后再删对应文字；删除 a 类文字；把 c 类改成精简版。
7. 跑全部 lint、类型检查和测试，贴出命令和结果。

验收标准：报告里每条分类都有证据（代码位置或命令输出）；每条新检查都演示过「违反时会报错」；所有检查和测试最后都是绿的；说明文字总字节数前后对比写清楚。不要删除我没确认的文件。
参考：poteto 的原帖和 prompt：https://x.com/poteto/status/2128593148456898836 、https://x.com/poteto/status/2128595523787431957
```

- 原文：[increasingly feel like most if not all of the unstructured text you have in your codebase is a liability](https://x.com/poteto/status/2128593148456898836)、[here's a prompt you can try](https://x.com/poteto/status/2128595523787431957)（lauren / @poteto，2026-12-04）
- 佐证：[Mihail Eric 转述 Uber skill 评测](https://x.com/mihail_eric/status/2128569756416659523)（Mihail Eric）；Uber 原文 [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)（Andrew Mager 等，11-28 已介绍）
- 评论：[@RodMorehead](https://x.com/RodMorehead/status/2128660092585115863)、[@milhouscc](https://x.com/milhouscc/status/2128654665562898498)

## 2. Dan Fein 的「Van Dyck 循环」：把你反复给的修改意见变成经过盲测的 skill

**一句话要点**：不用专门写 skill，正常给意见就好，只是把意见写「宽」一点；隔一段时间让 agent 回看全部历史，把跨任务重复出现的意见归纳成原则，盲测通过才写进 skill，每周跑一次。

Dan Fein（@dfeinition，在 Anthropic 负责 Claude 的发布内容）12-01 23:54（Asia/Kuala_Lumpur）发了 X Article《Claude is starting to match my taste》（约 1370 收藏），meng shao（列表内）12-03 做了中文整理。我读了原文：

- **比喻**：画家鲁本斯的画室里，助手画大部分，他最后补脸和手。最出色的助手 Van Dyck 画得太像他，专家至今分不清。Dan 想让 Claude 成为自己的 Van Dyck。
- **两个指标**：一件作品要改几轮才通过（rounds to approval），每轮改几处（nits per round）。
- **意见写宽一点**（他叫 neighbor fixing，顺手修邻居）：「这个单元格的内边距不对」改成「把所有单元格的内边距都修一下」；「这句太冲」改成「把全文偏冲的句子都写顺一些」，再补一句为什么。
- **一条 prompt 跑循环**：让 Claude 回看项目里的主对话、所有线程和全部反馈，跳过一次性意见，找出跨不同工作重复出现的意见；固定规则放进 memory，不做成原则；每条原则用一两句话写清楚，标明适用哪类工作，附上依据；**你批准后，拿旧需求分别生成「有这条原则」和「没这条原则」的稿子，在不知道哪份是哪份的情况下对照你批准过的范例打分**，通过了才写进 skill，在 memory 里留一行指针；设成每周一次的定时任务。
- **两个提醒**：原则要描述「想要的感觉」，不要写成死步骤，否则会像模板一样印出千篇一律的东西；两条意见冲突时，更新、更具体的那条优先。

他的场景是写文章、剪视频，用的是 Claude Projects。换到写代码，你给 agent 的 PR 评论、会话里的纠正，就是同一种「批注」。

```text
目标：从我过去给 coding agent 和 PR 的修改意见里，归纳出可复用的「工程品味原则」，盲测验证后写进本仓库的 skill。全程先出方案和草稿，等我批准每一条原则后才写文件。

步骤：
1. 收集我的历史意见：先确认你能访问哪些来源，并告诉我实际用了哪些（例如：本仓库 PR 的 review 评论（如能用 gh CLI，先确认已登录）、提交信息里的「review 后修改」、仓库里的会话记录或笔记）。不要访问我没授权的外部账号。
2. 归纳：跳过只出现一次的意见，找出在不同 PR / 不同类型任务里反复出现的意见，聚成若干组。
3. 每组写成一条原则：一两句话描述「我想要的效果」，不要写成死板步骤；标明适用的工作类型（例如 UI 组件、API、测试、文档）；附上 3 条以上原始意见作为依据（带链接或位置）。如果某条其实是硬规则（能用 lint/测试检查的），单独列出，建议改成自动检查，不做成原则。
4. 把原则清单给我看，等我逐条批准。
5. 对我批准的每条原则做盲测：从历史里挑 2–3 个我已经批准过的类似改动，回到它们的父提交，在独立的 worktree 里分别让一个全新会话「带原则」和「不带原则」各做一遍；去掉标识后，让另一个独立会话对照我最终合并的版本打分，并说明理由。
6. 只有「带原则」明显更接近我合并版本的原则，才写进对应的 skill 文件（先读仓库现有 skill 的位置和格式，沿用它）；每条原则附 1 个我批准过的范例作为对照样本。
7. 记录两个指标的基线：最近 10 个 PR 平均要几轮 review 才合并、每轮平均多少条意见，以后每周重跑本流程时对比。

验收标准：每条原则都有 3 条以上原始意见作为证据；盲测结果（两版改动 + 裁判理由）都贴出来；只有通过盲测的原则进 skill；临时 worktree 用完清理；不改任何业务代码。
参考：Dan Fein《Claude is starting to match my taste》https://x.com/dfeinition/status/2127793511445533031
```

- 原文：[Claude is starting to match my taste](https://x.com/dfeinition/status/2127793511445533031)（Dan Fein / @dfeinition，Anthropic，2026-12-01）
- 中文整理：[用一条提示词把反复出现的修改意见写成可验证的 Skill](https://x.com/shao__meng/status/2128393948716757441)（meng shao）
- 相关：12-03 第 3 条（Langfuse 讲测 skill 要分「有没有被选中」和「用了有没有变好」）；今日概念「消融」。

## 3. agent 记忆的「苦涩教训」：让 agent 自己查原始日志，比精心设计的记忆系统更好

**一句话要点**：记忆系统先压缩再存，会丢掉以后才知道重要的信息；只存不可改的原始事件日志，让 agent 用 SQL 和全文搜索自己去查，在几大记忆 benchmark 上追平或超过专门系统，而且模型越强效果越好。

Arjun Kumar（@arjunkmrm，Hatchery）12-02 23:32（Asia/Kuala_Lumpur）发了《The bitter lesson for agent memory》（帖子约 7800 收藏、4800 赞）。「苦涩的教训」（The Bitter Lesson）是 Richard Sutton 的名言：通用的搜索和学习方法，最终总会胜过人精心设计的领域知识。Mario Zechner（@badlogicgames，列表内）12-04 02:30 转发推荐：「给你的 agent 一个好用的历史查询工具，再加一个交接（handoff）工具代替压缩（compaction），就够了。」我读了原文：

- **做法**：不做任何提取和整理，只把会话事件原样存进 SQLite。给 agent 几个工具：全文搜索（SQLite FTS5，返回排好序的片段和位置）、按范围原文读取、直接跑 SQL 查询。
- **结果**（作者自测）：在 LongMemEval V1 上 S 集 94.6%、M 集 92.2%；DolphinBench 上 85.7%，成本 4.73 美元，对比 Mem0 70.7%、96.21 美元。换更强的模型，分数在每个 benchmark 上都涨，历史越长涨得越多（BEAM-10M 上从 53.2% 涨到 67.0%），因为强模型更会写 SQL 查询。
- **「做梦」没带来明显提升**：他们照 Anthropic 的做法加了「做梦整理」（每次任务后让另一个 agent 把日志整理成笔记和 wiki），在强模型上几乎没有额外收益。
- **建议的设计**：以不可改的事件日志为唯一真相，上面做三层派生视图：L0 热缓存（常用结论直接放上下文）、L1 索引（指向日志的高信息量线索）、L2 原始日志（无损、容量不限）。

同一天 HN 上还有一篇相关的（约 280 分）：UT Austin 的 Ron Yifeng Wang 和 Aditya Akella 写了《Agent Harnesses Need Their eBPF》。他们观察到，harness 会在多步调查做到一半时压缩对话，把「做过哪些实验」也压掉了，甚至每隔几轮就压缩一次（他们叫「压缩抖动」）。他们的研究原型 ext 让 agent 自己写「什么时候压缩」的策略，由验证器检查策略合规后才加载；论文称在一个 20 万 token 的审计任务上，原版 Sonnet 4.6 两次都中途中止（0/204），ext 拿到 199/204 和 204/204。代码还没开源，先当作「压缩会丢关键信息」的又一个证据。

```text
目标：给本仓库的 agent 工作流加一套「可搜索的工作日志 + 交接文档」，用它代替依赖自动压缩来延续长任务。先出方案，等我确认后再实现。

步骤：
1. 先调查现状：我在这个仓库用的 coding agent 把会话记录存在哪里、什么格式？（去本机实际目录里查看，并在官方文档里核对，附路径和一小段样例作为证据；没找到就如实说明，不要猜。）
2. 设计一个最小的工作日志：每个任务一个只追加的日志（例如 JSONL 或 SQLite），记录关键事件：做了什么决定、跑了什么命令和结果、试过哪些办法失败了。写清楚 agent 在什么时机写入。
3. 写一个小脚本（语言跟随仓库现有技术栈），把日志导入 SQLite 并建全文索引（FTS5），提供两个命令：按关键词搜索（返回片段和位置）、按范围读取原文。
4. 写一个交接文档模板 HANDOFF.md：当前目标、已完成、已确认的事实（附日志位置）、试过但失败的办法、下一步、未决问题。在 AGENTS.md（或仓库现有的 agent 说明文件）里只加几行：上下文快满或换会话时，先写交接文档再开新会话；新会话先读交接文档，需要细节时用搜索命令查日志。
5. 演示：用一个真实的小任务跑一遍。中途主动换一个新会话，只靠交接文档和日志搜索继续完成任务。

验收标准：贴出脚本、建库和搜索命令的真实运行输出；演示中新会话至少用搜索命令找回一条之前的决定或失败记录；HANDOFF.md 模板不超过 30 行；AGENTS.md 新增内容不超过 10 行；不把任何凭据或 .env 内容写进日志（加一个过滤并演示它生效）。
参考：Arjun Kumar《The bitter lesson for agent memory》https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
```

- 原文：[The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)（Arjun Kumar，Hatchery，2026-12-02）；[作者帖](https://x.com/arjunkmrm/status/2128150195246661867)
- 推荐：[give your agents a nice history tool, and a handoff tool instead of compaction](https://x.com/badlogicgames/status/2128557504137146501)（Mario Zechner）
- 相关：[Agent Harnesses Need Their eBPF](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/)（Ron Yifeng Wang、Aditya Akella，UT Austin；[HN](https://news.ycombinator.com/item?id=50740535)）；11-08 讲过的「agent 记忆 / 做梦整理」；11-30 讲过的「上下文腐烂」。

## 4. 「这个 PR 能不能合？」把合并风险拆成三项，再分三条道

**一句话要点**：AI 审查只告诉你「哪里有问题」，要自动合并还得知道「合了会出什么事」。把风险拆成影响范围、行为复杂度、潜在损失三项分别打分，低风险自动合并，中风险人审，高风险连方案一起审；打分要由独立会话来做，不能让写代码的 agent 给自己打分。

Qodo 的 Itamar Friedman 在 AI Engineer Code Summit 的演讲《Should This Merge?》12-04 09:00（Asia/Kuala_Lumpur）上传到 AI Engineer 频道。我读了字幕：

- **为什么**：现在 PR 是一批批来的（他举例：四个仓库同时来九个），审查成了瓶颈。AI 审查工具给出的「问题清单」仍要人看，没解决瓶颈。
- **三个互不相关的维度**：
  1. **潜在损失**：出错了有多糟。改交易相关的共享库，比改文档严重得多；
  2. **影响范围（blast radius）**：会波及哪些功能和用户流程；
  3. **行为复杂度**：改动不大也可能很复杂，比如算法、并发、执行顺序的改动，人和 AI 都更容易看错。
  另外还要问「是单向门还是双向门」：数据库迁移这类改动上线后很难回退。
- **不要只给一个标签**：要像资深审查者那样写简短说明，比如「总体中风险，因为影响范围大、复杂度中、潜在损失中」，每项一句理由，附上能把风险从中降到低的修改建议，给 agent 照着改，然后**重新评估**。
- **三条道**：低风险自动通过（他说哪怕只占 30%，这条道的吞吐也很高）；中风险要人审 PR；高风险除了审 PR，还要审规格和计划。**「不知道」一律按高风险处理。**
- **不要让 agent 给自己打分**：同一会话里自评有偏差，agent 天生想让你满意，harness 本身也有偏向。
- 他也提醒，合并风险不是唯一信号，其他审查意见有没有处理、安全检查过没过，也要看。

（讲者来自做 AI 代码审查的 Qodo，演讲后半段在演示自家产品；下面的 prompt 不依赖任何产品。）

```text
目标：为本仓库建立一个「合并风险评估」流程，先在最近合并过的 PR 上回测，看它能不能区分高风险和低风险改动。只读分析，不改代码、不改任何仓库设置。

步骤：
1. 先读仓库：模块划分、哪些是被很多地方依赖的共享代码、有没有数据库迁移、支付或权限等敏感目录、现有 CI 检查有哪些。列出路径作为证据。
2. 写一份评分标准（放在你的回复里，先不写进仓库），三个维度各分 低 / 中 / 高，每档写清判断依据：
   a. 潜在损失：出错会多严重（数据丢失、资金、安全、权限、仅文档等）；
   b. 影响范围：改动会被多少调用方或用户流程用到（用 grep / 引用关系实际统计）；
   c. 行为复杂度：是否涉及并发、顺序、状态机、算法、缓存失效等，而不只看改动行数。
   另加一项「能否回退」：迁移、外部 API 发布、数据格式变化等算单向门。
   总规则：任何一项判断不了 = 高风险；三条道：低 → 可自动合并；中 → 需要人审；高 → 人审 PR + 审设计/计划。
3. 用 git log（如能用 gh CLI 先确认已登录）取最近 15 个已合并的 PR 或合并提交。请以「独立审查者」的身份评估：只看 diff 和仓库代码，不看 PR 描述里作者的自我评价。每个 PR 给出三项打分、每项一句理由、所在的道。
4. 回测：查这些改动后来有没有被回滚、跟进修复或引发 bug（看后续提交信息、revert 记录、关联 issue），对照风险评级，列出「评低但后来出事」和「评高但一直没事」的例子并分析原因。
5. 给出评分标准的修改建议，以及如果要落地，建议放在哪一步（CI、PR 模板、agent 的提交前检查）。

验收标准：每个 PR 的评分都引用了具体文件或代码行；第 4 步的回测有提交号作为证据；明确写出这套标准目前的误判例子；不修改任何文件和仓库设置。
参考：Itamar Friedman《Should This Merge?》https://www.youtube.com/watch?v=u97zh6Rx8to
```

- 原文：[Should This Merge? — Itamar Friedman, Qodo](https://www.youtube.com/watch?v=u97zh6Rx8to)（Itamar Friedman，AI Engineer Code Summit，字幕已读；笔记见 talks/2026-12-04-itamar-merge-risk.md）
- 相关：12-03 第 6 条 Kent C. Dodds「合并按风险分级」；12-03 第 5 条宝玉「新开会话验收」。

## 5. 先量基线再优化：「只保留量得出来的进步」，并且别让 agent 碰到评分器

**一句话要点**：让 agent 做性能优化时，先跑一次基准记下基线，每改一处就重跑，只保留量出来有进步、且测试全过的改动；同时把基准脚本和测试设为 agent 不能改，因为审 benchmark 最常见的错误就是评分器没和模型隔开。

Philipp Schmid（@_philschmid，列表内）12-03 23:48（Asia/Kuala_Lumpur）分享了他启动优化循环用的 prompt 模板（约 150 收藏）：「优化 [目标：延迟 / 吞吐 / 构建时间 / 包体积 / 成本]。改动前先跑 [确切的基准命令] 记录基线，每次改动后再跑一次。只保留能量出改进、并且通过 [测试命令]、没有任何视觉或功能回退的改动。」

同一天 Hamel Husain（列表内）12-04 02:10 转述了 xeophon 审了一万多小时 benchmark 后发现的最常见错误，第一条就是**评分器没有和模型隔离，模型能作弊，比如直接改写评分器**；第二条是用了被削弱或不适合该模型的 harness；第三条是限制联网的措施没做好，模型能直接查到答案。放到自己的优化循环里，意思就是：agent 能改基准脚本，它就可能「优化」基准而不是代码。

```text
目标：对本仓库做一轮「量化驱动」的性能优化。优化指标：[在这里填一个：测试运行时间 / 构建时间 / 包体积 / 某接口延迟]。如果我没填，先读仓库，推荐一个最值得优化、且能稳定测量的指标，等我确认。

规则：
1. 先读仓库确认真实的构建、测试和基准命令（package.json / Makefile / CI 配置），贴出命令。没有现成基准就先写一个最小基准脚本，给我看过后再继续。
2. 防作弊：开始前记录基准脚本、测试文件和 CI 配置的 hash（例如 git hash-object）。整个过程中不允许修改它们；结束时再算一次 hash 并贴出，证明没变。
3. 改动前把基准跑 5 次，记录中位数和波动范围，作为基线。
4. 每次只做一个改动，改完跑全部测试 + 基准 5 次。只有「中位数优于基线且超出波动范围」并且测试全过，才保留（单独提交，提交信息写清前后数字）；否则撤回，并记一行「试过、无效」。
5. 最多尝试 8 个改动，或在连续 3 个无效后停止。

验收标准：最后输出一张表：每个尝试过的改动、前后中位数、波动范围、保留/撤回；贴出最终基准和测试的原始输出；贴出开始和结束时的 hash 对比；所有保留的改动都有单独提交，可以逐个回滚。
参考：Philipp Schmid 的优化循环模板 https://x.com/_philschmid/status/2128516609539231818 ；Hamel Husain 转述 xeophon 的 benchmark 常见错误 https://x.com/HamelHusain/status/2128552523883852268
```

- 原文：[Here is the prompt template I use to kick off an optimization loop](https://x.com/_philschmid/status/2128516609539231818)（Philipp Schmid）
- 原文：[The most common errors in AI Benchmarks @xeophon found](https://x.com/HamelHusain/status/2128552523883852268)（Hamel Husain，转述 xeophon）
- 相关：11-18 讲过的「奖励作弊」；11-29 讲过的「误差线」。

## 扫描记录

- **X 列表「Agent 工程」**：拉取了 12-03 03:58（Asia/Kuala_Lumpur）之后的 282 条帖子，按收藏数排序后筛选。
  - 收了：poteto 两条（第 1 条）、meng shao 整理的 Dan Fein（第 2 条）、Mario Zechner 推荐（第 3 条）、Mihail Eric 转述 Uber（第 1 条佐证）、Philipp Schmid 和 Hamel Husain（第 5 条）。
  - 看过没收：
    - poteto「learn new words」术语清单（已涨到约 1.1 万收藏），宝玉 12-04 05:09 做了逐词中文讲解。昨天已记为看过未收，今天概念选了更贴主题的「消融」。
    - Erwin 讲 worktree 的两道墙（端口 / 缓存共享、逻辑冲突），是昨天第 1 条的摘要。
    - ClaudeDevs：Anthropic Terraform provider 公测，可以把 Managed Agents、skills、memory stores 写成代码（约 1700 收藏，产品新闻）。
    - Mitchell Hashimoto 发布 Rex、Charlie Marsh 调侃「靠硬编码答案通过一致性测试」的 ultrafast（反面教材，和第 5 条同理）、Kieran Klaassen 的「AFG」直播、Shreya Shankar 谈 trace analytics、后量子密码联合声明、SemiAnalysis 订阅折算等，偏新闻或观点。
- **GitHub**（带 token 调 API，按 stars 排序；关键词 claude-code skills、agent skills、AGENTS.md、claude plugin、subagent、mcp、codex、coding agent、agent harness、evals agent，限 11-30 之后新建）：新仓库星数都很低（最高约 320 星，与主题无关）。vtrivedy/skills（约 34 星）、musbabaff/rulebench 仍在观察。
- **官方插件市场**：claude-plugins-official 仍是 316 个，和 12-03 快照比没有增删（只有 slack、neon 版本更新），已存 plugins-snapshot-2026-12-04.txt；openai/plugins 最新提交仍是 11-19。
- **X 关键词搜索**（中英文，12-02 20:00 之后）：结果以 skill 合集搬运和推广为主，没有高收藏的一手实践帖，没收。
- **HN**（Algolia，近 3 天，40 分以上）：收了《Agent Harnesses Need Their eBPF》（约 280 分，第 3 条相关）。「The bitter lesson ate your AI factory」（约 420 分）12-02 已讲过；「The end of freelance web development」「Objections to AI」等偏观点。
- **会议演讲 / 视频**：
  - 读了 1 场：Itamar Friedman《Should This Merge?》（第 4 条），笔记存 talks/2026-12-04-itamar-merge-risk.md。
  - 新上传没读：AI Engineer 的 Tejas Kumar（IBM）《Build a Coding Agent Harness From an Empty Loop》（hUCn9ZnXujQ）、Natalie Serrino（Gimlet Labs）《What Will You Build When AI Is 10x Faster?》（5cLSqc4i3WY，剪辑帖说推理提速 10 倍后，工具调用占等待时间从 18% 升到 67%）；AI Native Dev 的 Landon Cox（GitHub Next）《Security in GitHub Agentic Workflows》（hM-xZk3Wv0I）和《The naming tweak that made people care about their agents》（eadtUVvKYRs）；InfoQ《APIs in the Age of AI》。留作候选。
- **博客 / 课程**：Simon Willison 这两天是 Datasette Advent 系列，和主题无关；Anthropic 工程博客页面是前端渲染，curl 拿不到列表，没发现新文章的线索。CS146S 作业仓库最新提交仍是 11-23。
- **来源体检**：今天周五，不做。

## 本期去重用源链接（机器可读）

- https://en.wikipedia.org/wiki/Ablation_(artificial_intelligence)
- https://x.com/poteto/status/2128593148456898836
- https://x.com/poteto/status/2128595523787431957
- https://x.com/mihail_eric/status/2128569756416659523
- https://x.com/dfeinition/status/2127793511445533031
- https://x.com/shao__meng/status/2128393948716757441
- https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
- https://x.com/arjunkmrm/status/2128150195246661867
- https://x.com/badlogicgames/status/2128557504137146501
- https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/
- https://news.ycombinator.com/item?id=50740535
- https://www.youtube.com/watch?v=u97zh6Rx8to
- https://x.com/_philschmid/status/2128516609539231818
- https://x.com/HamelHusain/status/2128552523883852268
- （看过未收）https://x.com/dotey/status/2128597439124746602 、https://x.com/ErwinWu000/status/2128406387298296235 、https://x.com/ClaudeDevs/status/2128621163396088106 、https://x.com/charliermarsh/status/2128302886216167892 、https://x.com/kieranklaassen/status/2128279156417085505 、https://x.com/sh_reya/status/2128260560928260435
- （演讲候选，字幕未读）https://www.youtube.com/watch?v=hUCn9ZnXujQ 、https://www.youtube.com/watch?v=5cLSqc4i3WY 、https://www.youtube.com/watch?v=hM-xZk3Wv0I 、https://www.youtube.com/watch?v=eadtUVvKYRs 、https://www.youtube.com/watch?v=VUj46D0Y5Yk
