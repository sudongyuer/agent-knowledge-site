# Agent 工程实践简报 · 2026-12-28

> 说明：今天的 6 条实践高度围绕同一根主线展开——**怎么用真实行为验证而不是碰运气，把 agent 的输出质量拉高**。从 Surge AI 拆穿公开榜单刷分、`chen9965/shift` 的「并行多路补丁 + 盲测裁判」，到 `@hboon` 排查压缩后规则悄悄丢失、`alexeyw/lot-map` 实时可视化工具调用，再到 DeepSeek Harness 0.4 删除 Workflow 凸显三家底层原语趋同，以及 Simon Willison 让 agent 连续跑 12 小时自动模拟 1,000 场对战把原型改到「好玩」。文末附今日周一来源体检的增删明细。

---

## 今日概念：多路采样（Best-of-N Sampling）：花几倍推理算力，让多个 agent 并行解题再由独立验证选优

- **一句话要点**：**多路采样（Best-of-N Sampling）**的意思很直白——遇到复杂 bug 或拿不准的难任务，别把希望押在 agent 一次生成上，而是**同时派 N 路互相独立的尝试（比如开 N 个 Git worktree 各自写补丁），再用确定性测试或独立裁判挑出最好的那一份**。
- **为什么管用**：模型单次解题存在随机性，一次撞墙往往不是它完全不会，而是第一步思路走偏了。多路采样本质上是用**推理期算力（test-time compute）**换一次通过率：只要 N 路里有 1 路走通、且你的验证器能可靠分辨对错，整体成功率就会明显抬升。
- **和你已会概念的关系**：它把你已经熟悉的三个积木拼成了一套完整打法——**Git worktree**（给每路尝试隔离工作目录，互不干扰）、**Subagent**（并行派发多路任务）和 **Evals / 自动验证**（充当客观裁判，而不是靠人肉看谁写得像样）。
- **入门原文与作者**：[Large Language Monkeys: Scaling Inference Compute with Repeated Sampling](https://arxiv.org/abs/2407.21787)（Bradley Brown et al., Stanford / Oxford）

```text
我当前仓库遇到了一个棘手 bug（下面我会补充具体现象或复现方式）。请用「多路采样（Best-of-N，N=2）」的方式并行求解并择优合并：

步骤：
1. 先阅读当前仓库结构、配置文件与测试命令，确认真实可执行的测试/检查命令，不要猜测。
2. 先给出 2 种明显不同的修复思路（例如思路 A 侧重最小局部修补，思路 B 侧重上游状态/契约修正），写清各自假设与风险。
3. 基于当前分支创建 2 个独立的 git worktree，分别按思路 A 和思路 B 独立实现补丁（两路之间不要互相照抄）。
4. 在两个 worktree 里分别运行仓库真实的测试、类型检查/lint 命令，以及针对该 bug 的复现验证，记录完整输出与退出码。
5. 由主 agent 对比两份 diff 的改动范围、可读性、边界覆盖与测试证据，选出更优的一份合回当前分支，然后清理两个临时 worktree 和临时分支。

验收标准与证据：
- 给出两路方案的对照表（思路差异、改动文件数、测试退出码、边界覆盖）。
- 附上最终合回分支后的真实测试运行输出，并确认 git worktree list 已清理干净。
```

---

## 1. Surge AI 实测揭露「刷榜陷阱」：Amazon Ergo 在 DeepSWE 赢过 Opus 5.5，但在行为编码评测 `sudo L7` 排第 26/27

- **一句话要点**：Surge AI 的实测再次敲响警钟——**只盯着有缺陷的公开榜单刷分（benchmaxxing），模型学到的只是榜单套路，一到真实工程场景就会原形毕露**；真正能跨任务泛化的，是像「先规划去哪找信息、再动手计算」这样的通用行为习惯。
- **关键实测数据（均来自原文）**：
  - Amazon 模型卡报告 Ergo 1.0 在 DeepSWE 上拿到 **74.2%**，高于 Opus 5.5 的 **71.3%** 和 Inkling 2 Small 的 **67.3%**。
  - 但换到 Surge AI 自建的行为编码评测 **`sudo L7`** 上，Ergo 在 27 个模型里排第 **26 名（9.7%）**，甚至低于 Inkling 2 Small（**14.1%**）。
  - 在 Surge 全部 **13 个评测**中，Ergo 均败给 Opus 5.5（例如 Tuesday@Work：**70.2 vs 47.1**；Chartography：**89.6% vs 37.3%**；DAYJOB: Healthcare：**48.3% vs 4.4%**）。
  - 反过来，Surge 在 **1,465 个无工具的单 PDF 任务（`GDP.pdf`）**上做训练后，模型在完全不同的多文件+工具工作区评测 **`GDPval`** 上也显著涨分——原因在于模型学会了「先规划需要什么信息、去哪里找，再动手计算」的通用习惯，读了更少文本、减少了返工。
- **原文与作者**：[Amazon’s Ergo Beat Opus on DeepSWE. On Our Coding Benchmark, It Finished 26th of 27.](https://surgehq.ai/blog/amazon-ergo-coding-benchmarks) · [HN 讨论](https://news.ycombinator.com/item?id=51063915)（Surge AI）

```text
请帮我为当前仓库设计一套贴近真实日常开发的「行为级回归评测任务」，避免只靠单函数单元测试产生虚假安全感。

步骤：
1. 先阅读当前仓库目录结构、构建/测试命令，以及最近 20–30 条真实的 bugfix / 功能改动 git commit（用 git log 读取真实记录，不要编造）。
2. 从真实历史问题里提炼 5–8 个「行为级评测任务」：
   - 必须覆盖跨文件修改、隐含边界条件或端到端行为，而不是孤立的纯函数单测；
   - 要求被测 agent 在改代码前先输出「需要查哪些文件、验证什么假设」的定位计划，再动手实现。
3. 为这组任务编写一个可重复执行的评分/验证脚本（基于仓库现有真实测试或命令行检查，写清通过/失败判据），不要引入不必要的重依赖。
4. 拿其中 1 个任务做一次试跑，确认评分脚本在「未修复状态」下失败、在「正确状态」下通过。

验收标准与证据：
- 产出任务清单文档与可运行的评分脚本路径。
- 附上试跑的真实命令、退出码与关键日志，证明评测脚本可区分通过与失败。
```

---

## 2. Claude Code 三个 Hook 排查「精简指令或压缩上下文后，规则悄悄丢失」

- **一句话要点**：把 `AGENTS.md` / `CLAUDE.md` 精简瘦身，或者长对话触发上下文压缩（compact）之后，agent 偶尔会突然「失忆」漏掉某条规则——与其靠猜，不如用 **`InstructionsLoaded` + `PostCompact` + `PreToolUse(Skill)`** 三个只读 Hook 把真实加载记录打到日志里，一眼看出哪条规则没重载。
- **一线踩坑与排查机制**：
  - `@hboon` 升级 Opus 5.6 后，把全局 `AGENTS.md` 从 **667 行**精简到 **549 行**（删掉了一条和某 skill 重复的 TODO 规则），结果第二天 agent 就漏掉了这条规则。
  - Claude Code 官方 Hooks 文档提供了 **`InstructionsLoaded`**（当 `CLAUDE.md` 或 `.claude/rules/*.md` 初始加载或懒加载进上下文时触发）和 **`PostCompact`**（上下文压缩完成后触发）。
  - 但这两个 Hook **不覆盖 Skill 的加载**，所以要再补一个针对 `Skill` 工具的 **`PreToolUse`** Hook。把三类事件写进同一份本地日志后，每次压缩完对照清单，就能立刻定位是规则文件没加载，还是对应 Skill 压根没被打开。
- **原文与作者**：[X 原帖](https://x.com/hboon/status/2136748853659406502)（Hwee-Boon Yar / [@hboon](https://x.com/hboon)）· [Claude Code Hooks 官方文档](https://code.claude.com/docs/en/hooks)（Anthropic）

```text
参考 @hboon 的排查方法，请为当前仓库搭建一套「指令与 Skill 加载可观测性」只读日志方案，用来排查精简规则或上下文压缩后规则悄悄丢失的问题。

步骤：
1. 先检查当前仓库及用户环境中已有的 Claude Code hooks 配置（如 .claude/settings.json 等）、规则文件（CLAUDE.md / AGENTS.md / .claude/rules/）与 skills 目录，确认实际路径与运行环境，不要覆盖我原有的 hook。
2. 新增三个只读日志 Hook，将事件以 JSONL 格式追加写入一个本地日志文件（并确保该日志文件已加入 .gitignore）：
   - InstructionsLoaded：记录时间戳、会话 ID、加载的文件路径与加载原因；
   - PreToolUse（仅匹配 Skill 工具）：记录时间戳、会话 ID 与打开的 skill 名称；
   - PostCompact：记录时间戳、会话 ID 与压缩事件标记。
3. 编写一个零外部依赖的本地分析脚本，读取该 JSONL 日志并输出「每次压缩前后，哪些规则文件与 Skill 被重新加载、哪些在压缩后缺失」的对照报告。
4. 用构造的样例事件或一次真实触发测试跑通三个 Hook 与分析脚本。

验收标准与证据：
- 给出修改的 hook 配置 diff 与分析脚本路径。
- 附上真实测试运行生成的日志片段和分析报告输出，证明三类事件均能被正确记录和统计。
```

---

## 3. 【补课 · 多 Agent 编排】`chen9965/shift`（1,422★）：并行竞争补丁 + 「看不见补丁代码」的独立测试 Agent 当裁判

- **一句话要点**：开源项目 **`chen9965/shift`** 把今天的「多路采样」做成了开箱即用的双盲流程——**并行派 2–3 个 worker 在各自 Git worktree 里修同一个 bug，同时派一个完全看不见补丁代码的测试 agent 只按需求契约写验证测试，最后由 Judge 按测试证据选优**。
- **为什么「盲测裁判」比自己写测试靠谱**：
  - `shift` 是 MIT 协议的 Coding Agent Harness（当前 v0.4.0，支持 Claude Code / Codex / 终端 / MCP / Skills）。
  - 它的核心 **Arena / Fast Arena** 流程专门防「写补丁的 agent 顺手把测试写松」：测试 agent 看不到任何 worker 的实现代码，只能按需求契约写边界测试。比如面对 `ttl || 60` 和 `ttl ?? 60` 两种写法，独立测试只要写出「显式传入 `0` 必须保持 `0`」就能一锤定音。
  - 仓库给出的历史评测记录（作者注明**尚未在 v0.4.0 重跑**）：DeepSeek V4.1 Flash 1017 在 SWE-bench Pro V2 HARD-51 上解出 **48/51**，单次平均成本 **$0.38**（OpenCode Go）或 **$0.64**（API 标价）。
- **原文与作者**：[GitHub: chen9965/shift](https://github.com/chen9965/shift)（`chen9965`）

```text
针对我接下来指定的 bug，请在当前仓库执行一次「洁净室双盲验证（Arena）」流程，防止修复者写测试迁就自己的实现：

步骤：
1. 先阅读仓库结构、相关代码与真实测试命令，确认测试运行方式，不要猜测。
2. 由主 agent 先提炼一份「不依赖任何具体实现细节」的需求契约（明确输入、期望输出、关键边界条件，例如 0/空值/异常路径），发给我快速确认或直接作为下游唯一依据。
3. 并行派发 3 个互不通信的子 agent：
   - Worker A 与 Worker B：各自在独立的 git worktree 中独立修复该 bug；
   - Test Agent：严格禁止读取 Worker A / B 的任何补丁 diff，只能依据第 2 步的需求契约与现有公共接口，编写独立的边界验证测试。
4. 主 agent 将 Test Agent 写出的独立测试分别跑在 Worker A 和 Worker B 的 worktree 上，对比测试结果与 diff 质量，择优合并到当前分支，并清理临时 worktree。

验收标准与证据：
- 附上需求契约、Test Agent 新增的测试文件路径，以及两份补丁运行该独立测试集的完整输出与退出码对比。
- 确认最终合并后的分支测试全部通过，且临时 worktree 已清理干净。
```

---

## 4. 【补课 · 可观测性插件】`alexeyw/lot-map`（1,322★）：在 Claude Code 对话旁开一块本地实时地图，直观看到每次工具调用、Hook 与 Skill

- **一句话要点**：agent 跑起来后终端里刷出一长串折叠的工具调用日志，很难一眼看出它到底在忙什么、卡在哪一步；**`alexeyw/lot-map`** 通过 Claude Code 官方插件市场安装，在聊天旁开一块**完全本地运行、不外发数据**的实时地图，把每次 tool call、model step、hook、skill 映射到 `memory / files / shell / web / agents` 站点。
- **实用细节（来自官方仓库）**：
  - 安装命令：在 Claude Code 内执行 `/plugin install lot-map --marketplace alexeyw/lot-map`，或命令行执行 `claude plugin install lot-map --marketplace alexeyw/lot-map`。
  - 隐私与边界：完全本地运行，不向外部上报数据；仓库附带 `PRIVACY.md` 与 `PRINCIPLES.md`，约束只读取调用名称而非敏感正文。
  - 不想立刻装插件也可以先点开官方在线回放演示看一眼效果。
- **原文与作者**：[GitHub: alexeyw/lot-map](https://github.com/alexeyw/lot-map) · [在线回放演示](https://alexeyw.github.io/lot-map/)（`alexeyw`）

```text
请帮我评估当前环境的可观测性接入方案，让我能直观看到 coding agent 每次会话里的工具调用、Hook 和 Skill 热点：

步骤：
1. 先检查当前机器/仓库环境是否支持 Claude Code 插件安装（检查 claude CLI 版本或插件配置）以及本地会话日志存放路径，不要直接修改全局配置。
2. 给出接入本地可视化插件（如 alexeyw/lot-map）的安全评估清单：说明如何核查其本地运行边界、确认无外部网络上报，以及如何随时卸载。
3. 在不安装第三方插件的前提下，为当前环境写一个零外部依赖的本地日志汇总脚本，解析最近一次本地会话日志（先确认实际日志格式再写解析代码），按工具类别（文件/终端/搜索/Skill/Hook/子 agent）统计调用频次与耗时热点。
4. 实际运行该脚本一次并展示统计结果。

验收标准与证据：
- 给出环境检查结果与安全评估要点。
- 附上脚本路径以及针对真实本地日志运行后的统计输出（如未找到会话日志，请明确说明检查了哪些路径并用一段真实格式的样例测试脚本）。
```

---

## 5. DeepSeek Harness 0.4 删除 `Workflow`：Codex、Claude Code、DeepSeek 三家 Agent 基础抽象的趋同与分叉

- **一句话要点**：DeepSeek Harness 0.4 删掉了此前对齐 Claude Code Dynamic Workflows 的 `Workflow` 抽象，改为建议需要复杂编排的插件自己去调 SubAgent——透过这次删减可以看出，**三家主流 coding agent 的底层 5 个原语已经高度趋同，真正的路线分叉发生在上层编排**。
- **五层趋同与三路分叉（来自原文拆解）**：
  - **底层 5 个趋同原语**：**Tool**（具体操作）、**MCP**（连接外部系统）、**Skill**（专业知识与方法）、**SubAgent**（独立子任务）、**Code Mode / PTC**（用代码动态编排工具调用）。
  - **上层 3 种分叉**：
    - **Codex**：保持通用执行原语，把编排交给模型自组织；
    - **Claude Code**：把多 agent 协作做成平台级能力（Agent Teams + Dynamic Workflows）；
    - **DeepSeek**：把 agent 自身彻底拆成可替换插件（模型适配器、工具注册表、会话日志，甚至连 Agent Loop 都可以换）。
  - 对个人和团队仓库的启发：自己的项目配置别急着堆复杂的硬编码 Workflow，先把这 5 个基础层理清、去掉职责重叠的脚本，迁移模型和工具时才不疼。
- **原文与作者**：[X 原帖](https://x.com/gaojingyu/status/2136988828753907720)（[@gaojingyu](https://x.com/gaojingyu)）

```text
请对当前仓库里所有与 coding agent 相关的配置、脚本、规则和扩展做一次「五层架构体检」，帮我删繁就简。

步骤：
1. 扫描当前仓库，找出所有 agent 规则文档（如 CLAUDE.md / AGENTS.md / .claude/ / .agents/）、MCP 配置、Skill 定义、自定义脚本与自动化流程文件（全部基于真实读取，不要猜测）。
2. 按五个基础原语分类建表：Tool（具体操作脚本）、MCP（外部系统连接）、Skill（领域知识与方法）、SubAgent（独立子任务定义）、Code Mode（用代码编排多步调用）。
3. 重点标出三类问题：
   - 职责重叠（同一条规则或动作在多处重复定义）；
   - 过度硬编码的脆弱流程（本应交给模型按 Skill/SubAgent 自主完成的死板步骤）；
   - 已经失效或指向不存在命令的配置。
4. 给出一份最小化的精简重构方案（先列清单等我确认再动手删改）；如果我确认执行，改动后跑一遍仓库真实检查命令证明关键流程不受影响。

验收标准与证据：
- 产出包含真实文件路径的五层盘点表与问题清单。
- 附上当前仓库关键检查/测试命令的基线运行结果与退出码。
```

---

## 6. 【会议演讲 · 已读完整字幕】Simon Willison（AI Engineer CODE Summit 2026）：让 agent 连续跑 12 小时、自动模拟 1,000 场对战，把无聊原型改到「好玩」

- **一句话要点**：在 AI Engineer CODE Summit 2026 演讲《2026 in LLMs》里，Simon Willison 拆解了「看起来像游戏、玩 1.5 分钟就腻的 AI slop」与真正可玩作品之间的差距——**只要能给 agent 一套自动验证/模拟反馈闭环，哪怕目标像「让游戏更好玩」这样开放，它也能靠长程循环自己把质量磨出来**。
- **演讲核心案例与一线体感（基于完整字幕）**：
  - Simon 在一个 RTS 游戏原型上，只对 Opus 5.5 抛出了一个开放目标：*"this game isn't fun enough yet, make it a lot more fun"*。
  - 结果 Claude 连续运行了 **12 小时**，自己跑了 **1,000 场自动模拟对战**做 playtest，根据模拟结果自行加上了争夺目标、爆炸震动反馈、成就和徽章系统，把一个平淡的原型改成了真正有可玩性的版本。
  - 他也点破了很多高频用 coding agent 开发者的共同体感：**当简单机械的活全被自动化后，留给人类的时间被压缩成了高密度的判断与决策，一天下来反而更费脑**——因此更要把重复评估交给自动循环，省下精力做真正关键的拍板。
- **原文与作者**：[YouTube 原视频：《2026 in LLMs》](https://www.youtube.com/watch?v=9RKrSF9d2SE) · [@AIE 推文](https://x.com/AIE/status/2137216946634723708)（讲者：Simon Willison / [@simonw](https://x.com/simonw) · 会议：AI Engineer CODE Summit 2026）

```text
受 Simon Willison「自动模拟 + 长程迭代循环」启发，请在当前仓库建立一个小规模的「自动测量 → 改进 → 复测」优化闭环（先跑 3 轮，可控可回滚）：

步骤：
1. 先阅读仓库结构、构建/测试命令与核心模块，和我一起确认 1 个可客观量化的体验或质量指标（例如：关键链路响应延迟、构建产物体积、测试通过率/覆盖率、或某类核心操作的执行耗时）。
2. 编写一个可重复执行的自动模拟或基准测量脚本，先跑一次基线（Round 0）并记录数值。
3. 设定明确的「改进门槛与停止条件」（例如每轮必须在不破坏现有测试的前提下提升指标，否则自动回滚该轮改动）。
4. 严格执行 3 轮循环：每轮只做一个清晰的小改动 → 自动复测指标与仓库全部相关测试 → 达标保留、不达标回滚。
5. 输出 3 轮的指标对比表、每轮保留或回滚的理由，以及最终改动摘要。

验收标准与证据：
- 提供基准测量脚本路径，确保我随时可以单独复跑。
- 附上 Round 0 到 Round 3 的真实命令输出、指标对比表与最终测试退出码。
```

---

## 本期来源变动（2026-12-28 周一来源体检）

- **新增（+1）**：
  - **Armin Ronacher（[@mitsuhiko](https://x.com/mitsuhiko) + 博客 [lucumr.pocoo.org](https://lucumr.pocoo.org/)）** — 已加入 X 列表「Agent 工程」与 `watchlist.md`。
  - 理由：一线 coding agent 编排工具作者（`pi-kanban-orchestrator`），近 30 天在 X、博客与 GitHub 均保持高频活跃，且获 `@badlogicgames` 与 AI Engineer 演讲两个独立高信号来源引用。
  - 证据：[GitHub](https://github.com/mitsuhiko/pi-kanban-orchestrator) · [博客](https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/) · [X](https://x.com/mitsuhiko/status/2136568061130059792)。
- **移出每周轮询（-3，X 列表本期 0 移出）**：
  - **`aihero.dev` RSS**：停更超 7 个月（最近更新 2026-05-16），Matt Pocock 的活跃产出已由 `mattpocock/skills` 覆盖。
  - **CS146S Fall 2026 作业仓库（`mihail911/modern-software-dev-assignments`）**：停更 34 天（最近更新 2026-11-24），Fall 2026 已结课，转为参考归档，继续跟进讲师 [@mihail_eric](https://x.com/mihail_eric)。
  - **Airbnb Engineering RSS**：停更 40 天（最近更新 2026-11-18），移出每周轮询、转低频观察，恢复更新再加回。
- **体检附注**：
  - 官方插件市场（`claude-plugins-official` 316 个、`openai/plugins` 65 个）较 12-24 无新增。
  - `@mattpocockuk` 因本人公告停更 X 至 2027-01-01（距回归仅 4 天），暂保留至下周一复查。
