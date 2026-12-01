# Agent 工程实践简报 · 2026-12-01

> 给冻鱼。窗口约 2026-11-30 → 2026-12-01（Asia/Kuala_Lumpur）。今天的主线是**「先减再加，加了要测」**。
>
> 今日概念是「Agent 蜂群（Agent swarm）」：几个 agent 同时干同一个目标，靠一块共享留言板互相通气，最后由一个独立的验证者把关。它和你熟悉的 subagent（主 agent 派活、子 agent 做完再汇报）不是一回事。Toby Ord 用数据算过：蜂群主要换来的是**速度**，同样的效果大约要多花一倍 token。
>
> 今天有五条：
> 1. Anthropic 的 Nick Carmont 在 AI Native DevCon 讲「给 harness 减肥」：新模型已经自带验证习惯，prompt 里到处重复的「一定要验证」反而让成本涨约 30%。讲者说 Claude Code 团队今年夏天把 system prompt 砍掉了 80% 以上。同一天 poteto 说在 prompt 里加「empirical（用实验证明）」是个小窍门（约 5500 收藏）。两件事放在一起看：**加任何一句话之前，先用 eval 测一下**。
> 2. Claude Code Projects 公测扩大到 Team / Enterprise：一个「协调员」对话，按任务开并行的云端线程。最容易踩的坑是：**云端线程会读 CLAUDE.md，但不跑 hooks、不套用权限规则、不加载 .mcp.json**。
> 3. Claude Security 插件可以跑在 GitHub Actions 里审 PR、拦合并，还新增了「把别的扫描器结果复核一遍」和「攻击面分析」。Claude Code v2.1.333 的本地 `/code-review` 也开始读默认分支上的 REVIEW.md。
> 4. 补课 Anthropic 的 sentry-autofix 示例：线上报错 → agent 先写失败测试复现 → 修复 → 开 PR。核心设计是「PR 就是检查点」：无人值守的 agent 要先被四道边界框住。
> 5. Isaac Flath 的 LaundryBench（Hamel 推荐）：写 eval 时最容易出错的几个判断，比如提示里不小心泄露答案、`null` 到底表示什么、文本比对该多严格。
>
> 来源说明：第 1 条的演讲字幕已经读完，第 4 条读了仓库 README 原文，第 2、3 条读了官方文档原文。

## 今日概念：Agent 蜂群（Agent swarm）：几个 agent 同时干一个目标，靠共享留言板互相通气、由独立验证者把关

**是什么**：先回忆你已经会的 subagent。主 agent 把活拆好，交给几个 subagent，每个 subagent 关起门来做完，再把结果交回主 agent。子 agent 之间互相看不见，这是一棵「树」。

蜂群更像一个项目小组。Google 的 Philipp Schmid 今天发了一篇入门文章，说大多数能跑起来的蜂群都有 4 个部分：

1. **协调员或任务队列**：把大目标切成互不冲突的几块，写清每块归谁、做到什么算完成。
2. **隔离的工人**：每个 agent 有自己干净的上下文窗口，以及自己的沙箱或 git worktree。一个 agent 搜出来的杂乱结果不会挤进别人的上下文，并行改文件也不会互相覆盖。
3. **共享留言板**：大家在一个只能追加、不能修改的频道里发进展、提问题，用 @ 点名同伴。空闲的 agent 在板上「睡觉」，不花 token，被点名才醒。
4. **独立验证者**：并行的工人会做出互相矛盾的假设，也看不见自己的错。由一个单独的 agent 对照目标去跑测试、查来源，发现问题就在板上把返工请求发回给负责的工人。

和 subagent 最大的区别是：**工人做到一半就能互相传线索**，不用等主 agent 转达。比如一个 agent 先找到了 bug 的根因，发到板上，其他人马上转去验证和修复。

**解决什么问题**：任务太大、一个上下文窗口装不下，或者一步步串行做太慢。文章举的场景有：深度调研、跨多个包的重构、同时追几条线索查 bug、给产出配一个独立的审查者，以及按角色分配模型（强模型做协调和验证，快模型做体力活）。

**代价要算清楚**：牛津的 Toby Ord 在《Swarm Scaling》里用 OpenAI 公布的数据算了一笔账。

- 他借用了经济学里的「踩脚系数」λ：N 个人一起干，效果相当于 1 个人干 N^λ 倍的时间。λ = 1 表示完全可以并行，越小说明越会互相踩脚。
- 他算出 agent 蜂群在三个基准上的 λ 大约是 0.48–0.68，和人类团队的经验值差不多。
- 换成大白话：4 个 agent 大约快一倍，但总 token 也大约多一倍。**蜂群买的是速度，不是省钱。**
- 这和你 11-30 那期读到的 UIUC 研究结论一致：并行 subagent 花 2.6–3.8 倍的钱，在随机任务上只多过 1–5 个百分点的测试。

Philipp Schmid 自己也写了：如果一个任务只涉及一个文件、两分钟就能做完，单个 agent 更便宜、更干净。

**和你已会的东西的关系**：

- 11-11 讲过的**黑板架构**，就是蜂群里的「共享留言板」这一块。蜂群在它的基础上加了隔离的工人和独立验证者。
- 11-26 讲过的**生成-验证差距**解释了为什么要单独设一个验证者：检查比生成容易，而且不能让工人自己给自己打分。
- 今天第 2 条的 Claude Code Projects 是「协调员 + 并行线程」，但官方文档说协调员「只看线程汇报回来的结果，看不到每一步」，线程之间也不互相发消息。所以它更接近 subagent 那棵树，不是蜂群。
- Dex Horthy 今天在 AI That Works 节目里提到他们在用「三层 agent 层级：协调员管着几组蜂群」（节目本身没读，只是佐证这个词已经在一线流行）。

**最好的入门原文**：

- Philipp Schmid《What Are Agent Swarms?》：https://www.philschmid.de/what-are-agent-swarms （2026-12-01，6 分钟读完，4 个部分讲得最清楚）
- 配套读 Toby Ord《Swarm Scaling》：https://www.tobyord.com/writing/swarm-scaling （2026-09-21，「踩脚系数」λ 的出处；Martin Casado 11-30 转发时说「把成本和速度的取舍讲得很好」，约 840 收藏）

**通用上手 prompt**（复制给 Claude Code / Codex）：

```
目标：用这个仓库里一个真实任务，亲手比较「单个 agent」和「迷你蜂群」，搞清楚蜂群在我的场景里到底值不值。全程用简体中文、大白话。先出计划，等我确认再执行。

先读这两篇，各用 3 行大白话总结，并解释「踩脚系数 λ」是什么意思：
- Philipp Schmid《What Are Agent Swarms?》https://www.philschmid.de/what-are-agent-swarms
- Toby Ord《Swarm Scaling》https://www.tobyord.com/writing/swarm-scaling

1. 读仓库，确认构建、测试、lint 的实际命令（贴出这些命令写在哪个文件、第几行，不要猜）。跑一遍测试，记下基线。
2. 从 issue、TODO 或最近的需求里挑 1 个「至少跨 3 个模块或 3 类文件」的任务（例如代码 + 测试 + 文档）。写出验收标准，等我确认。
3. 做法 A（单 agent）：在一个独立的 git worktree 里，由你一个人从头做到尾。
4. 做法 B（迷你蜂群）：
   - 在仓库外新建一个只追加的留言板文件（例如 /tmp/swarm-board.md），每条消息格式：时间、发送者、@接收者、内容。
   - 你当协调员：把任务切成 2–3 块互不冲突的部分，在板上写清每块归谁、做到什么算完成。
   - 每块交给一个 subagent，各自在自己的 git worktree 里做。要求它们开始前和完成前各读一次留言板；发现别人需要知道的事（接口变了、发现了坑）立刻写到板上。
   - 再开一个只读的「验证者」subagent，它不写代码，只对照验收标准跑完整测试，把问题写回留言板，并 @ 负责的工人返工。
   - 最后由你合并各个 worktree。
5. 两种做法分别记录：总耗时（墙上时间）、token 或费用（看得到就记，看不到写「无法获取」）、测试结果、改动文件数、合并时有没有冲突、留言板上有几条「中途传线索」的消息。
6. 输出对比表和结论：这次蜂群是更快、更贵，还是两样都没占到？按 Toby Ord 的说法，「快一倍、贵一倍」算正常。如果明显更差，说说是不是任务本身不适合并行。

验收标准：两种做法用同一套验收标准；所有数字附命令和输出；留言板全文原样贴出；结论只基于本次数据，样本只有 1 个任务，要写明「仅供参考」；引用附上面的 markdown 原文链接和作者。不要合并到主分支，做完把两个 worktree 留着给我看。
```

---

## 本期条目

### 1. 「给 harness 减肥」：新模型已经自带验证习惯，prompt 里重复的「一定要验证」反而让成本涨约 30%。poteto 的「be empirical」窍门也一样，加之前先测

- **要点**：
  - **演讲**：Anthropic Applied AI 团队的 Nick Carmont 在 AI Native DevCon（Tessl 主办）讲《Building a Harness That Keeps Up With the Latest Models》，12-01 05:16 上传，字幕已读完。他的日常工作是：每出一个新模型，就帮创业公司重跑 eval，判断问题出在模型、harness 还是 eval。
  - **验证指令重复了**：讲者说，从 Opus 5 这一代开始，模型就算没人提醒也会自己去验证。可很多团队的 skill、system prompt、CLAUDE.md 里到处都写着「一定要验证、写测试、跑测试」，换了新模型以后就成了重复劳动。他见过有客户的成本因此涨了约 30%，把这些重复指令去掉后，涨幅回到 0–5% 左右。
  - **Claude Code 自己也砍过**：讲者说今年夏天 Claude Code 团队把 system prompt 砍掉了 80% 以上，只留最有信号的约 20%，效果反而更好。（这是讲者在台上的说法，没有附数据。）
  - **矛盾比冗长更伤**：他举了一个真实例子。CLAUDE.md 写「每次提交后跑测试流水线（要 10 分钟）」，system prompt 写「只在某些情况下跑」，某个 skill 又写「不要跑测试」。翻对话记录能看到模型很困惑，在「到底该听谁的」上浪费了大量 token。
  - **他推荐的循环（unharnessing）**：先删掉一类指令（例如所有验证步骤）→ 重跑 eval 建立新基线（不同 effort 档位都试）→ 找出少数退步的边缘情况 → 只把必要的部分加回来 → 发布 → 下次再来一轮。这个循环可以交给 Claude 自己跑。他见过的成本下降约 40%。
  - **eval 本身也要怀疑**：他遇到过一个客户的题集，一半的题根本不可能完成。不看分数、去读模型的对话记录，才发现模型一直在说「这条路封了，走不通」。他的经验是：最好的模型能拿 60%–80% 的 eval 最有区分度。
  - **同一天的反向例子**：poteto 发帖说，在 prompt 里加「empirical(ly)」（比如 be empirical、prove empirically）是个小窍门，约 8500 赞、5500 收藏。评论区最有用的两条提醒是：「前提是它真的能跑测试」，以及「只加这个词，没有证据来源和停止条件，它只会写出更自信的空话」。
  - **怎么看这两件事**：它们不矛盾。poteto 说的是「要求拿实验结果说话」，Carmont 说的是「同样的要求写了很多遍就是浪费」。在你的仓库里到底有没有用，只有 eval 能回答。11-29 讲过的误差线在这里也要用上：差距小于抖动就不算数。
- **对你的用处**：你写 skill、维护 CLAUDE.md，最容易越加越多。下面的 prompt 让 agent 先盘点重复和矛盾，再用一个小 eval 做「删掉 vs 保留 vs 改成 empirical」三组对比。

```
目标：给这个仓库的 agent 指令「减肥」，并用一个小实验验证删掉或改写指令有没有让效果变差。全程用简体中文、大白话。前 3 步只读不改；第 4 步之后，所有改动都放在单独的分支或 git worktree 里，不合并。

先读这两份材料，各用 3 行总结：
- Nick Carmont（Anthropic）在 AI Native DevCon 的演讲《Building a Harness That Keeps Up With the Latest Models》https://www.youtube.com/watch?v=IiAvs9hiQZ0 。如果拿不到字幕，就明说「未读到原文」，只按我下面的描述执行：新模型已经内置验证习惯，重复的验证指令会让成本上升；推荐「删一类指令 → 重跑 eval → 只加回必要部分」的循环。
- poteto 的帖子 https://x.com/poteto/status/2127183911050690606 （作者 @poteto）：在 prompt 里加 be empirical / prove empirically。

1. 盘点所有会被 agent 读到的指令：CLAUDE.md / AGENTS.md（包括子目录里的）、.claude/rules/、.claude/agents/、所有 SKILL.md、自定义命令、hooks 里注入的文字。列出路径和行数（用 wc -l 实测）。
2. 找出三类问题，每条注明文件和行号：
   a. 重复：同一个意思在 2 处以上出现，尤其是「验证 / 写测试 / 跑测试 / 检查」类；
   b. 矛盾：两处说法互相冲突，比如一处要求每次都跑测试、另一处说不要跑。用原文对照贴出；
   c. 「怎么做」写得太细、其实只需要说清「要什么」的段落，以及可能把输出带偏的示例。
3. 写一份去重方案：每类指令只保留一处「权威说法」，其他地方删掉或改成引用；矛盾的地方列出选项，标明需要我拍板。先不要动文件。
4. 等我确认后，搭一个小 eval：从最近的 git 历史或 issue 里挑 5 个真实的小任务，每个写清验收标准，以及「怎么判断 agent 真的验证过了」（例如对话记录里有测试命令和输出）。
5. 做三组对比，每组各在自己的分支或 worktree 里，每个任务至少跑 2 次：
   A. 现状指令；
   B. 去重后的指令；
   C. 去重后，在验证那一处的权威说法里加上「用实验证明：贴出命令和真实输出，没跑过就说没跑过」。
   每次记录：是否通过验收、是否真的跑了验证（引用对话记录里的证据）、token 或费用（看不到就写「无法获取」）、耗时。
6. 输出对比表。差距小于两次运行之间的波动，就写「看不出差别」，不要硬下结论。最后给出建议：哪些删除可以保留，哪些要加回来。

验收标准：第 1–2 步每条都有文件和行号；矛盾处有原文对照；三组用同一批任务、同一套验收标准；所有数字附命令或日志证据；最终建议写成可以直接替换的文本草稿，但不要合并到主分支；引用附上面的 markdown 原文链接和作者。
```

来源：[Building a Harness That Keeps Up With the Latest Models](https://www.youtube.com/watch?v=IiAvs9hiQZ0)（Nick Carmont，Anthropic，AI Native DevCon，AI Native Dev 频道 2026-12-01 上传，字幕已读，笔记 talks/2026-12-01-carmont-unharnessing-and-netflix.md）；[poteto：sprinkle in "empirical(ly)"](https://x.com/poteto/status/2127183911050690606)（@poteto，2026-11-30 07:32，约 8500 赞 / 5500 收藏）

---

### 2. Claude Code Projects 扩大到 Team / Enterprise：一个协调员开多个并行云端线程。注意：云端线程读 CLAUDE.md，但**不跑 hooks、不套用权限规则、不加载 .mcp.json**

- **要点**：
  - **是什么**：ClaudeDevs 12-01 05:01 宣布，Projects 公测扩大到 Team 和 Enterprise（需要组织 Owner 在设置里打开 Project coordinator），约 1800 赞、990 收藏。按官方文档，Pro、Max、Ultra 也在逐步开放，看不到可以排队。
  - **怎么用**：一个项目就是一个长期对话，Claude 在里面当「项目协调员」。你把 bug 报告、报错堆栈、任务清单随手丢进去，它给每件事开一个线程（独立会话、独立上下文、自己的分支，需要时开 PR），线程之间并行。Overview 面板显示哪些做完了、哪些 PR 能审、哪些在等你回答。你可以在手机上查看和指挥，关了电脑云端线程也会继续跑。
  - **共享的上下文有三层**：项目说明（每个新线程都会收到，最多 16,000 字符）；项目记忆（`MEMORY.md` 索引，记录需求、决定、坑，线程开始时会读）；仓库自己的 CLAUDE.md。官方建议：仓库相关的规则写进 CLAUDE.md，项目相关的笔记写进项目记忆；纠正某个线程之后，顺手让 Claude「记住」这条，后面的线程就会带上。
  - **最大的坑**：官方文档的表格写得很清楚，云端线程会加载 CLAUDE.md、`.claude/rules/` 和仓库里的 skills、agents、commands，但：
    - `.claude/settings.json` 里的 **hooks 不跑**；
    - **权限规则不套用**；
    - `env` 不生效；
    - `.mcp.json` 里的 MCP 服务器不加载，要改用 claude.ai 账号上的 connectors。
    
    也就是说，你用 hooks 做的硬拦截（11-30 那期讲的 ratchet 就属于这类）在云端线程里全部失效。要用 hooks，就得让线程在你自己的电脑上跑。
  - **官方的项目说明示例**值得照抄结构：做什么、在哪个仓库哪个分支、完成前必须跑哪些检查并贴出结果、缺东西时「明说缺什么然后停下，不要替代、不要 mock、不要猜」、哪些操作要先问我。
  - **什么时候不该用**：一次会话就能做完的单个任务；每个任务都要用你本机的东西（本地数据库、设备模拟器、VPN 后面的 API）。做移动端开发要特别注意后者，模拟器相关的活更适合本地会话。项目也比单个会话更费额度。
  - **线程「瞎猜」或卡住时**：官方建议先让协调员列出每个线程「被要求做什么、假设了什么、缺什么」，原因通常是项目配置里的同一个缺口。在项目说明或环境里补一次，先发一个线程试，再把其余任务重新发出去。
- **对你的用处**：在你开始把活交给 Projects 或任何云端并行 agent 之前，先查清楚哪些规则只靠 hooks 守着，补到 CLAUDE.md 和 CI 里，再写一份项目说明。

```
目标：评估这个仓库能不能安全地交给「云端并行 agent 线程」（例如 Claude Code Projects、云端会话）来做，并写好一份项目说明草稿。全程用简体中文、大白话。只读和新建文档，不改业务代码和配置。

先读官方文档 https://code.claude.com/docs/en/claude-projects （Anthropic）中的「What threads pick up from your repositories」和「Write project instructions」两节，用 5 行总结：云端线程会加载什么、不会加载什么。如果打不开，明说「未读到原文」，并按这条规则执行：云端线程会读 CLAUDE.md、.claude/rules/ 和仓库里的 skills / agents / commands，但不运行 .claude/settings.json 里的 hooks，不套用其中的权限规则和 env，也不加载 .mcp.json。

1. 列出这个仓库里所有「只在本机生效」的护栏：.claude/settings.json 里的 hooks、权限规则（allow / deny）、env，.mcp.json 里的服务器，以及 git hooks（.husky/ 或 .git/hooks/）。每条写清它防的是什么（例如禁止某个包管理器、禁止改某目录、提交前必须跑 lint）。
2. 对每条护栏判断：在云端线程里失效后，还有没有别的地方兜底？例如 CI 检查、分支保护、CLAUDE.md 里的明文规则。没有兜底的标为「高风险」。
3. 对每个高风险项给出补救建议，二选一：写进 CLAUDE.md（会被读到，但只是软约束）；或者加到 CI（硬约束）。CI 改动只写草稿，不要提交。
4. 读仓库，确认完成任务前必须跑的检查命令（测试、类型检查、lint、构建），贴出它们定义在哪个文件、第几行。
5. 按官方示例的结构写一份不超过 20 行的项目说明草稿，保存到 docs/agent-project-instructions.md，包括：项目目标；在哪个仓库、从哪个分支开、PR 怎么命名；完成前必须跑的检查，并要求贴出结果摘要；缺少仓库、密钥、API、connector 时，第一条消息就说清缺什么然后停下，不替代、不 mock、不猜；哪些操作必须先问我（合并、force push、改 CI 配置、改依赖）。
6. 列出这个仓库里「必须在本机跑」的任务类型（例如需要设备模拟器、本地数据库、内网服务），说明这些不适合交给云端线程。

验收标准：第 1 步每条护栏附文件路径和原文；第 2 步有「有兜底 / 高风险」的明确结论；第 5 步草稿不超过 20 行，里面每条检查命令都能在仓库里找到出处；引用附上面的 markdown 原文链接和作者。
```

来源：[ClaudeDevs：Projects 公测扩大到 Team 和 Enterprise](https://x.com/ClaudeDevs/status/2127508383783903626)（@ClaudeDevs，2026-12-01 05:01，约 1800 赞 / 990 收藏）；[Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)（Anthropic 官方文档）

---

### 3. Claude Security 插件能在 GitHub Actions 里审 PR、拦合并，还能复核别的扫描器结果、做攻击面分析。Claude Code v2.1.333 的本地 `/code-review` 也开始读 REVIEW.md

- **要点**：
  - **新消息**：ClaudeDevs 12-01 03:37 宣布，约 4800 赞、3200 收藏。11-20 那期介绍过这个插件的基本用法（扫整个仓库、扫改动、生成补丁），这次新增的是下面几样。
  - **在 GitHub Actions 里审 PR**：PR 一提交就扫描改动，自动发 review 和可以直接提交的修复建议，**可以拦住合并**；也能按计划定时扫整个仓库。
  - **官方的三条警告**（文档原文）：
    - 只在「能 push 的人你都信得过」的仓库里用。任何能往 PR 分支加文字或代码的人，都能左右扫描、让它运行那些代码，并用这个 job 的凭证调用模型。来自 fork 的 PR 默认直接失败。
    - 公开仓库里，review、job 摘要或报告附件可能会把还没修的漏洞暴露出去。想保密就在本地会话里扫。
    - 需要 GitHub 托管的 Linux runner，还需要 Anthropic API 或第三方云厂商的凭证，**不能用订阅登录**。扫描很费 token。
  - **漏洞复核（Vulnerability Triage）**：`/claude-security triage results.sarif`，把别的扫描器导出的 SARIF 文件（安全扫描结果的通用格式）拿来逐条对照代码，判断哪些站得住，按修复顺序排好。注意：被判「不成立」的那部分要自己再看一遍，因为原报告只用几个字描述的真问题容易被误判掉。
  - **攻击面分析**：`/claude-security:attack-surface-analysis`，找三类东西：默认配置能走到、但没有任何默认功能在用的代码；不用登录、不用任何操作就能触达的敏感代码；会悄悄关掉某个安全功能的选项组合。它可以提出补丁，但文档要求「在你自己检查之前，把发现和补丁都当作未经测试」。
  - **官方的分层图**：写代码时用 security guidance 插件 → 按需深扫用这个插件 → PR 阶段用 Code Review（Team / Enterprise）或这个插件的 Action → 再加上你已有的静态分析和依赖扫描。官方明确说它不能替代那些确定性的扫描工具。
  - **同一天的小更新**：Claude Code v2.1.333（12-01 06:30 发布）给 `/code-review` 加了 REVIEW.md 支持，本地审查会遵循仓库默认分支根目录的 REVIEW.md。官方文档说 Code Review 只从基础分支或默认分支读 REVIEW.md，**从不读 PR 自己改过的版本**。这样做是为了防止有人在 PR 里顺手改掉审查规则。
- **对你的用处**：移动端仓库通常已经接了一些扫描器。最便宜的第一步，是拿它们现有的 SARIF 结果做一次复核，看误报能砍掉多少，再决定要不要上 PR 级别的 Action。

```
目标：为这个仓库设计一套「分层的 AI 安全审查」方案，先做最便宜的一步（复核现有扫描结果），再评估要不要在 PR 上加 AI 深度扫描。全程用简体中文、大白话。不提交任何 workflow 文件，不创建、不读取、不打印任何密钥。

先读官方文档 https://code.claude.com/docs/en/claude-security （Anthropic）中的「Triage findings you already have」「Analyze your attack surface」「Scan pull requests in GitHub Actions」「How the plugin fits with other security tools」四节，用 6 行总结。特别列出 GitHub Actions 那一节的安全警告原文。打不开就明说「未读到原文」。

1. 盘点现状：这个仓库已经有哪些安全相关的检查？包括 CI 里的静态分析、依赖扫描、密钥扫描、GitHub code scanning、pre-commit，以及 REVIEW.md / CLAUDE.md 里和安全相关的规则。列出文件路径和触发条件。
2. 如果有扫描器能导出 SARIF（或者 GitHub code scanning 里已经有结果），说明怎么拿到一份最近的 SARIF 文件，命令要先读仓库和 CI 配置确认。拿到后：
   - 如果本机装了 Claude Security 插件，运行 /claude-security triage <文件>，并贴出 FINDINGS-TRIAGE.md 的摘要；
   - 如果没装，就自己逐条对照代码判断「站得住 / 站不住 / 证据不足」，每条附文件和行号。
   被判「站不住」的条目单独列出，提醒我人工复核。
3. 评估要不要在 PR 上加 AI 深度扫描，逐条回答：能 push 到这个仓库的人是否都可信？仓库是公开的还是私有的（公开仓库的扫描结果可能泄露漏洞）？有没有 API 凭证可以专门给这个 job 用（它不能用订阅登录）？来自 fork 和 Dependabot 的 PR 怎么处理？
4. 如果第 3 步结论是「可以加」，只写一份 workflow 草稿，保存到 docs/drafts/claude-security-workflow.md（不要放进 .github/workflows/）。草稿里凭证只写占位符名字；action 版本按文档要求固定到具体 commit。
5. 检查仓库根目录有没有 REVIEW.md。没有的话，从最近 20 个 PR 的 review 评论里找出重复出现的安全类意见，起草一份不超过 15 行的 REVIEW.md 草稿；有的话，指出里面缺了哪些安全检查项。

验收标准：第 1 步每项附路径；第 2 步每条判断附文件和行号；第 3 步每个问题都有明确的是或否，以及依据；任何地方都不出现真实密钥；所有草稿都不放进会自动生效的位置；引用附上面的 markdown 原文链接和作者。
```

来源：[ClaudeDevs：Claude Security 插件可作为 GitHub Action 运行](https://x.com/ClaudeDevs/status/2127487260300079139)（@ClaudeDevs，2026-12-01 03:37，约 4800 赞 / 3200 收藏）；[Scan your codebase for vulnerabilities](https://code.claude.com/docs/en/claude-security)（Anthropic 官方文档）；[Claude Code v2.1.333 发布说明](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)（Anthropic，2026-12-01 06:30）

---

### 4. 补课 Anthropic 的 sentry-autofix：线上报错 → agent 先写失败测试复现 → 修复 → 开 PR。核心是「PR 就是检查点」，无人值守的 agent 要被四道边界框住

- **要点**：
  - **是什么**：Anthropic 官方仓库 claude-quickstarts 里的一个示例，10-29 加入，简报此前没介绍过。meng shao 11-30 写了中文解读，把它带了出来。它和 11-30 那期讲的 knowledge-wiki 在同一个目录下。
  - **流程**：Sentry 里出现一个新错误 → 为它开一次 Managed Agents 会话 → agent 通过 Sentry MCP 读报错堆栈和根因分析 → 在仓库的克隆里**先写一个会失败的测试来复现 bug** → 修复 → 开一个写着 `Fixes SHOP-1A` 的 PR → 你审查合并 → 带这个提交的版本发布后，Sentry 自动把问题标为已解决。宿主程序大约 600 行 TypeScript。
  - **为什么要设边界**：凌晨 3 点被 webhook 触发的会话没人盯着，所以 agent 的 shell 不需要逐条批准命令。可它读到的报错文字，是任何能给你的服务发请求的人都能写进去的（也就是提示注入）。README 列出四道边界：
    1. **基础分支必须有规则集要求走 PR**：服务启动时会检查，没有就直接退出。否则 `git push origin HEAD:main` 就能绕过审查。经典的分支保护规则不算数，因为它默认放过仓库管理员，而 token 通常就是管理员的。
    2. **PR 由宿主程序来开，不由 agent 开**：仓库、分支、`Fixes` 那一行都来自配置和 webhook。agent 写的标题或正文里如果会顺手关掉别的 issue（比如 `Closes #12`），会被处理掉；改了 `.github/` 的分支直接拒绝，因为推上去的 workflow 文件可能在有人审查之前就在 Actions 里跑起来。**PR 一开，就收回这个会话的推送权限**；会话结束时再检查一次分支，有问题就关掉 PR。
    3. **凭证不进沙箱**：GitHub token 由 git 代理注入，Sentry token 由 MCP 代理注入。会话里的代码能用，但读不到。
    4. **没有出口**：网络只放行 GitHub、包仓库和 Sentry MCP；网页工具关掉；Sentry 工具只开只读的那几个，agent 不能自己把问题标成已解决或转给别人。
  - **另外两道保险**：每个会话有花费上限（默认 10 美元）；同时最多跑 3 个修复（默认值），一大波新错误涌进来时只记日志、跳过，不会把上限成倍放大。
  - **防重复**：webhook 重试不会启动第二次修复；宿主程序修到一半重启，下次收到同一个问题时会接着原会话继续（11-27 讲过的幂等）。
- **对你的用处**：你以后要是给 CI 或定时任务接上「自动修 bug」「自动升级依赖」这类 agent，可以直接拿这四道边界当检查清单。下面的 prompt 让 agent 对照仓库里现有的自动化逐条体检。

```
目标：对照 Anthropic sentry-autofix 示例的安全设计，体检这个仓库里所有「无人值守、会改代码」的自动化，找出缺了哪道边界。全程用简体中文、大白话。只读和写报告，不改任何配置。

先读 https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/sentry-autofix 的 README（作者 Anthropic），重点是「The pull request is the checkpoint」这一节，用大白话总结它的四道边界、花费上限、并发上限，以及「PR 打开后收回推送权限」这几点。打不开就明说「未读到原文」。

1. 列出这个仓库里所有会自动改代码或开 PR 的东西：.github/workflows/ 里调用 AI 或 bot 的 job、Dependabot / Renovate 配置、定时任务、任何 agent 的 webhook 或脚本。每项写清：什么事件触发、用什么凭证、能写哪些地方。
2. 对每一项逐条检查，结论写「有 / 没有 / 无法从仓库判断」，并附证据（文件和行号，或者说明需要去 GitHub 设置里确认）：
   a. 目标分支是否强制要求走 PR，并且管理员也不能绕过？
   b. PR 是由受控的程序开的，还是 agent 自己随意开的？agent 能不能改 .github/ 下的文件？
   c. 凭证是否对 agent 运行的代码不可见（通过代理或密钥注入，而不是放在环境变量里明文可读）？
   d. 网络出口是否被限制？
   e. 有没有花费上限和并发上限？
   f. 同一个事件重复触发时，会不会重复开 PR（是否幂等）？
   g. 它读到的外部文字（issue 内容、报错信息、PR 评论）会不会被当成指令执行？
3. 按风险排序，输出一张表：自动化名称、缺失的边界、可能的后果（用一句大白话描述最坏情况）、建议的修法。
4. 挑风险最高的一项，写出具体修改草稿（workflow 片段或配置），保存到 docs/drafts/，不要放进会自动生效的位置。

验收标准：第 1 步不漏项，用 rg 搜索 workflow 和脚本目录并贴出命令；第 2 步每格都有证据或「需在 GitHub 设置确认」的说明；不读取、不打印任何密钥；引用附上面的 markdown 原文链接和作者。
```

来源：[anthropics/claude-quickstarts · managed-agents/sentry-autofix](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/sentry-autofix)（Anthropic，2026-10-29 加入，README 已读）；[meng shao 中文解读](https://x.com/shao__meng/status/2127252019870367805)（@shao__meng，2026-11-30 12:02）

---

### 5. 写 eval 最容易做错的几个判断：Isaac Flath 用 11 张「洗衣机洗过的文档」讲清楚，Hamel 推荐

- **要点**：
  - **是什么**：Isaac Flath（11-23 那期和 Hamel 一起评测过 Claude 的 eval 插件）做了一个故意很小的基准 LaundryBench：11 张被洗衣机洗烂的书、卡牌、牛仔裤、钞票、游戏卡带的照片，每张配「文字识别」和「结构化提取」两类测试。**不发排行榜**，只讲设计 eval 时要做的取舍。他在 X 上的说法是「写针对性单元测试时的 10 个判断」。Hamel 12-01 转发并推荐（约 46 收藏）。
  - **判断 1：照原样读，还是帮忙补全？** 页面上印的是 `RS FROM A STOIC`，模型补成 `LETTERS FROM A STOIC`，补对了；另一行 `Tao Te Ch...` 却被补成了《Two Treatises of Government》（John Locke），这就是幻觉。作者的原话：「补对了叫有帮助，补错了叫幻觉，其实是同一件事。」而且一旦补全了，下游就再也分不清原文到底写了什么。
  - **判断 2：错误会往下游传**：两条流水线接同一个提取器。识别时没补全的那条，提取器正确地标了「不完整」；识别时已经补全的那条，提取器被骗，标成了「完整」。
  - **判断 3：提示里会不经意漏答案**：他自己就写错过。字段描述写「主标题，不含副标题」，等于暗示这本书有副标题，后来改成「主标题」。字段设计成「攻击 2 的额外伤害」，等于告诉模型哪一招有加成，后来改成三招对称的字段。
  - **判断 4：`null` 有好几种意思**：「本来就没印」和「印了但洗坏了」都返回 `null`，下游就不知道该放行还是让用户重拍。他的做法是加一个 `status` 字段（`complete` / `incomplete` / `unavailable`），并承认 `unavailable` 仍然把两种情况混在了一起。
  - **判断 5：比对该多严格**：去掉标点和大小写看起来很宽容，但在财务报表里 `(500)` 表示亏 500，去掉括号就成了赚；西班牙语里 `Peña` 和 `Pena` 是两个不同的姓。
  - **结论原话**：「换成 LLM 裁判，这些取舍也不会消失。」它们只能在三个地方做出选择：写进测试和 schema；写进裁判 prompt；或者让模型临场自己决定（作者说对产品来说这通常不是好选项）。
- **对你的用处**：这些判断不只适用于 OCR。你让 agent 汇报「做完了没有」时，同样有「真的验证过了」和「看起来应该没问题」的区别。下面的 prompt 一方面体检仓库里的 eval，另一方面给 agent 的完成汇报加上 status。

```
目标：用 Isaac Flath《What Machine-Washed Documents Taught Me About OCR Evals》里的判断清单，体检这个仓库里所有「检查 AI 或 agent 输出」的测试和 eval，并让 agent 的完成汇报区分「已验证 / 部分验证 / 无法验证」。全程用简体中文、大白话。先出报告，等我确认再改。

先读原文 https://isaac-flath.kit.com/posts/what-machine-washed-documents-taught-me-about-ocr-evals （作者 Isaac Flath；配套仓库 https://github.com/Isaac-Flath/LaundryBench ），用 6 行总结这几个判断：照原样还是补全、错误往下游传、提示泄露答案、null 的不同含义、比对严格度、LLM 裁判并不能消除取舍。打不开就明说「未读到原文」。

1. 找出仓库里所有评估 AI 输出的地方：eval 脚本、快照测试、LLM-as-judge 的 prompt、对 agent 输出做断言的测试、skill 里的验收步骤。列出路径。没有的话，就以 CLAUDE.md / AGENTS.md / skill 里「怎么算完成」的描述为对象。
2. 逐个检查，每条附文件和行号：
   a. 泄露：测试用例的描述或 prompt 里，有没有暗示答案的措辞（比如字段名或描述透露了「应该存在什么」）？
   b. null 和缺失：「本来就没有」和「没拿到 / 失败了」是否被混成同一个值？
   c. 比对规则：有没有做归一化（去标点、大小写、空白）？在这个项目里会不会把有意义的差别抹掉（金额符号、括号、专有名词、版本号）？
   d. 下游连带：前一步的「好心补全」会不会骗过后一步的检查？
   e. 裁判 prompt：哪些取舍被写明了，哪些是让模型临场自己决定的？
3. 输出问题表：位置、属于哪类、一句话后果、建议修法。
4. 起草一段不超过 8 行、可以加进 CLAUDE.md / AGENTS.md 的「完成汇报格式」：每项检查必须标 status（verified：附命令和输出；partial：说清做了哪些、没做哪些；unverified：说清为什么没能验证），不允许把没跑过的检查写成通过。只给草稿，不改文件。

验收标准：第 2 步每条都有文件和行号以及原文引用；第 4 步草稿不超过 8 行；没有发现问题的类别要写「已检查，未发现」并说明查了哪些文件；引用附上面的 markdown 原文链接和作者。
```

来源：[What Machine-Washed Documents Taught Me About OCR Evals](https://isaac-flath.kit.com/posts/what-machine-washed-documents-taught-me-about-ocr-evals)（Isaac Flath，X 长文 2026-12-01 00:59 发布）；[Isaac-Flath/LaundryBench](https://github.com/Isaac-Flath/LaundryBench)；[Hamel Husain 推荐](https://x.com/HamelHusain/status/2127467581519102301)（@HamelHusain，2026-12-01 02:19）

---

## 新源候选

- **Toby Ord**（[tobyord.com/writing](https://www.tobyord.com/writing)，牛津大学哲学家，长期研究 AI 的推理扩展）。理由：
  - 《Swarm Scaling》用公开数据估算出 agent 蜂群的「踩脚系数」λ ≈ 0.48–0.68，把「多开 agent 值不值」变成了可以算的账（今日概念的入门原文）；
  - 两个高信号来源分别引用：Martin Casado（列表成员）11-30 转发时说「把成本和速度的取舍讲得很好」，约 550 赞、840 收藏；Philipp Schmid（列表成员）在 12-01 的蜂群入门文章里引用了它的结论；
  - 更新频率不高，建议作为「每周查一次」的博客观察，不必加入 X 列表。

## 扫描记录

- **X「Agent 工程」列表**（拉了最新约 300 条，约 11-30 02:19 → 12-01 09:23，Asia/Kuala_Lumpur）：
  - 收了：poteto「empirical」（第 1 条）、ClaudeDevs Projects（第 2 条）、ClaudeDevs Claude Security（第 3 条）、meng shao 的 sentry-autofix 解读（第 4 条）、Hamel 转发的 Isaac Flath（第 5 条）、Philipp Schmid 蜂群长文和 Martin Casado 转发的 Toby Ord（今日概念）、Dex Horthy 的 AI That Works 节目（今日概念佐证，节目本身没看）。
  - 看过没收：
    - Anthropic 格密码 / 后量子算法论文（约 1.8 万赞），以及宝玉、lencx 的中文解读：属于安全研究新闻，不是 agent 工程实践。
    - poteto「你可以从《High Output Management》里学到很多管理 agent 的方法」（约 2800 收藏）：引用的是 Lenny 的「播客嘉宾推荐的 42 本书」，只有一句话，没有展开。
    - Cursor 改名 Grok Build、重写桌面端（poteto、宝玉、Peter Steinberger 等讨论）：产品新闻。
    - thdxr：内部测试把所有工具都放进 codemode，Neon 一次工具调用完成全部操作（约 1900 赞）。codemode 11-16 已经讲过概念，这条只是截图。另有 opencode 手机 App、团队用法的几条感想。
    - Kun Chen 发布开源的 Infinitary「endgame harness」（约 820 赞、720 收藏）：刚发布，只有宣传视频，等有实测再看。
    - Shreya Shankar 新实验室的《Analytics after AGI》（Hamel 推荐，约 780 收藏）：讲数据分析的未来，和 agent 编程关系较远。
    - Hamel：Evals 书感谢帖；关于基准可信度的讨论（引出第 5 条）。
    - Charlie Marsh：Codex app server 内存降低 25%–40%、Codex 补全预测接受率超过 40%：产品数据，没有可迁移的做法。
    - Thorsten Ball 用 Neon 写的「屏蔽 X」macOS 小应用（mrnugget/birdcage）：趣味项目。
    - Sam Bhagwat「构建 agent 难在 LLM 周围的一堆东西」（Martin Casado 转发，约 310 收藏）：只看到了帖子开头，没拿到全文。
    - AI Engineer 官方剪辑：Sydney Runkle（LangChain）主动式 agent、Scott Tolinski、Frank Coyle（11-30 已讲）。
    - 关于 Google 账号封禁、OpenAI / Anthropic 控速声明、TTS 排行、3D 展示等：与主题无关。
- **GitHub**（带 token 调 API，按 stars 排序）：
  - 搜索范围：claude-code skills（11-26 之后新建）、agent skills（11-27 之后）、AGENTS.md（11-25 之后）、claude plugin（11-27 之后）、subagent（11-25 之后）、mcp（11-28 之后）、codex / coding agent（11-27 之后）、swarm agent（11-24 之后）、evals agent（11-22 之后）、agent harness（11-24 之后）、skills（11-28 之后），以及 2000 星以上、11-29 之后有提交的 claude-code 仓库。
  - 收了：无新仓库（第 4、5 条的仓库来自列表和博客）。
  - 看过没收：mocasus/unprompted（约 460 星，11-29 新建，「反 AI 味」的网页设计 skill 加 UI linter，偏设计，记入待评估）；egoist/oi（新 coding agent，约 76 星，无说明）；yuwen-cool/actions-speedup（找出 GitHub Actions 慢在哪的 skill，约 34 星）；Falco-Studios/ctxlint（检查 CLAUDE.md / AGENTS.md 里过期路径的 lint，1 星，太新）；rajumuke-dev/mutantswarm（并行 subagent 写测试 + 变异测试筛选，2 星）；heygen-com/hyperframes（约 9.3 万星，AI 视频编辑，超出主题）。新建高星仓库仍以视频、游戏、3D 类 skill 为主，另有两个「Codex Executor」名字的 Roblox 外挂仓库，属于蹭名字的垃圾仓库。
- **官方插件市场**：claude-plugins-official 从 317 个变为 316 个，**移除了 convex**（提交「Remove convex plugin (#7238)」，12-01 09:16），没有新增，已存 plugins-snapshot-2026-12-01.txt。openai/plugins 最新提交仍是 11-19。
- **X 关键词搜索**（中英文）：
  - 英文：CLAUDE.md 和 AGENTS.md 怎么共用的讨论很多（比如在 CLAUDE.md 第一行写 `@AGENTS.md` 导入，或者用软链接），还有人转述「Claude Code 只在没有 CLAUDE.md 时才读 AGENTS.md」。这些都是低互动的转述，没核对官方文档，没写。
  - 中文：高互动帖以「xAI 开源 14 个仓库」「Anthropic 7 个官方仓库」这类合集搬运为主；「Copybook 提示词合集站」仍在被批量推广；SkillSpector、open-code-review、T3 Code、Hurdle 以前已经介绍过或记录过。
- **HN**（Algolia，近 3 天，40 分以上）：没有和主题直接相关的新高分帖。
- **会议演讲 / 视频**：
  - youtube-transcript-api 在本机仍被 YouTube 拦截，继续用 WebFetch 打开视频页读字幕。读完 2 场：Nick Carmont（第 1 条）、Utkarsh Shrivastava（Netflix）。笔记存 talks/2026-12-01-carmont-unharnessing-and-netflix.md。
  - Netflix《Scaling Enterprise AI: Platform Challenges Beyond MCP》：讲给 1 万多名员工上线内部 agent 套件时的平台治理，比如接的工具多了「两个工具给出两个答案」、用 20–50 个来自真实失败的 eval 用例当裁判。偏企业平台，和个人开发工作流关系远，没写成条目。
  - AI Native Dev 新上传的《Agentic Code Review: Beyond the AI Reviewer》（RrLFfrhFtXs）：视频页返回 404，没读到；Dan Lorenc《Don't Wait for a CVE to Upgrade》偏供应链安全，没读。
  - AI Engineer：Sydney Runkle（LangChain）《Proactive Agent Engineering》字幕没读，没写内容。
  - InfoQ 新上传的《Your Agents Lack Context: Here's How to Fix "You're absolutely right!"》和《Do Functional Programming and Agents Play Well Together…》：字幕没读，留作候选。
  - 往期待读的演讲继续留作候选。
- **博客 / 版本**：Claude Code 发布 v2.1.333（第 3 条提到了 REVIEW.md；其余大多是给 mods 用的 API）；hamel.dev 最新仍是 10-20；Simon Willison 新增《Code-driven AI illustrations…》和几个工具版本更新，与主题无关。今天周二，不做来源体检。

## 本期去重用源链接（机器可读）

- https://www.philschmid.de/what-are-agent-swarms
- https://x.com/_philschmid/status/2127436989637251123
- https://www.tobyord.com/writing/swarm-scaling
- https://x.com/martin_casado/status/2127119889290936574
- https://x.com/dexhorthy/status/2127507969290195366
- https://www.youtube.com/watch?v=IiAvs9hiQZ0
- https://x.com/poteto/status/2127183911050690606
- https://x.com/ClaudeDevs/status/2127508383783903626
- https://code.claude.com/docs/en/claude-projects
- https://x.com/ClaudeDevs/status/2127487260300079139
- https://code.claude.com/docs/en/claude-security
- https://github.com/anthropics/claude-code/releases/tag/v2.1.333
- https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/sentry-autofix
- https://x.com/shao__meng/status/2127252019870367805
- https://isaac-flath.kit.com/posts/what-machine-washed-documents-taught-me-about-ocr-evals
- https://github.com/Isaac-Flath/LaundryBench
- https://x.com/HamelHusain/status/2127467581519102301
- https://www.youtube.com/watch?v=CPFzXqnxIfk
- （看过未收）https://x.com/poteto/status/2127525487660683349 、https://x.com/thdxr/status/2127450550513913927 、https://x.com/kunchenguid/status/2127474701236941278 、https://x.com/sh_reya/status/2127439586099966290 、https://x.com/charliermarsh/status/2127497378177356228 、https://github.com/mrnugget/birdcage 、https://x.com/calcsam/status/2127399252414644737 、https://github.com/mocasus/unprompted 、https://github.com/Falco-Studios/ctxlint 、https://github.com/rajumuke-dev/mutantswarm
- （演讲候选，字幕未读）https://www.youtube.com/watch?v=cjiIvQqN5eI 、https://www.youtube.com/watch?v=RrLFfrhFtXs 、https://www.youtube.com/watch?v=rANywUG4Yhg 、https://www.youtube.com/watch?v=l7w1J2mltMo
