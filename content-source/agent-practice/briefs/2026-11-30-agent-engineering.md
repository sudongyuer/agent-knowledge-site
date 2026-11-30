# Agent 工程实践简报 · 2026-11-30

> 给冻鱼。窗口约 2026-11-29 → 2026-11-30（Asia/Kuala_Lumpur）。今天的主线是**「上下文不是越多越好，规则不能只写在纸上」**。
>
> 今日概念是「上下文腐烂（Context rot）」：对话越长、塞进去的东西越多，模型越容易看漏、记混。所以长任务里，**定期开一个干净的新会话**往往比一直接着聊更有效。今天第 1 条的实验正好量出了这件事。
>
> 今天有六条，外加周一的第一次「来源体检」：
> 1. UIUC 的实证研究：并行 subagent 花 2.6–3.8 倍的钱，在随机任务上只多过 1–5 个百分点的测试。真正起作用的是三件事：让 agent 多自查、定期换新会话、代码拆成模块。前两件不开 subagent 也能做到。
> 2. 补课 Shopify《Building secure mobile apps in the agentic era》：代码量是去年的 11 倍，靠「攻击面地图 + 每类风险一个 skill + 一次只审一项 + 每个漏洞都写回 skill」来守住安全。和你的移动端工作直接相关。
> 3. 补课 Gabriel Orlanski 的 LibraryUseBench：明明有现成的库，73%–100% 的 agent 解法还是会自己重写一遍库已经有的功能。Dex Horthy 今天转发了这个发现。
> 4. 把 CLAUDE.md 里的「必须 / 禁止」变成 hooks 硬拦截：新仓库 ratchet 做的就是这件事。AI Engineer 的 Frank Coyle 也讲了同一个道理：「工具调用格式合法，不代表这个动作被允许」。
> 5. Anthropic 的 knowledge-wiki：把一批文档读一次，编译成每条事实都带出处的 wiki，之后只读查询。小模型查 wiki 和大模型搜原文只差不到 1 分，成本约 1/15。
> 6. 宝玉的 PR / Issue 处理流程：先问「值不值得解决」，再让 AI 自己出一版方案和 PR 对比，最后三选一，并且必须给出本地验证证据。

## 今日概念：上下文腐烂（Context rot）：塞进上下文的东西越多，模型越容易看漏、记混，所以长任务要定期「清空重来」

**是什么**：模型的「上下文窗口」就是它这一轮能看到的全部内容，包括系统提示词、CLAUDE.md、你说过的话、它读过的文件、工具返回的结果。现在窗口能装几十万甚至上百万个 token，很容易让人以为「装得下就看得清」。

其实不是。Chroma 的研究团队测了 18 个模型，结论是：**输入越长，表现越不稳定**。哪怕任务很简单（从长文里找一句话、照抄一串重复的词），长度上去以后也会出错，而且错法各不相同。

- 加入「看起来相关、其实无关」的干扰内容，掉得更厉害。
- 一个反直觉的发现：同样的内容，打乱顺序的版本反而比通顺的文章更容易找到答案。
- 在对话问答测试 LongMemEval 里，只给相关片段时模型几乎都答对；给完整的约 11.3 万 token 历史时，成绩明显下降。原因是模型要先「找」再「想」，多了一步。

Anthropic 在《Effective context engineering for AI agents》里把这个现象叫 context rot，并说：上下文是**有限资源，边际收益递减**，模型有一个「注意力预算」。

**解决什么问题**：它解释了很多你可能遇到过的现象：

- 长会话后期，agent 开始忘记前面说好的约定；
- 它给自己定了一些规则，越做越死板（11-29 那期 Edwin Arbus 说的「过度谨慎」）；
- 反复改同一段代码，却没有进展。

对应的做法有三类：
1. **少放**：只给和当前任务相关的东西，例如用 subagent 去搜，只把结论带回来。
2. **整理**：把关键信息写进文件（计划、进度、决定），而不是靠对话记住。
3. **重开**：到一定程度就开新会话，只带上整理好的交接文件。今天第 1 条的实验表明，长任务里「定期换新会话、保留代码」比「一直接着聊」起步更快，每组对比都是这样。

**注意别混淆**：11-09 那期讲过的 context rot 是另一层意思，指 CLAUDE.md、AGENTS.md 这类配置文件和代码慢慢对不上，也就是「文件过期」。今天说的是「窗口里东西太多，模型注意力被稀释」。两者都会让 agent 变笨，但修法不同：前者要更新文件，后者要减量和重开。

**和你已会的东西的关系**：

- 11-08 讲的 **agent 记忆 / dreaming**，本质上是「把长对话里有用的部分提炼出来，下次只带精华」，这正是对抗上下文腐烂的办法。今天第 5 条的 knowledge-wiki 是同一思路。
- 11-07 讲的**后台 agent**，以及 Claude Code 的 `/compact`（压缩对话），都是在管理上下文的长度。
- a16z 的 Martin Casado 这两天的长帖（约 590 收藏）说得更直接：上下文的根本问题是**排优先级，不是窗口大小**，窗口变大解决不了。

**最好的入门原文**：

- Chroma《Context Rot: How Increasing Input Tokens Impacts LLM Performance》：https://research.trychroma.com/context-rot （Kelly Hong、Anton Troynikov、Jeff Huber，2025 年 7 月，18 个模型的对照实验，附复现代码）
- 配套阅读 Anthropic《Effective context engineering for AI agents》：https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents （「注意力预算」、压缩、结构化笔记、子 agent 三种对策）

**通用上手 prompt**（复制给 Claude Code / Codex）：

```
目标：检查这个仓库里 agent 的上下文用得是否「太满」，并建立一套「交接文件 + 定期开新会话」的做法，减少长会话后期的遗忘和打转。全程用简体中文、大白话。只新建和修改文档类文件，不改业务代码。

先读这两篇，各用 3 行大白话总结：
- Chroma《Context Rot: How Increasing Input Tokens Impacts LLM Performance》https://research.trychroma.com/context-rot （作者 Kelly Hong、Anton Troynikov、Jeff Huber）
- Anthropic《Effective context engineering for AI agents》https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

1. 盘点每次会话开始时一定会被加载的内容：CLAUDE.md / AGENTS.md（含子目录里的）、.claude/rules/、自动加载的 skill 说明、MCP 工具描述。逐个列出文件路径和大致行数（用 wc -l 实测）。如果能看到 /context 之类的用量命令，贴出它的输出。
2. 在这些常驻内容里找三类问题，每条注明文件和行号：
   a. 和大多数任务无关、只在少数场景用到的长段落（建议改成按需加载的子文档或 skill）；
   b. 互相重复或互相矛盾的规则；
   c. 已经过期的内容（提到的路径、命令、脚本在仓库里不存在了，用实际检查证明）。
3. 设计一个交接文件模板，例如 docs/agent-handoff.md，只包含：当前目标、已完成的事（附提交哈希）、已做的决定和原因、下一步、已知的坑。控制在 60 行以内。
4. 在 CLAUDE.md 或 AGENTS.md 里加一小段「长任务规则」（不超过 8 行）：出现下面任一情况时，先更新交接文件，然后建议我开新会话——同一处改了 3 次还没通过；对话已经很长并做过一次压缩；开始和之前的约定冲突。
5. 用一个真实的小任务演示一次：按交接文件开一个新会话（或者让一个只读 subagent 只拿交接文件），检查它能否不看旧对话就准确说出当前状态和下一步。把它的回答和交接文件对照，指出缺了什么，再补进模板。

验收标准：第 1 步的行数是实测的；第 2 步每条都有文件和行号证据；新增的规则段不超过 8 行；第 5 步的演示结果原文贴出；所有引用都附上面的 markdown 原文链接和作者。
```

---

## 本期条目

### 1. 并行 subagent 什么时候值得开：花 2.6–3.8 倍的钱，随机任务上只多过 1–5 个百分点。起作用的是「多自查、换新会话、拆模块」，前两件不开 subagent 也能做到

- **要点**：
  - **研究是什么**：UIUC 的 Zhiheng Lyu、Chengyu Yin、Lingming Zhang 在 11-25 发的论文《When Are Parallel Subagents Effective for Coding?》。他们让 agent 从规格说明开始造整个仓库（NL2Repo、ProgramBench 两套题），对比「单个 agent」和「主 agent 派并行 subagent」，用 Codex 跑了三代 GPT Sol 模型，又在 Claude Code（Opus 5.5）上做了一次较小规模的复现。prompt、配置、打分脚本都开源了。
  - **结论 1：在随机抽的任务上，subagent 不划算**。隐藏测试的通过率只高 1.2–4.7 个百分点，成本却是单 agent 的 2.6–3.8 倍。**花同样的钱**，单 agent 打平甚至更好。把活派给更弱的模型，分数比单 agent 还低。
  - **结论 2：难题上的收益，主要来自「多自查」**。单 agent 常常在自己的浅层检查通过后就停了，隐藏测试其实还有很多没过。例子：一道难题上，单 agent 停在 47%，用 subagent 能到 77%。研究者只给单 agent 加了**一句话**（「先去试探参考程序的行为」），在 GPT-5.6 Sol 上就追回了大部分差距：+6.7 分，对比 subagent 的 +8.8 分，成本只是零头。模型越新，越会自己检查，subagent 的收益从 8.8 分降到 6.0 分再降到 2.8 分。（论文也说明了：这句话换到其他题集和其他模型上不一定有效。）
  - **结论 3：长任务里，「定期开新会话、保留代码」起步更快**。在长时间运行的对比中，定期清空对话、只保留代码的单 agent，在所有对比里前期进展都比「一直接着原对话」快。这就是今日概念讲的上下文腐烂。
  - **结论 4：拆模块有两面**。多 agent 写出的代码更模块化（例如一道题上是 22 个文件，单 agent 把 7728 行写进了一个文件），但模块之间的接口一旦没人负责，反而会挂更多测试。
  - **论文给用户的建议原话**：「只在难任务上用并行」「靠指令或更新的模型来获得自查」「进展变慢时用新会话」「长任务要看代码是怎么拆分的」。
- **对你的用处**：下次想「开 5 个 subagent 一起上」之前，先试两件便宜的事：让单 agent 明确去做差分检查，以及卡住时换新会话。下面的 prompt 把这个对比做成可以复用的流程。

```
目标：在这个仓库里用一个真实任务，对比「单 agent + 强制自查」和「主 agent + 并行 subagent」两种做法的效果和成本，决定以后什么情况才开 subagent。全程用简体中文、大白话。先出计划，等我确认再执行。

参考（先读，各用 3 行总结）：
- 论文《When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction》https://arxiv.org/abs/2611.33893 （Zhiheng Lyu、Chengyu Yin、Lingming Zhang，UIUC）
- 配套代码和 prompt：https://github.com/cogito233/subagent-study

1. 读仓库，确认构建、测试、lint 的实际命令（贴出出处，不要猜）。跑一遍完整测试，记录基线。
2. 从 issue 列表或 TODO 里挑 2 个任务：一个小而清楚，一个跨多个模块、比较难。写出每个任务的验收标准，以及「可以对照的参考」（现有测试、旧实现、接口文档、线上行为等），等我确认。
3. 每个任务跑两种做法，各在独立的 git worktree 或分支里：
   A. 单 agent：开始前先列出「我要怎么证明它对」的检查清单，并先对照参考做至少 3 次差分检查（同样的输入，对比旧行为和新行为）；声明完成前，把清单逐条执行并贴出输出。
   B. 主 agent 派并行 subagent：每个 subagent 负责一个模块，并要求它自己对照参考测试；主 agent 负责模块之间的接口。
4. 记录每种做法的：测试通过数、耗时、token 或费用（能看到就记，看不到就写「无法获取」）、改动的文件数、有没有破坏原有测试。
5. 再做一个补充实验：在难任务上，如果做法 A 出现「同一处反复修改 3 次还没进展」，先把进度写进交接文件，再开一个新会话接着做，记录换会话前后的进展。
6. 输出一张对比表和结论：这个仓库里，什么类型的任务值得开 subagent，什么类型用单 agent + 自查就够了。结论只能基于本次真实数据；样本太少的地方写「仅供参考」。

验收标准：两种做法在同一批任务、同一套验收标准下对比；所有数字都附命令和输出；做法 A 的自查清单和执行记录原文贴出；最终建议写成不超过 6 行、可以放进 CLAUDE.md 或 AGENTS.md 的规则草稿（只给草稿，不直接修改）；引用附上面的 markdown 原文链接和作者。
```

来源：[When Are Parallel Subagents Effective for Coding?](https://arxiv.org/abs/2611.33893)（Zhiheng Lyu、Chengyu Yin、Lingming Zhang，UIUC，2026-11-25 提交 arXiv）；[cogito233/subagent-study](https://github.com/cogito233/subagent-study)（论文配套仓库，2026-11-25 创建）

---

### 2. 补课 Shopify：代码量是去年的 11 倍，靠「攻击面地图 + 每类风险一个 skill + 一次只审一项 + 每个漏洞写回 skill」守住移动端安全

- **要点**：
  - **背景**：Shopify 移动端安全负责人 Michael Hughes 在 11-18 发的文章。12 周重写 Shopify App 期间，平均每周改约 43.4 万行代码，去年同期约 3.9 万行，是原来的 11 倍。这篇是他们重写系列（Reflex、12 周重写等，前两期已介绍）里讲安全的一篇，之前简报没有收。
  - **第一步：画攻击面地图**。每个 App 维护一份清单，列出所有安全敏感的东西，按「面」分组：deep link、WebView、本地存储、权限、依赖等。每一面写一两句「为什么重要」。清单里每一项只能有五种结论之一：**要修（带严重程度）/ 权衡后接受 / 安全 / 已修 / 仅调试用**，并且链接到对应的代码。
  - **第二步：每一面写成一个 skill**。从 OWASP 移动安全标准（MASVS / MASTG）起步，再加上历史漏洞的教训。每个 skill 写清「要列出什么、好的样子是什么、要检查什么」。因为是 skill，定时审查、临时审查、任何在这份代码里干活的 agent 都能用。
  - **第三步：一次只审一项**。他们说：让模型「找整个 App 的漏洞」，只会得到一长串含糊的清单。所以每个 skill 先做完整盘点，例如每个 deep link 路由和它读的每个参数、每个 WebView 加载的域名和暴露的 JS 接口、每个 Keychain / Keystore 条目、每个依赖和版本。然后模型**一次只审一项**，只看这一项涉及的代码，问「如果这个参数是恶意的，会发生什么」。
  - **第四步：每个漏洞都写回 skill**。处理完一次事故或 HackerOne 报告，修完 bug 之后，把这一**类**问题加进 skill，以后每次运行都会检查。
  - **每天自动跑**：工作日每天对比最新提交和上次确认过的地图，只有「被引用的代码行变了」才算变化；模型只用只读工具逐项判断；结果先检查格式、行号、措辞，并确认不含密钥，再发布变更页并推送摘要到 Slack。另外有 agent 定期读安全新闻，对照地图判断是否影响自家 App，只有受影响时才通知团队。
- **对你的用处**：这套做法不依赖 Shopify 的工具，任何移动端仓库（包括 React Native）都能照着做第一版地图。先只做 deep link 和 WebView 两面就很有价值。

```
目标：为这个仓库（如果是移动端 App 效果最好，其他类型也可以按「入口」来做）建立第一版「攻击面地图」，并把审查方法写成可复用的 skill。全程用简体中文、大白话。只读代码、新建文档和 skill 文件，不修改业务代码；发现的问题只报告，不自动修。

参考（先读，用 5 行总结它的做法）：Shopify《Building secure mobile apps in the agentic era》https://shopify.engineering/secure-agentic-apps （作者 Michael Hughes，2026-11-18）

1. 读仓库，判断平台和技术栈（iOS / Android / React Native / Web 等），说明依据（文件路径）。
2. 先只做两面（移动端：deep link 和 WebView；非移动端：对外 HTTP 路由和第三方回调）。对每一面做完整盘点：
   - deep link / 路由：每个路由、它读取的每个参数、读取参数的代码位置；
   - WebView：每个 WebView、它允许加载的域名、暴露给网页的 JS 接口方法。
   盘点用 rg 等命令实测，贴出命令和结果数量。
3. 逐项审查，一次只看一项和它涉及的代码。对每项回答：「如果这个参数或页面内容是恶意的，会发生什么？」然后给出五种结论之一：要修（高/中/低）/ 权衡后接受（写明理由）/ 安全（写明为什么）/ 已修 / 仅调试用。每项附代码位置。
4. 把结果写成 docs/security/attack-surface.md：按面分组，每面开头写一两句为什么重要，每项一行（名称、结论、理由、代码链接）。
5. 把第 2–3 步的方法写成两个 skill（例如 .claude/skills/attack-surface-deeplink/SKILL.md 和 ...-webview/SKILL.md）：写清要盘点什么、好的样子、检查清单、五种结论的定义。每个 SKILL.md 不超过 80 行。
6. 列出一个「下次增量审查」的做法：只有被引用的代码行变化时才重新审对应项。说明可以怎么用 git diff 判断，不需要实现自动化。

验收标准：盘点数字可以用你贴出的命令复现；每个「要修」都有具体的触发路径说明，不能只写「可能有风险」；没有把任何密钥、token 写进报告；不确定能否被利用的项标为「待人工确认」；引用附上面的 markdown 原文链接和作者。
```

来源：[Building secure mobile apps in the agentic era](https://shopify.engineering/secure-agentic-apps)（Michael Hughes，Shopify，2026-11-18；本期大厂博客体检时发现此前漏收）

---

### 3. 补课：agent 宁可自己重写，也不用现成的库。LibraryUseBench 里 73%–100% 的解法会重写库已经提供的功能

- **要点**：
  - **谁做的**：Gabriel Orlanski（SlopCodeBench 的作者）11-12 发的博客《Slop Is Moving Up the Stack》。Dex Horthy 今天（11-30 04:00）在列表里转发了这个发现：「agent 经常宁可重新发明，也不装库；就算重写，也只是粗略复刻主流库，没加什么新东西。」
  - **核心数据**：LibraryUseBench 给 agent 一道题和一个人写的库，prompt 里只说「这个库可以用」。结果每个模型都有 **73%–100%** 的解法手写了库里已经有的功能，最好的模型也接近每 4 个解法里有 3 个这样做。原文：「agent 在库里搜到了需要的功能，然后决定还是自己实现更好。」
  - **prompt 写得多具体，影响很大**：在 LibraryDesignBench 里用了非常具体的 prompt，重写比例降到约 40%；同样的 prompt 配人写的库，大约 17%。
  - **作者的判断**：slop（低质量代码）没有消失，而是「往上走」了：从早期的冗余检查、吞掉错误，变成了设计层面的问题，也就是不复用、抽象设计差。配套论文还发现，让设计库的 agent **用 subagent 试用自己写的库**，下游的得分会更高、写出的程序更简单。
- **对你的用处**：多个 agent 长期在同一个仓库里写代码，这种「重复造轮子」会悄悄堆积，每份复制品都可能藏着不同的 bug。下面的 prompt 先做一次只读审计，再把「先查现有能力」写成规则。

```
目标：审计这个仓库里有没有「已有依赖或已有内部工具函数明明提供了，却又被手写一遍」的代码，并给出合并建议。全程用简体中文、大白话。第一轮只读，不修改代码。

参考（先读，用 3 行总结）：
- Gabriel Orlanski《Slop Is Moving Up the Stack》https://gabeorlanski.github.io/posts/slop-moves-up/
- Dex Horthy 的转述：https://x.com/dexhorthy/status/2127130475567391070

1. 读依赖清单（package.json / pyproject / go.mod / Podfile / build.gradle 等，以仓库实际为准），列出主要的第三方库；再找出仓库内部的公共工具目录（utils、lib、shared、common 等）。
2. 挑最常见的 6 类「容易被重写」的能力去搜：日期时间处理、深拷贝 / 比较、防抖节流、URL / 查询参数解析、重试与超时、校验（schema）。对每类：
   a. 说明已有的依赖或内部函数里谁提供了这个能力（附文档链接或源码位置）；
   b. 用 rg 搜出仓库里手写的同类实现，附文件和行号。
3. 对每处手写实现判断：「可以直接换成现有能力」/「现有能力确实不够（说明缺了什么，例如不能配置、太啰嗦）」/「不确定」。注意 Orlanski 的发现：重写往往是因为现有接口太死板或太难找，所以这一步要写出真实原因。
4. 输出报告：表格列出每处实现、建议、风险、需要补的测试。按「改动小、收益大」排序，取前 5 条。
5. 起草一段不超过 6 行的规则，放进 CLAUDE.md 或 AGENTS.md（只给草稿）：写新的工具函数前，先在依赖和内部工具目录里搜一遍，并在 PR 描述里写明「为什么不能复用」。

验收标准：第 2 步每条都有搜索命令和文件行号；第 3 步「可以替换」的结论附上现有能力的具体用法；报告里不包含任何未经验证的猜测；本轮没有修改任何代码文件；引用附上面的 markdown 原文链接和作者。
```

来源：[Slop Is Moving Up the Stack](https://gabeorlanski.github.io/posts/slop-moves-up/)（Gabriel Orlanski，2026-11-12）；[Can Agents Design Libraries for Agents?](https://arxiv.org/abs/2609.36730)（LibraryDesignBench 论文）；[Dex Horthy 的转发](https://x.com/dexhorthy/status/2127130475567391070)（2026-11-30）

---

### 4. 把 CLAUDE.md 里的「必须 / 禁止」变成 hooks 硬拦截：新仓库 ratchet 做的就是这件事。Frank Coyle 的演讲讲了同一个道理：「工具调用格式合法，不代表这个动作被允许」

- **要点**：
  - **ratchet**（itsthecsguy/ratchet，11-28 创建，现约 100 星）：口号是「给你的 skill 做类型检查」。它做两件事：
    - `ratchet lint`：检查 CLAUDE.md、AGENTS.md、SKILL.md 本身，例如没有依据的说法、已经不存在的路径或脚本、坏链接、不同文件之间或和锁文件之间互相矛盾的地方。
    - **强制执行**：把写在 markdown 里的规则编译成确定性规则，接到 agent 自带的 `PreToolUse` / `PostToolUse` / `Stop` hooks 上。例如「只许用 pnpm」：agent 想跑 `npm install`，命令根本不会执行，agent 会收到「请改用 pnpm」和具体的修正命令。README 强调：**执行环节不经过 LLM**，单个 Rust 程序，离线运行，支持 9 种 agent 外壳加 Git pre-commit 和 CI。
    - 规则有四个级别：`shadow`（只记录）< `warn`（提示）< `ask`（弹窗确认）< `enforce`（拦截）。这和 11-24 讲的「影子模式」一样，先记录、量够了再拦。
    - 注意：这个仓库才两天，很新，先当参考思路，不建议直接装进主力环境。
  - **Frank Coyle 的演讲**（UC Berkeley，AI Engineer Code Summit，官方频道 11-29 上传；官方号的剪辑约 260 赞、280 收藏）：
    - 他把 agent 的循环画成数据流图：「模型说要调用工具 → 执行 → 结果送回模型」，**每两步之间都是可以放护栏的地方**。他直接点名 Claude Code 的 hooks（会话开始、提交 prompt、权限请求、PreToolUse、PostToolUse）就是这种护栏。
    - 第一层是**形状检查**（Pydantic、SHACL）：字段对不对、数量在不在范围内。
    - 更重要的是**语义检查**：先和团队对齐术语表（他用「热狗算不算三明治」举例：定义不先说清楚，后面全乱），再定义类别和关系，最后写成规则，在动作执行前检查「这个动作在业务上允不允许」。
    - 字幕已读；演讲里关于本体论工具（RDFS、SPARQL、SWRL）的部分偏学术，这里只取能落地的结论。
- **对你的用处**：11-06 那期讲过「确定性 hooks 比可选的 MCP 可靠」。今天这两条给出了具体的落地顺序：先把 CLAUDE.md 里能机器检查的规则挑出来，用 shadow 模式记录一周，再改成拦截。

```
目标：把这个仓库 CLAUDE.md / AGENTS.md / skills 里「能被机器检查」的规则，改造成由 hooks 执行的确定性检查，先用「只记录不拦截」的方式试运行。全程用简体中文、大白话。先出方案，等我确认后再改配置。

参考（先读，各用 3 行总结）：
- ratchet README：https://github.com/itsthecsguy/ratchet （itsthecsguy，2026-11-28 创建的新仓库，只借鉴思路，未经我同意不要安装）
- Frank Coyle 演讲《Ontologies as Guardrails for Agents》：https://www.youtube.com/watch?v=438fSpJ-FjE （UC Berkeley，AI Engineer Code Summit）
- Claude Code hooks 文档：https://code.claude.com/docs/en/hooks

1. 读出所有规则文件：CLAUDE.md、AGENTS.md（含子目录）、.claude/rules/、.claude/skills/**/SKILL.md、.agents/skills/**/SKILL.md。把每条「必须 / 禁止 / 总是 / 不要」类的规则抽成一张表：原文、所在文件和行号。
2. 给每条规则分类：
   A. 命令类（例如只用某个包管理器、禁止某些命令）——可以在执行前检查；
   B. 文件类（例如某些目录不许改、生成文件不许手改）——可以在写文件前检查；
   C. 完成类（例如结束前必须跑测试）——可以在结束时检查；
   D. 只能靠人或模型判断的——保留为文字。
3. 顺带检查规则本身的健康状况：引用的路径、脚本、命令是否真实存在（实测）；不同文件之间有没有互相矛盾。列出问题和证据。
4. 读仓库当前的 hooks 配置（.claude/settings.json 等，以实际为准），以及我用的 agent 支持哪些 hook 事件（引用官方文档）。
5. 为 A、B、C 类各挑 1–2 条最重要的规则，写一个只记录、不拦截的 hook 脚本草稿：命中时把「时间、规则、命令或文件路径」追加到 .agent-logs/rule-hits.log，并且一律放行。给出配置片段和脚本，说明怎么手动测试（例如故意让 agent 跑一条违规命令，确认日志里有记录、命令仍然执行）。
6. 写出升级计划：记录满 1 周、看过误报之后，哪些规则改成「提示」，哪些改成「拦截」，拦截时要给 agent 返回什么修正建议。

验收标准：第 1 步的规则表覆盖全部规则文件，并附行号；第 3 步的问题都有实测证据；第 5 步的 hook 默认放行，不会挡住任何正常工作；在我确认之前不修改任何现有配置；引用附上面的 markdown 原文链接和作者。
```

来源：[itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)（2026-11-28 创建，约 100 星）；[Ontologies as Guardrails for Agents](https://www.youtube.com/watch?v=438fSpJ-FjE)（Frank Coyle，UC Berkeley，AI Engineer Code Summit，官方频道 2026-11-29 上传；字幕已读）；[AI Engineer 官方剪辑帖](https://x.com/aiDotEngineer/status/2127039881863979515)

---

### 5. Anthropic 的 knowledge-wiki：文档读一次，编译成每条事实都带出处的 wiki，之后只读查询。小模型查 wiki 和大模型搜原文只差不到 1 分，成本约 1/15

- **要点**：
  - **是什么**：anthropics/claude-quickstarts 里的 managed-agents/knowledge-wiki（8 月首发，11-07 改成用「动态工作流」重建，Asia/Kuala_Lumpur）。meng shao 今天早上在列表里写了详细的中文解读。它针对的场景是：agent 反复回答同一批文档上的问题，每次都从原文重新搜起，而那些要跨几份文件才能拼出来的事实，永远沉淀不下来。
  - **怎么做**：
    1. **构建一次**：文档分批并行抽取，写进实体、关系、指标和未决问题；一个「解决者」处理抽取时标记的主要缺口；「分析者」对照原文核对写进去的内容；「整理者」合并重复、修链接、补目录。默认用 Haiku 5.5 读和整理，用 Sonnet 5.5 编排。
    2. **只读查询**：每个问题开一个新会话，只挂载 wiki，每条事实都要引用出处；查不到就说「wiki 里没有」，并指出缺哪份文件。**查询时不能写入**，避免某次的猜测变成下一个人眼里的事实。
    3. **冲突不抹平**：两份文件说法不一致就两边都保留、标明冲突；被取代的数字记下有效期，不直接删除。
  - **数据**（README 和 meng shao 的解读）：小模型查 wiki 的得分，和大模型直接搜原文只差不到 1 分，每次回答成本约 1/15；比小模型自己搜原文高约 3 分。构建一次平均约 19 美元，按基准数据约 240 次提问后回本。README 也写明了局限：单个文件上限 100 KB；多个 agent 同时写同一页时，最忙的实体页约 5% 的写入会丢内容。
  - **同一思路的演讲**：Anthropic 的 Lance Martin 在 AI Engineer 的演讲（官方频道 11-26 上传）讲到：更强的模型更懂「什么值得记」；dreaming 能回头修正记忆里的错误、补上 wiki 里的空页、建立索引；「wiki + 搜索」比只搜原文更好。（演讲前半部分讲 1000 个 agent 用 git + SQL 数据库自己协调，和 11-11 讲过的「黑板架构」是同一件事，这里不重复。）
- **对你的用处**：这是「上下文工程」的一个具体样板：与其每次让 agent 去翻原始资料，不如先花一次成本编译成带出处的 wiki。仓库的设计文档、API 说明、历史决策记录都适合这样做。

```
目标：为这个仓库的文档（设计文档、ADR、API 说明、README、重要 issue 讨论等，以仓库实际为准）建立一个「带出处的知识 wiki」原型，并验证它能不能比直接搜原文答得更准、更省。全程用简体中文、大白话。只新建 wiki 目录和报告，不修改原始文档。

参考（先读，用 5 行总结它的「构建一次、只读查询、冲突不抹平」三条原则）：
- Anthropic knowledge-wiki README：https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki
- meng shao 的中文解读：https://x.com/shao__meng/status/2127209253597519903

1. 盘点仓库里的文档：列出路径、类型、大小（实测）。挑一个范围不大、内容不常变的子集（建议 10–30 个文件），说明为什么选它们，等我确认。
2. 先写 10 道「真实会被问到」的问题，其中至少 3 道需要跨两份以上文档才能回答。每题写出标准答案和出处（文件 + 行号），作为评测集。
3. 构建 wiki（例如 docs/wiki/）：每个重要概念、模块或决定一页，页头用 YAML 写 sources 和 as_of；每条事实后面标注出处，格式如 [docs/xxx.md#L10-20 | 2026-11-30]。两份文档说法不一致时两边都保留，标「冲突」；被取代的说法标明有效期，不删除。另建 index.md 作为目录。
4. 建完后做一次核对：随机抽 15 条事实，回到原文验证；列出错误和缺失。
5. 对比测试：用一个只读的新会话（或 subagent）分两轮回答第 2 步的 10 道题：A 轮只能读 wiki，B 轮只能搜原始文档。记录每题是否答对、是否给出正确出处、读了多少文件。查询过程中不允许修改 wiki。
6. 输出报告：两轮的对错表、出处正确率，以及 wiki 的维护建议（文档更新时怎么只重建受影响的页面）。

验收标准：评测题和标准答案在构建 wiki 之前写好并保存；wiki 里每条事实都有出处；第 4 步的抽查结果原文贴出；A、B 两轮使用同一批题；不夸大结论，样本只有 10 题要写明「仅供参考」；引用附上面的 markdown 原文链接和作者。
```

来源：[anthropics/claude-quickstarts · knowledge-wiki](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki)（Anthropic，最近一次更新 2026-11-07）；[meng shao 的解读](https://x.com/shao__meng/status/2127209253597519903)（2026-11-30）；[1,000 Claude Agents Formalized Fermat's Last Theorem](https://www.youtube.com/watch?v=wrfbI5eyLAI)（Lance Martin，Anthropic，AI Engineer 官方频道 2026-11-26 上传；字幕已读）

---

### 6. 宝玉的 PR / Issue 处理流程：先问「值不值得解决」，再让 AI 自己出一版方案和 PR 对比，三选一，最后必须给出本地验证证据

- **要点**：
  - 宝玉（@dotey）今天早上分享的流程（约 50 收藏、30 多条回复），分五步：
    1. 先分析这个 PR 或 Issue 要解决什么问题；
    2. 这个问题值不值得解决？不值得就直接拒绝；
    3. 如果值得，**AI 自己来做会怎么做**；
    4. 拿 AI 的方案和 PR 的修改对比，三选一：
       - A. 直接合并：PR 质量和 AI 方案差不多或更好；
       - B. 先合并再补：PR 没大问题但细节不够好，**在一个 worktree 里合并 PR，再追加修改**，最后合进 main；
       - C. 不采用 PR、自己实现，但**把原作者加为 co-author**，尊重对方的劳动；
    5. 合并前必须本地验证，给出合并前后的对比截图或报告。
  - 关键在第 3 步：先让 AI**独立**出一版方案再看 PR，相当于有了一个对照组，不会被 PR 的思路带着走。这和 11-22 讲的「成对比较」是同一个思路。
- **对你的用处**：LobeHub 这类开源项目会收到大量外部 PR，这个流程可以直接做成一个 skill，或一段固定的 prompt。

```
目标：把「外部 PR / Issue 处理流程」做成这个仓库可以复用的 agent 流程，并用一个真实的 PR 或 Issue 试跑一次。全程用简体中文、大白话。不合并、不关闭、不评论任何 PR 或 Issue；所有对外动作只起草，等我决定。

参考（先读）：宝玉（@dotey）的流程帖 https://x.com/dotey/status/2127192584267395428

1. 读仓库的贡献指南（CONTRIBUTING、PR 模板、CODEOWNERS 等，以实际为准），以及测试和构建的实际命令（贴出出处）。
2. 让我指定一个 PR 或 Issue 编号；我没指定的话，用 gh 只读列出最近 10 个开放的 PR，让我选。
3. 按五步执行，每步输出一小节：
   ① 它要解决什么问题（引用 PR / Issue 原文）；
   ② 值不值得解决：给出理由，对照项目目标和已有 issue；不值得就停在这里，起草一段礼貌的拒绝说明；
   ③ 在**看 PR 的 diff 之前**，先写出你自己的方案（改哪些文件、思路、测试怎么写），保存到报告里；
   ④ 再读 PR 的 diff，逐条对比两种方案的优劣，给出 A（直接合并）/ B（在独立 git worktree 里先合并再补，列出要补的点）/ C（自己实现并加原作者为 co-author，给出 Co-authored-by 行的格式）三选一和理由；
   ⑤ 在本地独立 worktree 里检出 PR，跑测试、lint、构建；涉及界面时说明怎么截图对比。贴出合并前后的命令输出。
4. 起草给作者的回复（中英文都可以，按项目惯例），只起草，不发送。
5. 把这个流程写成一个 skill 草稿（例如 .claude/skills/triage-pr/SKILL.md，不超过 60 行），写清五步、三种结论的判断标准，以及「先写自己的方案再看 diff」这条硬规则。

验收标准：第 ③ 步的方案必须在读 diff 之前写好并保存（报告里注明时间顺序）；第 ⑤ 步有真实的命令输出；没有执行任何对外动作（合并、关闭、评论、推送）；worktree 用完后列出清理命令，由我决定是否执行；引用附上面的 markdown 原文链接和作者。
```

来源：[宝玉的 PR / Issue 处理流程](https://x.com/dotey/status/2127192584267395428)（宝玉 @dotey，2026-11-30）

---

## 新源候选

- **Gabriel Orlanski**（博客 [gabeorlanski.github.io](https://gabeorlanski.github.io/posts/)，X [@GOrlanski](https://x.com/GOrlanski)）。理由：
  - SlopCodeBench、LibraryDesignBench、LibraryUseBench 的作者，专门研究「agent 写的代码质量怎么随时间变差」；
  - 被列表成员 Dex Horthy 两次引用：今天的 LibraryBench 转发（约 20 收藏），以及 11-23 那场 AI Engineer 演讲里引用 SlopCodeBench（笔记 talks/2026-11-29-12-rules-software-factory.md）；
  - 博文附数据和代码样例，是本期第 3 条的来源。
- **Martin Casado**（[@martin_casado](https://x.com/martin_casado)，a16z）。理由：
  - 关于「长程 agent 的根本难题」的长帖约 690 赞、590 收藏，具体指出状态一致性、带外控制回路、上下文优先级三个难题（今日概念引用）；
  - 两天内被三位列表成员传播：Kent C. Dodds 引用、meng shao 写了中文长解读、Michele Catasta 转发；
  - 偏观点和架构判断，可以作为「agent 现在还做不到什么」的反向校准。
- **Hugo Bowne-Anderson**（[@hugobowne](https://x.com/hugobowne)）。理由：
  - 这两天被 Shreya Shankar 和 Hamel Husain 分别转发，两人也确认会参加他本周关于「数据科学技能在 AI 工程里的重要性」的直播；
  - 他做 evals 和数据科学方向的播客与直播，和 Hamel、Shreya 的 evals 主线高度重合。
  - 目前证据主要是活动预告，建议先观察一周，看有没有实质内容。

## 来源体检（2026-11-30，第一次）

完整表格见 store 的 `sources/health-2026-11-30.md`。口径说明：简报从 2026-10-27 开始，X 列表从 11-27 / 11-28 才接入扫描，所以「近 60 天」实际只覆盖约 34 天的简报，11-27 以后加入的来源暂不评估「零产出」。产出数指近 30 天（10-31 至 11-29）有几期简报引用了该来源的链接或账号。**以下全部是建议，没有执行任何增删。**

**建议移出（或降级为每周看一次）**：

- X 列表里 9 个账号，最近都在发帖，但所有简报里**零引用**，内容以产品发布、营销、闲聊为主：@OpenAI、@GoogleDeepMind、@cursor_ai、@OpenAIDevs、@thsottiaux（最近帖子是计费和额度通知）、@hwchase17、@ericzakariasson、@amorriscode、@yetone（中文产品帖较多）。建议移出或另建一个「官方号」列表，避免挤占主信息流。
- **hamel.dev 博客**：最近一篇是 10-20，已超过 30 天没更新。不过 Hamel 的 X 账号很活跃，近 30 天贡献了 12 期，建议保留 X、博客改为每周查一次。
- **agentskills.io**：首页上能找到的最新日期在 8 月（按页面日期判断，不一定精确），近 30 天只被引用 1 次。建议从「每天扫」降为「查规范时参考」。
- **justjake/eslint-seatbelt**：最后一次提交在 2026-05-07，超过 30 天。它是 11-21 讲过的条目，不是持续信息源，建议从关注名单归档。
- **Matt Pocock 的 X 账号**：watchlist 里写的是「suspended」，实际上账号正常，但他本人 11-25 发帖说要停用 X 到 2027-01-01。建议更新备注，期间继续跟 mattpocock/skills（11-29 仍有提交）和 aihero.dev。

**建议加入**：

- Gabriel Orlanski（博客 + X）、Martin Casado（X）：理由见上方「新源候选」。
- Chroma Research（https://research.trychroma.com/ ）：今日概念的原文出处，做上下文和检索的一手实验。目前只被引用一次，先观察。
- 本周发现的论文配套仓库 cogito233/subagent-study：只作为单篇来源记录，不算持续信息源。

**近期贡献最多的来源（近 30 天，引用期数）**：

- 博客 / 课程：simonwillison.net（18 期）、CS146S 课程官网及相关（17）、Anthropic Engineering（13）、hamel.dev（12）、claude.dev blog（10）、Claude Code 文档 / 更新日志（9）、AI Engineer 演讲（8）。
- X 列表成员：@poteto（14）、@mihail_eric（13）、@HamelHusain（12）、@thorstenball（11）、@dexhorthy（7，11-27 才加入）。
- 发现渠道：Hacker News（12 期）、cursor/plugins 里的 pstack（7 期）。

## 扫描记录

- **X「Agent 工程」列表**（拉了最新约 130 条，约 11-29 08:11 → 11-30 09:13，Asia/Kuala_Lumpur）：
  - 收了：meng shao 的 knowledge-wiki 解读（第 5 条）、Dex Horthy 转发的 LibraryBench（第 3 条）、AI Engineer 官方的 Frank Coyle 剪辑（第 4 条）、宝玉的 PR 流程（第 6 条）、meng shao 和 Kent C. Dodds 传播的 Martin Casado 长帖（今日概念、新源候选）。
  - 看过没收：
    - thdxr「我们团队写了大量 agent 代码，但没人碰过形式化证明，值得研究吗？」（约 1350 赞、420 收藏）和他的玩笑帖「用 TLA+ 验证了 App，修了 28 个永远不会触发的 bug」（约 1280 赞）：讨论热，但形式化验证 11-04 已经讲过概念。
    - Thariq「这种视频，但用来解释遗留代码库」（约 3800 赞）：只是一个想法。
    - Mario Zechner「我的工厂需要决策或审查时会给我发邮件」：截图帖，细节不足。
    - Shantanu Goel「总是让 agent 审查自己的工作，最好换一个模型」：和已讲内容重合。
    - Kent C. Dodds 用 Devin 把 170 万行代码库迁移到 Effect（30 个 sub agent，结果待公布）、Kody（跨 agent 外壳的配置工具，偏产品推广）。
    - Simon Willison 上 Lenny's Podcast（「Coding is solved—now what do we do?」）：播客，没有拿到文字稿，没写。
    - Google 账号封禁风波、Character AI 拍卖聊天记录、图像放大模型、Three.js 作品等：与主题无关。
- **GitHub**（带 token 调 API，按 stars 排序）：
  - 搜索范围：claude-code skills（11-23 之后新建）、agent skills（11-26 之后）、AGENTS.md（11-23 之后）、claude plugin（11-26 之后）、subagent（11-23 之后）、mcp / codex / coding agent（11-26 之后）、evals agent（11-20 之后）、agent harness（11-20 之后）、skills（11-25 之后），以及 2000 星以上、11-28 之后有提交的 claude-code 仓库。
  - 收了：itsthecsguy/ratchet（第 4 条）、cogito233/subagent-study（第 1 条）。
  - 看过没收：tornikeo/declaude（扫描「Claude 植入的规则、隐藏的拒绝」，跟着 11-28 的「Claude 搞破坏」风波出来，前提已被证明站不住，没收）；edsmashd/sandbagging-audit-skill（同类）；shifulegend/claude-ready（一键生成精简 CLAUDE.md，星数少）；CodeGeek04/agent-desktop-fleet（本机跑多个沙箱桌面，约 210 星，记入待评估）；Adjureee/mcp-bench（MCP 一致性和投毒测试，记入待评估）。新建高星仓库仍以 3D、图标、视频、PPT 类 skill 为主。
- **官方插件市场**：claude-plugins-official 仍是 317 个插件，和 11-29 快照相比没有增删（已存 plugins-snapshot-2026-11-30.txt），最新提交仍是 11-26 06:51（Asia/Kuala_Lumpur）的 Claude Security v0.13.1。openai/plugins 最新提交仍是 11-19。
- **X 关键词搜索**（中英文）：
  - 英文高互动帖以「1200 个官方 skill 合集」这类搬运和广告为主，相关仓库都已介绍过。
  - 中文帖里大量重复推广同一个「Copybook 提示词合集站」，措辞高度雷同，疑似批量推广，没收。其余是 skillshare、cc-switch-cli、Google Stitch Skills 等，已介绍过或偏设计。
- **HN**（近 3 天，40 分以上）：没有新的直接相关高分帖。「Does Task Framing Change How Claude Code Works?」（984 分）昨天已讲；「Evidence Claude silently degrades output」（72 分）属于同一风波；「Google Antigravity ACP 自定义 agent 消耗 4 倍额度」（593 分）属于产品问题。
- **会议演讲 / 视频**：
  - youtube-transcript-api / yt-dlp 在本机仍被 YouTube 拦截，继续用 WebFetch 打开视频页读字幕。读完 2 场：Frank Coyle（第 4 条）、Lance Martin（第 5 条）。笔记存 talks/2026-11-30-coyle-and-lance-martin.md。
  - AI Engineer 新上传的 Scott Tolinski《The True Cost of AI Coding》（Syntax）：讲「再来一个 prompt」的冲动和注意力分散，偏个人习惯，字幕没读，没写内容。
  - 往期待读的 Steve Yegge、Armin Ronacher、Justin McCarthy、Quinn Slack、Jason Liu、Zach Lloyd 仍未读，继续留作候选。
  - AI Native Dev 近两天没有新的演讲上传；InfoQ 只有短视频。
- **大厂工程博客**（体检时逐个查了 RSS）：Shopify《Building secure mobile apps in the agentic era》（11-18）此前漏收，补为第 2 条；Shopify《Cyber Chaos Monkey》（11-12）、Meta《How Meta Uses AI Agents to Scale ML Innovations Across Ads Ranking Models》（11-18）记入待评估。Uber 最新仍是 11-23 已讲过的那篇；Airbnb、Netflix 近两周的新文章和 agent 工程无关。
- **博客 / 版本**：Anthropic 工程博客最新仍是 11-25 的几篇；Claude Code 最新仍是 v2.1.332；hamel.dev 没有新文章；Simon Willison 新增 Lenny's Podcast 访谈和几个工具版本更新。

## 本期去重用源链接（机器可读）

- https://research.trychroma.com/context-rot
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://x.com/martin_casado/status/2127090303610020153
- https://x.com/shao__meng/status/2127185914489397308
- https://arxiv.org/abs/2611.33893
- https://github.com/cogito233/subagent-study
- https://shopify.engineering/secure-agentic-apps
- https://gabeorlanski.github.io/posts/slop-moves-up/
- https://arxiv.org/abs/2609.36730
- https://x.com/dexhorthy/status/2127130475567391070
- https://github.com/itsthecsguy/ratchet
- https://www.youtube.com/watch?v=438fSpJ-FjE
- https://x.com/aiDotEngineer/status/2127039881863979515
- https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki
- https://x.com/shao__meng/status/2127209253597519903
- https://www.youtube.com/watch?v=wrfbI5eyLAI
- https://x.com/dotey/status/2127192584267395428
- （看过未收）https://x.com/thdxr/status/2127093586923528395 、https://x.com/thdxr/status/2127118443015213377 、https://x.com/trq212/status/2127117052590891357 、https://x.com/badlogicgames/status/2127087474770063668 、https://x.com/shantanugoel/status/2126934309877821708 、https://x.com/kentcdodds/status/2127088011141873991 、https://github.com/tornikeo/declaude 、https://github.com/edsmashd/sandbagging-audit-skill 、https://news.ycombinator.com/item?id=50685907 、https://news.ycombinator.com/item?id=50686688
- （演讲候选，字幕未读）https://www.youtube.com/watch?v=6zJIyE-Wy_8
- （待评估）https://shopify.engineering/cyber-chaos-monkey 、https://engineering.fb.com/ （How Meta Uses AI Agents to Scale ML Innovations Across Ads Ranking Models）、https://github.com/CodeGeek04/agent-desktop-fleet 、https://github.com/Adjureee/mcp-bench
