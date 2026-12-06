# Agent 工程实践简报 · 2026-12-06

> 给冻鱼。窗口约 2026-12-05 09:00 → 2026-12-06 09:00（Asia/Kuala_Lumpur）。今天的主线是 **「少替模型做决定，多给它能自查的标准」**：微软研究院的 Freehand 论文发现，前沿模型配上「只给 shell、记忆和计量表」的极简外壳，比各家自带的外壳分数更高、花钱更少；OpenAI 的 Henry Broomfield 和 Anthropic 的 SDLC 手册则说明，把力气花在「怎样算做对」上：写清评测标准，配置一改就跑 eval。
>
> 今日概念是「苦涩教训（The Bitter Lesson）」：靠人往系统里塞经验，短期有用，长期会被「让通用方法 + 更多算力自己找办法」超过。第 1 条 Freehand 的副标题就是「The Bitter Lesson Comes to Agent Harnesses」。
>
> 今天有三条：
> 1. Freehand（微软研究院等）：外壳只保留约 200 字的说明、一个 bash、可编辑的对话历史和一块「计量表」，在 11 组设置里全部超过 Codex / Claude Code / Gemini CLI 自家外壳，平均高 5.1 分、省 49% 的钱；但换成低一档的模型，自家外壳又赢回来。IBM 的 Tejas Kumar 在 AI Engineer 工作坊（字幕已读）也说，外壳里一定要有两道护栏：用量上限和危险工具前的审批闸门。
> 2. OpenAI 的 Henry Broomfield 讲怎么给一个 Codex skill 做评测：挑 8 个真实代码库，每个任务写一组「是 / 否」标准，过程和结果分开打勾；每次在独立 worktree 里跑，再由另一个 agent 打分；按失败原因改 skill，改动要求不重不漏，四轮后成功率从约 64% 升到约 94%。
> 3. Anthropic 的《AI-native SDLC playbook》：CLAUDE.md、skills 或 hooks 一改，CI 就自动跑 20–50 个真实任务的 eval；修 bug 先写一个会失败的测试，再用 hook 禁止 agent 改测试；同一个错误在评审里第二次出现，就写进 CLAUDE.md。配套的安全文章说，新的 AI 审查员要先在影子模式里跑，自动批准也要抽样复查。
>
> 来源说明：第 1 条读了 Freehand 项目页全文和 Tejas Kumar 工作坊字幕的相关段落；第 2 条的 X 长文正文拿不到，细节来自 meng shao（@shao__meng）的中文逐段整理，原帖链接附后；第 3 条读了两篇 Anthropic 原文的相关章节。

## 今日概念：苦涩教训（The Bitter Lesson）：往系统里塞人的经验，短期管用，长期会被「通用方法 + 更多算力」超过

**是什么**：2019 年强化学习奠基人之一 Rich Sutton 写了一篇短文《The Bitter Lesson》。他回顾 70 年 AI 研究：下棋、围棋、语音识别、图像识别，每一次都是研究者先把自己对问题的理解（棋理、音素、边缘特征）硬编码进系统，短期有效、也很有成就感；但过一段时间，靠搜索和学习、能吃下更多算力的通用方法总会大幅超过它们。之所以叫「苦涩」，是因为赢的不是人精心设计的那套方法。原文结论是：我们想要的是能像我们一样去发现的 agent，而不是装着我们已有发现的 agent。

**解决什么问题**：它帮你判断「这段为 agent 写的东西，值不值得留」。你在 CLAUDE.md、skill、外壳里写的每条规定（先做 A 再做 B、命令超时 30 秒、上下文满了自动压缩），都是在模型看到任务之前就替它做好的决定。模型弱的时候，这些规定像拐杖；模型变强以后，它们可能变成笼子。今天第 1 条的 Freehand 论文把这件事量化了。列表里也有同样的观察：Peter Steinberger（@steipete）说[最新一代模型已经不需要他写的 CLI 了，直接打开 sqlite 就行](https://x.com/steipete/status/2129344796506657146)；12-04 介绍过的「agent 记忆的苦涩教训」也是同一个道理。

**和你已会的东西什么关系**：
- 12-04 的「消融实验」是检验它的工具：拿掉一条规定，看分数掉不掉。掉得少或者反而涨了，就说明这条规定已经变成笼子。
- 11-10 讲的「agent harness（外壳）」是它作用的地方：外壳越厚，替模型做的决定越多。
- 它不是说什么都别写。Freehand 在低一档的模型上就输给了自家外壳；HarnessTax（12-05）也说成功率变化不大，但钱差很多。比较稳妥的做法是：写清楚「目标和验收标准」（第 2、3 条），少写「具体怎么做」。

**入门原文**：
- [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)（Rich Sutton，2019-03-13，原文很短，10 分钟能读完）
- [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://microsoft.github.io/FreeHand/)（Zezi Zeng、Yuke Zhao 等，微软研究院，2026-12，把这个道理用在 agent 外壳上）

**上手 prompt**：

```text
目标：用「苦涩教训」的视角审一遍本仓库给 coding agent 的说明和配置（AGENTS.md / CLAUDE.md、skills、hooks、自定义命令、subagent 定义），找出哪些是「替模型规定怎么做」的旧拐杖，哪些是「告诉它目标和怎样算做对」的长期资产。只读、只出报告，不改文件。

步骤：
1. 列出所有给 agent 的说明文件和配置，逐条拆出其中的规定。
2. 每条规定归入一类，并给出理由：
   A. 目标 / 验收标准 / 硬约束（例：「测试必须全绿」「不许改 migrations/」「不许联网」）：长期保留；
   B. 流程规定（例：「先写计划再动手」「每次只改一个文件」「命令超时 30 秒」）：可能是旧拐杖；
   C. 项目事实（命令、目录结构、约定）：保留，但检查有没有过时。
3. 对每条 B 类规定，查 git log / blame，找出它是什么时候、为了解决什么问题加进来的（找不到就写「来源不明」，不要猜）；判断它针对的问题对现在的模型是否仍然存在。
4. 选 3 条最可疑的 B 类规定，设计一个消融小实验：同一个有客观验收标准的真实小任务，保留和拿掉这条规定各跑 3 次全新会话，记录是否通过、花费、轮数。先把实验方案给我，等我同意再跑。
5. 先读 package.json / Makefile / CI 配置，确认真实的测试命令，不要猜。

验收标准：输出表格「规定原文 → 文件:行号 → 分类 A/B/C → 来源（commit 或「来源不明」）→ 建议（保留 / 做消融 / 更新）」；每条建议都有依据；实验方案写清楚变量、次数和判定标准。报告末尾附参考：[The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)（Rich Sutton）、[Freehand](https://microsoft.github.io/FreeHand/)（Zezi Zeng、Yuke Zhao 等，微软研究院）。
```

## 1. Freehand：模型越强，外壳越该少替它做决定，但「计量表」和危险操作闸门要留

**一句话要点**：前沿模型配上极简外壳（约 200 字只描述运行环境的提示、一个 bash 且超时由模型自己定、对话历史是模型能自己删改的文件、一块显示花费的「计量表」），11 组设置全部胜过自家外壳，平均高 5.1 分、省 49% 的钱；但低一档模型上自家外壳仍领先 5.1–6.7 分。所以「删规定」之前要先确认你用的是哪档模型，并用数据说话。

Mario Zechner（@badlogicgames，pi 外壳作者，列表成员）12-06 03:36（Asia/Kuala_Lumpur）推荐了这篇论文，说「微软学了 pi 的经验，做了一个更简单的外壳，提升了一点，但有很多前提」（约 400 收藏）。我读了项目页全文，要点：

1. **主流外壳替模型做了三类决定**：提示词规定怎么做事（策略）、工具集和固定超时规定怎么动手（执行）、按阈值自动压缩规定记住什么（记忆）。Freehand 把三样都还给模型：提示里没有工作流、行为规则或运行时提醒；只有一个 bash 接口，每条命令的超时由模型自己设，需要什么脚本和工具自己写；对话历史是一个模型能编辑的文件，过时的输出由它自己决定什么时候删，没有按固定阈值的自动压缩。
2. **结果**：在五个领域、三个前沿模型家族上，11 组设置里 Freehand 分数全部最高、花费全部最低；对比 Codex、Claude Code、Gemini CLI 这些模型厂商自家的外壳，平均高 5.1 分、便宜 49%；同条件重跑时，其他外壳耗时多 17–62%。也赢过 OpenCode、Pi、DeepSeek Harness，以及「只有 bash、但流程和超时写死」的外壳。
3. **四个具体例子**（论文图示，前三个是单次运行）：OSWorld 订票任务里，Codex 有 20 多个 GUI 工具，每次点击、截屏、看图都单独调用一次，共 430 次调用、57.45 美元，还失败了；Freehand 把 GUI 操作写成脚本批量执行，9.95 美元订成。读一份 78 页财报，OpenCode 第 3 步把全文读进上下文，之后每次调用都重发，共 909 万输入 token、13.09 美元；Freehand 先转成文本放磁盘再 grep，116 万 token、2.66 美元，得分相同。mini-swe-agent 也只有 bash，但 30 秒超时写死，长任务只能反复轮询，403 次调用、70.77 美元；Freehand 自己设超时，一次最多等 24 分钟，42 次调用、2.28 美元。还有一个例子：只把系统提示换成 Codex 的，一个正常的蛋白质对接任务 10 次里 10 次被拒；换成 Freehand 的提示，10 次全部完成。
4. **前提**：在 Terminal-Bench 4 上，三个低一档模型都是自家外壳领先 5.1–6.7 分；三个前沿模型则是 Freehand 领先 2.5–7.6 分。作者原话：「模型越强，最好的外壳就是做决定最少的那个。」

IBM 的 Tejas Kumar 在 AI Engineer 工作坊《Build a Coding Agent Harness From an Empty Loop》（12-04 04:00 上传，Asia/Kuala_Lumpur；字幕相关段落已读）里从一个空循环开始搭外壳，把外壳归纳成三样：工具、上下文管理（压缩、prompt 缓存）和护栏。护栏他只要两道：一是用量上限（演示里每个任务最多 25 步、30 万 token），二是调用危险工具前必须问人（例如删 .git 这类做了撤不回的操作）。这正好对应 Freehand 留下的「计量表」：外壳可以很薄，但预算和不可逆操作的闸门不能省。

```text
目标：检查本仓库 / 本机给 coding agent 的外壳配置里，有哪些「在模型看到任务之前就替它做好的决定」，判断它们对我现在用的模型是帮忙还是拖后腿；同时确认预算上限和危险操作闸门这两道护栏确实存在。先只读、出报告，实验要等我同意。

步骤：
1. 盘点三类预设，每项写明出处（文件路径:行号或设置项名）：
   - 策略：系统提示 / AGENTS.md / CLAUDE.md / skills 里规定的工作流和行为规则；
   - 执行：启用的工具和 MCP 数量、命令默认超时、输出截断长度；
   - 记忆：自动压缩的触发条件、是否有让 agent 自己整理上下文或写笔记文件的办法。
2. 盘点护栏：有没有单任务的步数 / token / 花费上限？哪些不可逆操作（删目录、force push、改生产配置、发消息）调用前必须人工确认？是用 hook 或权限设置强制执行，还是只写在说明文字里？列出缺口。
3. 读最近 2–4 周的 agent 会话记录（先确认存放位置，找不到就告诉我，不要编造），找出被预设拖累的证据：命令因固定超时被打断后反复轮询；大文件整份读进上下文、之后每轮重发；同一类操作被拆成大量单独的工具调用；被系统提示里的规则误拒。每类给 1–3 个例子，附会话位置。
4. 设计一个对照实验（先给方案，等我同意再跑）：挑 3–5 个有客观验收标准的真实任务，A 组用现有配置，B 组去掉第 1 步里最可疑的 2–3 个预设（例如放开固定超时、去掉流程规定），但保留第 2 步的护栏。每组每任务跑 3 次全新会话，记录是否通过、花费、耗时、调用次数。
5. 先读 package.json / Makefile / CI 配置，确认真实的测试命令，不要猜。

验收标准：一张「预设 → 出处 → 类别 → 拖累证据（会话位置）或『无证据』→ 建议」的表；一张护栏缺口清单，每项写明建议用 hook 还是权限设置来强制；实验方案写清变量、次数和判定标准，并写明：两组差距小于同组多次运行之间的波动时，不能下结论。报告末尾附参考：[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://microsoft.github.io/FreeHand/)（Zezi Zeng、Yuke Zhao 等，微软研究院）；[Build a Coding Agent Harness From an Empty Loop](https://www.youtube.com/watch?v=hUCn9ZnXujQ)（Tejas Kumar，IBM，AI Engineer）。
```

- 原文：[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://microsoft.github.io/FreeHand/)（Zezi Zeng、Yuke Zhao、Muzhao Tian、Yifan Yang、Qi Dai、Bei Liu、Kai Qiu、Bohan Zhuang、Jihua Zhu、Chong Luo；西安交大、浙大、复旦、微软研究院；arXiv:2612.02442）
- 推荐帖：[recommended reading. MS learns pi's lessons…](https://x.com/badlogicgames/status/2129298900251263188)（Mario Zechner / @badlogicgames）
- 演讲：[Build a Coding Agent Harness From an Empty Loop](https://www.youtube.com/watch?v=hUCn9ZnXujQ)（Tejas Kumar，IBM，AI Engineer Code Summit 工作坊）

## 2. 给 skill 做评测：真实仓库、过程 + 结果两类「是 / 否」标准、每轮按失败原因改，四轮从约 64% 到约 94%

**一句话要点**：skill 本身不会告诉你它让结果好了多少，要专门为它建评测：先定这个 skill 真实会被用来做哪几类任务，挑代表性的真实代码库，每个任务写一组「是 / 否」勾选项（既查 agent 做事的过程，也查最终代码），在隔离的 worktree 里跑，由另一个 agent 打分；然后按失败原因改 skill，改动要不重不漏，最后把「只为迁就某个模型怪脾气」的改动单独隔离。

OpenAI Applied AI 的 Henry Broomfield（@HennersBro98）12-04 19:36（Asia/Kuala_Lumpur）发了 X 长文《How I built and evaluated one of OpenAI's Codex skills》（约 110 收藏）。长文正文我这边拿不到，下面的细节来自列表成员 meng shao（@shao__meng）12-05 21:04 的中文逐段整理：

1. **对象**：OpenAI Developers 插件里的「OpenAI API 迁移」skill，帮开发者从 Chat Completions 迁到 Responses API。skill 按标准格式模块化写成，内容包括：先读懂代码库并保留现有行为、问清是否需要零数据保留、把迁移拆成多个功能分支上的小增量（没人想合并一个几千行的 PR）等。
2. **先定任务范围，再找代表性仓库**：四类真实用法（切到 Responses API、从 AI 网关判断要不要改为直连、只调用一次模型的应用、多 agent 应用）。他先把任务分布想清楚，再让 ChatGPT 上网找最贴近的项目，来回讨论后选定 8 个，「不把对评测的理解整个外包出去」。
3. **每个任务一组二值标准，分「过程」和「结果」**：例如迁移过程中至少查过一次官方开发者文档（过程）；原有的图像生成工具保留且能返回图片（结果）；按开发者要求在适用请求里显式设置 verbosity，不支持的模型就不传这个字段；改过的入口补一段简短用法示例。
4. **跑法**：每个任务在新线程加载 skill，在独立 worktree 里做迁移；另一个线程里的 agent 分别对照过程标准和结果标准检查步骤和代码。
5. **爬坡循环**：跑评测 → 找出没达标的标准 → 读轨迹弄清原因 → 汇总失败模式并排优先级，逐条核对是不是真的违背了预期行为 → 有依据地修改。他特别要求改动保持 MECE（不重不漏），先过目确认简洁再采纳，避免 prompt 变成一条条应付特例的规则清单。爬坡 prompt 还强调：保住原有体验、优先改已有指令、允许撤销没用的改动、允许并行试不同假设。四轮后成功率从约 64% 升到约 94%。有人问：有没有 diff 看着正常、却没过评测的情况？他说有，误报和漏报都出现过，下一轮在人工把关下补成了新标准。
6. **收尾**：回头区分两类改动，一类是真正的澄清或之前漏写的细节，另一类只是迁就当前模型的怪脾气。后者放进模型专用分支，下一个模型从没有这些临时改动的主干重新开始。上线后可以把这些标准做成线上 LLM-as-judge 监测，发现失败就补进评测。

这和 12-03 介绍的「测 skill 拆成该不该加载、加载后有没有变好」是互补的：那篇管路由，这篇讲怎么给「变好」打分并一轮轮改进。

```text
目标：为本仓库里的一个 agent skill（或一份 AGENTS.md / CLAUDE.md 里的某段工作流说明，由我指定；没指定就先列出所有候选让我选）建一套小评测，并用它做最多 4 轮有依据的改进。第一阶段只建评测、跑基线，我确认后再进入改进阶段。

第一阶段（建评测 + 基线）：
1. 读这个 skill，写出它声称要解决的 3–5 类真实任务；再从本仓库的历史 PR / issue / 会话记录里找出这些任务的真实例子，凑出 5–8 个评测任务。找不到真实例子的类别要明确标出，不要编造任务。
2. 每个任务写 4–8 条「是 / 否」标准，分两栏：
   - 过程标准（看 agent 轨迹）：例如「动手前读了 X 文件」「查了官方文档」「跑了测试」；
   - 结果标准（看最终代码和状态）：例如「原有某功能仍可用并有测试证明」「没有改动 Y 目录」「新增配置项有用法示例」。
   每条标准必须能由另一个 agent 或脚本凭证据判定，不能写「质量好」这类判断不了的话。
3. 跑法：每个任务开全新会话、在独立 git worktree 里执行；由另一个全新会话的 agent 只读轨迹和 diff，逐条打勾并引用证据（文件:行号、命令输出、轨迹位置）。每个任务至少跑 2 次，记录每条标准的通过情况。
4. 输出基线：每个任务的通过率、整体通过率、最常失败的 3 条标准。

第二阶段（改进，最多 4 轮）：
5. 每轮：读失败轨迹，写出失败原因；按影响排序；核对每种失败是否真的违背了预期行为（可能是标准写错了，要指出来）；然后只做有依据的最小修改。修改要不重不漏：优先改已有的句子，不要往末尾追加特例规则；没用的修改要撤回。
6. 每轮改完重跑全部任务，对比上一轮。
7. 收尾时把所有改动分成两类：A 真正的澄清 / 漏写的信息；B 只为迁就当前模型行为的改动。B 类单独列出，并建议放到哪里（例如标注了模型名的附录），不要混进主体。
8. 先读 package.json / Makefile / CI 配置，确认真实的测试命令。

验收标准：评测任务和标准存成仓库里的文件（例如 evals/<skill名>/），可重复运行；每轮一张「标准 → 通过次数 / 总次数」表，附打分 agent 引用的证据；最终报告写明基线和最终通过率，并注明：每个任务只跑了几次时，差距小于运行间波动就不能下结论；最后给出 skill 的 diff 和 A / B 分类。报告末尾附参考：[How I built and evaluated one of OpenAI's Codex skills](https://x.com/HennersBro98/status/2128815744976670825)（Henry Broomfield，OpenAI）；中文整理 [如何构建并评测 OpenAI 的一条 Codex Skill](https://x.com/shao__meng/status/2129200262896034110)（meng shao）。
```

- 原文：[How I built and evaluated one of OpenAI's Codex skills](https://x.com/HennersBro98/status/2128815744976670825)（Henry Broomfield / @HennersBro98，OpenAI Applied AI）
- 中文整理：[如何构建并评测 OpenAI 的一条 Codex Skill？](https://x.com/shao__meng/status/2129200262896034110)（meng shao / @shao__meng）

## 3. Anthropic SDLC 手册：配置一改就跑 eval，修 bug 先写失败测试、用 hook 锁住测试，同一个错第二次出现就写进 CLAUDE.md

**一句话要点**：agent 写代码快了以后，瓶颈移到了计划、评审、测试、部署这些还按人的速度走的环节。Anthropic 的做法是：每个阶段产出一份提交进 git 的文件给下一阶段读（intent.md → spec.md → plan.md → diff 和测试 → PR 和评审结论 → 事故记录）；把「给 agent 的配置」当代码来做回归测试；用 hook 强制执行关键规定。

宝玉（@dotey，列表成员）12-06 01:47 和 05:31（Asia/Kuala_Lumpur）连发两帖推荐 Anthropic 的两篇文章（约 330 收藏），说「仔细反复阅读」。我读了《The AI-native SDLC playbook》的总览和 Test、Deploy 两部分，以及《How Anthropic secures its AI-native software development lifecycle》的开头和治理部分。可以直接照做的几条：

1. **给 agent 一个能自查的反馈回路**：把「检查工作」包成一条失败时返回非零的命令（如 make test）；在 CLAUDE.md 的 Commands 部分列出每条命令和「正常输出长什么样」；目标要量化，比如「test_status.py 全部通过」「接口返回 200 且带新字段」。「完成」的定义里写明要跑测试并贴出输出，修测试不如修代码。
2. **修 bug 先写失败测试，并用 hook 锁住测试**：先让 agent 把 bug 复现成一个测试，确认它因为预期的原因失败，提交；再让 agent 在不改这个测试的前提下修好。修 bug 期间用 hook 阻止编辑测试文件，因为「修代码的 agent 不能有机会削弱检查这段代码的测试」。手册说，修复前就存在、agent 又改不了的测试，才是 bug 已修好的证据。
3. **配置的持续评测**：从最近的工作里收集 20–50 个真实任务和被接受的结果，每个写成「prompt + 检查项」；每当 CLAUDE.md、skills 或 hooks 有改动，以及每天定时，在 CI 里无交互运行；skill 改动让通过率下降，就要先审再合并；每个线上事故由负责团队写一条 eval，永久留作回归测试。手册给了 GitHub Actions 示例：PR 改到 `CLAUDE.md` 或 `.claude/**` 时触发，循环 `claude -p` 跑每个 eval，再用脚本检查结果。它还提醒：模型变强后，原来能区分好坏的用例会失效，要从线上监控里补新的。
4. **REVIEW.md 和评审回流**：在仓库根目录写 REVIEW.md，分三轮审（bug、安全、是否符合 spec.md / plan.md），定义什么算 Important、什么只是 nit，每次最多报 5 条 nit，CI 已经检查的东西不报。同一个错误在评审里第二次出现，就把纠正写进 CLAUDE.md；写代码的 agent 无权批准自己的 PR，批准仍由代码负责人通过分支保护来做。
5. **hook 当审批闸门**：hook 除了允许和拦截，还可以「问」，暂停到指定的人批准为止。手册示例：PreToolUse hook 检查 Bash 命令里同时有 deploy 和 production 时，没有发布授权就以退出码 2 拦下，并把原因告诉 Claude。拦截要说明原因和申请批准的途径。
6. **安全文章补充的治理做法**（Anthropic 副 CISO Jason Clinton）：Anthropic 约 80% 合并进代码库的代码由 Claude 编写；代码库按风险分级，自动化审查的力度跟着级别走；所有新的 AI 审查员先跑影子模式，评论要人批准才算，直到赢得信任，团队还会红队测试它，故意塞恶意改动看能不能被发现；自动批准按比例抽样复查；每次自动批准、工具调用和 agent 之间的消息都进 SIEM（安全日志系统）留痕。

```text
目标：给本仓库补上「agent 配置的回归测试」和「修 bug 时锁住测试」两道保障，让 AGENTS.md / CLAUDE.md、skills、hooks 的每次改动都有数据说明有没有变差。分两阶段：第一阶段只读、出方案；我确认后第二阶段再落地。

第一阶段（只读）：
1. 读 package.json / Makefile / CI 配置，确认真实的构建、测试、lint 命令。检查是否已经有「一条命令跑完全部检查、失败返回非零」的入口；没有的话，给出建议的入口名和内容。
2. 检查 AGENTS.md / CLAUDE.md 是否写了：每条命令和它的正常输出示例、可量化的完成标准、「报告完成前必须运行并贴出输出」「测试失败要修代码不改测试」。列出缺失项。
3. 从最近 1–3 个月合并的 PR 和已关闭的 issue 里挑 10–20 个有明确验收结果的真实小任务（数量不够就如实说明），每个写成：prompt、允许 agent 使用的工具、检查项（测试通过 / lint 干净 / 行为不变 / 某条规定被遵守）。不要编造任务。
4. 列出最近的线上事故或回归 bug（如能找到），各自能否写成一条 eval。

第二阶段（我确认后）：
5. 把第 3 步的任务存成 evals/ 目录下的文件，加一个检查脚本，逐条判定并输出通过率。
6. 加一个 CI 工作流：PR 改到 agent 配置文件（AGENTS.md、CLAUDE.md、skills、hooks 所在目录）时触发，并每天定时运行一次；通过率低于上一次主干结果时标红，要求人工审查后才能合并。用仓库实际使用的 CI 系统和 agent CLI 的无交互模式，先查官方文档确认参数，不要猜。
7. 加一个 hook 或等效的权限设置：在「修 bug」类任务中，阻止 agent 修改测试文件，被拦时输出原因和如何申请例外。写明怎样开启和关闭。
8. 在 AGENTS.md / CLAUDE.md 加一条流程：修 bug 先写能复现的失败测试并提交，再修代码。

验收标准：第一阶段交一份缺口清单和 eval 任务清单（每个任务附来源 PR / issue 链接）；第二阶段贴出：本地跑一遍 eval 的完整输出和通过率；故意改坏一条配置后 eval 通过率下降的截图或输出；hook 成功拦下一次测试文件修改的输出。所有新增文件列出路径。报告末尾附参考：[The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)（Anthropic Applied AI）；[How Anthropic secures its AI-native software development lifecycle](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)（Jason Clinton，Anthropic）。
```

- 原文：[The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)（Anthropic Applied AI 团队；致谢 Jim Blackhurst、Will Steuk、Jamal Arif）
- 原文：[How Anthropic secures its AI-native software development lifecycle](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)（Jason Clinton，Anthropic 副 CISO）
- 推荐帖：[仔细反复阅读](https://x.com/dotey/status/2129271386413941043)、[AI 原生开发……两篇推荐阅读](https://x.com/dotey/status/2129327785533444505)（宝玉 / @dotey）

## 扫描记录

- **X 列表「Agent 工程」**：拉了 2 页共 194 帖（最早 2026-12-05 02:56，Asia/Kuala_Lumpur）。收进简报：Mario Zechner 推荐 Freehand、meng shao 整理 Henry Broomfield 长文、宝玉推荐 Anthropic 两篇文章。看过未收：
  - poteto 发布 Grok Bot「samwise」（约 3400 收藏）：「代码库园丁」，从新 PR 或指定代码库里找出「杂草」，把每次拔掉的杂草变成一条规则防止再长，底层用 pstack。我只能读到 bot 页面的一句介绍，具体做法没读到，不写细节；思路和 12-04 poteto「说明文字变成代码」、12-05 Aviator「评审意见变成规则」一致。
  - Dex Horthy 转述 @vaibcode「别再死守 skills 和 steering」，并说自己每天维护的 skills 至少 80% 是输出模板（agent 怎样跟他汇报最省他的时间）；只有视频片段，未收。
  - Shreya Shankar 推荐开源的 Quail（用开源小模型跑 LLM judge，10 万条影评 2 个 judge 0.37 美元）；Peter Steinberger 说新模型不再需要他写的 CLI（已写进今日概念）；Kent C. Dodds 用户通过 MCP 反馈、bot 自动修 bug 回邮件；Felix Rieseberg「AI 当编辑」写作法（宝玉、meng shao 转述，偏写作）；Claude Code 桌面版更新（12-05 已看过）；Anthropic / OpenAI 加密学联合声明、Jared Kaplan 预训练 loss（非工程实践）。
- **AI Engineer / AI Native Dev / InfoQ 频道**：读了 Tejas Kumar 工作坊（hUCn9ZnXujQ，相关段落）和 Ishaan Dey《Judgement Is the Last Job》（JNcLmpm7Gds，Google DeepMind，全文）。Ishaan 讲产品判断：模型变强后要回头质疑以前的设计决定（例如从回合制排队指令改成直接交意图），可执行做法少，未收。Yacine Mahdid《Agent Shapes》（QMtY2ZVLyUY）字幕已下载，没读完，未收。AI Engineer Sydney 主题直播（foA3Iio0Uzs）未看。
- **GitHub 搜索**（近 3 天新建、按星数排序）：没有新的、和主题相关的高星仓库；高星的大多是社区 fork（orca-community、t3code-extended、Claude-BugHunter-Lite）或领域 skill（像素画、抖音），未收。
- **插件市场**：claude-plugins-official 仍为 316 个，与 12-05 相同（plugins-snapshot-2026-12-06.txt）；openai/plugins 12-04 以来没有新提交。
- **Hacker News**：Mistral Vibe 上线（319 分，产品发布）、OpenAI mcpfs（114 分，此前已记）、Make Me a Million-Bench（268 分，benchmark）；「The bitter lesson for agent memory」12-04 已介绍。
- **X 关键词搜索**（中英文）：高互动帖以工具清单和营销为主，没有一手实践，未收。
- **博客 / 课程**：Simon Willison 仍是 Datasette 降临节系列；CS146S 没有新动态。
- **来源变动**：今天没有来源达到加入标准，名单不变。新记入 candidates.md：Henry Broomfield（@HennersBro98）、Freehand 作者组、Jason Clinton（Anthropic）；xeophon 再被 Hamel Husain 提到一次（仍是同一来源）。
- **来源体检**：今天周日，不做。

## 本期去重用源链接（机器可读）

- http://www.incompleteideas.net/IncIdeas/BitterLesson.html
- https://microsoft.github.io/FreeHand/
- https://x.com/badlogicgames/status/2129298900251263188
- https://www.youtube.com/watch?v=hUCn9ZnXujQ
- https://x.com/steipete/status/2129344796506657146
- https://x.com/HennersBro98/status/2128815744976670825
- https://x.com/shao__meng/status/2129200262896034110
- https://claude.com/resources/articles/the-ai-native-sdlc-playbook
- https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle
- https://x.com/dotey/status/2129271386413941043
- https://x.com/dotey/status/2129327785533444505
- （看过未收）https://x.com/poteto/status/2129302748898484386 、https://x.ai/bot/XVhPCRTLUKviN4Lr4-AlP 、https://x.com/dexhorthy/status/2128957514918015130 、https://x.com/sh_reya/status/2129041270865564074 、https://x.com/kentcdodds/status/2129246632235704797 、https://x.com/HamelHusain/status/2128926308830748793 、https://www.youtube.com/watch?v=JNcLmpm7Gds 、https://news.ycombinator.com/item?id=50774578
- （演讲候选，字幕未读完）https://www.youtube.com/watch?v=QMtY2ZVLyUY 、https://www.youtube.com/watch?v=bDeg7BJWVFU
