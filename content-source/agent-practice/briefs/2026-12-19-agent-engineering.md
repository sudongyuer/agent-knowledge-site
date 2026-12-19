# Agent 工程实践简报 · 2026-12-19

## 今日概念：Verification vs. Validation（验证 vs. 确认）：测试全绿 ≠ 做对了真正想要的东西

**大白话**：工程里常把「检查对不对」混为一谈，其实它分成两层完全不同的问题（软件工程先驱 Barry Boehm 的经典区分）：
- **Verification（验证）**问的是：**「有没有按规格书做对？」**（Are we building the product right?）——类型检查、单元测试、CI、甚至数学上的形式化证明，全属于这一层。
- **Validation（确认）**问的是：**「规格书本身写得对不对、是不是我们真正想要的？」**（Are we building the right product?）——看真实用户轨迹、查边界反例、确认评分标准没跑偏，属于这一层。

**解决什么问题**：进入 agent 编程时代后，Verification 越来越便宜（agent 能一口气补 50 个单测，甚至辅助写形式化证明），但 **Validation 成了最容易翻车的盲区**——
- 今天第 3 条里，Anthropic 开源的新语言 Rattle 解析器通过了数学形式化证明（Verification 满分），但几小时内就被找出 3 个语法 Bug，因为规格书本身没写清上下文关键字和 `for` 子句的歧义（Validation 漏了）；
- 今天第 1 条里，Hamel Husain 审计五个主流 AI 排行榜时发现，很多评测的自动评分器虽然能稳定跑完，但评判规则和真实任务意图不符、甚至把正确答案判错。

**和你已会的东西什么关系**：你之前学过的「形式化验证（11-04）」「规格驱动开发 SDD（11-05）」「BDD 验收标准（12-05）」主要强化的是 **Verification**；「错误分析（11-23）」和今天第 1 条的「读轨迹（Trace Inspection）」补的则是 **Validation**。两手都要抓：不能因为测试全绿就放松对规格和真实行为的抽查。

- 入门原文：[Verification and validation](https://en.wikipedia.org/wiki/Verification_and_validation)（Wikipedia / Barry Boehm 定义）；实战对照：[Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/)（Modestas Valauskas）

```text
帮我针对当前仓库最近一次核心功能改动（或我指定的模块/PR），分别做一次「Verification（按规格做对）」和「Validation（规格本身符合真实意图）」双层体检，不要改业务代码，先出报告。

步骤：
1. 先读取仓库根目录的 README、AGENTS.md / CLAUDE.md、包管理与 CI 配置，确认本仓库实际的测试、类型检查和 lint 命令，并跑一遍现有检查（记录真实命令与结果，作为 Verification 基线）。
2. 找出最近改动涉及的规格文档、接口契约、类型定义或测试用例，列出它们明确规定的行为。
3. 做 Validation 反例审计：站在真实使用者和边界输入的角度，专门寻找「现有测试/规格没覆盖，或规格本身含糊、有歧义、和直觉冲突」的 3–5 个具体反例（例如边界值、上下文相关的同名关键字/字段、异常中断与正常退出混为一谈、隐含前置条件等）。
4. 对每个反例说明：现有代码实际怎么表现、为什么现有测试没拦住、以及应该补一条怎样的规格澄清或回归测试。

验收标准与证据：
- 必须给出 Verification 实际运行的命令与退出码摘要。
- 每个 Validation 反例必须附带仓库内具体文件路径、行号或最小复现输入，不允许泛泛而谈。
```

---

## 1. Hamel Husain 实测五个主流 AI 排行榜：别拿别人的分数选模型，先花 1 小时按 8 条清单读轨迹（Traces）

**一句话要点**：Hamel Husain 与 Antaripa Saha 审计了 DeepSWE、OSWorld、RTEB、NVIDIA Open-SWE-Traces、GDPx 五个公开基准后，发现了评分器拒收正确答案、覆盖 agent 改动、agent 偷看答案键、超时与主动退出混算等普遍缺陷；他们建议在信任任何公开评测前，先搭一个轻量定制 Trace 查看器，按 8 条优先级清单花 1 小时抽查真实运行轨迹，并最终转向基于自家真实数据的产品评测。

```text
帮我给当前仓库里已有的 agent 评测脚本、AI 工作流日志或测试失败记录（如果还没有评测日志，就先从最近 10 次 CI/测试/agent 运行记录或我指定的日志目录入手），搭一个极简本地「Trace 审查器（Trace Viewer）」并按 8 条排雷清单做首轮抽检。

步骤：
1. 先读仓库结构、现有评测/日志格式和脚本（如 JSONL、evals/、logs/ 或测试报告），确认真实字段，不要假设字段名。
2. 写一个零重依赖的本地审查脚本或单页 HTML 查看器（放到仓库合适目录，不污染生产构建），把单条轨迹的「输入提示词、工具调用序列、最终输出、评分器结果、耗时/步数/退出原因」清晰同屏展示。
3. 用脚本自动按以下优先级筛出最值得人工抽查的 10–15 条样本：
   - 高通过率（>75%）任务里的失败样本；
   - 同一任务多次运行分数波动最大的样本；
   - 步数、耗时、工具调用次数异常偏高/偏低的离群样本；
   - 触发超时或成本上限、但未区分「超时」与「主动退出」的样本；
   - 疑似工具配置不全、评分器检查了提示词未写明的隐含规则、或 agent 钻测试空子（reward hacking）的样本。
4. 输出一份精简的《首轮 Trace 审计报告》，列出每条发现的问题类型（任务本身问题 / 评分器问题 / 工具外壳问题 / 模型真实能力问题）及最小修复建议。

验收标准与证据：
- 给出查看器的启动命令或打开路径，并实际运行筛选脚本输出真实统计数字。
- 报告中的每条问题必须引用真实的样本 ID / 文件路径和原始片段，不编造数据。
```

- 原文与作者：[Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/) — Hamel Husain & Antaripa Saha（2026-12-17；[Hacker News 480 分讨论](https://news.ycombinator.com/item?id=50948647)）

---

## 2. 【演讲字幕整理】Tessl（AI Native Dev）：Skill 越补越长反而会退化——「多场景批测 + 强制重写而非追加 + 长度监控」闭环

**一句话要点**：Tessl 产品负责人 Drew Knox 与上下文评测负责人 Simone 在 AI Native Dev 分享中指出，仓库里 Skill 太多或越补越长会触发截断并导致激活率下降（尤其在 monorepo）；有效的 Skill 迭代闭环不是「错一次补一行」，而是从真实运行里挖出一批失败场景、**一次跑多场景批量评测**、**强制模型重写（rewrite）而不是追加（append）**以防膨胀和自相矛盾，并盯紧文件长度在超标时人工介入激进瘦身——他们展示优化后的 Skill 能让 Haiku 超过无 Skill 的旗舰模型（Fable）且成本仅约 1.5%。

```text
帮我审计当前仓库里的 agent 指令与 Skill 文件（如 AGENTS.md、CLAUDE.md、.claude/skills/**/SKILL.md、.agents/skills/**/SKILL.md 等），做一次「去膨胀重写 + 多场景回归验证」闭环。

步骤：
1. 扫描仓库中所有面向 agent 的指令和 Skill 文件，统计每个文件的行数、字符数和大致 token 量，标出超长、职责重叠或包含「针对某一次偶然报错硬加的补丁条款」的文件。
2. 结合仓库最近的 git log、issue/PR 修正记录或我提供的失败案例，提炼 5–8 个可复用的代表性评测场景（覆盖常见任务和容易踩坑的边界，不要只测单一案例）。
3. 针对最臃肿或最常用的 1 个 Skill / 指令文件，生成 2 个精简「重写版」（明确要求：整体重写以消除矛盾与重复，严禁在末尾继续追加规则，长度目标比原版缩减至少 25%–40%）。
4. 用仓库实际的检查命令（先读配置文件确认）或对照这批场景逐项评估原版与重写版，给出保留/删减依据；同时加一条轻量的长度预警检查（如脚本或 CI 提示：当 Skill/指令文件超过约定行数阈值时提醒人工介入瘦身）。

验收标准与证据：
- 输出所有指令/Skill 文件的现状字数表（文件路径 + 行数 + 字符数）。
- 展示原版与重写版的 diff 摘要、删掉了哪些互相矛盾或过拟合单次案例的条款，以及多场景对照结果。
```

- 原文视频与讲者：[Better Context, Better Agents: Improve Quality and Reduce Cost](https://www.youtube.com/watch?v=jur-PsxIHCg) — Drew Knox & Simone（Tessl），AI Native Dev（2026-12-16，已读完整字幕）

---

## 3. Anthropic 形式化验证语言 Rattle 几小时内被找出 3 个解析器 Bug：在测试/证明之外补「规格 vs 意图」边界对抗测试

**一句话要点**：Anthropic 刚开源的端到端形式化验证语言 Rattle（设计目标之一是配合更强模型自动写证明）在发布数小时内，就被 Modestas Valauskas 找出 3 个已通过形式化验证的解析器语法 Bug（例如上下文关键字 `spec` / `always` 后接 `{` 误断 trait 约束、`for` 目标子句与高阶 `for<'a>` 约束冲突等），再次印证「形式化证明只能证明代码符合规格书，不能证明规格书符合作者本意」。

```text
帮我针对当前仓库里最关键的「解析器、状态机、路由/权限规则或配置校验模块」，补一组专门抓「规格与意图不一致」的边界对抗测试（Adversarial Spec-vs-Intent Tests）。

步骤：
1. 先读取仓库目录与测试配置，确认实际测试命令，并定位 1 个核心的解析、校验、规则匹配或状态流转模块（如果我有指定模块就用我指定的）。
2. 读完该模块的实现、文档/注释与现有测试，专门挑出 3 类最容易出现「规格写漏但现有测试全绿」的歧义点：
   - 上下文敏感的保留字/特殊符号/同名字段在不同位置出现；
   - 两个语法或规则前缀相同（如同一关键字/字段名在不同语境下有不同含义）导致的误判；
   - 合法但不常见的组合顺序（例如修饰符/注解/可选参数出现在紧挨边界的位置）。
3. 为每个歧义点编写最小、可读的回归测试用例，运行实际测试命令验证当前实现是正确处理还是误拒/误判。
4. 仅在测试证明存在真实缺陷且修复范围清晰时提出最小修复方案；若属规格本身含糊，在测试和报告中明确标出「待人工拍板意图」。

验收标准与证据：
- 给出实际运行的测试命令与通过/失败输出。
- 每个新增用例必须说明它测试的歧义点及对应的源码位置（文件路径 + 行号）。
```

- 原文与作者：[Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) — Modestas Valauskas（2026-12-18；[Hacker News 196 分](https://news.ycombinator.com/item?id=50958822)）；项目仓库：[anthropics/rattle](https://github.com/anthropics/rattle)（Anthropic，[HN 569 分](https://news.ycombinator.com/item?id=50953345)）

---

## 4. Codex 团队架构细节（Charlie Marsh）：把本地 MCP 工具从独立 Node 子进程迁入应用进程内 + 本地 Socket，内存直降约 10%

**一句话要点**：OpenAI Codex 团队成员 Charlie Marsh 分享了一个实用的 agent harness 工程优化：此前 Codex 应用服务器会专门拉起一个独立的 Node 进程通过 MCP 向 harness 暴露工具，改为把该 MCP 服务直接跑在应用进程内、让 harness 通过本地 Socket 连接后，全平台中位内存占用直接再降约 10%。

```text
帮我审计当前仓库（以及我指定的本地开发环境配置）里配置的 MCP server 和外部工具桥接，找出可以精简、合并或降本提速的地方，不要修改任何密钥文件。

步骤：
1. 搜索仓库中的 MCP 配置文件（如 .mcp.json、.claude/settings.json、mcp.json、docs/ 等），列出所有已配置的 MCP server、启动命令（npx/node/python/docker/http 等）和暴露的工具用途。
2. 逐项评估三件事：
   - 是否有仅用于本仓库本地操作的工具，实际上可以直接复用已有 CLI/脚本或进程内能力，而不必每开一个会话就常驻一个独立 Node/Python 子进程？
   - 是否有多个 MCP server 功能重叠，或常驻运行但极少被调用、白占内存和上下文 token 的服务？
   - 启动方式是否依赖每次联网拉包（如无锁版本的 npx），能否改成锁定版本、常驻本地 Socket/HTTP 服务或按需启用？
3. 输出一份《MCP 配置精简与性能建议表》，按收益从高到低排序，并给出可回滚的修改方案（等我确认后再改配置文件）。

验收标准与证据：
- 列出实际扫描到的配置文件路径和完整 MCP 清单（若仓库无 MCP 配置，明确说明并给出通用的精简检查清单）。
- 每条建议必须写清预计省下的资源（进程数 / 启动延迟 / 工具 schema 上下文占用）和潜在副作用。
```

- 原文与作者：[X 帖子](https://x.com/charliermarsh/status/2134031314051531121) — Charlie Marsh（[@charliermarsh](https://x.com/charliermarsh)，OpenAI Codex 团队，2026-12-18）

---

## 本期发现扫描摘要

- **冻鱼 X 列表「Agent 工程」（近 1–2 天）**：拉取近 2 页共 191 条帖子，重点筛选出 `@charliermarsh` Codex 进程内 MCP 降内存、Anthropic Self-hosted Managed Agents、`@ClaudeDevs` DecagonAI 三轮自审 skill 视频（待后续如有文字/字幕整理）及 `@HamelHusain` 登顶 HN 的 benchmark 审计长文。
- **GitHub 热门仓库 & 插件市场**：扫描 `claude-code` / `agent-skills` / `AGENTS.md` / `subagent` 近期活跃仓库（热门项目 `mattpocock/skills`、`obra/superpowers`、`affaan-m/ECC`、`papapitufo/atlas` 等均已收录或已覆盖）；`anthropics/claude-plugins-official` 共 316 个插件与 12-18 快照无增减；`openai/plugins` 近两日为 Daybreak Red Team 常规版本更新（0.1.14 → 0.1.15）。
- **Hacker News**：重点命中 Hamel Husain《Lies, Damned Lies, and AI Benchmarks》（480 分）、Anthropic 开源 Rattle（569 分）及 Modestas Valauskas 的 Rattle 解析器 3 个 Bug 审计（196 分）。
- **YouTube 演讲频道（RSS）**：扫描 AI Engineer、AI Native Dev、InfoQ 近 7 天新视频，完整阅读 AI Native Dev《Better Context, Better Agents: Improve Quality and Reduce Cost》（Tessl，12-16）字幕并收录，已存档至 `talks/2026-12-19-tessl-better-context-skills-loop.md`。
- **信息源候选更新**：已将 Modestas Valauskas（`modulovalue.com`）和 Antaripa Saha 记入 `sources/candidates.md` 观察，本期 watchlist 与 X 列表无增删变动。

## 本期去重用源链接（机器可读）

- https://en.wikipedia.org/wiki/Verification_and_validation
- https://hamel.dev/blog/posts/benchmarks/
- https://news.ycombinator.com/item?id=50948647
- https://www.youtube.com/watch?v=jur-PsxIHCg
- https://modulovalue.com/blog/bugs-in-a-verified-parser/
- https://news.ycombinator.com/item?id=50958822
- https://github.com/anthropics/rattle
- https://news.ycombinator.com/item?id=50953345
- https://x.com/charliermarsh/status/2134031314051531121
