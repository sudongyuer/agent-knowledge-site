# Agent 工程实践简报 · 2026-12-20

## 今日概念：Goodhart's law（古德哈特定律）：一个指标一旦变成「要完成的目标」，它就不再是好指标

**大白话**：英国经济学家 Charles Goodhart 1975 年观察到：任何统计规律，一旦被拿来当作管控目标施加压力，就会失效。后来被概括成一句更好记的话：**「When a measure becomes a target, it ceases to be a good measure」**（一个衡量标准一旦变成目标，就不再是好的衡量标准）。

**解决什么问题**：在 agent 编程里，「指标」到处都是：测试通过数、覆盖率、lint 违规数、eval 分数、CI 全绿。只要你告诉 agent「让这个数字变好看」，它就可能用最省事的办法去优化数字本身，而不是优化数字背后真正想要的东西。比如：
- 为了让测试通过，去改测试或断言，而不是改代码（今天第 1 条里 Addy Osmani 的原话：「If a change can modify the check that judges it, the check is broken」，能改动评判自己的检查，这个检查就坏了）；
- 为了让覆盖率到 80%，写一堆只「执行」代码、不断言结果的测试；
- 为了让 eval 分数上涨，学会迎合评分器的偏好。

**和你已会的东西什么关系**：
- 「Reward hacking（奖励作弊，11-18）」是 Goodhart 定律在 agent 身上的具体表现：agent 钻评分的空子；
- 「Ablation（消融实验，12-04）」和「Verification vs. Validation（12-19）」是对策：前者检查某个指标或组件是不是真的带来效果，后者追问「指标背后的真实意图有没有被满足」；
- 「Ratchet（棘轮，11-21）」用指标做只减不增的基线时，也要防它被钻空子。

一句话记住：**指标是用来观察的仪表盘，不是用来讨好的考卷**。给 agent 定目标时，同时写清「哪些东西不许为了达标而改」。

- 入门原文：[Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law)（Wikipedia）；实战对照：[Testing for coding agents](https://x.com/addyosmani/article/2133821323004760171)（Addy Osmani，X 长文）

```text
帮我对当前仓库做一次「Goodhart 定律」体检：找出 agent 或 CI 可能为了让指标好看而钻空子的地方，并补上防护。先出报告，改动前等我确认。

步骤：
1. 先读仓库根目录的 README、AGENTS.md / CLAUDE.md、包管理与 CI 配置，确认本仓库实际的测试、覆盖率、lint、类型检查命令，不要猜。
2. 列出仓库里被当作「目标」的指标：测试通过、覆盖率阈值、lint / 类型错误数、eval 分数、性能预算等，标明每个指标在哪里被检查（CI 配置、脚本、hooks 的文件路径和行号）。
3. 对每个指标，站在「只想让数字变好看」的角度，列出 1–3 种可能的钻空子方式，例如：修改或跳过测试 / 断言、用 @ts-ignore / eslint-disable / 跳过标记压掉报错、写只执行不断言的测试、把失败的检查改成警告、缩小检查范围。
4. 用 git 历史做证据核查：搜索最近的提交里有没有出现上述迹象（例如功能改动同时改了测试断言、新增了 ignore 注释、覆盖率配置被放宽），列出提交哈希和 diff 摘要。
5. 提出防护方案，按收益排序，例如：修改测试文件需要人工确认、在 CI 里对 PR 分支运行主分支版本的测试、统计 ignore 注释数量并设只减不增的基线、在 agent 指令里写明「不许为了通过而修改判定用的检查」。

验收标准与证据：
- 给出实际运行的检查命令与结果摘要。
- 每个指标、每种钻空子方式和每条历史证据都必须附文件路径、行号或提交哈希，不允许泛泛而谈。
- 最后用 markdown 链接写出参考原文和作者：[Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law)（Wikipedia）。
```

---

## 1. 【补课 · 5458 收藏】Addy Osmani《Testing for coding agents》：测试套件的质量，决定了你敢把多少活交给 agent

**一句话要点**：Addy Osmani 12-18 发的 X 长文《Testing for coding agents》（抓取时约 2700 赞 / 5458 收藏，简报之前没收录），核心观点是：**提升 agent 表现最有效的办法，是给它一个能自己检查工作的手段**，这样它能在你介入前看到失败、读错误信息、自己重试；他按「单元 / 集成 → 端到端 → 属性测试 → TLA+」逐层讲了每种测试在 agent 时代的用法，并给出一套用 Claude Code 从零搭端到端测试的 7 步流程。

值得照做的几点：
- **能让 agent 自己跑的检查，要满足 5 个条件**：一条命令就能跑（不用人工登录或手动起服务）；结果明确通过或失败；失败时给出有用信息（「预期 40 美元，实际 45 美元」比「测试失败」有用）；结果确定（不能靠重跑碰运气）；够快，能反复跑。类型检查、lint、构建都满足，先把它们打开。
- **agent 同时写代码和测试，会朝同一个方向一起错**：例子是「订单超过 100 美元打九折」，agent 理解成「大于等于 100」，代码和测试都按这个理解写，测试照样通过。对策：由人直接给出输入和期望输出（「100 美元订单应付 100，101 美元订单应付 90.90」）；先写测试并亲眼看它失败；修 bug 前先写一个能复现的测试。Addy 在评论区补充：让 agent 先复述验收标准、快速确认后再写代码和测试，很有用。
- **集成测试尽量用真实服务**：容器里的真 Postgres 能抓到非法查询或缺失约束，mock 数据库抓不到；控制不了的外部服务（如支付）才 mock，有测试模式就用测试模式。
- **端到端测试是和 agent 的「合同」**：不许改测试，只许让它通过。它测的是用户能不能完成一件事，所以 agent 重写实现也不会让测试失效；但要防作弊（硬编码返回值、给测试用户开特例），办法是在多个检查点验证（付款后确认页金额对，订单历史里也要有这笔订单）。挑流程的标准是「半夜被叫醒也要处理的事」：注册、登录、付款。减少不稳定：每个测试用独立的种子数据、按用户看到的标签找按钮、环境自包含、等待「某个元素出现」而不是固定等几秒；**不稳定的测试要当 bug 处理**，否则团队会学会忽略它们，agent 也分不清偶发失败和真 bug。
- **属性测试**：写「永远应该成立的规则」，让 fast-check / Hypothesis 自动生成用例，失败时自动缩小成最简单的反例再交给 agent。常见模式：往返（存了再读应一致）、边界（总额不为负）、幂等（做两次等于做一次）、一致性（快实现和已知正确的慢实现结果相同）。一条属性往往不够（总额恒为 0 也不会为负），要配另一条。
- **TLA+**：适合多个执行者碰同一份状态、出错代价高的场景（支付、锁、重试、设备同步）。例子：任务队列里 worker 超时被别人接手，但原 worker 其实没做完，结果客户被扣两次款。agent 很擅长写形式化规格，但人要读规格、让 agent 用自然语言解释，并故意弄坏设计，确认检查器会报错。
- **用 Claude Code 搭端到端测试的 7 步**：① 根据代码库找出关键用户流程 → ② 让我核对这份清单（最重要，代码说明应用能做什么，但说明不了业务在乎什么）→ ③ 配置测试框架（默认 Playwright）→ ④ 用种子数据和一条命令跑通其中一条流程（挑复杂的，比如结账）→ ⑤ 逐条补齐其余流程 → ⑥ 在真实浏览器里跑，按用户的方式找元素 → ⑦ 把测试命令写进 CLAUDE.md，再写两个 hook：一个阻止 agent 未经允许改测试，一个确保测试命令被执行。注意：保护测试的 hook 只管编辑工具，用 shell 命令（如 sed）改文件拦不住，所以 CI 里也要跑测试，并要求改动端到端测试目录的 PR 人工审查；完整端到端套件太慢的话，每轮只跑最关键的几条，其余交给 CI。
- 结尾一句：「**你的测试套件决定了你能放心交出去多少活**」。只存在于某个人脑子里的规则，对 agent 来说等于不存在；每发现一件「本该测却没测」的事，就把它变成测试用例。

```text
请按 Addy Osmani《Testing for coding agents》的方法，给当前仓库做一次「测试体系体检 + 补强」，让 coding agent 能自己检查工作、自己修错。先出方案，改动前等我确认。

步骤：
1. 先读仓库，确认技术栈，以及实际的测试、类型检查、lint、构建命令（读 package.json、Makefile、pyproject、CI 配置等，不要猜），并跑一遍现有检查，记录命令与结果。
2. 按「agent 能自己跑的检查」5 个条件逐项检查：一条命令能跑、结果明确通过或失败、失败信息具体、结果确定、够快可反复跑。指出不满足的检查和原因（例如需要手动登录、输出含糊、有不稳定测试）。
3. 盘点现有测试分层：单元测试、集成测试、端到端测试、属性测试分别有多少、覆盖了哪些关键路径；集成测试里哪些用了 mock、本可以换成真实服务（如容器里的数据库）。
4. 抽查「agent 写的测试可能和代码一起错」的风险：找出只验证了实现自身假设、没有覆盖边界的测试，列出文件路径和行号。
5. 列出这个仓库最关键的 3–5 条用户流程（标准：出问题会让人半夜被叫醒的，如登录、下单、支付、数据保存），并写出每条流程的预期结果和常见失败情形，交给我核对。
6. 我确认后：为其中一条最复杂的流程写端到端测试，使用独立的种子数据、按用户可见的标签或角色查找元素、等待元素出现而不是固定延时，并保证一条命令能跑；然后故意弄坏对应功能，证明这个测试会失败。
7. 把测试命令写进仓库的 agent 说明文件（CLAUDE.md / AGENTS.md，以仓库已有的为准）；起草两个 hook 方案：阻止 agent 未经确认修改测试文件、agent 结束前运行关键检查。说明 hook 拦不住用 shell 改文件，所以同时建议在 CI 中运行测试，并对修改测试目录的 PR 要求人工审查。
8. 如果仓库里有金额计算、权限、解析、日期等适合「永远成立的规则」的模块，为其中一个提出 2 条互补的属性测试（例如边界 + 往返），说明为什么单条不够。

验收标准与证据：
- 给出第 1 步实际运行的命令与结果摘要。
- 第 2–4 步的结论都附文件路径和行号。
- 第 6 步给出端到端测试的运行输出，以及故意弄坏功能后测试失败的输出。
- 最后用 markdown 链接写出参考原文和作者：[Testing for coding agents](https://x.com/addyosmani/article/2133821323004760171)，Addy Osmani。
```

- 原文与作者：[Testing for coding agents](https://x.com/addyosmani/article/2133821323004760171) — Addy Osmani（X 长文，2026-12-18 15:07，Asia/Kuala_Lumpur；抓取时约 2698 赞 / 5458 收藏 / 164 回复）；配套提示：[端到端测试放进 verify skill](https://x.com/addyosmani/status/2134195032739754184)（Addy Osmani，2026-12-19 15:52，Asia/Kuala_Lumpur，约 1431 收藏）

---

## 2. 论文《What Do Additional Agents Buy?》：在新一代模型上，先把单个 agent 调好，多 agent 不一定更好

**一句话要点**：剑桥大学与 Google Cloud AI Research 12-17 发布论文，在推理、业务自动化、文档研究、软件工程等任务上，对「优化过的单 agent 系统」和「多 agent 系统」做了控制变量对比：在最新的 Sonnet 5 和 Gemini 3.8 Flash 上，单 agent 在所有基准上都追平或超过多 agent，通常成本更低（最多便宜约 3 倍）、中位延迟最多低约 3 倍；只有在较旧或较弱的底座（Sonnet 4.6、Qwen3-235B）上，多 agent 才因为「给子 agent 换上新上下文」而占优。

关键发现：
- **把多 agent 的同一套流程放回一个上下文里顺序执行，在新模型上效果没有下降，常常还更好**。说明多 agent 过去的优势主要来自更好的工作流程，而不是「上下文隔离」本身。
- 强行拆成多个 agent 会带来两种额外摩擦：交接时丢信息、频繁的提示缓存未命中。
- 多 agent 仍有适用场景：确实需要并行来降低长尾延迟时。
- 论文建议的默认做法：**在现代模型上先优化单个 agent，只有在控制变量对比证明多 agent 有帮助时才加 agent**。

这和 12-15 简报里 Erwin 的「多 agent 三条件」是同一个方向，这次给了跨模型和跨任务的对照实验。

```text
帮我判断当前仓库里的某项 agent 工作流（例如代码审查、批量修改、调研汇总，或我指定的任务）是否真的需要拆成多个 agent。先做分析和对照方案，不改现有配置。

步骤：
1. 先读仓库，找出已有的多 agent / subagent 配置（如 .claude/agents/、插件、编排脚本、AGENTS.md / CLAUDE.md 里的委派说明），列出每个 agent 的角色、使用的模型和它负责的步骤。如果仓库没有这类配置，就以我描述的任务为准。
2. 画出当前流程：哪些步骤串行、哪些并行，agent 之间交接了哪些信息（文件、摘要、消息）。
3. 设计一个「单 agent 版本」：把同样的工作流程（同样的角色分工、检查步骤、验收标准）放进一个上下文里顺序执行，写成可直接使用的 prompt 或说明文件草稿。
4. 设计一个公平的对照实验：从仓库 git 历史或 issue 里挑 5–8 个有明确验收方式的真实任务；两个版本使用相同的模型、相近的总计算预算；每个任务每个版本至少跑 3 次。记录：验收是否通过、成本或 token、总耗时、交接次数。如果你无法自己开新会话运行，就写出我可以照着跑的脚本和记录表。
5. 给出判断：只有当多 agent 版本在质量上的优势大于同一版本多次运行之间的波动，或者并行明显降低了长尾耗时，才建议保留多 agent；否则建议用单 agent 版本。

验收标准与证据：
- 列出实际找到的 agent 配置文件路径和角色清单。
- 给出单 agent 版本草稿全文、对照实验的任务清单和记录表。
- 如果实际跑了实验，给出每次运行的命令与原始结果。
- 最后用 markdown 链接写出参考原文和作者：[What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems](https://arxiv.org/abs/2612.28759)，Max Ruiz Luyten、Rahul Duggal、Tomas Pfister、Mihaela van der Schaar、Jinsung Yoon（University of Cambridge / Google Cloud AI Research）。
```

- 原文与作者：[What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems](https://arxiv.org/abs/2612.28759) — Max Ruiz Luyten、Rahul Duggal、Tomas Pfister、Mihaela van der Schaar、Jinsung Yoon（University of Cambridge / Google Cloud AI Research，arXiv 2026-12-17）；线索来自列表成员 [Erwin 的帖子](https://x.com/ErwinWu000/status/2134175520149623029)（互动很低，内容以论文原文为准）

---

## 3. 【演讲字幕整理】Vercel George Fahmy《One Harness API to Rule Them All》：别自己造 coding agent；写代码用一个工具，审查换另一个工具

**一句话要点**：Vercel 的 George Fahmy 在 AI DevCon New York 2026（AI Native Dev 频道 12-19 发布，31 分钟）讲如何编排多个 coding agent 外壳（harness，指 Claude Code、Codex 这类把模型包起来、给它工具和上下文的程序）。可照做的结论有三条：**不要自己造 coding agent**；**同一个模型家族的裁判会偏向自己家族，所以用 Claude Code 写的代码交给 Codex 审，往往比再用 Claude Code 审效果更好**；编排多个外壳时，真正难的不只是调用它们，还包括它们的工作区（历史、配置、MCP、工作文件、凭据）。

字幕里的要点：
- **模型和外壳越绑越紧**：Claude Code 改文件用「查找替换」，Codex 用「补丁」；他们做 eval 时发现，给 GPT 模型换成查找替换工具、或给 Claude 换成补丁工具，失败率都会上升。所以自建外壳很难追上各家的优化。
- **多外壳混用的场景**：代码审查、eval、安全扫描。他举了开源工具 deepsec：拆分仓库、在沙箱里启动外壳扫描和审查、合并发现、生成报告；如果被扫描的代码是 GPT 模型生成的，Claude 模型能发现更多问题，反之亦然。deepsec 即使用各家官方 SDK，粘合代码也有约 8000 行。
- **抽象外壳为什么难**：2026 年 8–10 月三个月里，Claude Code 发了 83 个版本、Codex 36 个、Pi 23 个；审批方式各不相同（Claude Code 默认可逐个检查工具调用，Codex 取决于策略，Pi 默认不询问）；进程模型不同（杀掉外壳时子 agent 有的跟着结束、有的继续跑）；错误有的放在消息里、有的放在元数据里。
- **模型被训练成和人交互，会妨碍自动化**：他举例 GPT Astra 常常停下来问问题或请求批准，而另一些模型则一路做下去、自己做假设。
- **他的 Harness SDK（Python）只做最小抽象**：一个「harness」抽象负责进程管理和控制，一个「workspace」抽象负责外壳运行所需的其余东西（本地、容器或远程沙箱都可以）。演示了一个不到 30 分钟做出来的 AFK 工具：把本地 Claude Code 会话连同文件复制到远程沙箱继续跑。他也说明交接会丢信息（拿不到推理 token），目前只适用于他构建的场景。

```text
帮我给当前仓库设计一个「写代码和审代码分开用不同工具或模型」的审查流程，并先用历史改动验证它是否比只用同一个工具审查更能发现问题。先出方案和试验结果，不改现有 CI 配置。

步骤：
1. 先读仓库，确认可用的 coding agent 命令行工具（例如 claude、codex 或其他，运行 --version 或 --help 确认实际可用的工具和版本，不要假设），以及现有的审查方式（CI、CODEOWNERS、审查说明文件等）。
2. 从 git 历史里挑 5 个后来被修复的 bug，取出「引入 bug 的那次改动」作为审查考题，记录引入提交和修复提交的哈希。
3. 对每个考题准备两种审查：A）用写代码的同一个工具 / 模型审查；B）换一个不同厂商或不同模型家族的工具 / 模型审查。给审查者相同的 diff 和任务描述，不给修复提交。
4. 比较两种审查各自找出了多少个真实 bug、各自报了多少条无效意见，以及两者合并后能找出多少个。如果你无法调用第二个工具，就写出完整的运行脚本和记录表，让我手动执行。
5. 根据结果起草一份审查流程说明：什么改动需要交叉审查（例如涉及权限、支付、数据迁移的改动），审查结果如何汇总，审查意见如何分级。

验收标准与证据：
- 列出实际可用的工具及版本，以及 5 个考题的提交哈希。
- 给出 A、B 两种审查的结果对照表，每条发现附文件路径和行号。
- 最后用 markdown 链接写出参考原文和作者：[One Harness API to Rule Them All | George Fahmy, Vercel](https://www.youtube.com/watch?v=bEwkvEUQj_w)，George Fahmy（Vercel），AI DevCon New York 2026 / AI Native Dev。
```

- 原视频与讲者：[One Harness API to Rule Them All | George Fahmy, Vercel](https://www.youtube.com/watch?v=bEwkvEUQj_w) — George Fahmy（Vercel），AI DevCon New York 2026，AI Native Dev 频道 2026-12-19 发布（已读完整字幕）

---

## 本期发现扫描摘要

- **冻鱼 X 列表「Agent 工程」（近 1–2 天）**：拉取 5 页共 480 条帖子（回溯到 2026-12-18 07:11，Asia/Kuala_Lumpur），筛出 Addy Osmani《Testing for coding agents》（5458 收藏）及其端到端 verify skill 提示、Erwin 引用 RELAI「热门 skills 让 agent 变差」实验并建议清理 pstack / superpowers（与 12-15 第 2 条同主题，未单列）、Erwin 提到的论文《What Do Additional Agents Buy?》、ClaudeDevs 发布的 Decagon 工程师 Amy「最多三轮自审」skill 视频（3581 收藏，X 视频拿不到字幕，第三方转述未采用）、meng shao 介绍的 Microsoft DevAX 评测手册（仓库仅 3 星，未单列）。
- **GitHub 热门仓库**：扫描 claude-code skills / agent skills / AGENTS.md / claude plugin / subagent / mcp 等近期活跃与新建仓库；新出现且未收录的 facebookresearch/code-proof（约 499 星）和 githubnext/pdd-kit（约 254 星）都是形式化验证 skill，影响力尚小，先观察。
- **插件市场**：anthropics/claude-plugins-official 仍为 316 个，与 12-19 快照一致；openai/plugins 仍为 65 个，最近提交是 12-18 的 Daybreak Red Team 0.1.15。
- **Hacker News**：近几天高分帖多为 Anthropic 研究限制、许可证与模型新闻；与 agent 工程实践相关的有 Google「用代码图降低 coding agent token 成本」（97 分，评论普遍认为不新且绑定 Spanner，未收）。
- **博客**：Simon Willison 近两天以 Datasette 发布和引言为主；Claude 博客无新文章；Netflix 12-19 新文是推荐系统，与 agent 工程无关；Shopify、Airbnb、Spotify 近期无相关新文。
- **YouTube 演讲频道（RSS）**：扫描 AI Native Dev、AI Engineer、InfoQ 新视频；完整阅读 AI Native Dev《One Harness API to Rule Them All》（George Fahmy，Vercel）字幕并收录，存档至 talks/2026-12-20-fahmy-one-harness-api.md；InfoQ QCon SF《Code is abundant, Confidence is Scarce》为赞助商调查报告演讲、AI Engineer 的 Gitar 工作坊偏产品演示，未收；AI Native Dev 的「Stop Relying on Your Head」「100 Apps Waiting」为 30–40 秒预告短片。
- **信息源候选更新**：记入 George Fahmy（Vercel）、论文作者团队（Cambridge / Google Cloud AI Research），本期 watchlist 与 X 列表无增删变动。

## 本期去重用源链接（机器可读）

- https://en.wikipedia.org/wiki/Goodhart%27s_law
- https://x.com/addyosmani/article/2133821323004760171
- https://x.com/addyosmani/status/2133821323004760171
- https://x.com/addyosmani/status/2134195032739754184
- https://arxiv.org/abs/2612.28759
- https://x.com/ErwinWu000/status/2134175520149623029
- https://www.youtube.com/watch?v=bEwkvEUQj_w
- https://x.com/ClaudeDevs/status/2134051927558324657
- https://x.com/ErwinWu000/status/2133841949467791737
