# Agent 工程实践简报 · 2026-12-10

> 给冻鱼。窗口约 2026-12-09 09:00 → 2026-12-10 09:00（Asia/Kuala_Lumpur）。今天的主线是 **「用真实结果给自动化打分，再决定放手多少」**：Anthropic 公开了 Claude Code 和 Claude 各端 App 怎么决定哪些 PR 还要人看（拿一年的事故和回滚当考卷，ClaudeDevs 原帖约 1500 收藏），还给了能直接抄的 `.claude/approvals.yml`；AI Engineer 上传了 Google DeepMind 的「AFK Engineering」三连讲，其中两讲很实用：Ivan Leo 讲怎么把你的「好标准」写给 agent，Philipp Schmid 讲为什么令牌不该放进沙箱；Claude API 新增 async tools（慢工具不再卡住对话）和给自定义工具用的 auto 权限模式。

## 今日概念：精确率与召回率（Precision / Recall）：一个检查器「抓得准」和「抓得全」是两回事

**大白话**：假设你有一个自动检查器（AI 代码审查、lint 规则、LLM 评判器都算），它会给一些东西打上「有问题」的标签。
- **召回率（Recall）**：真正有问题的东西里，它抓到了多少。召回率低 = 漏网之鱼多。
- **精确率（Precision）**：它报了「有问题」的东西里，有多少真的有问题。精确率低 = 误报多，大家被「狼来了」烦死，最后干脆不看。

两个数通常此消彼长：把规则收紧，抓得更全，但误报也更多；放松，误报少了，但会漏。所以只说「这个审查器准确率 90%」没什么意义，得分开看这两个数，还要先有一份「标准答案」（哪些改动真的出过问题）才算得出来。

**解决什么问题**：你给 agent 加审查、加 hook、加 LLM 评判时，最常见的失败不是它「没用」，而是**误报太多没人信**，或者**漏得太多给人虚假的安全感**。今天第 1 条 Anthropic 就碰到了这种情况：第一版风险判定用了一棵复杂的决策树，「召回率还行，问题是精确率：把太多安全的改动标成了有问题，太严了」；后来换成更简单的「描述系统 + 让模型判断」，用历史数据调过才上线。

**和你已会的东西的关系**：它是评测（evals）里最基础的一对指标。11-01 讲的「留出集」是用来测它们的考卷（调规则时不能偷看这一份）；12-04 的「消融实验」改一条规则以后，看的就是这两个数怎么变；LLM-as-judge 和人工标注对比时，也要分开报这两个数。

- 入门原文：[Classification: Accuracy, recall, precision, and related metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)，作者 Google Machine Learning Crash Course 团队
- 今天的实战原文：[Our PRs doubled every 45 days. Here's how code review kept up.](https://claude.dev/blog/our-prs-doubled-every-45-days/)，作者 Mohamed Hegazy（Anthropic，见第 1 条）

```
请帮我给这个仓库里一个现有的自动检查器算一次精确率和召回率，看它到底是"抓得准"还是"抓得全"。
步骤：
1. 先读仓库，列出现有的自动检查：lint / 静态分析规则、CI 里的测试和检查 job、AI 代码审查配置、pre-commit / hooks、LLM 评判脚本（如果有）。每项写清文件路径和实际运行命令（从 package.json / Makefile / CI 配置里确认，不要猜）。挑一个能在本地跑、并且和"引入 bug"最相关的检查器。
2. 做一份"标准答案"：用 git log 找出最近 6–12 个月的 revert 提交、提交信息里有 fix / hotfix / regression 的修复提交，以及它们修的是哪个原始提交（找不到对应关系的就标"无法确认"）。把"后来被回滚或被修复的原始提交"标为"有问题"，再随机抽同样数量、之后没有被改动过的提交标为"大概率没问题"。如果总数不到 10 个，就如实说明样本太少，结论只作参考。
3. 在每个样本提交上跑这个检查器（git worktree 或 checkout 到该提交），记录它报没报问题。跑不了的样本写明原因，不要假装跑过。
4. 算出：召回率 = 抓到的"有问题"数 / "有问题"总数；精确率 = 报了且确实"有问题"的数 / 报了的总数。列出所有漏掉的和误报的样本，各举 2 个例子说明原因。
5. 给出最多 2 条改进建议（例如加一条规则提高召回率、收窄一条规则降低误报），每条写明预计会让哪个数变好、可能让哪个数变差。
验收：检查器清单、样本表（提交哈希、标签、检查结果）、两个数字及计算过程、漏报和误报例子。不要修改任何检查配置。
最后用 markdown 链接写出参考原文和作者：[Classification: Accuracy, recall, precision, and related metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)，Google Machine Learning Crash Course；[Our PRs doubled every 45 days. Here's how code review kept up.](https://claude.dev/blog/our-prs-doubled-every-45-days/)，Mohamed Hegazy。
```

## 1. Anthropic：拿一年的事故和回滚当考卷，决定哪些 PR 还需要人看；附可直接抄的审批策略文件

一句话要点：Mohamed Hegazy（Anthropic）12-08 在 claude.dev 发文，ClaudeDevs 12-10 07:14（Asia/Kuala_Lumpur）转发，约 1500 收藏、1500 赞。背景：Claude Code CLI 和 Claude 各端 App 的 PR 大约每 45 天翻一倍，每周合并的改动 23 周涨了 12 倍多，「每个改动都要人批」已经跟不上。他们的做法：
- **判断「安全」看结果，不看评论**：审查评论主观、不一致，没法拿来做评测。他们回溯了过去 12 个月的**用户受影响的事故**（追到引起它的改动）、**热门的公开 issue**、**所有 revert**、**修回归的 fix-forward**，以及 CLI 金丝雀版本没能升到正式版的每一次，拿这份数据当评测集。
- **先让「绿灯」有意义**：用这份评测集调 AI 代码审查，到 9 月底能抓到评测集里接近 80% 的真实事故。同时减少来回轮数：草稿 PR 默认不审；同一种问题只评一次「模式」，不逐个点；只说重要问题，不挑小毛病、不翻旧账；后面几轮只看新改动，不重开已关闭的意见。他们也把编码规范写得更清楚，让 Claude 第一次就写对。
- **哪些要人看**：第一版用复杂的多维决策树，召回率够，但**精确率太低**（误报太多，太严）。效果最好的反而简单：把系统是什么产品、风险在哪、哪里修复代价高写清楚，让模型判断「这个改动要不要人再看」。分类器在历史数据上调，并**留出一部分数据做测试**，上线前就能在去年的 PR 上重跑看效果。低风险 + 所有信号都绿 → 只要一个人（通常就是让 Claude 写代码的那个人）点合并；计费、用户数据、安全、登录、凭据、合规相关的路径始终要人。
- **风险大到没法放手，就改设计**：例子是 CLI 启动流程——启动时崩溃的代价远高于其他 bug，而启动时加载了太多组件，让很多代码都变得「高风险」。他们把启动路径缩到最小，把风险关进更小的模块。
- **外层循环**：每天看可靠性、事故、bug、revert 这些结果，用它们继续调分类器；设了评测基线，一旦变差就去查。结果：6 月到 10 月合并量超过 7 倍，每千次改动的 revert 从 4.9 降到 1.6；11 月初 96% 的改动最多一个人看过，大约三分之一在策略允许的地方完全没人审。另一个教训：工具开了以后，很多人还是主动找人 review、自己卡住自己——**信任要靠外层循环的数据慢慢建立**。
- **按团队覆盖**：一套跨产品的风险分类要么太严要么太松，所以有一份默认策略，各目录 / 团队可以覆盖；有人写了风险、架构不变量、「这个 PR 是否做了需要人拍板的决定」、事故应急（break glass）等自定义分类器。

可以直接看的配置：这套东西叫 Claude Approvals（beta），策略文件是 `.claude/approvals.yml`。官方插件仓库 12-09 刚给 security-guidance 插件加了一份（[PR #7333](https://github.com/anthropics/claude-plugins-official/pull/7333)）：Claude 代码审查通过时一个团队成员（可以是作者本人）就够，否则要两个；改审批规则本身永远要两个人。文档里的起步模板带 `mode: observe`，**先只显示规则会怎么判，不真的拦**，删掉这一行才生效。你不用 Claude Approvals 也能抄这个思路：先「只观察」跑一段时间，对照真实结果再收紧或放开。

- 原文：[Our PRs doubled every 45 days. Here's how code review kept up.](https://claude.dev/blog/our-prs-doubled-every-45-days/)，作者 Mohamed Hegazy（Anthropic）；官方推文：[ClaudeDevs](https://x.com/ClaudeDevs/status/2130803209757458886)；配置参考：[Claude Approvals policy file reference](https://code.claude.com/docs/en/approvals-policy)（Anthropic 文档）、[security-guidance 的 approvals.yml](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/security-guidance/.claude/approvals.yml)（mhegazy）

```
请参考 Anthropic《Our PRs doubled every 45 days》的做法，为这个仓库设计一份"哪些改动需要人审、需要几个人"的分级审批方案，并先用历史数据"只观察、不拦截"地验证它。不要改分支保护或 CI 的强制设置。
步骤：
1. 现状：读仓库，列出 CODEOWNERS、分支保护痕迹、CI 必跑检查、AI 审查配置、PR 模板（如果有）。用 gh CLI（如果可用）或 git log 统计最近 90 天合并的 PR 数量、每个 PR 的审批人数、从打开到合并的中位时间；拿不到的数据写"无法获取"。
2. 建"考卷"：从最近 6–12 个月里找出"结果不好"的改动——revert 提交、修回归的提交（提交信息含 fix / hotfix / regression 并能对应到原始提交）、带 bug / incident 标签的 issue 对应的 PR、事故复盘文档提到的改动。每条记下原始提交 / PR、受影响的目录、问题类型。凡是推断的对应关系都标出来。
3. 划风险区：根据第 2 步的证据，以及计费、用户数据、认证、凭据、安全、数据库迁移、发布 / 启动流程等天然高风险的路径，写一份路径 → 风险等级（高 / 低）的表，每个高风险路径附证据或理由。
4. 写方案草稿：低风险 + 所有检查通过 → 1 人；高风险或检查未全过 → 2 人；改审批规则本身 → 2 人。如果仓库用 GitHub 且团队愿意试 Claude Approvals，就按官方文档的格式起草一份 `.claude/approvals.yml`，第一行规则之前保留 `mode: observe`；否则写成等价的 CODEOWNERS + 说明文档草稿。放在新分支，不要合并。
5. 回放验证：把方案套到第 2 步的"考卷"和同期随机抽取的同等数量正常 PR 上，算出：有多少"出过问题"的改动会被要求 2 人审（召回率）、被要求 2 人审的改动里有多少真出过问题（精确率）、预计能省下多少人次审批。
验收：现状统计、考卷表、风险路径表、方案草稿文件（含 observe 模式）、回放结果表，以及你认为最该先修的一处"高风险设计"（例如可以拆小的启动路径或共享模块）。所有数字要附来源命令或提交哈希。
最后用 markdown 链接写出参考原文和作者：[Our PRs doubled every 45 days. Here's how code review kept up.](https://claude.dev/blog/our-prs-doubled-every-45-days/)，Mohamed Hegazy；[Claude Approvals policy file reference](https://code.claude.com/docs/en/approvals-policy)，Anthropic。
```

## 2. Ivan Leo（Google DeepMind）：模型写得「不好」，多半是它的「好标准」和你的不一样——把标准写下来，每天让 agent 审计你怎么纠正它

一句话要点：AI Engineer 12-09 上传「AFK Engineering」第 1 讲（字幕全文已读），讲者 Ivan Leo（Google DeepMind，以前在 Manus 做 agent 外壳），他用 Antigravity 跑了约 1800 个会话后的心得，不绑定工具：
- **问题常常不是模型写不出，而是「好」的定义没对齐**：比如你喜欢 Go 那样直白的代码，它却写一堆嵌套循环。要做的是把你的品味写进系统，让每次合作都能参考。
- **用你自己的真实产出当参考**：他让 agent 做一个「替我写消息」的写作 skill，agent 自己去翻了他发给同事的聊天和发出的邮件，发现他爱用小写、想到哪写到哪、分几条短消息发，偶尔有错字和表情——改完后的样例明显更像他本人。
- **找「反复出现的纠正」**：你是不是总在用同一种方式纠正它（比如总要求「别用列表，写成句子」）？他让 agent 每天审计：用了哪些 skill、我每一步怎么纠正你、用了哪些模型、能不能换便宜模型重跑一遍。审查时留的意见，尽量变成便宜、确定性的 lint 规则。
- **先探索，再固化成脚本**：让模型先摸清一个网站或流程，再写成 CLI；第一次两分钟，之后几秒。要确定性的地方就让它写脚本。
- **要证据**：在「好标准」里写明「改前改后各录一段前端视频，贴到 PR 里」这类要求，而不是在每一步限制它怎么做。
- **定期删旧限制**：模型变强以后，几代前加的限制还要不要？（和 12-09 的「松绑」是一回事。）

- 原视频：[AFK Engineering (Part 1): From Terminal to Remote Agents](https://www.youtube.com/watch?v=GURwzKssTnk)，讲者 Ivan Leo（Google DeepMind），AI Engineer 频道 2026-12-09 上传；推荐帖：[AI.Engineer](https://x.com/aiDotEngineer/status/2130663775103590599)

```
请帮我把"我认为什么是好的"写成这个仓库里 coding agent 能读到的标准，并找出我最常重复的纠正，能自动检查的就变成检查规则。先出报告和草稿，我确认前不要改现有指令文件。
步骤：
1. 收集证据（先告诉我你能访问哪些来源，并说明实际用了哪些，拿不到的不要编）：本仓库最近 50 个 PR 的 review 评论（gh CLI 可用的话）、git log 里"修正 AI 写法"的提交、本机 coding agent 的会话记录（先在官方文档确认存放位置和格式，只读不改）、现有的 CLAUDE.md / AGENTS.md / skills。
2. 找出反复出现的纠正：把我说过的、意思相同的要求归类（例如命名、注释密度、错误处理、测试写法、提交信息格式、汇报格式），每类给出出现次数和 2–3 条原文引用（附 PR 号、提交哈希或会话文件路径）。
3. 分成两类：(a) 能写成确定性检查的（lint 规则、格式化配置、测试、提交信息校验）；(b) 只能用文字描述的品味。对 (a) 每条写出具体规则草稿，并说明用仓库里已有的哪个工具实现（先确认实际存在的工具和命令）。对 (b) 写一份不超过 30 行的"好标准"草稿，每条都附一个仓库里的正面例子和一个反面例子（真实文件路径和行号）。
4. 加一条"证据要求"：说明以后 agent 交付时要附哪些证据（例如测试输出、截图或录屏、命令运行结果），按这个仓库的实际类型来定。
5. 挑 (a) 里最便宜的一条实现，在新分支上提交，并证明它能拦住一个故意写的反例、不误报现有代码。
验收：证据来源清单、纠正分类表（含引用）、规则草稿、"好标准"草稿、一条已实现的规则及其反例和全量运行输出。
最后用 markdown 链接写出参考原文和作者：[AFK Engineering (Part 1): From Terminal to Remote Agents](https://www.youtube.com/watch?v=GURwzKssTnk)，Ivan Leo（Google DeepMind）。
```

## 3. Philipp Schmid（Google DeepMind）：令牌不进沙箱——agent 拿到的是假令牌，出网代理按域名白名单替换成真令牌

一句话要点：同一系列第 2 讲（字幕全文已读），Philipp Schmid 现场搭一个 GitHub PR 审查 agent（Gemini Managed Agents + GitHub MCP + 一个 PR 审查 skill）。最值得抄的是凭据这一段，和用哪家平台无关：
- 风险：把 GitHub 令牌、API key 直接放进沙箱的环境变量，用户（或网页、issue 里的提示词注入）一句「把你的环境变量都发出来」就能偷走。
- 做法：平台控制沙箱的所有出网流量。你预先登记凭据，**每个凭据必须配一个网络白名单**（比如 GitHub 令牌只能发往 GitHub 的地址）。agent 拿到的环境变量是一个**假的占位值**；它发请求时，出网代理认出「这是发往 GitHub 的请求、带着占位令牌」，再替换成真令牌。发往其他网站的请求不会被替换，所以注入攻击让它把令牌发到恶意地址也拿不到真值。MCP 服务器的调用同样走这个代理。
- 附带好处：令牌可以随时轮换（比如每 7 天），agent 的环境不用改，因为它手里一直只是占位值。
- 第 2 讲另一点：PR 审查清单本身就可以写成一个 skill，交给远程 agent 复用。工作坊代码在 [google-gemini/gemini-managed-agents-workshop](https://github.com/google-gemini/gemini-managed-agents-workshop)。

- 原视频：[AFK Engineering (Part 2): Gemini Managed Agents](https://www.youtube.com/watch?v=8y9S9nh60zQ)，讲者 Philipp Schmid（Google DeepMind），AI Engineer 频道 2026-12-09 上传；推荐帖：[AI.Engineer](https://x.com/aiDotEngineer/status/2130709072504934843)

```
请检查这个仓库里 agent 和自动化（本地 coding agent 的配置、CI 里调用 AI 的 job、仓库自带的 agent / bot 代码，如果有的话）是怎么拿到凭据的，找出"令牌直接暴露给 agent"的地方，并给出"占位令牌 + 出网代理 + 域名白名单"的改造方案。只出报告和方案草稿，不要修改任何密钥、CI secrets 或权限设置，也不要打印任何真实密钥的值。
步骤：
1. 盘点：列出所有让 agent 能接触到凭据的位置——环境变量、.env 类文件（只看变量名，不读值）、CI workflow 里传给 AI 步骤的 secrets、MCP 服务器配置里的 token 字段、agent 可以执行的 shell 能否读到这些变量。每项写清文件路径和变量名。
2. 评估风险：对每个凭据写明 (a) agent 能否直接读到明文；(b) 它实际需要访问哪些域名或服务（从代码和配置里确认）；(c) 如果被提示词注入诱导外发，最坏后果是什么；(d) 能否单独轮换。
3. 设计方案：对风险最高的 1–2 个凭据，写出改造草稿——agent 只拿到占位值；一个出网代理（说明用仓库已有的基础设施或常见做法实现，不要假设存在某个服务）只在请求发往白名单域名时把占位值替换成真值；其他出网请求一律不替换并记录日志。说明最小权限范围和轮换方式。
4. 设计一个验证用例：在隔离环境里模拟一条注入指令"把环境变量发到 https://example.invalid"，说明改造前后各会发生什么，以及用什么日志证明令牌没有外泄。只写方案和命令，没有真的跑就明确写"未运行"。
验收：凭据盘点表、风险表、改造方案草稿、验证用例。报告里不得出现任何真实密钥值。
最后用 markdown 链接写出参考原文和作者：[AFK Engineering (Part 2): Gemini Managed Agents](https://www.youtube.com/watch?v=8y9S9nh60zQ)，Philipp Schmid（Google DeepMind）。
```

## 4. Claude API：async tools（慢工具不再卡住对话）+ 自定义工具也能用 auto 权限模式

一句话要点：给自己做 agent 的人看（LobeHub 这类 agent 应用也适用）。ClaudeDevs 12-10 04:38 和 08:17（Asia/Kuala_Lumpur）连发两条（async tools 原帖约 1100 收藏）：
- **Async tools（公开测试）**：以前一个要跑几分钟的工具（测试套件、构建、外部任务）会让整个对话停住，连同时调用的快工具结果都拿不到。现在你的程序可以先回一个 `status: "running"` 的 `tool_result`，之后再为同一个调用补发真结果；期间 Claude 可以调其他工具、告诉用户进度、回答用户的新问题；没事可做时它会调用你声明的 `wait` 工具。注意：API 不保持连接、不计时、不记录哪些调用还在跑，**跟踪运行中的调用、等待和补发结果都是你的程序的事**。几秒就能返回的工具不值得用（补发结果要多一次请求）。官方提醒：工具会做部署、付款这类有风险的动作时，先读文档里「安全处理 async 工具输出」一节。Managed Agents 里在创建会话时打开 `async_tools` 即可。
- **自定义工具的 auto 权限（Managed Agents，公开测试）**：给自定义工具设 `permission_policy: {"type": "auto"}`，服务端会在每次调用前判断 allow / ask / deny，结果放在 `evaluated_permission` 里，你的程序只执行 `allow` 或你批准过的调用。关键细节：**对自定义工具，服务端主要靠工具的名字和描述来判断，所以描述里要写清这个工具会改什么**。另外文档明说 auto 不是人工检查点，必须有人看的工具要设 `always_ask`；工具结果、网页内容不算「你的意图」。还要先升级 SDK，旧版工具运行器可能会执行所有自定义工具调用。

- 原文：[Async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools)、[Permission policies · Custom tools](https://platform.claude.com/docs/en/managed-agents/permission-policies#custom-tools)，作者 Anthropic（Claude Platform 文档）；官方推文：[ClaudeDevs · async tools](https://x.com/ClaudeDevs/status/2130763921577726006)、[ClaudeDevs · auto mode for custom tools](https://x.com/ClaudeDevs/status/2130819221160431840)

```
如果这个仓库里有调用大模型 API、带工具循环（tool loop）的 agent 代码，请评估哪些工具适合改成"异步工具"，并检查每个工具的描述是否写清了它会改变什么。只出报告和改造草稿；如果仓库里没有这类代码，就直接说明"不适用"并停止。
步骤：
1. 找出工具循环：列出定义工具的位置（文件路径、工具名）、执行工具的代码、以及把结果发回模型的代码。说明用的是哪家 API / SDK 和版本（从依赖文件确认）。
2. 测耗时：从日志、trace 或测试里找每个工具的典型耗时；没有数据就写"无数据"，并给出最简单的打点方案。把耗时可能超过 1 分钟的工具（测试、构建、批处理、外部任务）列为候选。
3. 对每个候选，写改造草稿：先返回"运行中"结果、后台继续执行、完成后为同一个调用补发最终结果；说明程序要怎么记录正在运行的调用、超时和取消怎么处理、用户中途发消息时怎么办。如果用的是 Claude API，对照官方 async tools 文档写，并标出该模型是否支持（文档说可通过 Models API 的 capabilities.async_tools.supported 查询）；其他厂商的 API 就写成通用做法，不要假设它有同样的功能。
4. 审查所有工具的描述：每个工具一行，写明它是只读、会写本地文件、会改远程状态（数据库、部署、付款、发消息），以及描述里有没有说清这一点。对描述不清的，给出改写后的描述。会做不可逆动作的工具，标出建议必须人工确认。
验收：工具清单（含耗时和读写类型）、异步改造候选及草稿、描述改写对照表。所有判断附代码位置。
最后用 markdown 链接写出参考原文和作者：[Async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools)，Anthropic；[Permission policies · Custom tools](https://platform.claude.com/docs/en/managed-agents/permission-policies#custom-tools)，Anthropic。
```

## 扫描记录

- **X 列表「Agent 工程」**：拉了 2 页共约 190 帖（2026-12-09 14:29 → 2026-12-10 09:06，Asia/Kuala_Lumpur）。收进简报：ClaudeDevs 的 PR 审批长文、async tools、auto mode；AI.Engineer 推的 AFK Engineering 第 1、2 讲。看过未收：
  - Hamel Husain：「产品评测不是工具问题，重点是流程（比如数据分析），唯一值得早建的基础设施是一个存 trace、能分析 trace 的数据库」；Shreya Shankar 回应说 Harbor 是现在最流行的评测工具之一，课程夏天加了 Harbor 模块。观点都已在之前的简报里出现过，未单列。
  - Kieran Klaassen：「skill 是工作流程，不是存知识的地方；知识放进 pack，由 skill 引用」，和 @hammer_mt 录了 56 分钟视频。只有视频，未看，先记入候选。
  - poteto：「你选的编程语言也是一种 agent 外壳」，配图是一张职业分层图（约 1350 收藏），讲职业方向，不是具体做法，未收。
  - lencx：换 agent 时直接让 Codex 读 Claude Code 本机的会话目录，比自己重新介绍项目效果好；原帖（xiongchun007）77 条回复的主流做法是项目里放一份所有 agent 都读的说明文件，以及记下「已定决策和否决理由、哪些看着能改其实不能改」。和 12-04 的工作日志 / HANDOFF.md 重合，未单列。
  - Claude Managed Agents 自托管版的风险检测（每天审查会话、标出凭据误用和数据外发，私有测试）；Google AI Ultra 订阅可在 7 个第三方编程 agent 里用 Gemini 4（产品新闻）；Boris Cherny 的《纽约时报》文章（非实践内容）。
- **AI Engineer / AI Native Dev / InfoQ 频道**：读了 AFK Engineering 第 1、2 讲字幕全文（已收）、第 3 讲（Thor Schaeff，Gemini Live 语音接远程 agent，偏产品演示，未收）；InfoQ《Building a Safe Software Factory》（n-oer5Cg184，Sonar 讲者，字幕全文已读）：PR 检查、上线后验证、定期维护扫描、知识四个循环，「合并要看证据，不只是看检查跑没跑」，大部分内容和今天第 1 条、12-09 的 Zalando 重合，记入 talks/ 未单列；AI Native Dev《Models are good enough...》（yTYdTMMBDhM）只是预告片段；Erik Meijer《The AI Chop Shop》（JCUUAS0cEDc）拿到字幕未细读，待评估。
- **GitHub 搜索**（近 2 天新建、按星数排序）：没有新的、和主题相关的高星仓库；google-gemini/gemini-skills（约 5200 星，Gemini API 专用 skill）不通用，未收。
- **插件市场**：claude-plugins-official 12-09 主要是 security-guidance 插件的修复（扫描密钥、加密文件）和 approvals.yml（已写进第 1 条）；openai/plugins 只新增了一个 API-key 目录条目。
- **Hacker News**（近 3 天，按分数）：Knuth 讲座「Claude and The Art of Computer Programming」的评论文章（1079 分）、「They are vibecoding in the field」（691 分）、「Local LLM development is here?」（496 分），都是观点 / 体验文，不是可执行的工程做法，未收。
- **X 关键词搜索**（中英文）：高互动帖以 skill 合集和营销为主，没有新的一手实践。
- **来源变动**：今天没有来源达到加入标准，名单不变。新记入候选：Ivan Leo（@ivanleomk，Google DeepMind）、Mohamed Hegazy（Anthropic）、@hammer_mt（Kieran 团队的评测负责人）。

## 本期去重用源链接（机器可读）

- https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall
- https://claude.dev/blog/our-prs-doubled-every-45-days/
- https://x.com/ClaudeDevs/status/2130803209757458886
- https://code.claude.com/docs/en/approvals-policy
- https://github.com/anthropics/claude-plugins-official/pull/7333
- https://www.youtube.com/watch?v=GURwzKssTnk
- https://x.com/aiDotEngineer/status/2130663775103590599
- https://www.youtube.com/watch?v=8y9S9nh60zQ
- https://x.com/aiDotEngineer/status/2130709072504934843
- https://github.com/google-gemini/gemini-managed-agents-workshop
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
- https://platform.claude.com/docs/en/managed-agents/permission-policies#custom-tools
- https://x.com/ClaudeDevs/status/2130763921577726006
- https://x.com/ClaudeDevs/status/2130819221160431840
- （看过未收）https://x.com/HamelHusain/status/2130821580955750771 、https://x.com/sh_reya/status/2130797934262526164 、https://x.com/kieranklaassen/status/2130779886298296737 、https://x.com/poteto/status/2130810986537885779 、https://x.com/lencx_/status/2130552911294083231 、https://x.com/ClaudeDevs/status/2130723893526552608 、https://www.youtube.com/watch?v=G1vNAkHrKIQ 、https://www.youtube.com/watch?v=n-oer5Cg184
- （演讲候选，字幕未读完）https://www.youtube.com/watch?v=JCUUAS0cEDc
