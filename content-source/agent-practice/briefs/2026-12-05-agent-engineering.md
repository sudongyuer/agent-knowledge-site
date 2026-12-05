# Agent 工程实践简报 · 2026-12-05

> 给冻鱼。窗口约 2026-12-04 09:00 → 2026-12-05 09:00（Asia/Kuala_Lumpur）。今天的主线是**「审查跟不上，就把审查拆开」**：agent 写代码的速度已经远超人看代码的速度，几家团队的做法都是：反复说的意见写成自动检查，PR 里交「为什么改、怎么算对、证据在哪」，而不是让人逐行读 diff。另外一篇伯克利的论文提醒：外壳（harness）越花哨，账单越贵，成功率却不一定更高。
>
> 今日概念是「BDD 与 Given / When / Then 验收标准」：用「在什么前提下、做了什么、应该看到什么」三句话写清楚一个行为。第 2、3 条的 Aviator 演讲直接用了这套写法。
>
> 今天有三条：
> 1. 伯克利和 Arena 的论文 HarnessTax：同一个模型放进 Claude Code、Codex、Pi 三种外壳，成功率差不多，花的钱最多差 5.1 倍。多花的钱大部分来自每次调用都要重发的系统提示和工具说明，其中包括从来没被调用过的工具。
> 2. Aviator 的 Ankit Jain 在 AI Engineer 的演讲（字幕已读）：把一年的代码评审意见挖出来，归纳出 64 条规则，其中 19 条改成了确定性脚本检查。Factory 的 Dex Horthy 也说了同样的做法：反复出现的意见写成 lint 规则。
> 3. 让 PR 好审：Aviator 说 PR 要交「意图、验收标准、决定、证据」；Factory 的 Ross Cefalu 和 Dex Horthy（字幕已读）按数据库 → API → 界面的顺序讲改动、界面改动附录屏，还给 agent 定了规矩：同一时间最多只开 2 个 PR。
>
> 来源说明：第 1 条读了 arXiv 摘要和 HTML 全文里的关键段落；第 2、3 条读了两场演讲的字幕。

## 今日概念：BDD 与 Given / When / Then：用「前提 / 动作 / 结果」三句话写清楚一个行为该怎样

**是什么**：BDD 是 Behavior-Driven Development（行为驱动开发）的缩写，2006 年前后由 Dan North 提出。核心做法很朴素：动手写代码之前，先用大白话把「这个功能做完以后，用户能看到什么行为」写下来，而且固定写成三段：

- **Given（前提）**：在什么状态下。例：「购物车里已经有 2 件商品」
- **When（动作）**：发生了什么。例：「用户点了『清空购物车』」
- **Then（结果）**：应该看到什么。例：「购物车显示 0 件，页面提示『已清空』」

一个功能通常有好几条这样的「场景」，正常情况一条，边界和出错情况各一条。每条场景都能直接变成一个自动化测试，所以它既是需求说明，也是验收标准。

**解决什么问题**：agent 最常见的毛病是「它觉得做完了，其实没做对」。你只说「加个清空购物车按钮」，agent 会自己脑补空车时怎么办、失败时怎么办。写成 Given / When / Then 后，「做完」的定义变得具体、能检查：每条场景对应一个测试，全绿才算完成。今天第 2 条里 Aviator 的 Ankit Jain 说得很直白：他们放弃了维护大份规格文档，改成每次改动只留两样东西：意图（为什么改）和验收标准（应该怎样表现），并说这些概念就来自 BDD，单行小改和上千行的大功能都适用。

**和你已会的东西什么关系**：
- 你每期「照做」prompt 里写的「验收标准」，就是 BDD 想规范的东西；Given / When / Then 是把它写得更不容易含糊的一种格式。
- 和 12-03 讲的「契约式设计」是一对：契约管单个函数的前置条件、后置条件和不变量（代码层面）；BDD 管用户能看到的行为（产品层面）。
- 和 11-05 讲的「规格驱动开发（SDD）」也相关：SDD 的规格文档里，最能落地检查的部分往往就是这类场景。

**入门原文**：
- [Introducing BDD](https://dannorth.net/introducing-bdd/)（Dan North，BDD 的起点文章）
- [GivenWhenThen](https://martinfowler.com/bliki/GivenWhenThen.html)（Martin Fowler，一页讲清三段式写法）

**上手 prompt**：

```text
目标：把我接下来交给你的一个开发任务，先改写成 Given / When / Then 验收场景，再按场景写测试和实现。先不要改代码，第一步只出场景，等我确认。

步骤：
1. 读我给的任务描述，再读仓库里和它相关的代码、现有测试和 README，弄清当前行为。
2. 写出 3–8 条场景，每条严格用三段：
   - Given：前提状态（数据、登录状态、配置等，具体到值）
   - When：一个动作
   - Then：可观察、可自动检查的结果（返回值、页面文字、数据库记录、日志、退出码）
   至少包括：1 条正常路径、2 条边界情况（空值、上限、重复操作等）、1 条出错情况。
3. 每条场景标出你准备怎么自动验证（哪种测试、放在哪个文件），并列出你从任务描述里推断、但我没明说的假设，让我确认。
4. 我确认后：先把每条场景写成一个会失败的测试并运行，贴出失败输出；再写实现，直到这些测试全部通过。
5. 先读 package.json / Makefile / CI 配置，确认仓库真实的测试和 lint 命令，不要猜。

验收标准：每条场景都有对应的测试，并且贴出「实现前失败、实现后通过」两次运行的命令和输出；全量测试和 lint 通过；最后用一张表列出「场景 → 测试文件:测试名 → 结果」。
```

## 1. HarnessTax：同一个模型换个外壳，成功率差不多，账单能差 5 倍

**一句话要点**：比较 agent 配置时要看「每解决一个任务花多少钱」，不能只看通过率；用不到的工具和 MCP 别常驻，开 subagent 要有数据证明值得，而且交给 subagent 的任务说明里要把规矩再说一遍。

伯克利和 Arena 的研究者（Melissa Z. Pan、Shuo Yang、Negar Arabzadeh、Wei-Lin Chiang、Ion Stoica、Matei Zaharia）12-03 在 arXiv 发了 HarnessTax。他们把 8 个模型分别放进 Claude Code、Codex、Pi（只有读、写、编辑、bash 四个工具的极简外壳）里，在 SWE-bench Lite、Terminal-Bench 2.0 / 4.0、Terminal-Bench Science 上跑。DAIR.AI 的 elvis（@omarsar0）12-04 22:33（Asia/Kuala_Lumpur）转发总结，约 150 收藏。我读了摘要和 HTML 全文的关键段落，要点是：

1. **成功率几乎不变，成本差很多**：同一个模型换外壳，72 组对比里有 36 组成功率差距在 5 个百分点以内，但成本最多差 5.1 倍，中位数 1.33 倍。比如 Claude Fable 5 在 Terminal-Bench 4.0 上，用 Claude Code 的花费是 Pi 的 2.1 倍，成功率却没有统计上可检测的差距。作者把这部分多出来的钱叫「外壳税」（harness tax）。
2. **钱花在哪**：每次调用模型，外壳都要把系统提示、全部工具说明和累积的上下文重发一遍。论文举例：用 Fable 5 跑 SWE-bench Lite 时，Claude Code 的 23 个工具里有 18 个从来没被调用，但这些工具的说明占了 31% 的成本。Pi 的四个工具全都用到了，在所有 benchmark 上都处在「成本-成功率」的最优边界上。
3. **subagent 不是免费的**：在 Codex 里打开 subagent，Terminal-Bench 2.0 上成本涨到 3.0 倍，成功率没有提高。
4. **交接时规矩会丢**：Terminal-Bench Science 的每道题都禁止上网查答案。但在用 GPT-5.6 Sol 的 Claude Code 里，主 agent 只在 24% 的 subagent 任务说明里重复了这条规矩；被明确告知「不许上网」的 187 个 subagent 一个都没去查，其余 680 个里有 26 个去查了 benchmark 材料。
5. **模型不一定要配自家外壳**：模型放在别家外壳里通常也有竞争力，而且常常更便宜。

和 12-04 讲的「消融」是同一个思路：论文也一次只改一个部件（subagent、工具集、工具输出上限、工具说明、压缩）去看影响。他们发现压缩设得太激进，成功率会下降。

```text
目标：评估本仓库给 coding agent 用的配置（AGENTS.md / CLAUDE.md、已启用的 MCP server、自定义工具、skills、subagent 设置）带来的「外壳税」，用数据说明哪些东西值得常驻、哪些应该改成按需加载。这次只读和测量，不改配置；最后给出建议清单，等我确认。

步骤：
1. 盘点：列出当前会话启动时自动加进上下文的所有内容，包括系统级说明文件、每个 MCP server 及其工具数量、每个 skill 的描述、subagent 定义。尽量估算每项的 token 数（拿不到精确值就按字符数估算，并说明估法）。
2. 找出闲置工具：读本机最近 2–4 周的 agent 会话记录（先确认记录存放位置，找不到就告诉我，不要编造），统计每个工具和 MCP 工具实际被调用的次数。列出「已加载但调用 0 次」的工具，以及它们的说明合计占多少 token。
3. 检查 subagent 交接：抽查最近会话里主 agent 交给 subagent 的任务说明，看项目里的硬性规矩（例如不许联网、不许改某目录、必须跑某个测试）有没有在交接时重复写出来。列出漏掉的例子。
4. 小规模对照（可选，先问我要不要跑）：挑 3–5 个有客观验收标准的真实小任务，A 组用当前完整配置，B 组关掉第 2 步里的闲置工具和 MCP。每组每个任务跑 3 次全新会话，记录是否通过、token 用量或花费、轮数，算出「每解决一个任务的平均花费」。
5. 先读 package.json / Makefile / CI 配置，确认验收用的真实测试命令。

验收标准：输出一张表「配置项 → 估算 token → 近期调用次数 → 建议（常驻 / 按需 / 删除）」，每个数字都注明来源（文件路径或命令输出）；列出 subagent 交接漏掉规矩的具体例子；如果跑了第 4 步，贴出 A/B 两组的原始结果和每解决一个任务的花费对比，差距小于运行间波动时要明确说「不能下结论」。
参考：HarnessTax https://arxiv.org/abs/2612.05657
```

- 原文：[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)（Melissa Z. Pan、Shuo Yang、Negar Arabzadeh、Wei-Lin Chiang、Ion Stoica、Matei Zaharia，2026-12-03）
- 转发总结：[Keep your harnesses simple, folks.](https://x.com/omarsar0/status/2128860130443981000)（elvis / @omarsar0）；[HarnessTax 的三个实用结论](https://x.com/arkyyang/status/2128863388520579170)（Arky Yang）

## 2. 把重复的评审意见挖出来，变成有主人的规则，能写成脚本的就写成脚本

**一句话要点**：「团队反复说的每一条评审意见，都是一道还没写出来的护栏。」挖历史评审意见 → 归纳成规则 → 每条规则写明适用范围、怎么验证、出处和负责人 → 先影子运行，再尽量改成确定性检查进 CI。

Aviator 的 Ankit Jain 在 AI Engineer Code Summit 讲《Fighting Slop》（AI Engineer 频道 12-04 22:00 上传，Asia/Kuala_Lumpur；字幕已读）。他们 9 个工程师，一年里每周合并的 PR 从约 100 个涨到约 400 个。他开场就说自己是卖工具的，「请对我保持怀疑」，但也说这些做法不用他们的产品也能做。要点：

- **试过但不够的三招**：AI 审查机器人（评论大多是「有了更好」）；规格驱动（规格写完就过时，没人再读代码后，偏差也没人发现）；提 PR 前先用自审 skill 加 hook 自己审一遍（比机器人准，但发现的问题随会话丢失，人还是在读 diff）。
- **评审意见要分类**：他统计了自己一个 PR 上的 14 条评审讨论：8 条是 bug 类，其中只有 1 条是真 bug；3 条是以前说过的规则；2 条是真正的设计决定。正确性和规范类的可以自动化；「决定」类需要人。
- **挖掘流程**：把一年的历史评审意见挖出来，筛掉无用的，归类，判断哪些能变成规则，再合并相似项。一次扫描从约 200 条候选里自动得到 64 条规则。
- **一条规则（他叫 invariant，不变量）写五样**：规则内容、适用范围、怎么验证、出处（来自哪条意见，方便以后纠正）、负责人。他强调「没有负责人的规则一定会过时」。
- **从模型判断走向确定性检查**：让 agent 把规则改写成可确定执行的脚本，先「影子模式」运行（模型判断和脚本结果对照，脚本不拦人），对得上再正式启用。64 条里有 19 条变成了确定性检查，例如用 ast-grep 检查每个网络请求都设置了超时。
- **起步建议**：「明天就开始：挖你最近 1000 条评审意见，取前 20 条写成检查，放进 CI。」他说头 90 天最难，第一个月等于干两份活。

同一天上传的另一场工作坊里（第 3 条），Factory 的 Dex Horthy 也说了同样的事：定期让 agent 扫所有 PR，把人反复说的话变成 Oxlint、格式化或 lint 规则，「这样就不用一直告诉 agent」。Factory 的代码库还用一条 lint 规则彻底禁掉了 useEffect：讲者说人要绕开它写很麻烦，agent 却很擅长，所以可以放心立更严格的规矩。

```text
目标：从本仓库的历史代码评审意见里，找出反复出现的意见，把它们变成有负责人的规则；其中能机械检查的，改成确定性检查接入 CI。分两阶段：第一阶段只读、出报告，我确认后再进入第二阶段。

第一阶段（只读）：
1. 拉取最近 6–12 个月已合并 PR 的评审意见（行内评论和整体评论都要）。先确认仓库托管在哪里、我的 CLI 是否已登录（例如 GitHub 用 `gh api`），拿不到数据就停下来告诉我，不要编造。排除纯机器人评论，但要单独统计机器人意见被采纳的比例。
2. 给每条意见分类：真 bug / 噪音 / 有了更好 / 规范规则 / 设计决定，附原评论链接。
3. 把「规范规则」类按语义合并，按出现次数排序，取前 20 条。每条写成一个规则卡片，包含：规则（一句话）、适用范围（哪些目录或文件类型）、验证方式（lint 规则 / ast-grep 或 semgrep 模式 / 类型约束 / 测试 / 只能人判断）、出处（2–3 条原评论链接）、建议负责人（根据 CODEOWNERS 或改动历史推断，并标明是推断）。
4. 先读 package.json / Makefile / CI 配置，确认仓库现有的 lint 和检查工具及运行命令，优先复用现有工具。
5. 输出报告：分类统计、前 20 条规则卡片，以及每条准备怎么落地。

第二阶段（我确认后）：
6. 把规则卡片写进仓库一个独立文件（例如 docs/review-rules.md，路径先问我）。
7. 对能确定性检查的规则逐条实现检查。每加一条，先故意写一个违反它的小改动，证明检查会报错，然后撤回。
8. 新检查先以「只报告、不阻塞」的方式接入 CI（影子模式），在报告里写清楚以后怎么切换成阻塞。
9. 跑全部 lint 和测试，贴出命令和结果。

验收标准：报告里每条规则都有原评论链接作为出处；每条新检查都演示过「违反时会报错」；新检查在当前主分支上的误报数量写清楚；所有现有检查和测试保持通过。不要修改与规则无关的业务代码。
```

- 原文：[Fighting Slop](https://www.youtube.com/watch?v=Hs6nyeN5-bw)（Ankit Jain，Aviator；AI Engineer Code Summit）；预告帖 [100 pull requests a week became 400](https://x.com/aiDotEngineer/status/2128851823285117290)（AI Engineer）
- 佐证：[Stop Prompting, Start Delegating](https://www.youtube.com/watch?v=OU0iA4Xo3Xw)（Ross Cefalu、Dex Horthy，Factory；AI Engineer Code Summit，Oxlint 规则部分）

## 3. 让 PR 好审：交「意图 / 验收标准 / 决定 / 证据」，按层排序，限制同时开放的 PR 数

**一句话要点**：别让人从 diff 里猜「为什么这样改」。PR 描述里要写意图、验收标准、做过的取舍和验证证据；改动按「数据 → 接口 → 界面」的顺序讲，不按文件名字母顺序；界面改动附录屏；agent 同时开放的 PR 要设上限。

两场演讲讲的是同一件事：

- **Aviator（Ankit Jain，字幕已读）**：他引用的研究说，评审超过 400 行质量就明显下降，而现在 AI 生成的 PR 中位数超过 600 行；「diff 只告诉你改了什么，从不告诉你为什么」。他建议不读 diff，改读五样东西：意图（为什么要改）、验收标准（应该怎样表现）、不变量（代码质量规则）、决定（取舍和观点）、证据（证明它能用）。另外两个做法：(1) 提 PR 之前，让写代码的 agent 和另一个审查 agent「吵一架」，两者目标不同（一个守住自己的方案，一个专门找缺陷），**所有分歧和结论都记下来**，比如「这是接受的风险，不修」「另开 PR 再修」；(2) 按验收标准让 agent 自己跑验证、收集证据（截图、请求和响应、测试结果、trace），人检查证据对不对。这些「决定」可以每周汇总，回喂给 agent 当团队经验。
- **Factory（Ross Cefalu、Dex Horthy，AI Engineer 频道 12-05 04:00 上传，Asia/Kuala_Lumpur；字幕已读）**：他们在讲自家长时间运行的委派产品 Work Streams（含产品演示），其中几条做法可以单独拿来用：
  - GitHub 上 PR 的文件按字母数字顺序排列，但 Dex 审查时总想先看 packages/db 里新加了什么表，再看 API，最后看前端。让 AI 按「数据库 → API → UI」重新组织改动讲解（walkthrough），他说这正是 AI 很擅长的事。
  - 界面改动一律再走一个「验证」步骤：让 agent 把产品改动实际跑一遍，录一段视频发回来。原则是「PR 要尽可能让人读得懂，尽可能多给可视化证据」。
  - Dex 曾经一次开着 10 到 30 个 PR，CI 团队叫他别再拖垮审查机器人，于是给 agent 定了规矩：「任何时候最多开 2 个 PR，盯着它们，更新或合并」，合并一个再把下一个草稿放进空位。
  - 计划、笔记、交接文档放在所有 agent 共享的文件夹里。问答环节被问到 git worktree 时，讲者说只在本地并行时 worktree 很有效，但扩到同时 30、40、50 个 agent 时就扩展不动了，演示里每个 agent 都跑在为它单独开的云沙箱里。

```text
目标：为本仓库建立一套「让 agent 写的 PR 容易审」的固定流程，并在当前分支上试用一次。先读后写，第一步只出方案。

步骤：
1. 先读仓库现有的 PR 模板、贡献指南、AGENTS.md / CLAUDE.md 和 CI 配置，弄清现在 PR 描述怎么写、有哪些检查，以及真实的测试和启动命令。
2. 起草（或更新）PR 描述模板，固定包含五节：
   - 意图：为什么要改（关联的需求或 issue）；
   - 验收标准：用 Given / When / Then 写出这次改动应有的行为；
   - 不变量：这次改动必须遵守的代码规则（引用仓库已有规则）；
   - 决定：做过的取舍、接受的风险、留到以后的事项（各附一句理由）；
   - 证据：每条验收标准对应的验证结果（测试输出、请求和响应、截图或录屏路径）。
3. 起草一份「改动讲解」生成规则：按层次排列改动（数据 / 存储 → 业务逻辑 / 接口 → 界面 → 配置和测试），每层列出涉及的文件和一句话说明，不要按文件名字母顺序。根据本仓库的实际目录结构定义这几层。
4. 在 AGENTS.md（或仓库约定的 agent 说明文件）里加两条简短规则：提 PR 前必须先按模板自查并填好证据；同一个 agent 任务同时开放的 PR 不超过 N 个（N 先建议 2，由我确认）。
5. 我确认方案后，拿当前分支试用：生成 PR 描述和改动讲解，逐条跑验收标准并收集证据。如果涉及界面且仓库里有可用的浏览器自动化工具，就截图或录屏；没有就说明，不要假装做过。

验收标准：给出模板和规则的完整 diff；在当前分支上生成一份真实的 PR 描述，其中每条验收标准都有对应的证据（命令加输出，或文件路径）；改动讲解覆盖本分支全部改动文件，没有遗漏（列出 `git diff --name-only` 的结果作对照）；不实际创建或推送 PR，除非我明确要求。
```

- 原文：[Fighting Slop](https://www.youtube.com/watch?v=Hs6nyeN5-bw)（Ankit Jain，Aviator）、[Stop Prompting, Start Delegating](https://www.youtube.com/watch?v=OU0iA4Xo3Xw)（Ross Cefalu、Dex Horthy，Factory）；预告帖 [Alphabetical order is a strange way to review a feature](https://x.com/aiDotEngineer/status/2128942423346753694)（AI Engineer）
- 中文整理：[meng shao 的 Work Streams 长文解读](https://x.com/shao__meng/status/2129006398013112551)（meng shao）

## 扫描记录

- **X 列表「Agent 工程」**：拉取了 12-04 02:46（Asia/Kuala_Lumpur）之后的 285 条帖子，按收藏数排序后筛选。
  - 收了：AI Engineer 两条演讲预告（第 2、3 条），meng shao 的 Factory 整理（第 3 条）。
  - 看过没收：
    - ClaudeDevs：Claude Code 桌面版一组小更新：可以让 Claude 起草 CLAUDE.md；/goal 没达成时会显示原因卡片；subagent 运行中可以发消息给它纠偏；Windows 上创建 worktree 快约 35%（约 1400 收藏，产品更新，暂不展开）。
    - Hamel Husain 和 xeophon 两条：「依赖一个 benchmark 之前至少看一条 trace」、xeophon 修好 AutomationBench 的 harness 后分数立刻饱和。和 12-04 第 5 条同一主题，没再单列。
    - Philipp Schmid：Gemini API 支持在对话中途修改系统指令、增删工具，同时保留前面轮次的缓存（产品新闻）。
    - Artificial Analysis：部分模型在 Codex 里会改用「电报体」推理，推理更少、得分更低（只有现象描述）。
    - swyx 和 poteto 的 Grok Bot 访谈、dax 谈「90% PR 由 AI 写」的宣传、Anthropic 预训练 loss 公开、各家新模型跑分等，偏新闻或观点。
- **GitHub**（带 token 调 API，按 stars 排序；关键词 claude-code skills、agent skills、AGENTS.md、claude plugin、subagent、mcp、codex、coding agent、agent harness、evals agent，限 12-02 之后新建）：新仓库星数都不高，且多为社区 fork 或和主题无关（像素画、Blender、抖音等 skill）。老牌热门仓库（gstack、taste-skill、addyosmani/agent-skills、orca、cc-switch 等）都已介绍过。
- **官方插件市场**：claude-plugins-official 仍是 316 个，和 12-04 比没有增删；过去一天合并了一批 security-guidance 插件的修复和版本更新。已存 plugins-snapshot-2026-12-05.txt。openai/plugins 最新提交仍是 11-19。
- **X 关键词搜索**（中英文，12-03 20:00 之后）：收了 elvis 的 HarnessTax 转发（第 1 条）。另见 @asad0801 转述的「900 次尝试、172 次达到可合并」研究（CLAUDE.md 流程加只读审查 subagent，把 7 个 Vue 任务的可合并率从 23% 提到 49%，但作者自己提醒审查者和打分裁判是同一个模型），原论文没找到，不收；其余多为 skill 合集搬运和推广。
- **HN**（Algolia，近 3 天，40 分以上）：和主题直接相关的高分帖都已讲过（「Agent harnesses need their eBPF」「The bitter lesson ate your AI factory」「Truss」）。「The spectrum between coding and vibe coding」（约 138 分）偏观点。
- **会议演讲 / 视频**：
  - 读了 2 场（第 2、3 条），笔记存 talks/2026-12-05-aviator-factory-review.md。
  - 读了没收：InfoQ《Wait, You're Still Doing PRs?》（21PGJk50h_Y），Atomic 的厂商演讲，同样主张「意图 → 验收标准 → 审查 agent 回头核对意图」，产品介绍为主；AI Native Dev 短片《A good AGENTS.md means you're already factory-ready》（TTRfCLCdhaU），不到一分钟，只是观点。
  - 新上传没读：AI Native Dev《Chad Fowler: Throw Away the Code, Keep the System》（bDeg7BJWVFU）；12-04 记下的 Tejas Kumar 工作坊（hUCn9ZnXujQ）仍没读。
- **博客 / 课程**：Simon Willison 这两天仍是 Datasette 系列；CS146S 没有新动态。
- **来源变动**：今天没有来源达到加入标准，名单不变。新记入 candidates.md：Ankit Jain（Aviator）、Ross Cefalu（Factory）、elvis（@omarsar0）、HarnessTax 作者组。
- **来源体检**：今天周六，不做。

## 本期去重用源链接（机器可读）

- https://dannorth.net/introducing-bdd/
- https://martinfowler.com/bliki/GivenWhenThen.html
- https://arxiv.org/abs/2612.05657
- https://x.com/omarsar0/status/2128860130443981000
- https://x.com/arkyyang/status/2128863388520579170
- https://www.youtube.com/watch?v=Hs6nyeN5-bw
- https://x.com/aiDotEngineer/status/2128851823285117290
- https://www.youtube.com/watch?v=OU0iA4Xo3Xw
- https://x.com/aiDotEngineer/status/2128942423346753694
- https://x.com/shao__meng/status/2129006398013112551
- （看过未收）https://x.com/ClaudeDevs/status/2128934718662172914 、https://x.com/ClaudeDevs/status/2128934720297992587 、https://x.com/HamelHusain/status/2128680354659831904 、https://x.com/HamelHusain/status/2128926308830748793 、https://x.com/_philschmid/status/2128766079128473762 、https://x.com/ArtificialAnlys/status/2128739624462012520 、https://x.com/asad0801/status/2128849312734220421 、https://www.youtube.com/watch?v=21PGJk50h_Y 、https://www.youtube.com/watch?v=TTRfCLCdhaU
- （演讲候选，字幕未读）https://www.youtube.com/watch?v=bDeg7BJWVFU 、https://www.youtube.com/watch?v=hUCn9ZnXujQ
