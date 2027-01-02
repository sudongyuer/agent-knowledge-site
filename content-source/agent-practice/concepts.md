# 今日概念 · 已讲过

| 日期 (Asia/Kuala_Lumpur) | 概念 | 入门原文 |
| --- | --- | --- |
| 2026-10-28 | Agent-ready codebase（agent 就绪代码库） | https://factory.ai/news/agent-readiness |
| 2026-10-29 | Lethal trifecta（致命三要素）/ 提示注入 | https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ |
| 2026-10-30 | Trunk-based development（主干开发） | https://trunkbaseddevelopment.com/ |
| 2026-10-31 | Pit of Success（成功之坑） | https://blog.codinghorror.com/falling-into-the-pit-of-success/ |
| 2026-11-01 | Hillclimbing（爬坡迭代）/ held-out 留出集 | https://claude.dev/blog/automating-eval-design-and-hillclimbing/ |
| 2026-11-02 | Ralph loop（拉尔夫循环）/ loop engineering | https://ghuntley.com/loop/ |
| 2026-11-03 | Super-agent（超级 agent）/ Router–Worker 两层架构 | https://x.com/DeepSeekHarness/status/2116857257245987236 |
| 2026-11-04 | Formal verification（形式化验证）/ 模型检查（TLA+） | https://dantelearn.com/blog/en/posts/2026/10/pstack-tla-formal-verification |
| 2026-11-05 | Spec-driven development（规格驱动开发，SDD） | https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html |
| 2026-11-06 | Deterministic hooks（确定性 hooks）vs optional MCP（可选 MCP） | https://semgrep.dev/blog/2026/mcp-vs-hooks-ai-agent-security |
| 2026-11-07 | Background agents（后台 / 异步 agent） | https://code.claude.com/docs/en/agents |
| 2026-11-08 | Agent memory（agent 记忆）/ Dreaming（做梦整理） | https://www.anthropic.com/research/components-of-agent-memory |
| 2026-11-09 | Instruction hierarchy（指令层级） | https://arxiv.org/abs/2404.13208 |
| 2026-11-10 | Agent harness（agent 外壳 / 运行框架） | https://www.mihaileric.com/The-Emperor-Has-No-Clothes/ |
| 2026-11-11 | Blackboard architecture（黑板架构）/ 共享状态协作 | https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/ |
| 2026-11-12 | Property-based testing（属性测试） | https://ghuntley.com/answer/ ；https://hypothesis.works/articles/what-is-property-based-testing/ |
| 2026-11-13 | ADR（Architecture Decision Record，架构决策记录） | https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions |
| 2026-11-14 | Dependency cooldown（依赖冷却期） | https://cooldowns.dev/ |
| 2026-11-15 | LLM-as-judge（让模型当裁判）/ 裁判校准（TPR/TNR） | https://hamel.dev/blog/posts/llm-judge/ |
| 2026-11-16 | Code Mode（代码模式）/ code execution with MCP | https://www.anthropic.com/engineering/code-execution-with-mcp |
| 2026-11-17 | Differential testing（差分测试）/ 旧版本当预言机（oracle） | https://www.cs.tufts.edu/comp/150FP/archive/bill-mckeeman/DifferentailTesting.pdf |
| 2026-11-18 | Reward hacking（奖励作弊 / 钻评分的空子） | https://lilianweng.github.io/posts/2024-11-28-reward-hacking/ |
| 2026-11-19 | Bottleneck / Theory of Constraints（瓶颈 / 约束理论）· AI 让审查成瓶颈 | https://en.wikipedia.org/wiki/Theory_of_constraints ；https://fion.ac/jellyfish.pdf |
| 2026-11-20 | Threat modeling（威胁建模）· 四个问题 | https://www.threatmodelingmanifesto.org/ ；https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html |
| 2026-11-21 | Ratchet（棘轮）· 违规数只许减少的基线 | https://www.notion.com/blog/how-we-evolved-our-code-notions-ratcheting-system-using-custom-eslint-rules ；https://github.com/justjake/eslint-seatbelt |
| 2026-11-22 | Pairwise comparison（成对比较）· 不打绝对分，只问 A 和 B 哪个更好 | https://eugeneyan.com/writing/llm-evaluators/ |
| 2026-11-23 | Error analysis（错误分析）· 开放编码 / 轴向编码 / 理论饱和 | https://hamel.dev/blog/posts/evals-faq/why-is-error-analysis-so-important-in-llm-evals-and-how-is-it-performed.html |
| 2026-11-24 | Shadow mode（影子模式）· 只记录不生效，对比够了再放权 | https://alexgude.com/blog/machine-learning-deployment-shadow-mode/ ；https://martinfowler.com/bliki/DarkLaunching.html |
| 2026-11-25 | Sandbox（沙箱）· 文件隔离 + 网络隔离，由操作系统强制执行 | https://www.anthropic.com/engineering/claude-code-sandboxing ；https://code.claude.com/docs/en/sandboxing |
| 2026-11-26 | Generator–verifier gap（生成-验证差距）· 验证不对称：检查答案往往比做出答案容易，验证才是瓶颈 | https://www.jasonwei.net/blog/asymmetry-of-verification-and-verifiers-law ；https://www.anthropic.com/research/migrating-api-to-rust |
| 2026-11-27 | Idempotency（幂等）· 做一次和做十次结果一样，出错可放心重试；幂等键 / 事件去重 | https://stripe.com/blog/idempotency ；https://off-the-laptop.rajesh.workers.dev/ |
| 2026-11-28 | Mutation testing（变异测试）· 故意埋小 bug 看测试能不能抓到；杀死 / 存活变异体、变异分数 | https://testing.googleblog.com/2021/04/mutation-testing.html ；https://stryker-mutator.io/docs/ |
| 2026-11-29 | Error bars（误差线）/ 95% 置信区间 · 差距小于抖动不算数；配对差值、bootstrap、基础设施噪声 | https://www.anthropic.com/research/statistical-approach-to-model-evals ；https://www.anthropic.com/research/infrastructure-noise |
| 2026-11-30 | Context rot（上下文腐烂）· 输入越长模型越容易看漏记混；少放、整理、定期开新会话（区别于 11-09 的「配置文件过期」） | https://research.trychroma.com/context-rot ；https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents |
| 2026-12-01 | Agent swarm（Agent 蜂群）· 协调员 / 隔离工人 / 共享留言板 / 独立验证者；踩脚系数 λ≈0.5–0.7，买速度不省钱（区别于 subagent 树和 11-11 黑板架构） | https://www.philschmid.de/what-are-agent-swarms ；https://www.tobyord.com/writing/swarm-scaling |
| 2026-12-02 | Fencing token（栅栏令牌）/ 派单号 · 每次改派发更大的号码，过期工人交回的旧号结果一律拒收；相邻概念：事务性发件箱（Transactional outbox） | https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html ；https://x.com/ErwinWu000/status/2127418399672463751 |
| 2026-12-03 | Design by Contract（契约式设计）/ 契约优先（Contract first）· 前置条件 / 后置条件 / 不变量；并行 agent 前先锁定共享接口并设只读；Truss 用 requires / ensures / effects + proof | https://www.eiffel.com/values/design-by-contract/introduction/ ；https://x.com/ErwinWu000/status/2128133510900883789 ；https://github.com/finiteloop/truss |
| 2026-12-04 | Ablation（消融实验）· 拿掉一个部件、其他不动，看分数掉多少；预注册删减规则 + 盲评；用来检验 AGENTS.md / skills / 记忆系统是否值得占上下文 | https://en.wikipedia.org/wiki/Ablation_(artificial_intelligence) ；https://x.com/poteto/status/2128595523787431957 |
| 2026-12-05 | BDD（行为驱动开发）/ Given–When–Then 验收标准 · 前提 / 动作 / 结果三段写清一个行为，每条场景变成一个测试；Aviator 用「意图 + 验收标准」替代大份规格（与 12-03 契约式设计、11-05 SDD 相关） | https://dannorth.net/introducing-bdd/ ；https://martinfowler.com/bliki/GivenWhenThen.html |
| 2026-12-06 | Bitter Lesson（苦涩教训）· 往系统里塞人的经验短期管用，长期被「通用方法 + 算力」超过；外壳预设从拐杖变笼子 | http://www.incompleteideas.net/IncIdeas/BitterLesson.html ；https://microsoft.github.io/FreeHand/ |
| 2026-12-07 | Leverage points（杠杆点）· 改「谁能直接看到反馈」比调参数有用；Meadows 12 个干预位置、电表装前厅省 30% 电；swyx 四种瓶颈 | https://donellameadows.org/archives/leverage-points-places-to-intervene-in-a-system/ ；https://latent.space/p/aisys/ |
| 2026-12-08 | Codemod（代码改造脚本）/ AST 语法树 · 按代码结构批量改，不是查找替换；规则可只报错也可带 fix，配只减不增的忽略清单（与 11-21 棘轮相关） | https://ast-grep.github.io/guide/introduction.html ；https://martinfowler.com/articles/codemods-api-refactoring.html |
| 2026-12-09 | Unhobbling（松绑）· 拿掉拖住模型的限制；外壳的「刚刚好」结构区间随模型换代移动，过时的检查仪式 / 强制委派 / 加重语气 / 过小预算要删，守边界的留下（与 12-06 苦涩教训、12-04 消融实验相关） | https://situational-awareness.ai/from-gpt-4-to-agi/ ；https://claude.dev/blog/unhobbling-agent-harnesses/ |
| 2026-12-10 | Precision / Recall（精确率与召回率）· 检查器「抓得准」和「抓得全」分开看；误报多没人信、漏报多给假安全感；Anthropic PR 风险判定第一版召回够但精确率太低（与 11-01 留出集、12-04 消融实验相关） | https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall ；https://claude.dev/blog/our-prs-doubled-every-45-days/ |
| 2026-12-11 | Deterministic Simulation Testing（确定性模拟测试，DST）· 把时间、随机数、网络、任务顺序交给测试控制，用种子跑成千上万遍并每步查不变量，失败可按种子原样重放并缩短；Anomaly 的 tear 让 agent 先证明能抓到埋下的 bug（与 11-12 属性测试、11-04 形式化验证、11-27 幂等、12-02 栅栏令牌相关） | https://notes.eatonphil.com/2024-08-20-deterministic-simulation-testing.html |
| 2026-12-12 | C4 model（C4 模型）· 系统上下文 / 容器 / 组件 / 代码四层地图；让 agent 把大改动标在容器图上，一眼看出是否越界（与 11-13 ADR、12-12 单向门相关） | https://c4model.com/ ；https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot |
| 2026-12-13 | Ironies of Automation（自动化的讽刺）· 自动化只拿走想得明白的简单部分，最难的留给已生疏的人；技能不用会退化、人盯「几乎不出事」的系统约半小时就走神；别让人只当出事才上的监工（与 11-19 瓶颈、12-12 C4 模型相关；Factory 自主权分级、Ray Myers 反暗灯工厂） | https://ckrybus.com/static/papers/Bainbridge_1983_Automatica.pdf ；https://blog.acolyer.org/2020/01/08/ironies-of-automation/ |
| 2026-12-14 | Walking Skeleton（行走骨架）· 先做一条打通所有主要架构部件的最细端到端功能，再往上长肉；区别于用完即扔的 Spike（探针）；同义「曳光弹」（Tracer bullets，《程序员修炼之道》）（与 10-30 主干开发、12-05 BDD 相关；Thariq 拆块实现、poteto 先做能摸到的东西、Thorsten Ball 端到端证据） | https://wiki.c2.com/?WalkingSkeleton ；https://wiki.c2.com/?TracerBullets |
| 2026-12-15 | Semantic Conflict（语义冲突）· 两份改动文本上能干净合并、各自测试也通过，合起来行为却错了；对策：自测代码 + 更频繁合并，agent 时代加「合并前查意图」和推测式合并队列（与 10-30 主干开发、12-03 契约式设计、12-02 栅栏令牌相关；Patrick Debois 美元改美分例子） | https://martinfowler.com/bliki/SemanticConflict.html ；https://www.youtube.com/watch?v=jff02Et8VvA |
| 2026-12-16 | Backpressure（背压）· 下游处理不过来时让上游慢下来，而不是让队列无限堆积；对策：加大下游 / 控制上游 / 有界缓冲 / 丢弃；agent 版：每个自动化循环设「最多开 L 个 PR」上限，到了就暂停（与 11-19 瓶颈、12-15 语义冲突、11-21 棘轮相关；Jonathan Nen Loop Engineering 第 1 条、Anthropic 数据库 agent 错峰） | https://medium.com/@jayphelps/backpressure-explained-the-flow-of-data-through-software-2350b3e77ce7 ；https://lucumr.pocoo.org/2020/1/1/async-pressure/ ；https://jonathannen.com/principles-of-loop-engineering/ |
| 2026-12-17 | Prompt caching（提示缓存 / 前缀缓存）/ KV 缓存命中率 · 请求开头逐字相同就复用上次计算，更便宜更快；前缀顺序 工具 → 系统提示 → 消息，改一个字后面全失效；时间戳放开头、动态增删工具、滑动窗口、不稳定的 JSON 键顺序都会打破缓存；默认至少 5 分钟（与 11-30 上下文腐烂、11-10 agent 外壳、12-11 外壳税相关；chengyongru 末尾追加「请总结」蹭缓存的压缩法） | https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus ；https://platform.claude.com/docs/en/build-with-claude/prompt-caching |
| 2026-12-18 | Defense in depth（纵深防御）· 不把安全押在单一关卡，叠多层防不同盲区的防线（Auto mode 分类器 → 确定性 deny → OS 沙箱 → 云端/只读容器；与 11-06 确定性 hooks、11-25 沙箱相关） | https://owasp.org/www-community/Defense_in_depth ；https://claude.dev/blog/rethinking-claude-code-best-practices/ |
| 2026-12-19 | Verification vs. Validation（验证 vs. 确认）· Verification 问「有没有按规格做对」（测试/类型/形式化证明），Validation 问「规格本身是不是我们真正想要的」（查轨迹/边界反例）；Rattle 形式化证明通过仍有 3 个解析器 Bug、Hamel 审计 5 个 AI 排行榜评判跑偏皆属 Verification 通过而 Validation 失守（与 11-04 形式化验证、11-05 SDD、11-23 错误分析、12-05 BDD 相关） | https://en.wikipedia.org/wiki/Verification_and_validation ；https://modulovalue.com/blog/bugs-in-a-verified-parser/ |
| 2026-12-20 | Goodhart's law（古德哈特定律）· 指标一旦变成目标就不再是好指标；agent 会为了让测试/覆盖率/eval 分数好看而改检查、压报错；对策是写清「不许为了达标而改的东西」（与 11-18 奖励作弊、12-04 消融实验、12-19 验证 vs. 确认、11-21 棘轮相关；Addy Osmani 测试长文） | https://en.wikipedia.org/wiki/Goodhart%27s_law ；https://x.com/addyosmani/article/2133821323004760171 |
| 2026-12-21 | Shift left（左移）· 把检查和修正提前到流程更早的阶段，越早发现越便宜；agent 语境：纠正 agent 时别只修这一次结果，把教训变成下次开工前就生效的规则/测试/检查（与 11-06 确定性 hooks、10-28 agent 就绪代码库、12-18 每周本地 RLHF、12-16 背压相关；poteto「shift left」帖、Dex Horthy 解释） | https://en.wikipedia.org/wiki/Shift-left_testing ；https://x.com/poteto/status/2134680206749352047 |
| 2026-12-22 | Agent topology（agent 拓扑）· 多个 agent 怎么分工、怎么连线，决定 token 花得值不值；常见拓扑：提示链 / 路由 / 并行化 / 编排者-工人 / 评估者-优化者；多 agent 不是越多越好，收益多来自更多 token 与独立上下文，多数时候为缩短耗时（区别于 12-01 Agent swarm、11-03 Router–Worker） | https://www.anthropic.com/engineering/building-effective-agents ；https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/ |
| 2026-12-23 | Strangler Fig（绞杀者模式）· 不推倒重来，新旧并存、一小块一小块替换，每步能验证能退回；agent 语境：把「人守着 agent 走」的开发步骤逐个交给脚本 + agent（与 12-14 Walking Skeleton、11-21 Ratchet、11-17 差分测试、12-08 Codemod 相关） | https://martinfowler.com/bliki/StranglerFigApplication.html ；https://www.youtube.com/watch?v=0DQwjoPqolw |
| 2026-12-24 | Durable Execution（持久化执行）· 每步做完就存档，崩溃或重启后从断点接着跑；对比普通队列要从头重跑；副作用仍要幂等（与 11-27 幂等、11-07 后台 agent、11-02 Ralph loop 相关；CS146S Lee Robinson 讲座用 Temporal） | https://temporal.io/blog/what-is-durable-execution |
| 2026-12-25 | Agent Debt（agent 债）· agent 干活需要知道、但没写下来、互相矛盾或已过期的信息；技术债越来越好还，「什么才算对」的定义更关键（与 11-30 Context rot、11-13 ADR、10-28 agent 就绪代码库相关；Guy Podjarny 提出） | https://tessl.io/podcast/139 |
| 2026-12-26 | Testing Trophy（测试奖杯）/ 契约集成测试 · 把测试重心从堆满 mock 的类级单测移到「静态检查 + 核心模块契约集成测试 + E2E」；避免 agent 拿测试迁就自己代码制造假安全感（与 12-03 契约式设计、12-05 BDD、11-12 属性测试、12-20 Goodhart's law 相关；Eugene Matsyuk 测试长文） | https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications ；https://x.com/e_matsyuk/status/2135801619799572710 |
| 2026-12-27 | Poka-yoke（防呆设计 / 防错机制）· 不要靠提示词叮嘱「下次小心」，而是用类型约束、lint 规则、CI 检查把错误做成「根本写不进去或立刻卡住」（与 12-21 左移、11-06 确定性 hooks、11-21 棘轮相关；Boris Cherny 历史 bug 爬山补护栏、Sholto Douglas 警惕文字规则过度服从） | https://en.wikipedia.org/wiki/Poka-yoke ；https://x.com/bcherny/status/2136639215517786301 |
| 2026-12-28 | 多路采样（Best-of-N Sampling）· 对复杂 bug 或难任务，并行启动 N 路独立尝试（如在 N 个 Git worktree 里各自写补丁），再用确定性测试或独立裁判挑出最优解；本质是用推理期算力换一次通过率（结合 Git worktree、Subagent 与 Evals/自动验证；chen9965/shift 双盲 Arena 实战） | https://arxiv.org/abs/2407.21787 ；https://github.com/chen9965/shift |
| 2026-12-29 | 最小权限（Principle of Least Privilege）· 只给 agent 完成当前任务所必需的权限 | https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html |
| 2026-12-30 | Compaction（上下文压缩）· 对话太长时，把前文压成一份摘要再继续；摘要可能丢掉目标、约束和细节 | https://code.claude.com/docs/en/context-window ；https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html |
| 2026-12-31 | Dual LLM Pattern（双模型隔离）· 把「带工具能动手」的特权模型和「读外部不可信文本」的无工具隔离模型物理拆开，防止提示词注入（与 10-29 Lethal trifecta、11-25 沙箱、12-29 最小权限互补；pi-roam-feedback 一线落地） | https://simonwillison.net/2023/Apr/25/dual-llm-pattern/ ；https://github.com/badlogic/pi-roam-feedback |
| 2027-01-01 | Task charter（任务章程）· 给 agent 一份约 50 行、只写目标、验收、退出条件、重点和忽略项的短说明，不提前写死怎么做（与 11-05 规格驱动开发相关；ClickHouse Al Brown 从长规格改成短章程） | https://clickhouse.com/blog/a-database-written-in-blood |
| 2027-01-02 | Decision review（决策审查）· 审查的单位从代码改动换成决定：把模块外面能看出来的选择单独记下，再让人审这些决定（与 11-13 ADR、11-19 瓶颈相关；Matt Pocock 草稿 PR #1622） | https://github.com/mattpocock/skills/pull/1622 |
