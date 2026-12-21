# Agent 工程实践简报 · 2026-12-21

## 今日概念：Shift left（左移）：把检查和修正提前到流程更早的阶段，问题越早发现越便宜

**大白话**：软件开发流程画成时间线，左边是需求、设计、写代码，右边是测试、上线和事后修 bug。「Shift left（左移）」就是把测试、检查这类原本放在右边的工作，往左边挪：尽量在写代码时、甚至在设计和提需求时就发现问题。这个说法最早指「左移测试」，Wikipedia 的定义是「在生命周期更早的阶段做测试（也就是在项目时间线上往左移）」。原因很简单：同样一个 bug，写代码时发现，改一行就好；上线后才发现，就要排查、回滚、通知用户，代价大得多。

**放在 agent 编程里是什么意思**：poteto 12-20 发了一句「whenever you find yourself correcting your agent, tell it to "shift left"」（每当你发现自己在纠正 agent，就让它「shift left」），约 3961 收藏，是这两天列表里互动最高的帖子。她本人没有展开解释。列表成员 Dex Horthy 引用这条帖子时的解释是：「shift left - find the things that are easy to fix cheaply early on in the process, vs leaving all feedback for the end」（找出那些在流程早期就能便宜修好的问题，而不是把所有反馈都留到最后）。按这个意思理解：你纠正 agent 时，别只让它改眼前这一次的结果，而是让它把这次教训往前挪，变成下次一开始就会遵守的规则、测试或检查，这样同样的错下次不用你再纠正。

**解决什么问题**：和 agent 协作时，很多纠错是「事后补救」：它做错了，你指出来，它改掉，下次换个会话又犯同样的错。每纠正一次，就多花一次你的注意力。左移就是把「你每次都要说一遍的纠正」变成「它开工前就带着的约束」。

**和你已会的东西什么关系**：
- 「Deterministic hooks（确定性 hooks，11-06）」和 Stop hook 自动验收（12-18）是左移的落地手段：把「做完要检查」从靠人提醒，提前成每次结束都会自动执行的检查；
- 「Agent-ready codebase（agent 就绪代码库，10-28）」是在代码库层面左移：提前把测试、类型、清楚的结构准备好；
- 12-18 的 Kun Chen「每周本地 RLHF」是另一种左移：把一周里零散的人工纠偏，整理成以后自动生效的规则；
- 「Backpressure（背压，12-16）」管的是流程里堆积的量，左移管的是问题被发现的时间点。

一句话记住：**别只修这一次的结果，要把这次的教训放到下一次的起点**。

- 入门原文：[Shift-left testing](https://en.wikipedia.org/wiki/Shift-left_testing)（Wikipedia）；当天出处：[poteto 的「shift left」帖](https://x.com/poteto/status/2134680206749352047)（poteto）；解释：[Dex Horthy 的引用帖](https://x.com/dexhorthy/status/2134708945508016447)（Dex Horthy）

```text
帮我在当前仓库做一次「Shift left（左移）」体检：找出最近我和 agent 反复在事后纠正的问题，把它们提前成开工前就会生效的规则或自动检查。先出报告和方案，改动前等我确认。

步骤：
1. 先读仓库根目录的 README、AGENTS.md / CLAUDE.md、.claude/ 或同类 agent 配置、CI 配置和包管理文件，确认本仓库实际的测试、类型检查、lint、构建命令，不要猜。
2. 收集「事后纠正」的证据：最近 2–4 周的 git 提交（尤其是 fix、review、revert、follow-up 类提交）、可用时只读查询的 PR 评审意见，以及仓库里已有的规则文件。如果某类记录不存在，直接说明，不要编造。
3. 找出重复出现的纠正（同类问题至少出现 2 次），每条写清：问题是什么、在流程的哪个阶段才被发现（写代码时 / 本地检查 / CI / 评审 / 上线后）、证据（提交哈希、文件路径和行号）。
4. 对每条重复问题，提出一个「左移」方案，按确定性从高到低优先选择：① 类型约束或 lint 规则；② 测试用例；③ pre-commit 或 agent hook（例如结束前自动运行检查）；④ CI 检查；⑤ 实在无法自动化时，才写进 AGENTS.md / CLAUDE.md，并且只写一句。
5. 评估每个方案的成本和误报风险：会不会拖慢每次运行、会不会误伤合理改动。只推荐高把握的方案（最多 5 条），其余标为「继续观察」。
6. 提醒我：规则文件不要因为左移而无限变长；能用自动检查表达的，就不要写成文字规则。

验收标准与证据：
- 给出第 1 步实际运行的检查命令与结果摘要。
- 重复问题清单中每条都附提交哈希或文件路径、行号。
- 给出最多 5 条左移方案的最小改动草稿（diff），说明为什么选这种落地形态。
- 最后用 markdown 链接写出参考原文和作者：[Shift-left testing](https://en.wikipedia.org/wiki/Shift-left_testing)（Wikipedia）；[whenever you find yourself correcting your agent, tell it to "shift left"](https://x.com/poteto/status/2134680206749352047)（poteto）。
```

---

## 1. Kun Chen 的每周架构体检 prompt：找出一周里被反复打补丁的地方，追问背后是不是架构问题

**一句话要点**：Kun Chen 12-21 分享了他开始每周定时运行的一个 prompt（约 550 收藏）：让 agent 分析过去一周代码库的改动，找出**反复被打补丁的区域**，判断这些问题背后有没有更深的架构原因，再提出能从结构上防止这一整类问题的改进方案，并用「改前 vs 改后」的 SVG 架构图展示（图大、字少），由人决定采纳哪些。

为什么值得照做：
- agent 修 bug 往往是「哪里报错补哪里」，同一个模块一周被修好几次，说明问题可能不在这一行代码，而在模块划分、数据流或接口设计。这个 prompt 把视角从单个补丁抬到「这一类问题」。
- 它和 12-18 简报介绍的 Kun Chen「每周本地 RLHF」是一对：那个从你一周的审批和纠偏里提炼**规则**；这个从一周的代码改动里找**架构**层面的根因。两个都可以做成每周自动化。
- 用前后对比的架构图而不是长篇文字汇报，方便你快速判断值不值得改。

```text
请对我的仓库做一次「每周架构体检」：分析过去一周的改动，找出反复被打补丁的地方，判断背后有没有更深的架构原因，并提出能从结构上防止这一整类问题的改进方案。只分析和提方案，不要修改代码。

步骤：
1. 先读仓库的 README、AGENTS.md / CLAUDE.md 和目录结构，了解模块划分；确认本仓库用的版本控制和查看历史的命令。
2. 列出过去 7 天的提交和改动文件（如果过去 7 天改动很少，就扩大到 14 天并说明）。统计每个文件、每个模块被修改的次数，以及其中属于修复（fix、bug、hotfix、patch、revert 等）的次数。
3. 找出「反复被打补丁」的区域：同一文件或同一模块在这段时间里被多次修复，或者同一类问题在不同地方反复出现。每处附上提交哈希和简短的改动说明。
4. 对每处区域追问根因：是局部实现错误，还是架构问题（例如职责划分不清、同一逻辑散落在多处、模块之间耦合过紧、缺少统一的校验或数据入口、接口设计让调用方容易用错）？给出判断依据，引用具体代码位置。
5. 对确认有架构原因的问题（最多 3 个），提出结构性改进方案：说明改什么、为什么能防止这一整类问题、影响哪些模块、风险和迁移成本。
6. 为每个方案画一张「改前 vs 改后」的 SVG 架构图，图大、字少，保存为文件并告诉我路径；再用几句话说明每个方案的取舍，由我决定采纳哪些。

验收标准与证据：
- 给出过去一段时间的提交统计表（模块 / 文件、修改次数、修复次数）。
- 每处反复打补丁的区域和每条根因判断都附提交哈希或文件路径、行号。
- 给出每个方案的前后对比 SVG 文件路径，并确认 SVG 能正常打开。
- 不要修改任何代码或配置。
- 最后用 markdown 链接写出参考原文和作者：[Kun Chen 的每周架构体检 prompt](https://x.com/kunchenguid/status/2134778383515160677)（Kun Chen）。
```

- 原文与作者：[another high value prompt i started running as a weekly automation…](https://x.com/kunchenguid/status/2134778383515160677) — Kun Chen（@kunchenguid，2026-12-21 06:30，Asia/Kuala_Lumpur；抓取时约 286 赞 / 550 收藏）

---

## 2. 【演讲字幕整理】Moog Music Geert Bevin《A Dream Factory for an Instrument Made of Light》：几乎不读代码也能交付，靠的是测试、变异测试和五条规则

**一句话要点**：Moog Music 软件开发总监 Geert Bevin 在 AI DevCon New York 2026 做闭幕演讲（AI Native Dev 频道 12-20 发布，约 37 分钟）：他用 Claude Code 的 auto mode，两个月做出一款在 Vision Pro、iPhone、iPad 上用双手演奏的乐器 Glinster，期间**几乎没有读代码**。他的结论是：敢不读代码，是因为保留了几十年软件工程里的流程——单元测试、功能测试、变异测试、CI/CD、真人测试；同时他也讲了 agent 经常「看不见自己的失败」。

字幕里值得照做的几点：
- **不读代码 ≠ 不要流程**：他保留的保障是单元测试、功能测试、变异测试、快速发布、真人测试者、CI 和 CD 流水线，「最大的保障其实是我自己」——他作为产品设计者亲自试用。
- **把 agent 当团队成员，而不是告诉它怎么做**：他一开始总想指挥 Claude「去看这份文档」「你这里有线程问题」，后来改成像带七人团队一样，不微观管理，而是给足它成功所需的信息，让它自己决定怎么做。他的反馈多是体验层面的，比如「我弹不出脑子里的旋律」「这个音色太暗，应该更空灵」。
- **agent 看不见自己的失败**：他举了几个例子，共同点是 agent 以为自己做对了。原因通常有三种：接到了错误的抽象层级；测试写在了另一个粒度上；缺少让 agent 能验证结果的基础设施。例子一：显示手部翻转角度的表盘长期不工作，因为检查只测了最底层，没发现它根本没接到输入事件；他口头指出、发截图、录视频，Claude 都不信，直到他在另一台设备上排除了设备、代码版本和构建的问题。例子二：应用启动要 30 秒，他自己推测是渲染星云太慢，把 Claude 带偏去优化不需要优化的地方；最后 Claude 在每一步加了耗时统计，才发现是音频会话还没就绪就先启动音频，进入了长时间等待。例子三：重构后 MIDI 消息其实没有被送进队列，但 agent 以为 MIDI 正常。**教训：排查时先测量，不要先按自己的猜测指挥 agent。**
- **他总结的五条规则**（按字幕原话整理）：
  1. 发现一个错误，就四处看看有没有同类的错误；
  2. 做自审：每次修复或实现功能后，写测试、自己审一遍、反复迭代，并确认「没有这个测试时，改动确实会失败」（他说变异检查让结果可靠了很多）；
  3. 审查时总是从干净构建开始；
  4. 审查发现如果没有百分之百把握，先来问我，不要陷入无限自我审查的循环；
  5. 没有我做最后把关，不许提交。他把关时不逐行读代码，而是看改了哪些文件、改动落在哪些部分、架构上是否合理，他说这样也能发现很多问题。
- **远程会话让他能边工作边迭代**：在家同一 Wi-Fi 下直接把构建推到手里的设备；不在家时，自动走单独的测试环境完成打包、签名、公证并上传，他有空再下载试用。

```text
请参考 Geert Bevin 演讲中的做法，检查当前仓库的「agent 自动验证」是否可靠，重点找出 agent 可能「以为自己做对了、其实没做对」的地方。先出报告，改动前等我确认。

步骤：
1. 先读仓库的 README、AGENTS.md / CLAUDE.md、测试配置、CI 配置和 hooks 配置，确认本仓库实际的构建、测试、lint、类型检查命令，并实际运行一遍，记录命令和结果。
2. 检查验证是否接在正确的层级：找出只测了底层函数或模块、却没有验证它们真的被上层调用或接入真实输入输出的测试（例如功能在界面或集成层面已经失效，单元测试仍然通过）。列出文件路径和行号，并说明风险。
3. 检查测试是否真的能抓到错误：挑 3 个关键功能，分别故意做一个小破坏（例如改反一个条件、删掉一次调用），运行相关测试，看测试是否失败；记录每次破坏和测试结果，然后恢复改动。如果仓库已有变异测试工具，直接运行它并给出结果。
4. 检查 agent 的工作规则里是否已有类似下面的要求，没有的话给出最小草稿：
   - 发现一个错误后，搜索代码库里有没有同类错误；
   - 每次修复或实现后写测试、自审，并确认去掉修复后测试会失败；
   - 审查或验证前从干净构建开始；
   - 对没有把握的审查发现，先询问人，不要无限循环自审；
   - 提交前由人把关，并在提交说明里列出改动的文件和模块，方便人从架构层面快速检查。
5. 检查排查流程：如果仓库里有性能或启动慢之类的历史问题，看看是否有逐步测量耗时的手段；建议 agent 排查问题时先加测量、拿数据，而不是先按猜测优化。

验收标准与证据：
- 给出第 1 步实际运行的命令与结果摘要。
- 第 2 步的每个发现附文件路径和行号。
- 第 3 步给出每次故意破坏后的测试输出，并确认改动已恢复（git status 干净或说明剩余改动）。
- 给出第 4 步的规则草稿，说明建议放在哪个文件。
- 最后用 markdown 链接写出参考原文和作者：[A Dream Factory for an Instrument Made of Light | Geert Bevin, Moog Music](https://www.youtube.com/watch?v=5bDYF02lt1E)，Geert Bevin（Moog Music），AI DevCon New York 2026 / AI Native Dev。
```

- 原视频与讲者：[A Dream Factory for an Instrument Made of Light | Geert Bevin, Moog Music](https://www.youtube.com/watch?v=5bDYF02lt1E) — Geert Bevin（Moog Music），AI DevCon New York 2026 闭幕演讲，AI Native Dev 频道 2026-12-20 发布（已读完整字幕）

---

## 3. Anthropic 总结六支团队怎么评估新模型：用真实工作出题，每个推理强度都测一遍，不只看通过率，还要回头检查 eval 本身

**一句话要点**：Anthropic 12-17 发布文章《How to evaluate new models: four best practices from six teams》，总结 Optiver、Rogo、Deloitte、Walleye Capital、Factory、Box 六支团队评估新模型的做法。公开基准正在被新模型刷到接近满分（文章举例：SWE-bench Pro 的一个子集上，Opus 5.5 解决 89.9%，Fable 5.2 解决 93%），而且小差距有时来自基础设施噪声，所以要**用自己的真实工作来评估**。

四条做法：
- **用真实工作出题，按自己团队的标准打分**：Rogo 请金融从业者写了 928 个开放式研究任务，由 52 位金融从业者写出 15,656 条评分标准、12 位资深评审独立审核，每个任务平均 17 条带权重的标准，评的是研究过程、概念运用和分析严谨度，而不只是最终数字对不对。原话：「答案错但推导清楚，一分钟就能修好；答案对但没有推导，就不能信，也就不能用。」Walleye Capital 让 agent 在自家代码的真实检出和真实市场数据上做任务，理由是公开基准「不跑在我们的数据、代码和惯例上」。
- **新模型出来时，把每个推理强度（effort）都重新测一遍**：推理强度决定模型回答前思考、检查、探索多少。Optiver 用内部交易实习生考题（88 题）测，每个模型每个强度各做 5 遍：Opus 5.5 在 medium 强度得 75.7%，Opus 5 在 extra-high 强度得 75.0%，而前者输出 token 少 53%。Factory 发现 Opus 5.5 在 medium 强度追平 Opus 5 在 high 强度，输出 token 少 20–25%，于是第一次把默认强度设为 medium。Deloitte 的做法是：为每类工作定质量标准，找出**能稳定达标的最低强度**；并且把人复查和修改的时间也算进成本，「答案便宜了，但如果要重跑或花更多时间修，整件事可能更贵」。
- **不只看通过或不通过**：Box 在同一次运行里同时记录 token、成本、耗时和调用的工具，并重复运行看结果是否稳定，原话：「跑一次告诉你模型能做到什么，重复跑告诉你它会做到什么。」Deloitte 评估代码审查时，同时统计漏掉的 bug 和误报：只看抓到多少 bug，会奖励把所有可能问题都报出来的模型；只看误报，几乎不报问题的模型会显得很好。
- **检查 eval 本身，而不只是检查模型**：Optiver 有一道题，之前所有模型都没发现「把纳秒时间戳转成浮点数会丢精度」这个坑，Opus 5.5 发现了并改用完整精度重算；这道基准因此接近饱和，Optiver 打算在同一领域出更难的题。Rogo 会淘汰所有模型都能通过的题，并补上检验产品新能力的题：「把 eval 当产品来维护，而不是一次性报告。」

```text
帮我为当前仓库搭一套「评估新模型或新推理强度」的小型 eval：用本仓库的真实任务出题，比较不同模型或不同推理强度的质量、成本和稳定性。先出方案，运行前等我确认。

步骤：
1. 先读仓库，确认可用的 coding agent 命令行工具、模型选项和推理强度设置（运行 --help 或查阅本机已安装工具的文档确认，不要假设），以及现有的测试和检查命令。
2. 从 git 历史、issue 或 PR 里挑 8–12 个真实任务作为题目，优先选有明确验收方式的（例如后来被修复的 bug、已合并的功能）。每道题记录来源提交或 issue，并准备好起始状态。
3. 为每道题写评分标准：不要只看最终是否通过，还要写出过程要求（例如是否先复现问题、是否补了测试、是否改动了不该改的文件）。如果适合，加入「陷阱」检查，惩罚那些声称做完但实际没验证的结果。
4. 设计对照：至少比较两个模型，或同一模型的两个以上推理强度。每个组合每道题至少跑 3 次。记录：是否通过验收、评分标准得分、耗时、token 或成本、agent 轮数、多次运行之间是否稳定。如果你无法自己运行，就写出我可以照着跑的脚本和记录表。
5. 汇总结果：找出「能稳定达标的最低成本组合」作为默认；同时列出漏报和误报（如果题目包含审查类任务）。注意把失败后重跑和人工修改的成本也算进去。
6. 检查 eval 本身：标出所有组合都通过的题（考虑以后淘汰）和所有组合都失败的题（检查是题目或评分有问题，还是确实太难），并建议如何补充更难或更贴近真实工作的题。

验收标准与证据：
- 列出实际可用的工具、模型和推理强度选项及其确认方式。
- 给出题目清单（每道附来源）和评分标准。
- 如果实际运行了，给出每次运行的命令与原始结果表；否则给出脚本和记录表。
- 不要修改仓库的业务代码；eval 文件放在单独目录，提交前等我确认。
- 最后用 markdown 链接写出参考原文和作者：[How to evaluate new models: four best practices from six teams](https://claude.com/resources/articles/how-teams-evaluate-new-models)，Anthropic（Claude 官方文章，介绍 Optiver、Rogo、Deloitte、Walleye Capital、Factory、Box 的做法）。
```

- 原文与作者：[How to evaluate new models: four best practices from six teams](https://claude.com/resources/articles/how-teams-evaluate-new-models) — Anthropic（Claude 官方文章，2026-12-17 发布）

---

## 本期发现扫描摘要

- **冻鱼 X 列表「Agent 工程」（近 1–2 天）**：拉取 6 页共 573 条帖子（回溯到 2026-12-18 14:38，Asia/Kuala_Lumpur）。高互动且未收录的有：poteto「shift left」（约 3961 收藏，用作今日概念）、Kun Chen 每周架构体检 prompt（约 550 收藏，第 1 条）；Addy Osmani 的 Stop hook 提示（约 1870 收藏）与 12-18 简报 Lydia Hallie 的 Stop hook 内容重复，且已被 prompt-collector 收录，未单列，但其评论区补充了实用细节：Stop hook 输入里的 stop_hook_active 为 true 时应直接放行以防死循环；检查要快，只跑改动附近的测试；反馈只输出失败用例名和第一条错误；防止 agent 为了通过而给测试加跳过标记。Dex Horthy 分享 Oskar Wickström 的属性测试视频（X 视频，未取字幕）。宝玉分享「更多用 Sub Session 而不是 SubAgent」（约 66 收藏，互动不高，未单列）。meng shao 介绍斯坦福 CS329Z Engineering AI Agents 课程资料公开（低互动，记入候选）。
- **GitHub 热门仓库**：扫描 claude-code skills / agent skills / AGENTS.md / claude plugin / subagent / mcp / codex 等近期活跃与 11-25 后新建仓库，与 store 全文比对。头部 skills 仓库（mattpocock/skills、obra/superpowers、anthropics/skills 等）均已收录；未收录的新仓库多为视频、图像、交易、API 中转等主题外项目，或星数不高的配置检查小工具，没有值得补课的 agent 工程实践仓库。
- **插件市场**：anthropics/claude-plugins-official 仍为 316 个，与 12-20 快照一致；openai/plugins 仍为 65 个，最近提交仍是 12-18 的 Daybreak Red Team 0.1.15。
- **X 全站搜索**：中英文搜索 Claude Code / Codex / skills / AGENTS.md / subagent / evals 等近几天帖子。Arpit Bhayani 的 agent swarm 小原型教学帖（约 477 收藏）与 12-01「Agent swarm」概念重合，未单列；第三方账号转述的「Sonnet + Haiku 子 agent + Opus advisor」配置与之前介绍过的 advisor 重合，未采用。
- **Hacker News**：近几天高分帖多为 Anthropic 研究限制、模型拒绝、许可证等新闻；Hamel 的 benchmark 审计文已在 12-19 收录；其余与 agent 工程实践直接相关的高分帖不多。InfoQ 12-20 报道 GitHub Copilot Fusion 多模型编排（偏产品发布，用户反馈不一，未收）。
- **博客**：Simon Willison 近两天以 Datasette 为主；Claude 官方 12-17 的《How to evaluate new models》未收录，作为第 3 条；Shopify、Netflix、Meta 近期新文与 agent 工程实践无关或已收录。
- **YouTube 演讲频道（RSS）**：AI Native Dev 12-20 新上传 Geert Bevin 闭幕演讲，已读完整字幕并收录（第 2 条），存档至 talks/2026-12-21-bevin-dream-factory.md；AI Engineer 自 12-17 后无新上传；InfoQ「1 Engineer, 10 AI Agents」是 1 分钟片段，Venkat Subramaniam 访谈偏观点，未收。
- **信息源候选更新**：记入 Geert Bevin（Moog Music）、斯坦福 CS329Z 课程、Arpit Bhayani；本期 watchlist 与 X 列表无增删变动。

## 本期去重用源链接（机器可读）

- https://en.wikipedia.org/wiki/Shift-left_testing
- https://x.com/poteto/status/2134680206749352047
- https://x.com/dexhorthy/status/2134708945508016447
- https://x.com/kunchenguid/status/2134778383515160677
- https://www.youtube.com/watch?v=5bDYF02lt1E
- https://claude.com/resources/articles/how-teams-evaluate-new-models
- https://x.com/addyosmani/status/2134453729986560380
- https://x.com/dexhorthy/status/2134725522223509833
- https://x.com/dotey/status/2134744715446645061
- https://x.com/shao__meng/status/2134816365492244704
- https://x.com/arpit_bhayani/status/2134271291637051445
- https://www.infoq.com/news/2026/12/copilot-fusion-orchestration/
