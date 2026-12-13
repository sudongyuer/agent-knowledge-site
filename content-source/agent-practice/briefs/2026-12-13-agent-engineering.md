# Agent 工程实践简报 · 2026-12-13

> 给冻鱼。窗口约 2026-12-12 09:00 → 2026-12-13 09:00（Asia/Kuala_Lumpur）。周日，列表里大半还在晒 GPT-6.3 Astra 做的 3D 视频，按规矩不写模型新闻。今天的主线是 **「agent 的自主权要一点点挣来，而且要能量出来」**：Factory 的 Luke Alvoeiro 在 AI Engineer 讲他们怎么用「无悔合并率」（合并后不需要回滚、也不需要再修的比例）决定 agent 能不能自动合并（字幕全文已读）；同一天 AI Native Dev 发了 Ray Myers 的反方演讲《Dark Factory Considered Harmful》（字幕全文已读），提醒「不看代码」会让人慢慢失去对系统的理解，正好对上今天的概念「自动化的讽刺」。另外几条能照做的：OpenAI 官方的新版提示词建议（换模型后一条条删掉宽泛指令，Codex 团队 Eric Lim 的帖约 1070 收藏）；MiniMax Code 负责人 Ronny He 讲「外壳是实验科学」（通过率没变不代表改动没用，要看 token 和轨迹）；Han Lee 给 MCP 服务器加 4 个「让 agent 留下反馈」的参数；poteto 的「对着 agent 群咆哮」清单（约 4700 收藏）里藏着一套严肃的验证做法；Mario Zechner 说「在系统基本构件上下功夫，让 agent 做错事很难受」；Composio 的 Karan Vaidya 讲部署后自动盯梢的 agent 群。

## 今日概念：Ironies of Automation（自动化的讽刺）：自动化拿走了简单的活，把最难的那部分留给了已经生疏的人

**大白话**：这是英国心理学家 Lisanne Bainbridge 1983 年的一篇只有 5 页的论文，研究工厂控制室和飞机驾驶舱里「机器自动干、人在旁边看」的情况。她发现几件反直觉的事：

1. **设计自动化的人，只把自己想得明白怎么自动化的部分交给了机器**，剩下那堆零散、最难、没人想清楚的活，原样留给了操作员，而且很少有人为这些活设计辅助工具。
2. **技能不用就会退化**。一个以前很熟练的操作员，盯了几年自动化系统之后，真要他接手时，他已经变成新手了。
3. **人盯着一个「几乎不出事」的东西，最多大约半小时就会走神**（她引用的是 1950 年的警觉性研究）。所以「让人盯着自动化，出事了再接手」这个设计本身就有问题，那谁来发现报警系统坏了？
4. 原话：「自动化拿走了操作员任务里简单的部分，反而让困难的部分变得更难。」以及：控制系统越先进，人的作用可能越关键。

**解决什么问题**：现在大家说的「暗灯工厂」（dark factory，全交给 agent、人不看代码）就是经典的自动化讽刺场景：agent 写了 99% 的代码，人只在出大事时接手，可那时候人已经不熟悉代码了。知道这篇论文，你就能在设计 agent 流程时主动避坑：**别让人只当「出事才上」的监工**，而是有计划地让人保持对系统的理解（定期读关键设计、亲手做一部分、用工具帮人看懂改动），并且给「接手」这件事准备好材料。

**和你已会的东西的关系**：今天第 1 条 Factory 的做法是「自主权一级一级挣」，每升一级都靠数据，就是在缓解这个问题；第 2 条 Ray Myers 的演讲直接引用了这篇论文。11-19 讲的**瓶颈 / 约束理论**说「审查成了瓶颈」，这篇论文补上另一半：就算你把审查也自动化了，剩下的人工环节会更难。12-12 讲的 **C4 模型**就是一种「帮人保持全局理解」的工具。

- 入门原文：[Ironies of Automation](https://ckrybus.com/static/papers/Bainbridge_1983_Automatica.pdf)，作者 Lisanne Bainbridge（Automatica，1983，PDF）
- 好读的导读：[Ironies of automation（The Morning Paper）](https://blog.acolyer.org/2020/01/08/ironies-of-automation/)，作者 Adrian Colyer
- 今天把它带出来的演讲：[Dark Factory Considered Harmful](https://www.youtube.com/watch?v=iS8NbFAcGYA)，Ray Myers（AI Native Dev）

```
请用 Lisanne Bainbridge 的《Ironies of Automation》（自动化的讽刺）检查这个仓库里人和 coding agent 的分工，找出「自动化把最难的活留给了已经生疏的人」的地方。只读代码和文档、只新增一份报告，不要改任何配置或业务代码。
步骤：
1. 先读仓库里和 agent 相关的所有配置与说明（AGENTS.md、CLAUDE.md、.claude/、.codex/、skills、hooks、CI 配置、PR 模板、CONTRIBUTING 等，以实际存在的为准），列出「哪些环节已经交给 agent / 自动化做」，每项附文件路径。
2. 再列出「哪些环节仍然要人做」（例如审查、合并、回滚、处理线上问题、改架构、处理 agent 卡住的情况）。对每个人工环节回答三个问题：a) 人平时会不会练到这件事，还是只有出事才碰；b) 出事时有没有现成材料帮人接手（runbook、架构图、最近改动摘要、复现脚本）；c) 有没有自动报警，报警本身坏了谁会发现。
3. 用 git log 统计最近 30 天的提交（先确认主分支名和作者识别方式，不要猜），粗略估算 agent 提交与人工提交的比例，并列出最近 30 天里人工介入修复或回滚的提交（附 commit hash）。
4. 输出 docs/agent-ops/ironies-audit.md（目录不存在就新建）：一张表，列「人工环节 / 平时是否练到 / 接手材料 / 报警兜底 / 风险等级 / 建议」；建议只写 3–5 条最值得做的，每条都要具体到「新增什么文件或什么定期动作」。
验收：报告文件内容；每个结论对应的文件路径或 commit hash；第 3 步的原始命令和输出。
最后用 markdown 链接写出参考原文和作者：[Ironies of Automation](https://ckrybus.com/static/papers/Bainbridge_1983_Automatica.pdf)，Lisanne Bainbridge；[Dark Factory Considered Harmful](https://www.youtube.com/watch?v=iS8NbFAcGYA)，Ray Myers。
```

## 1. Factory 的 Luke Alvoeiro：agent 的自主权分 L1–L4 一级一级挣，升级标准是「无悔合并率」不低于人写的 PR

一句话要点：Luke 是 Factory 核心 agent 团队负责人，演讲《Earning Autonomy: From Missions to Workstreams》（AI Engineer Code Summit，12-12 上传，字幕全文已读）。他们早期的产品 Missions 让你一次把计划讲清、agent 连跑几天，结果发现：大多数工作没法一开始就规划完；每个里程碑都加对抗式审查，项目从约 60 个功能膨胀到 200 多个，钱和时间跟着涨；而且经验只留在一个人手里。现在改成 **workstream（工作流）**：一个长期目标 + 一组 agent + 共享文件夹（记忆和 skills 放在这里，越用越好）。具体做法：

- **自主权分级**：L1 在写 spec、开 PR、合并前三处都停下来等人；一直到 L4 默认自动合并。什么时候升级由负责人决定，**依据是看它干活的记录**：spec 提得准、PR 合并质量稳定，就升一级。你不用第一天就决定信不信它，只要决定「解锁下一道关卡」。
- **升级的硬指标是 regret-free merge rate（无悔合并率）**：合并后从来不需要回滚或补修的比例，**agent 写的和人写的 PR 并排统计**。他用自动驾驶打比方：只有当 agent 改的代码出事比人少，并且你能量出来，才让它自动合并。
- **审批裁判不能被改动本身改写**：每个 PR 都要过代码审查、安全审查、QA 和预览环境，最后由一个「风险裁判」决定能否批准；裁判拿到确切的 diff 和代码检出，可以自己构建和测试，但**它的规则从主分支读**，所以这次改动没法顺手改掉评判自己的规则。
- **两个每天 / 每周自动跑的学习循环**：每周挖一遍审查评论，找出作者真的照着改了的那些，写进审查指南；每天分析回滚、热修复、新的线上报错，追溯到引起它们的 PR。
- 数据：10 月某一周他们开发分支合并约 800 个 PR，99% 由 Droid 写、全部由 Droid 审；52% 的 PR 来自 workstream 自动接单，修 Slack 里 bug 报告的那个 workstream 每周合并 53 个，修不稳定测试的每周约 40 个。
- 他的最后一问：**你能叫出并追踪你的「信号」吗？**（Slack 里的 bug 报告、失败的 CI、报错激增、没人认领的工单。）把它们写下来，挑最浪费你时间的一个，从 L1 开始交给 agent。
- 他们放弃过一个方案：一开始用强规则把 agent 组成 DAG（有向图），太死板、太贵、不通用，后来改成编排者自己决定怎么分派，指令很短：「先委派，给每个 agent 一块负责区域」。

- 原文：[Earning Autonomy: From Missions to Workstreams](https://www.youtube.com/watch?v=PEkRWqhBbl4)，作者 Luke Alvoeiro（Factory），AI Engineer Code Summit；[AI Engineer 的推荐帖](https://x.com/aiDotEngineer/status/2131762572680741052)

```
请为这个仓库计算「无悔合并率」（regret-free merge rate：合并后在观察期内从未被回滚、也没有专门的补修提交的 PR 占比），并把 agent 写的和人写的分开统计，作为决定「哪些类型的改动可以给 agent 更多自主权」的依据。只读 git 历史和 PR 数据、只新增脚本和报告，不要改任何已有代码。
步骤：
1. 先确认仓库的主分支名、合并方式（merge commit / squash / rebase）以及能不能用 gh 等工具读 PR 数据，不要猜；把确认过程的命令和输出贴出来。
2. 定义「agent 写的 PR」的识别规则（例如提交信息里的 Co-Authored-By、bot 作者、分支前缀、PR 标签；以仓库里实际存在的痕迹为准），把规则写清楚并抽 5 个样本人工核对给我看。
3. 定义「后悔」：a) 被 revert；b) 合并后 N 天内（默认 14 天，可配置）有提交信息里出现 fix/hotfix/修复 且改动了同一批文件的后续提交；c) 关联了线上报错或 bug 工单（如果仓库里能查到）。每条规则写明局限和可能的误判。
4. 写一个可重复运行的脚本（放在 scripts/ 下，语言跟随仓库现有脚本），统计最近 90 天：总 PR 数、agent / 人工各自的无悔合并率、按目录或改动类型（文档、测试、依赖升级、业务代码）分桶的结果。
5. 输出 docs/agent-ops/regret-free-merge-rate.md：结果表、每个「后悔」样本的 PR 编号或 commit hash、以及「哪些分桶里 agent 已经不比人差、可以考虑少一道人工关卡；哪些还不行」的建议（建议必须引用表里的数字）。
验收：脚本路径和运行命令；原始输出；抽样核对记录；报告内容。不要编造数字，数据不足就明确写「样本不足」。
最后用 markdown 链接写出参考原文和作者：[Earning Autonomy: From Missions to Workstreams](https://www.youtube.com/watch?v=PEkRWqhBbl4)，Luke Alvoeiro（Factory）。
```

相关已收录做法（复盘返工 / 回滚的共同根因）：[知识站 Prompt：复盘返工/回滚的共同根因，沉淀成规则、自动化或 Skill](https://kb.tapiro.app/prompts/kz-retro-to-rules/)

## 2. Ray Myers《Dark Factory Considered Harmful》：「不看代码」不是目标；机器人负责找明显 bug，人读代码看设计和可维护性

一句话要点：Ray Myers（播客 The Coding Agency 主理人）在 AI Native Dev 的演讲（12-12 上传，字幕全文已读）是和第 1 条相对的另一面。他的观点：

- **「我能写 500 行的 PR，所以必须能合 500 行」不是目标**，代码库长得快也不是目标；审查瓶颈是真的，但它只是症状。真正的风险是长期效果：离细节越远，你越理解不了自己改动的后果。
- 「暗灯工厂」这个说法在他看来是被夸大传播的：最早那篇博客没有实证；之后半年几乎所有文章都在引同一个 3 人团队（StrongDM）；现实里「熄灯生产」的工厂也只有几十家。
- 借丰田生产方式：大野耐一说**过度生产是最糟糕的浪费，因为它会掩盖其他所有浪费**。agent 生成的海量代码看起来很像过度生产。借《目标》（Goldratt）：只宣布「人审是瓶颈」还不算约束理论，目标是让整个系统有产出，而不是让机器人本身显得高效。
- 他赞同 Liz Fong-Jones 的分法：**「我不再为了找明显的 bug 读代码了，机器人很擅长；但我仍会为了设计、可维护性和可读性读代码。」**「少读代码 + 一套具体的办法」可以是好建议，「别读代码」本身是坏建议。
- 他也引用了今日概念的论文，并提到 Dex Horthy（HumanLayer）试过全「暗灯」后推倒重来。
- 同期 HN 有个讨论《Ask HN: Why doesn't Anthropic ship a software factory?》（约 84 分、116 条评论），评论区大多持怀疑态度，tptacek 的看法是 Anthropic 更关心模型能一次做成什么，而「工厂」是外壳活儿。可以对照着看。

- 原文：[Dark Factory Considered Harmful](https://www.youtube.com/watch?v=iS8NbFAcGYA)，作者 Ray Myers（The Coding Agency），AI Native Dev；讨论：[Ask HN: Why doesn't Anthropic ship a software factory?](https://news.ycombinator.com/item?id=50859956)，发帖人 memjay

```
请帮我把这个仓库的代码审查分成两层：「交给机器检查的」和「人必须读的」，并检查最近的改动有没有「过度生产」。只新增文档和报告，不要改业务代码、不要改 CI。
步骤：
1. 先读仓库现有的审查相关配置（CI、lint、类型检查、测试、PR 模板、CODEOWNERS、AGENTS.md / CLAUDE.md 里的审查规则、已有的审查 bot 配置，以实际存在的为准），列出「已经由机器自动检查的项目」，每项附文件路径和实际运行命令（先读仓库确认命令，不要猜）。
2. 写 docs/review/human-review-focus.md：人读代码时只看机器查不出来的东西，至少覆盖：设计和模块边界是否合理、是否引入新的公共接口或数据格式（一旦发布就难改）、是否有更简单的做法、命名和可读性、改动是否超出任务范围。每一项写成可勾选的问题，并配一个本仓库里的真实例子（文件路径或 commit hash）。
3. 统计最近 30 个合并的 PR 或提交（先确认主分支名）：每个的新增 / 删除行数（业务代码和测试分开）、对应的任务描述；找出「新增行数明显多于任务需要」的前 5 个，逐个说明哪些代码可能是多余的（重复实现、没被调用的函数、已有工具没复用），附文件路径和行号。
4. 在报告末尾给出 3 条以内的建议，说明怎样让人既少读代码、又不失去对系统的理解。
验收：两份文档内容；第 1 步的命令输出；第 3 步的统计表和 5 个例子的证据。
最后用 markdown 链接写出参考原文和作者：[Dark Factory Considered Harmful](https://www.youtube.com/watch?v=iS8NbFAcGYA)，Ray Myers；[Ironies of Automation](https://ckrybus.com/static/papers/Bainbridge_1983_Automatica.pdf)，Lisanne Bainbridge。
```

## 3. OpenAI 新版提示词建议：换了新模型，先把 AGENTS.md 和提示词里的宽泛指令一条条删掉，在同一批任务上对比

一句话要点：OpenAI 随 GPT-6.3 Astra 更新了官方文档里的「Prompting best practices」，第一段就是做减法：**从现有提示词开始，把关于格式、代码风格、前端设计的宽泛要求一条一条拿掉**（例如应用只需要一行状态更新，就删掉「总是附上总结和下一步」），保留应用真正依赖的约定和输出格式；**每改一处都用生产环境的推理设置在同一批任务上对比**。需要调某种行为时，文档给了 Codex 系统提示里的 5 段原文可以照抄：独立判断（被质疑时按道理评估，对就坚持、不确定就继续查、错了就指出具体错处）、完成任务（做法受阻就在范围内换个做法继续，部分受阻就先做完其余的并说明）、进度更新（约每 60 秒一句）、替别人写（区分「帮你写的背景」和「该出现在消息里的内容」）、代码动画。Codex 团队的 Eric Lim 发帖（约 1070 收藏）总结成四条：回头检查 AGENTS.md 和现有提示词，**删掉为旧模型攒下来的多余指令，但保留重要的架构约定和安全边界**；写清结果、约束和验收标准，把实现方式留给 agent；鼓励它质疑你的假设；日常任务先用中等推理强度。和 12-09 讲的「松绑」、12-04 的「消融实验」是同一个方向，这次是官方给的具体做法。（这里只取做法，不讲模型本身。）

- 原文：[Using GPT-6.3 · Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices)，作者 OpenAI；[A few tips for getting the most out of 6.3 Astra](https://x.com/ericlim/status/2131515954270236760)，作者 Eric Lim（OpenAI）

```
请给这个仓库的 agent 指令文件做一次「换模型后的大扫除」：逐条删掉宽泛、过时的指令，用同一批任务证明删了不变差。不要一次性大改，每次只删一条。
步骤：
1. 找出仓库里所有给 agent 看的指令文件（AGENTS.md、CLAUDE.md、各级子目录里的同类文件、.cursor/rules、skills 的 SKILL.md、自定义提示词文件等，以实际存在的为准），逐条编号列出其中的指令。
2. 把每条指令分成三类并说明理由：A) 应用真正依赖的约定（架构约定、输出格式、安全边界、权限限制）——保留；B) 宽泛的风格或格式要求（如「总是附上总结」「写简洁优雅的代码」「用最佳实践」）——候选删除；C) 看起来是为了纠正旧模型某个毛病而加的（加重语气、重复强调、具体到某次事故）——候选删除，并尽量从 git log / blame 找到它当初加进来的提交和原因。
3. 先确认仓库的测试 / lint / 构建命令（读配置确认，不要猜）。从仓库最近的 issue、提交或 TODO 里挑 3–5 个小而真实的任务作为固定对照集，写下每个任务的验收标准。
4. 对 B、C 类每条候选：在单独分支或工作区里只删这一条，用相同模型和推理设置跑对照集（或在你能做到的范围内模拟：说明你实际怎么跑的），记录是否通过验收、改动行数、有没有违反 A 类约定。变差就恢复这一条并记下证据。
5. 输出 docs/agent-ops/instruction-cleanup.md：每条指令的分类、处理结果和证据；最终精简后的指令文件 diff；删除前后的字数 / token 估算对比。
验收：分类表；每条删除的对照结果；最终 diff；没有删掉任何 A 类指令的说明。
最后用 markdown 链接写出参考原文和作者：[Using GPT-6.3 · Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices)，OpenAI；[A few tips for getting the most out of 6.3 Astra](https://x.com/ericlim/status/2131515954270236760)，Eric Lim。
```

同一做法已收录：[知识站 Prompt：给 AGENTS.md / skills「减肥」：能写成代码、类型、lint、测试的规则就别留成文字，剩下的用盲评消融实验证明它值得占上下文](https://kb.tapiro.app/prompts/poteto-agent-text-to-code-audit/)

## 4. MiniMax Code 的 Ronny He：外壳是实验科学，通过率没变不代表改动白做，要同时看 token、请求数和轨迹

一句话要点：Ronny He（MiniMax Code 研发负责人、DeerFlow 共同作者）在 X 发长文《A Harness Isn't a Wrapper. It's an Experimental Science.》（12-12）。他们把同一个模型放进 8 套主流外壳，用同一个自动评分器跑同样的 230 个任务：前六名分数挤在 1.31 个百分点以内，MiniMax Code 57.59%、Claude Code 58.18%，差距没有统计显著性，但 MiniMax Code **每个任务少用 57.1% 的 token**（总量约 4.755B 对 11.092B）。这和 12-05 讲过的伯克利论文 HarnessTax 结论一致（外壳几乎不影响成功率，但很影响花费），是第二个独立来源。他更有用的是方法：

- **「程序化调用工具」（PTC，让模型写一段程序一次调多个工具）上线后分数几乎没变**，只看通过率会以为白做了，但请求次数和 token 明显下降。所以评估外壳改动不能只看通过率。
- **测试全绿也可能误导人**：通过之后还要看轨迹，有没有重复劳动、有没有丢掉约束。
- **每个外壳功能都是对模型的一次判断，换模型就要重新算**。他的做法：先测量，一次只改一处，看轨迹不只看测试，只留下经得起重复验证的改动。
- 他还提到：外壳本身太耗上下文，装一堆别人分享的插件后，偶尔才用的工具也会每轮占上下文，把整台机器拖慢。

- 原文：[A Harness Isn't a Wrapper. It's an Experimental Science.](https://x.com/Ronny_MiniMax/status/2131700243909529750)，作者 Ronny He（MiniMax）；中文转述：[@shao__meng](https://x.com/shao__meng/status/2131912536966709526)，meng shao；对照：[HarnessTax](https://arxiv.org/abs/2612.05657)，Melissa Z. Pan 等

```
我准备改这个仓库的 agent 配置（例如增删一个 MCP 服务器、一个 skill、一个子 agent、一条 hook，或改指令文件；具体改动我会写在下面，没写就挑最近一次配置改动来复盘）。请把这次改动当成一次对照实验来做，不要只看「测试过没过」。
本次改动：<在这里填写>
步骤：
1. 先读仓库确认：agent 配置放在哪些文件、测试 / lint / 构建命令是什么（读配置确认，不要猜）、能不能拿到会话日志或 token 用量（例如本地会话记录、CLI 的用量输出），把确认结果和证据路径列出来。
2. 选 3–5 个真实的小任务作为固定对照集（从最近的 issue、提交或 TODO 里挑），每个写清验收标准。
3. 定义要记录的指标：是否通过验收、总 token（或能拿到的最接近的成本指标）、模型调用 / 工具调用次数、耗时、改动行数；另外定义 2–3 个轨迹检查项：有没有重复做同一件事、有没有违反指令文件里的约束、有没有读了大量没用的上下文。
4. 改动前后各跑一遍对照集（条件允许就各跑 2–3 遍看波动），只改这一处，其他设置不变。如果你无法在当前环境里真跑 agent，就写出精确的运行步骤和记录模板，并说明哪些数据缺失。
5. 输出 docs/agent-ops/harness-experiments.md（追加一节，不覆盖已有内容）：改动描述、对照表、每个轨迹检查项的证据（日志片段或文件路径）、结论（保留 / 回退 / 需要更多数据），以及「如果换模型，这个结论需要重测」的提醒。
验收：对照表原始数据；轨迹证据；结论和依据。不要编造数字。
最后用 markdown 链接写出参考原文和作者：[A Harness Isn't a Wrapper. It's an Experimental Science.](https://x.com/Ronny_MiniMax/status/2131700243909529750)，Ronny He；[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)，Melissa Z. Pan 等。
```

## 5. Han Lee：给 MCP 服务器的每个工具加一个 `context` 参数，再加 `get_more_tools`、`feedback` 两个「空工具」和 `run_id`，让 agent 留下反馈

一句话要点：Han Lee 的博客《Designing MCP Servers for Agent Analytics》（12-05，Shreya Shankar 今早转发说「很喜欢把意图作为 MCP 工具参数的想法」）。问题：用 agent 的人能看到完整轨迹，但**提供 MCP 服务器的一方只看到一次次孤立的工具调用**，不知道 agent 为什么调、调了有没有用、为什么放弃。他的 4 个设计：

| 信号 | 回答什么问题 | 怎么收集 |
| --- | --- | --- |
| 意图 | agent 为什么调这个工具 | 每个工具加一个 `context` 参数（一两句话） |
| 缺口 | agent 想要但我们没有的工具 | 一个 `get_more_tools(description, context)` 空工具：只记录请求，回复「这个工具还没有，请用现有工具继续」 |
| 反馈 | 用 agent 自己的话说哪里不对 | 一个 `feedback(description, context)` 空工具 |
| 会话 | 哪些调用属于同一次任务 | 每个工具加 `run_id`，由入口工具发放（MCP 2026-07-28 规范已去掉连接级会话） |

由此能算：工具出错率、空结果率、同一 `run_id` 内的重试率（高说明参数说明或报错信息让 agent 困惑）、`context` 聚类、缺口请求聚类、常见工具调用序列。风险提示也很实在：`context` 要求短；agent 写垃圾内容也别拒绝调用，空泛的 `context` 本身就是信号（说明工具描述没讲清用途）；这几个自由文本输入都要当成可能的攻击输入，只当字符串处理、不执行、不渲染；埋点异步发送，不能让分析故障变成工具故障；在服务说明里写清记录了什么。

- 原文：[Designing MCP Servers for Agent Analytics](https://leehanchung.github.io/blogs/2026/12/05/agent-analytics-mcp-servers/)，作者 Han Lee；[Shreya Shankar 的转发评论](https://x.com/sh_reya/status/2131916008445407274)

```
请检查这个仓库里有没有自己实现的 MCP 服务器或给 agent 用的工具定义（MCP server、tool schema、function calling 定义、CLI 工具说明等，以实际存在的为准）。如果没有，只输出一段「未找到」的说明和你搜索过的路径，然后停止。如果有，请按 Han Lee 的「为 agent 分析而设计」思路做一次改造方案，并实现最小可用版本：
1. 列出所有工具：名称、参数、描述、返回格式，附文件路径。
2. 设计并实现：a) 每个工具新增可选参数 context（一两句话说明调用意图，描述要短）；b) 新增 get_more_tools(description, context) 和 feedback(description, context) 两个只记录、不执行任何操作的工具，返回固定提示（例如「已记录，该工具暂不存在，请使用现有工具继续」）；c) 如果有多次调用属于同一任务的情况，设计 run_id 的发放和传递方式（说明为什么需要或不需要）。
3. 埋点要求：异步记录，记录失败绝不能让工具调用失败；context / description 等自由文本只当字符串存储，不执行、不拼进命令、不未转义地渲染；在服务说明或 README 里写清记录了哪些字段。
4. 写测试覆盖：带 / 不带 context 都能正常调用；两个空工具只记录不产生副作用；记录模块抛异常时工具仍返回正常结果；恶意字符串（含引号、命令片段、HTML）被原样当文本保存。先读仓库确认测试命令再运行。
5. 写一个小脚本或文档说明怎样从记录里算出：工具出错率、空结果率、同一 run_id 内重试率、缺口请求列表。
验收：改动 diff；测试运行输出；隐私与安全说明的位置。
最后用 markdown 链接写出参考原文和作者：[Designing MCP Servers for Agent Analytics](https://leehanchung.github.io/blogs/2026/12/05/agent-analytics-mcp-servers/)，Han Lee。
```

## 6. poteto 的「对着 agent 群咆哮」清单：玩笑语气里是一套正经的验证做法，每个修掉的 bug 都变成永久的属性测试

一句话要点：poteto（约 4700 收藏、9000 赞）用游戏开发当例子写了一份半开玩笑的「超级霸主式提示」，去掉夸张语气，里面是几条能直接用的验证做法：**并行做 5 个版本留最好的、删掉其余**；放 1 万个无头机器人去「搞破坏」，直到它们穿墙、刷物品或把服务器弄崩，**把每次崩溃存成可重放的种子，直到 1 万个全部通过**；**找出循环里所有隐含的不变量（不能刷物品、不能卡死、不能出界），要么证明它们成立，要么交出反例**；**每个修掉的 bug 都变成永久的属性测试，下一轮就不可能再引入**；先压测到目标帧率再删一半代码且不弄坏任何东西；最后一句「别再跟我说『能用了』，我买 token 是让你知道问题在哪，把它跑起来，用实测证明」。后半段还列了几十个游戏设计术语，用来给 agent 指方向。和 12-11 的确定性模拟测试、11-12 的属性测试、11-28 的变异测试是同一套思路。

- 原文：[rageprompt like a super overlord](https://x.com/poteto/status/2131783153215766591)，作者 poteto

```
请在这个仓库里落实一条规则：「每个修掉的 bug 都要变成一个永久测试，最好是属性测试，让同类 bug 以后不可能悄悄回来。」先补最近的 bug，再把规则写进 agent 指令。
步骤：
1. 先读仓库确认测试框架、测试命令、是否已有属性测试库（如 fast-check、Hypothesis、proptest、QuickCheck 等，以实际依赖为准）。没有的话，说明引入哪个库最合适，但先不要安装，等我确认；本次先用普通测试实现。
2. 从 git log 里找最近 60 天提交信息含 fix / bug / 修复 的提交（先确认主分支名），列出每个修复：commit hash、改了什么、有没有配套测试。
3. 对没有配套测试的修复（最多挑 5 个最重要的），先写一个在「修复前的代码」上会失败、在当前代码上通过的测试，证明它真能抓住这个 bug（用 git stash 或临时检出旧版本验证，验证完恢复）。能抽象成不变量的（例如「任何输入都不会产生重复 ID」「序列化再反序列化结果不变」「金额永远不为负」），写成属性测试；不能的写成普通回归测试。
4. 在 AGENTS.md（或仓库现有的 agent 指令文件）里加一条简短规则：修 bug 时必须先写一个能复现的失败测试，修完后它通过；能写成不变量的优先写属性测试。规则不超过 3 行。
5. 运行全部测试并贴出输出。
验收：修复清单；每个新测试在旧代码上失败、新代码上通过的证据（命令和输出）；指令文件 diff；全部测试结果。
最后用 markdown 链接写出参考原文和作者：[rageprompt like a super overlord](https://x.com/poteto/status/2131783153215766591)，poteto。
```

## 7. Mario Zechner：最新模型照样会写出越来越大的一团面条，唯一的办法是在系统基本构件上下大功夫，逼 agent 用它们

一句话要点：Mario Zechner（pi 编程 agent 作者）说过去两个月做的系统设计决定比他一辈子都多。他的经验：最新的模型照样会提出「纸面上看着还行」的设计，但只要不是简单的增删改查应用，这些设计都很糟；模型会很乐意写出几十万行互相缠绕的模块，**因为上下文有限，它总是局部打补丁、全局搞乱**（他说不管什么技巧，包括 agent 群，都避免不了）。他找到的唯一办法：**花大量心思设计系统的基本构件（primitives），强迫模型使用它们**，「还是面条，但是手工面条」。他还说，什么都提前写好一大堆设计文档的「超级瀑布」也是坏主意，都经不起现实。他转发的 @holomer 的说法很好记：现在唯一的办法是给保龄球道装护栏，写好「金标准」测试结果，**让 agent 做错事变得不可能，至少很难受**。

- 原文：[sota still lures you in with designs that look ok at first glance on paper](https://x.com/badlogicgames/status/2131829794702516336)，作者 Mario Zechner；[make it repulsive for agents to do the wrong thing](https://x.com/badlogicgames/status/2131839867407483295)，Mario Zechner 引用 [@holomer_](https://x.com/holomer_/status/2131838057813098647)

```
请找出这个仓库最核心的 3–5 个「系统基本构件」（例如数据访问层、状态管理、网络请求封装、错误处理、日志、权限检查、任务队列等，以仓库实际存在的为准），并检查 agent 和人有没有绕开它们自己另写一套；然后把「必须用这些构件」变成机器能检查的规则。
步骤：
1. 读仓库结构和关键模块，列出候选的基本构件：名称、所在文件、对外接口、一句话职责。说明你为什么认为它是核心（被多少处调用，附 grep 命令和结果）。
2. 对每个构件，搜索绕开它的写法（例如直接调用底层库、复制粘贴一份类似实现、绕过统一的错误处理），列出每一处的文件路径和行号，并按「明显违规 / 可疑 / 合理例外」分类。
3. 选一个违规最多的构件，设计一条自动检查（优先用仓库已有的 lint 工具写自定义规则或禁止某些导入；没有合适工具就写一个简单的检查脚本），对现有违规先建一个只许减少不许增加的忽略清单，不要一次性全改。
4. 在 AGENTS.md（或仓库现有的 agent 指令文件）里加不超过 5 行：列出这几个基本构件和它们的入口文件，说明「新代码必须通过它们实现，如需绕开先说明理由」。
5. 运行 lint / 测试（先读配置确认命令）并贴出输出，证明新规则能抓到一个故意写的违规示例（示例验证完删除）。
验收：构件清单与调用统计；违规清单；新检查规则的 diff 和抓到违规的输出；指令文件 diff。
最后用 markdown 链接写出参考原文和作者：[Mario Zechner 的帖子](https://x.com/badlogicgames/status/2131829794702516336)，Mario Zechner；[@holomer_ 的回复](https://x.com/holomer_/status/2131838057813098647)，holomer。
```

同一做法已收录（把规则变成代码 / lint / 测试）：[知识站 Prompt：给 AGENTS.md / skills「减肥」：能写成代码、类型、lint、测试的规则就别留成文字……](https://kb.tapiro.app/prompts/poteto-agent-text-to-code-audit/)

## 8. Composio 的 Karan Vaidya：部署后自动盯梢的 agent 群，一个 agent 只看一块，可疑的立刻叫人，其余排队等早上

一句话要点：Karan 是 Composio 联合创始人兼 CTO，演讲《What It Takes to Run a Company on Agent Swarms》（AI Engineer Code Summit，12-13 上传，字幕已读前半部分）。他说 coding agent 之所以能接近自主，是因为有单一仓库装上下文、有测试能自检、有 git 历史、有代码审查、能回滚；而公司里其他工作分散在上百个应用里，几乎没法验证也没法撤销。他们所有 agent 群都是同一个套路：**触发（定时，例如每 30 分钟；或事件，例如每次部署）→ 按「监控面」分派，一个 agent 只负责一块（日志、云审计日志、报错……），避免注意力打架 → 判断 → 把发现报给对应负责人**。安全方面：每 3 小时读 CVE、厂商公告、事故复盘，发现和自家技术栈相关的就在 Slack 叫负责人；每 30 分钟扫各类审计日志，**真可疑的立刻呼叫人，不太可疑但值得看的放进队列，第二天早上统一发出**，人不用半夜醒。运维方面：他说约 70% 的事故来自生产变更（部署、环境变量、配置），所以每次变更都触发 agent 群去看报错和异常的模式有没有变化，必要时在 Slack 线程里建议负责人回滚。

- 原文：[What It Takes to Run a Company on Agent Swarms](https://www.youtube.com/watch?v=UexsaUJzmjg)，作者 Karan Vaidya（Composio），AI Engineer Code Summit；[AI Engineer 的推荐帖](https://x.com/aiDotEngineer/status/2131841525646602457)

```
请为这个仓库设计一份「部署后自动检查」方案，让 agent 在每次部署或配置变更后检查有没有出问题的苗头，并按严重程度决定「立刻叫人」还是「排队到第二天」。本次只写方案和一个可本地运行的最小脚本，不要接入任何真实的告警或消息渠道，不要修改部署配置。
步骤：
1. 先读仓库确认：怎么部署（CI/CD 配置、部署脚本）、有哪些可观察的数据源（日志、错误监控、健康检查接口、指标；以仓库里实际配置的为准），以及哪些属于「生产变更」（代码部署、环境变量、配置文件、依赖升级）。每项附文件路径。
2. 按「一个检查者只看一块」的原则，把数据源分成若干监控面，每个监控面写清：看什么、和部署前比什么（例如报错种类和频率、新出现的异常类型、健康检查失败）、什么情况算「立刻叫人」、什么算「记入早上的队列」、什么可以忽略。
3. 写 docs/agent-ops/post-deploy-watch.md：触发方式、监控面表格、分级规则、每次检查的输出格式（发现、证据链接或日志片段、建议动作、对应负责人或 CODEOWNERS）、以及「检查本身坏了谁会发现」的兜底（例如检查没按时产出就报警）。
4. 写一个本地可运行的最小脚本（放在 scripts/ 下，语言跟随仓库），能读取一段部署前和部署后的日志或报错样本（没有真实数据就用你构造并标明是样本的数据），输出分级结果。附测试或示例运行输出。
验收：方案文档；脚本和运行输出；明确列出哪些部分需要接入真实系统、目前没做。
最后用 markdown 链接写出参考原文和作者：[What It Takes to Run a Company on Agent Swarms](https://www.youtube.com/watch?v=UexsaUJzmjg)，Karan Vaidya（Composio）。
```

## 扫描记录

- **X 列表「Agent 工程」**：拉了 2 页共约 190 帖（2026-12-12 08:43 → 2026-12-13 08:56，Asia/Kuala_Lumpur）。一大半是 GPT-6.3 Astra 做的 3D 场景、视频（宝玉、Martin Casado、Simon Willison 等），属于模型新闻，未收；只取了 OpenAI 官方提示词建议里「删指令」这部分做法（第 3 条）。收进简报：poteto 咆哮清单（第 6 条）、Mario Zechner（第 7 条）、AI Engineer 推荐的 Luke Alvoeiro / Karan Vaidya 演讲（第 1、8 条）、meng shao 转述的 Ronny He 长文（第 4 条，已读英文原文）、Shreya Shankar 转发的 Han Lee 博客（第 5 条）。看过未单列：
  - Shreya Shankar 长帖：她和学生让 AI 写 RFC 和 PR，但很难判断 AI 的提议和自己的意思是否一致，她觉得系统课应该教「怎么和 AI 建立共同基础（common ground）」，正在试「一个 AI 尽量全面列想法、另一个 AI 过滤掉和我们出发点不一致的想法」。还在摸索，没有成型做法，先记下。
  - Thorsten Ball：「PR 已经是表演了」「也许更多在生产环境开发反而更安全」，只有一句话。
  - meng shao 转述 ChatGPT Learn 的「Long-running work」文档：目标写成结果、约束、验证三件事；和 12-05 的 BDD、本期第 3 条重合，未单列。
  - meng shao 转述 Claude Code Bash 沙箱文档（11-25 已讲过沙箱概念）。
  - AI Engineer 推荐 Owen Kephart（Vercel）工作坊：简单的 agent 回合在轻量函数里跑，有代码要执行时才唤醒沙箱；字幕已拿到但没细读，未收。
- **AI Engineer / AI Native Dev / InfoQ 频道**：读了 Luke Alvoeiro（PEkRWqhBbl4）、Ray Myers（iS8NbFAcGYA）字幕全文，Karan Vaidya（UexsaUJzmjg）字幕前半部分；Owen Kephart（8ySD9XA19_Y）、Jeffrey Pinner（Exa，4P4T9fvAsmA）、Ankit Mathur（Databricks，1KedACPCONk）字幕已拿到未细读；InfoQ 新视频都是 1 分钟左右的短片段，跳过。
- **Hacker News**（近 2 天，按分数）：只有《Ask HN: Why doesn't Anthropic ship a software factory?》（84 分）和主题相关，放在第 2 条；其他高分帖是开源模型立法争议、Claude 用自造语言隐藏思考、Anthropic 预训练对齐研究、像素风游戏，不是工程做法。
- **GitHub 搜索**（12-11 后新建、按星数排序，以及 claude-code 高星且近期有推送）：新仓库多是视频生成、量化交易类 skill 和 Astra 作品合集，星数都不高；有几个小仓库方向值得留意但还太新（如把 AGENTS.md 里的文字规则转成 hooks / CI 的 rules-to-gates、检查 AGENTS.md 里失效链接和脚本的 guidedelta，都只有 1 星），不收。
- **插件市场**：claude-plugins-official 12-11 16:27（UTC）之后没有新提交；openai/plugins 12-11 中午之后无新增。
- **X 关键词搜索**（中英文）：英文高收藏帖多是仓库合集；HarnessTax（12-05 已讲）、MergeReady-Bench（12-02 已讲）又被转述，不重复；中文帖多是 Claude Code 2.1.345 的「工作流断点续跑」和 context-mode 插件推广，未收。

## 来源变动

- **加入 X 列表「Agent 工程」**：Han Lee（[@HanchungLee](https://x.com/HanchungLee)，user_id 15291497）。理由：12-11 被 Hamel Husain 推荐、12-13 被 Shreya Shankar 转发评论，两个不同的高信号来源；博客持续产出 agent 评测、skills、MCP 设计类长文（最新 12-05，已读全文）。已用 `add_lists_member` 加入并用 `get_lists_members` 核实（列表现为 42 人）。
- 移出：无。

## 本期去重用源链接（机器可读）

- https://ckrybus.com/static/papers/Bainbridge_1983_Automatica.pdf
- https://blog.acolyer.org/2020/01/08/ironies-of-automation/
- https://www.youtube.com/watch?v=PEkRWqhBbl4
- https://x.com/aiDotEngineer/status/2131762572680741052
- https://www.youtube.com/watch?v=iS8NbFAcGYA
- https://news.ycombinator.com/item?id=50859956
- https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices
- https://x.com/ericlim/status/2131515954270236760
- https://x.com/Ronny_MiniMax/status/2131700243909529750
- https://x.com/shao__meng/status/2131912536966709526
- https://leehanchung.github.io/blogs/2026/12/05/agent-analytics-mcp-servers/
- https://x.com/sh_reya/status/2131916008445407274
- https://x.com/poteto/status/2131783153215766591
- https://x.com/badlogicgames/status/2131829794702516336
- https://x.com/badlogicgames/status/2131839867407483295
- https://x.com/holomer_/status/2131838057813098647
- https://www.youtube.com/watch?v=UexsaUJzmjg
- https://x.com/aiDotEngineer/status/2131841525646602457
- （看过未收）https://x.com/sh_reya/status/2131895439134003626 、https://x.com/thorstenball/status/2131890468204302565 、https://x.com/shao__meng/status/2131553715945677151 、https://x.com/shao__meng/status/2131589932301066322 、https://x.com/aiDotEngineer/status/2131871732365504790 、https://www.youtube.com/watch?v=8ySD9XA19_Y
