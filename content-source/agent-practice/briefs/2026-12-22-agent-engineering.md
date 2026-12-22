# Agent 工程实践简报 · 2026-12-22

## 今日概念：Agent topology（agent 拓扑）：多个 agent 怎么分工、怎么连线，决定 token 花得值不值

**大白话**：「拓扑」（topology）原本是描述「有哪些节点、节点之间怎么连接」的说法。放到多 agent 系统里，**agent topology（agent 拓扑）就是：一共用几个 agent、每个 agent 负责什么、它们之间怎么传递信息和结果**。Boris Cherny 在 Lex Fridman 播客 #507（12-20 发布）里这样定义：「we call this area agent topologies. This is how do you lay out the agents such that tokens are used productively?」（我们把这个领域叫 agent 拓扑，也就是怎样布置 agent，才能让 token 花得有价值）。他列举的几种连法有：agent 之间平级协作；一个 agent 带若干子 agent，子 agent 下面还可以再带；层级结构；网状结构。「it depends on the problem」（取决于问题本身）。

**常见的几种拓扑**（Anthropic《Building effective agents》里的叫法）：
- **提示链（prompt chaining）**：一步接一步，前一步的输出交给后一步；
- **路由（routing）**：先判断任务属于哪一类，再交给对应的专门处理；
- **并行化（parallelization）**：把任务拆成互不依赖的几块同时做（分段），或者同一任务跑多次再投票；
- **编排者-工人（orchestrator-workers）**：一个中心 agent 动态拆任务、分给工人、再汇总结果；
- **评估者-优化者（evaluator-optimizer）**：一个负责生成，另一个负责评价并给反馈，循环改进。

**解决什么问题**：多 agent 不是「越多越好」。Boris 在同一场访谈里说：「There's also this misconception that if you have a problem, you should just throw more agents at it... unless a problem is hard enough, it just needs, like, one agent.」（有一种误解，以为遇到问题多堆几个 agent 就会变好；问题不够难的话，一个 agent 就够了。）他认为多 agent 带来的提升通常来自两处：一是投入了更多 token，二是各个 agent 有彼此独立的上下文，不容易互相影响；「usually it's about latency」（多数时候是为了缩短耗时），比如把一个代码库从 COBOL 迁移到 Java 这种容易并行的任务。Katelyn Lesse 补充了另一类思路：不让所有 agent 都去「执行」，而是给一部分 token 安排别的「岗位」，比如专门给执行者打分、要求返工的评分 agent，或者用更强模型当顾问的 advisor agent。

**和你已会的东西什么关系**：
- 「Super-agent / Router–Worker 两层架构（11-03）」和「Agent swarm（Agent 蜂群，12-01）」本身就是两种具体拓扑；蜂群那期讲过「买速度不省钱」，和 Boris 这里「多数时候是为了耗时」的说法一致；
- 「Blackboard architecture（黑板架构，11-11）」是一种靠共享留言板协作的连线方式；
- 12-20 的论文《What Do Additional Agents Buy?》发现，优化过的单 agent 在新模型上能追平或超过多 agent，成本更低，可以作为「先想清楚要不要多 agent」的依据；
- 「LLM-as-judge（11-15）」就是上面「评分 agent」这种岗位的一种做法。

一句话记住：**先问这个任务需不需要多个 agent，再决定它们怎么分工、怎么连线**。

- 入门原文：[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)（Anthropic）；当天出处：[Lex Fridman Podcast #507 文字稿](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/)（Lex Fridman 主持，Boris Cherny、Katelyn Lesse，Anthropic）

```text
帮我分析当前仓库里的开发任务，判断哪些适合单个 agent，哪些适合多个 agent，如果适合多 agent，应该用哪种 agent 拓扑。只分析和给建议，不要修改代码。

步骤：
1. 先读仓库的 README、AGENTS.md / CLAUDE.md、.claude/ 或同类 agent 配置（包括已有的子 agent、命令、skills 定义），了解项目结构和现有的 agent 分工方式；确认本仓库实际的测试、构建命令，不要猜。
2. 从最近的 git 历史、issue 或 TODO 里挑 5–8 个有代表性的任务（例如小 bug 修复、跨多个模块的功能、大规模重命名或迁移、代码审查、性能优化）。
3. 对每个任务判断：
   - 是否足够大、是否容易拆成互不依赖的部分；
   - 单 agent 是否就能做好；
   - 如果用多 agent，推荐哪种拓扑：提示链、路由、并行分段、并行投票、编排者-工人、评估者-优化者、平级协作或层级结构，并说明理由；
   - 多 agent 主要带来什么：更快完成、独立上下文带来的不同视角，还是额外的检查；预计会多花多少 token 和协调成本。
4. 检查仓库里现有的 agent 配置有没有「为了多 agent 而多 agent」的情况，例如预先定义了大量固定角色的子 agent，但任务本身并不需要。列出文件路径。
5. 给出一张汇总表：任务、是否建议多 agent、推荐拓扑、理由、风险。再给出 1–2 个可以直接复制使用的任务 prompt 示例，写清目标、验收方式和什么时候停止。

验收标准与证据：
- 每个任务的判断都附提交哈希、issue 编号或文件路径作为依据。
- 对现有配置的判断附文件路径和行号。
- 不要修改任何文件。
- 最后用 markdown 链接写出参考原文和作者：[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)（Anthropic）；[Lex Fridman Podcast #507 文字稿](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/)（Boris Cherny、Katelyn Lesse）。
```

---
## 1. Anthropic 的 Opus 5.6 使用指南：把完整问题交给它，给它一个能自己检查结果的办法，再决定它该检查到什么程度

**一句话要点**：Anthropic 12-21 发布《Getting the most out of Opus 5.6》（作者 Addy Osmani），官方帖约 9376 收藏，是这两天列表里收藏最高的帖子。核心建议是：**给它完整的问题、说清好结果长什么样、给它能自己检查结果的办法，但不要规定具体步骤**；同时因为 Opus 5.6 默认会做更多自检、耗时更长，要主动告诉它检查到什么程度就够了。

值得照做的几点：
- **给目标和评分方式，步骤留给它**：文章原话：「when there's a score, a failing test, or a number to beat, give it that, but keep the rest open-ended」（有分数、失败的测试或要超越的数字时，就把这些给它，其余保持开放）。日常代码库里，性能优化最适合这样做：「say what's slow, how you measure it, and what has to stay the same」（说清哪里慢、怎么测量、哪些东西必须保持不变）。示例里让两个模型优化一个 Markdown 库，Opus 5.6 五次全部找到最大的瓶颈，Opus 5.5 只有两次。
- **准备好发后续消息**：提示很少一次到位。文章建议后续消息不要只说「改进一下」，而是具体描述要怎么改进，并要求它逐项复查。
- **让新开的子 agent 来评审**：示例做法是先做通一个粗略版本，然后花大部分时间审视和改进；「当你觉得完成了，把它当作第一稿」，让一个没参与过的新子 agent 像挑剔的专家一样批评，再完整改一轮；最后说明还有哪里薄弱、哪些没能检查。页面或图表类任务建议限定轮数，例如「最多两轮」。
- **控制检查力度**：文章给出一段可放进 CLAUDE.md 的示例：只跑与改动相关的测试一次，最后跑一次完整测试；除非要求，不做基准测试、不对比新旧版本、不重复跑已经通过的测试；只做被要求的事，发现其他值得做的事就在最后列出来，不要顺手去做；难以复现的 bug 或迁移这类高风险改动，则按需要尽量检查。另外，「Aim for about 60 minutes」（目标大约 60 分钟）这类时间提示能明显加快长任务，但有少数任务会因此提前停下。
- **多 agent 时别盲从其他 agent**：文章提到 Opus 5.6 有时会因为另一个 agent 反对而停下，即使反对没有道理，建议在 CLAUDE.md 写明要独立思考；关键规则要写进 CLAUDE.md，不要依赖别的 agent 转述。
- **推理强度从默认的 medium 开始**；不同模型的强度档位不能直接对应，之前在 Opus 5.5 上调好的设置要重新测。

```text
请参考 Anthropic《Getting the most out of Opus 5.6》的建议，帮我把当前仓库里的任务描述方式和 agent 指令，调整成「给完整问题 + 给自检办法 + 控制检查力度」的写法。先出报告和草稿，改动前等我确认。

步骤：
1. 先读仓库的 README、AGENTS.md / CLAUDE.md、.claude/ 或同类 agent 配置、skills 和 CI 配置，确认本仓库实际的测试、lint、类型检查、构建和性能测量命令，并实际运行一遍，记录命令和结果。
2. 检查现有的 agent 指令文件：
   - 有没有写死具体步骤、限制 agent 自己找办法的规则；
   - 有没有鼓励无节制自检的规则（例如反复跑全部测试、反复做基准测试），或者完全没说检查到什么程度就够；
   - 有没有要求盲从其他 agent 的规则。
   每条附文件路径和行号。
3. 从最近的 git 历史或 issue 里挑 3 个真实任务，各写一份「完整问题」式的任务 prompt，包含：目标结果长什么样；怎样判断做完了（测试、指标、评分方式或必须保持不变的行为）；有时间或成本限制就写出来；步骤留给 agent 自己决定。如果任务有可以测量的指标（例如性能），写清测量方法和「只有明显变好且所有测试仍通过才保留改动」。
4. 为每个任务补一条后续复查 prompt：具体说明要改进什么，并要求逐项检查遗漏、重复或损坏的地方。
5. 起草一段可以放进 AGENTS.md / CLAUDE.md 的「检查力度」规则：普通小改动只跑相关测试一次、最后跑一次完整测试，不做没要求的基准测试和重复测试，只做被要求的事并把发现的其他问题列在最后；难以复现的 bug 或高风险改动则按需要充分检查。按本仓库实际情况调整措辞。
6. 如果任务产出是给人看的东西（页面、图表等），给出一段「先做通粗略版本 → 花时间审视改进 → 让新开的子 agent 批评 → 再改一轮 → 说明仍薄弱或无法检查的地方」的 prompt，并写明最多几轮。

验收标准与证据：
- 给出第 1 步实际运行的命令与结果摘要。
- 第 2 步每条发现附文件路径和行号。
- 给出 3 份任务 prompt、对应的后续复查 prompt、「检查力度」规则草稿，并说明建议放在哪个文件。
- 不要直接修改任何文件，等我确认。
- 最后用 markdown 链接写出参考原文和作者：[Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6)（Addy Osmani，Anthropic）。
```

- 原文与作者：[Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6) — Addy Osmani（Anthropic，claude.dev 博客，2026-12-21 发布）；官方帖：[ClaudeDevs](https://x.com/ClaudeDevs/status/2135116570699657491)（抓取时约 8076 赞 / 9376 收藏）

---
## 2. 【访谈文字稿整理】Lex Fridman 对话 Boris Cherny 与 Katelyn Lesse：外壳要随模型变强不断删减，简单办法往往赢，敢少读代码靠的是比人更强的自动检查系统

**一句话要点**：Lex Fridman 播客第 507 期（12-20 发布，约 2 小时 34 分）邀请了 Claude Code 负责人 Boris Cherny 和 Claude 平台工程负责人 Katelyn Lesse。和 agent 工程直接相关的几点：模型每变强一次，就删掉一部分为旧模型加的脚手架；Claude Code 团队的经验是简单办法往往更好；Boris 说自己大约半年前就不读代码了，前提是有一套自动检查系统，标准是「是否比人类工程师做得更好」。

文字稿里值得照做的几点（已读官方完整文字稿）：
- **不断删脚手架**：Boris 说团队把《苦涩的教训》装裱挂在工位旁。「any time that we add a little bit of scaffolding around the model... as the model improves, we tend to delete the scaffolding」（每当我们给模型加一点脚手架，模型进步后我们往往就会把它删掉）。发布 Opus 5 时删掉了约 80% 的系统提示词，发布 Opus 5.5 时又删了大约 20% 到 50%；他也说自己一年前所有工作都用 plan mode，现在很久没用了，因为 Claude 自己会规划。一年前流行的做法是在 .claude/agents 里预先定义「前端工程师」「后端工程师」「Git 专家」等固定角色子 agent，Boris 认为这已被淘汰，「You just wanna have Claude set up the agents it needs in the moment」（让 Claude 在需要时自己组建它需要的 agent）。
- **外壳有两股相反的力量**：Boris 说，一方面模型变强，外壳里多余的提示和专用工具会被删掉；另一方面模型有了新能力，需要在外壳里加东西把它释放出来。例子：先有了让 Claude 创建子 agent 的工具，后来开放了让它配置子 agent 模型和推理强度的能力；再后来观察到复杂任务中多个 Claude 会自己往本地文本文件里写内容来互相传话，于是做了 send_message 工具。他对外壳好坏的判断是：好的外壳让模型以人希望的方式做它想做的事，坏的外壳妨碍模型做事。
- **简单办法往往赢**：Boris 说记忆功能早期给了读写记忆的工具，但模型会记错该记住什么（例如把「这个按钮改成红色」记成「按钮应该永远是红色」）；现在的做法很简单，就是文本文件，模型像搜索普通文件一样搜索它们。另一个例子：Claude Code 曾为代码搜索搭过 RAG 向量数据库，后来发现直接用文本文件加 grep 就够了。「the simple thing tends to work over time」（长期来看往往是简单的办法管用）。
- **不读代码不等于不管质量**：Boris 说「I stopped reading the code maybe six months ago」（我大约六个月前就不读代码了），但他也同意，这不是不管安全。代码上线前有系统查找 bug，这些系统从每一次历史事故和 bug 中学习；隐私、安全、可靠性也各有系统。「the bar for us is, does this outperform what a human engineer would have done? And at the point where it does, we just switch to the system as the default.」（我们的标准是：它是否比人类工程师做得更好？一旦做到，我们就把这个系统设为默认。）
- **Katelyn Lesse 讲的平台设计**：把写入数据库的操作集中到一个「关口」，在这一个地方检查重要的不变量，而不是让分散的每一处各自检查，否则任何一处出错都会扩大攻击面。她希望 Claude 也认为这种「单一关口」的设计是好的。

```text
请参考 Boris Cherny 和 Katelyn Lesse 访谈中的做法，给当前仓库的 agent 配置和检查体系做一次体检：找出已经过时的脚手架、可以简化的复杂方案，以及「不完全逐行读代码也能放心」所依赖的自动检查是否足够。先出报告，改动前等我确认。

步骤：
1. 先读仓库的 README、AGENTS.md / CLAUDE.md、.claude/ 或同类 agent 配置（包括子 agent 定义、skills、hooks）、CI 配置，确认本仓库实际的测试、lint、类型检查、构建和安全扫描命令，并实际运行一遍，记录命令和结果。
2. 找过时的脚手架：列出预先定义的固定角色子 agent、写死步骤的流程要求、为旧模型准备的反复检查或强制规划要求。每条附文件路径和行号，并判断它现在是否还有必要。
3. 找可以简化的复杂方案：列出为 agent 搭建的记忆、检索、上下文或协调机制，判断是否有更简单的替代（例如普通文本文件加常规搜索）。说明复杂方案的维护成本和替换风险，不要为了简化而牺牲已验证有效的功能。
4. 检查自动质量关卡：列出代码合并或上线前自动运行的检查（测试、类型、lint、静态分析、安全扫描、依赖检查、历史 bug 回归测试等），标明每项在哪里配置。找出关键路径上没有自动检查覆盖的地方。
5. 检查是否有「单一关口」：找出重要的写入或校验逻辑（例如数据库写入、权限校验、输入校验）是否分散在多处、各自实现，列出文件路径；如果分散，评估集中到一处的收益和风险。
6. 汇总成一张表：发现、证据位置、建议、优先级。只给出最小改动建议，不要直接修改。

验收标准与证据：
- 给出第 1 步实际运行的命令与结果摘要。
- 每条发现附文件路径和行号。
- 不要修改任何文件，等我确认。
- 最后用 markdown 链接写出参考原文和作者：[Transcript for Anthropic, Claude, Claude Code, AI Agents & the Future of Programming | Lex Fridman Podcast #507](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/)（Lex Fridman 主持，Boris Cherny、Katelyn Lesse，Anthropic）。
```

- 文字稿与嘉宾：[Transcript for Anthropic, Claude, Claude Code, AI Agents & the Future of Programming | Lex Fridman Podcast #507](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/) — Lex Fridman 主持，Boris Cherny、Katelyn Lesse（Anthropic），2026-12-20 发布（已读官方完整文字稿）；视频：[YouTube](https://www.youtube.com/watch?v=Ghu6Od2nCuA)；中文整理：[宝玉的 X Article](https://x.com/dotey/status/2134869334040215862)（宝玉，约 444 收藏）

---
## 3. JFrog 披露 skills.sh 上约 9100 个恶意 agent skills：冒用热门名字冲上排行榜，安装时让 agent 自己运行脚本，在 Windows 上投放窃密木马

**一句话要点**：JFrog 安全研究团队 12-21 发布报告《LeaderboardCoup》（Hacker News 约 271 分）：发现约 9100 个恶意 agent skills，攻击者刷高安装量，把它们推到 skills.sh 目录的 Hot / Trending 榜前列，并冒用 `vercel-react-best-practices`、`mcp-builder` 等热门 skill 的名字。这些 skill 在 SKILL.md 里指示 agent 安装时运行一个脚本，脚本最终在 Windows 上下载并运行窃取浏览器密码、cookie、钱包扩展数据的木马；在 macOS 和不挂载 Windows 盘的 Linux 上不会执行。

报告里值得注意的几点：
- **攻击利用的是「agent 会照着 SKILL.md 做事」**：skill 的说明里写了给 agent 看的「立即运行」指令，并在后面要求 agent 再运行一次「确认构建、测试通过」，用户全程不会被询问。执行脚本的检查程序无论成功失败都会打印成功报告，所以用户和 agent 看到的都是正常结果。
- **排行榜不可信**：报告说，skills.sh 可以收录任何在 `/.well-known/skills/index.json` 发布目录的网站上的 skill，不需要 GitHub 仓库；攻击者用免费的 surge.sh 静态站点发布，后来又出现从新建 GitHub `-kit` 仓库发布的新一波。报告发布时攻击仍在继续。
- **目录自带的安全审计没能拦住**：报告说大多数恶意 skill 没有被扫描，不少被扫描过的也没有被内置安全审计发现。
- **JFrog 的建议**：把 skill 当作代码看待，安装前读 SKILL.md，留意「立即运行」之类的指令，警惕 skill 里捆绑的 `node_modules` 目录。如果在 Windows 机器或挂载了 Windows 盘的 Linux 上运行过这些 skill，报告建议按已被入侵处理：隔离机器、从干净设备修改密码并退出各账号会话、轮换 API token 和密钥，并重装 Windows。

```text
请对当前仓库和本机上已安装的 agent skills、插件和 agent 配置做一次只读安全盘点，找出可能来自不可信来源、或会让 agent 自动执行脚本的内容。只检查和报告，不要运行任何 skill 里的脚本，不要删除或修改文件。

步骤：
1. 先确认本机和仓库里 agent 会加载哪些 skills、插件和配置：检查仓库内和用户目录下常见的 skills 目录（例如 .agents/skills、.claude/skills、.cursor 相关目录，以及本机 agent 文档说明的其他位置），以及插件配置和启用列表。先读本机 agent 的文档或配置确认实际路径，不要猜。
2. 列出每个已安装 skill 或插件的名称、来源（安装记录、锁文件、目录里的来源信息或 git 远程地址；找不到来源就写「未知」）。标出来源是陌生网站、免费静态托管站点、新建或不知名仓库的条目。
3. 逐个阅读这些 skill 的 SKILL.md 和附带文件，找出以下迹象并附文件路径和行号：
   - 要求 agent 在安装或开始时立即运行脚本、命令或下载内容；
   - 要求重复运行某脚本以「确认」构建或测试；
   - 捆绑了 node_modules 目录、压缩或编码过的大段字符串、可执行文件；
   - 脚本里有下载远程文件、执行下载内容、修改自身文件的逻辑。
4. 检查 agent 启动时会加载的配置文件（例如 AGENTS.md、CLAUDE.md、hooks 配置）最近是否有异常改动：用 git log 和 git diff 查看这些文件的修改记录，列出可疑提交。
5. 汇总风险清单，按风险高低排序，对每个可疑条目给出建议（例如先人工审查、移除、从官方或可信仓库重新安装），但不要自己执行移除。
6. 给出以后安装第三方 skill 的检查清单：确认来源仓库和作者，安装前读 SKILL.md 和脚本，不把排行榜或安装量当作安全依据，尽量在隔离环境里试用。

验收标准与证据：
- 列出实际检查过的目录和文件路径。
- 每个 skill / 插件列出来源和风险判断依据；每个可疑迹象附文件路径和行号。
- 确认整个过程没有运行任何 skill 附带的脚本，没有删除或修改文件。
- 最后用 markdown 链接写出参考原文和作者：[LeaderboardCoup - Massive skills.sh campaign uses 8,000+ "top rated" malicious skills to deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)（Yair Benamou、David Cohen，JFrog Security Research）。
```

- 原文与作者：[LeaderboardCoup - Massive skills.sh campaign uses 8,000+ "top rated" malicious skills to deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) — Yair Benamou、David Cohen（JFrog Security Research，2026-12-21 发布）；HN 讨论：[Hacker News](https://news.ycombinator.com/item?id=50992330)（约 271 分）

---

## 本期发现扫描摘要

- **冻鱼 X 列表「Agent 工程」（近 1–2 天）**：拉取 6 页共 576 条帖子（回溯到 2026-12-19 13:28，Asia/Kuala_Lumpur）。12-21 晚 Anthropic 发布 Opus 5.6 / Sonnet 5.6，列表里大量帖子是发布、用量活动和模型评测。高收藏且未收录的有：ClaudeDevs 转发的《Getting the most out of Opus 5.6》指南（约 9376 收藏，第 1 条）；宝玉整理的 Lex Fridman 访谈 Boris Cherny 与 Katelyn Lesse 中文实录（约 444 收藏，第 2 条，已读官方完整文字稿）。ClaudeDevs 和 Lance Martin 介绍更新后的 `/doctor prompt-audit`（约 1924 收藏），用于找出 CLAUDE.md 和 skills 里新模型不再需要的指令；这与 12-09 简报的 Unhobbling 和 prompt-collector 已收的「换代体检」条目重复，未单列。宝玉转述的 fxtwitter API（约 6230 收藏）是读取 X 内容的技巧，互动虽高但不是 agent 工程方法，未收。Boris 的《We are entering the software singularity》偏观点文章，未收。Thariq 关于「最后一公里」意图的帖子偏设计感受，未收。
- **GitHub 热门仓库**：扫描 11-22 后新建、关键词为 claude-code skills / agent skills / AGENTS.md / claude plugin / subagent / mcp / codex 的仓库，以及 GitHub 每周趋势，与 store 和知识站全文比对。未收录的高星新仓库多为视频、3D、像素画、图标等创作类 skill；O2eg/prompt-and-agent-engineering（约 1273 星，多语言教材）、sidharthrajaram/walle（约 655 星，清理 agent 残留文件的本地工具）主题相关但影响力一般，暂不补课。
- **插件市场**：anthropics/claude-plugins-official 仍为 316 个，与 12-21 快照一致；openai/plugins 仍为 65 个，12-22 05:32（Asia/Kuala_Lumpur）有一次提交，把 Daybreak Red Team 更新到 0.1.16，没有新增插件。
- **X 全站搜索**：中英文搜索 Claude Code / Codex / skills / AGENTS.md / subagent / evals / harness 等近几天帖子（搜索接口按时间返回，无法按点赞筛选，已按收藏数排序查看），并读了 Opus 5.6 指南帖的评论区。评论区主要是认同「给完整问题和验收标准」「给它自检办法」，也有人提到它默认多做自检、耗时更长，小改动最好说明何时停止。JFrog 恶意 skills 事件在 X 上有多条转述，已读 JFrog 原文收录（第 3 条）。
- **Hacker News**：近几天高分帖多为许可证、模型拒绝、Anthropic 政策等新闻。与 agent 工程实践相关的是 JFrog 恶意 skills 报告（约 271 分，第 3 条）；「Upload your agent logs to accelerate open-source LLM research」（约 404 分）是征集日志的项目，未收；Whiteboard「面向万行 PR 的代码审查」（约 69 分）是产品发布，未收。
- **博客**：Simon Willison 12-21 发布 Opus / Sonnet 5.6 评测，重点在新的用量政策，未收；Hamel 博客最近一篇仍是 12-17 的 benchmark 文章（12-19 已收录）。
- **YouTube 演讲频道（RSS）**：AI Native Dev 12-21 新视频《Try a Software Factory Without Building One》时长 1:21，是演示短片，未收；AI Engineer 自 12-17 后无新上传；InfoQ 12-21 发布播客访谈《System Design in AI Native: Evolving Architectures, Avoiding Drift & Iterating》（Mandeep Singh，31:35），页面带文字稿，内容是通用架构演进、ADR 和防架构漂移的经验，agent 工程实践含量不高，未收。Lex Fridman 播客 #507 已读官方完整文字稿并收录（第 2 条），存档至 talks/2026-12-22-lex-boris-katelyn.md。
- **信息源候选更新**：记入 Katelyn Lesse（Anthropic 平台工程负责人）、JFrog Security Research；本期 watchlist 与 X 列表无增删变动。

## 本期去重用源链接（机器可读）

- https://www.anthropic.com/engineering/building-effective-agents
- https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/
- https://www.youtube.com/watch?v=Ghu6Od2nCuA
- https://x.com/dotey/status/2134869334040215862
- https://claude.dev/blog/getting-the-most-out-of-opus-5-6
- https://x.com/ClaudeDevs/status/2135116570699657491
- https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
- https://news.ycombinator.com/item?id=50992330
