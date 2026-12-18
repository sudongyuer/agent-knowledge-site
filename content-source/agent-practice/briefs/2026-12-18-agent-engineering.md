# Agent 工程实践简报 · 2026-12-18

## 今日概念：Defense in depth（纵深防御）：不把安全押在单一关卡，叠多层互相补洞

**大白话**：不要指望某一道安全措施就能防住所有事故，而是把多道**防不同东西**的防线叠在一起——前一道漏了，后一道还能兜底。就像家门有小区门禁、防盗门、屋里保险柜：门禁防陌生人进楼，防盗门防撬门，保险柜防进屋后拿走贵重物品。

**解决什么问题**：在让 coding agent 长时间自动跑任务时，**任何单层防护都有盲区**——
- 让另一个模型当裁判自动审批命令（Auto mode）：反应快，但它是概率判断，可能被绕过；
- 写死 `deny` 规则禁止读 `.env` 或 `git push --force`：100% 确定，但它只看命令字符串——`npm test` 看起来无害，跑起来却可能由恶意依赖偷读 `.env`；
- 操作系统沙箱（[11-25 讲过的 Sandbox](https://kb.tapiro.app/briefs/2026-11-25-agent-engineering/)）：锁住 shell 命令的文件和网络权限，但 agent 自己的文件读写工具、MCP 服务和 hooks 仍在宿主机上跑；
- 云端 / 一次性容器环境：宿主机上的 SSH 密钥和私人文件压根不存在，即使前面全漏也偷不到宿主机。

**和你已会的东西什么关系**：把你之前学过的「确定性 hooks（11-06）」和「OS 沙箱（11-25）」串成了一张网——每一层只管它最擅长的边界，合起来才能放心地把长任务交给后台 agent。今天第 1 条（Anthropic 新版最佳实践）和第 5 条（Cloudflare 开源安全审计 skill）用的都是这套分层思路。

- 入门原文：[Defense in Depth](https://owasp.org/www-community/Defense_in_depth)（OWASP）；实战对照：[Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)（Lydia Hallie，Anthropic）

```text
帮我做一次当前仓库的「Agent 纵深防御（Defense in Depth）」盘点。不要读取任何 .env 文件、私钥或 ~/.claude.json 等含密钥文件（检查用户级 settings 时只统计键名和规则条数，不要打印具体内容）。

步骤：
1. 读取本仓库的 AGENTS.md / CLAUDE.md、.claude/settings.json（如有）、hooks、CI 配置、容器/devcontainer 配置和 .gitignore。
2. 按四层防线列一张现状表：
   - 第 1 层（指令与审批）：有没有过时的高压提示词？有没有跳过安全检查的宽泛 allow 规则？
   - 第 2 层（确定性 deny / hook）：不可逆操作（强推、删库、发包、读密钥文件）有没有写死拦截？
   - 第 3 层（进程沙箱）：运行测试或脚本时，能否限制文件读写范围和外网访问？测试是否使用假密钥而非真实 .env？
   - 第 4 层（环境隔离）：能否在全新克隆或一次性容器/CI 里无宿主机密钥地跑完检查脚本？
3. 挑出「最容易单点失效」的 3 个缺口，说明攻击面或误操作后果，并给出最小改动方案（先给 diff 草稿，等我确认后再改）。

验收标准：输出四层现状表（每条附实际检查的文件路径）、Top 3 单点失效缺口及最小改动 diff 草稿，且全程未输出任何密钥内容。
```

---

## 1. Anthropic 全面重写 Claude Code 最佳实践：重心从「写好 prompt」转向「搭好环境与防线」（含 AI Engineer 演讲字幕整理）

一句话要点：Lydia Hallie（Anthropic Claude Code 团队）发布长文及 AI Engineer Code Summit 17 分钟演讲，系统总结长会话时代的新最佳实践——把人从「盯每一步」解放出来，靠 **精简指令 + Auto mode / deny / 沙箱 / 云端隔离 + Stop hook 自动验收 + 新上下文 PR 审查** 四步托底。

核心可照做要点：
- **精简 CLAUDE.md**：删掉旧模型时代留下的 `IMPORTANT`、`NEVER DO THIS` 和目录导览；只保留代码里看不出的事实与测试命令，每条写清「为什么」；绝不能违背的规则升级为 `deny` 规则、hook 或 CI 检查。
- **权限四层叠加**：开启 Auto mode 并**清理旧的 `allow` 规则**（旧 allow 会直接跳过分类器）；用 `deny` 规则在分类器之前拦住读 `.env`、强推、发包、删数据；本机开启沙箱且别把测试命令放进 `excludedCommands`；长时间会话丢进云端隔离环境。
- **把验收写进 Stop hook，并设失败上限**：只靠 prompt 要求「做完前跑测试」在长会话压缩后会忘；文章给出了完整的 `.claude/hooks/on-stop.sh`——在云端会话结束时强制跑 `scripts/check.sh`，失败返回退出码 `2` 把报错退回给 agent，**连续失败 3 次后放行并报告阻塞原因**（防止死循环）；同时用 `Edit` deny 规则锁住 hook、settings、`check.sh` 和验收测试，防止 agent 改弱检查。
- **独立新上下文审 PR**：让另一个没参与写代码的会话当审查者，先过一遍 PR，再交给人类。

```text
按 Anthropic 最新的四层最佳实践（指令精简、权限与隔离、自动验收 hook、CI 与审查）审计当前仓库的 agent 配置。全程不要打开或打印 .env、私钥、~/.claude.json 等敏感文件。

步骤：
1. 先盘点本仓库现有配置：CLAUDE.md / AGENTS.md、.claude/settings.json（如有）、.claude/hooks/、测试命令、CI 工作流和 CODEOWNERS。确认当前仓库真实的测试/类型检查/lint 命令（不要猜）。
2. 输出一张对照表，标出「已有 / 缺失 / 不适用」：
   - 指令文件是否包含冗余目录导览、全大写警告、未写原因的规则，以及本该做成 hook/CI 的硬约束；
   - 是否存在过于宽泛的 allow 规则，以及是否缺少保护敏感文件和不可逆命令的 deny 规则；
   - 是否有一个可从全新克隆直接运行的统一检查脚本（如 scripts/check.sh）和对应的 Stop hook（带最多重试 3 次的熔断逻辑）；
   - CI 与分支保护是否覆盖了检查脚本与测试文件本身。
3. 挑出风险最高的 3 个缺口，逐条说明「不补会出什么事」。
4. 经我确认后，在新分支上先补齐统一的检查脚本和 Stop hook（失败 3 次自动停止并汇报），并在临时目录克隆仓库做实测：正常状态退出码为 0，故意破坏一个测试后退出码为 2，清理临时计数文件并贴出两次实测输出作为证据。

验收标准：现状对照表（带具体文件路径）、Top 3 风险说明、以及实测退出码 0 与 2 的命令输出证据。
```

来源：[Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)（Lydia Hallie，Anthropic）；配套演讲：[Rethinking Claude Code Best Practices](https://www.youtube.com/watch?v=vlfCjWuv4es)（Lydia Hallie，Anthropic，AI Engineer Code Summit，已读完整字幕）

---

## 2. Claude Code 团队怎么用 Artifact：先问「能活多久」，扔掉一次性「Midput」前先提炼成 Skill

一句话要点：Claude Code 团队把 AI 生成的文档、原型、看板按生命周期分成 **Ephemeral（一次性）** 和 **Living（长期维护）** 两类；用一次性的「Midput（中间产物）」集中拍板设计决策或讲清 PR 变更，**扔掉之前先检查它的 prompt 或结构模板能不能存成可复用 skill**。

核心可照做要点：
- **动工前先问一句**：「这个产物下周还会有人打开吗？」会，就归为 Living（必须有负责人 + 用定时任务或数据源自动刷新并标出上次刷新时间）；不会，就归为 Ephemeral（用完即弃，不花精力维护）。
- **两类高效一次性产物**：① **Review brief**——给没有上下文的评审者从第一性原理讲清一批改动做了什么、为什么这么改，PR 合并就扔；② **Midput（中间产物）**——在需求（input）和正式代码变更（output）之间，让 agent 把所有开放设计决策放到同一个可视化页面/文档里集中拍板。
- **反哺复用**：团队工程师把「列出所有设计决策的 Midput 布局」存成了可复跑的 skill；用户研究员把一次性分析模板里的分类和筛选器搬进了团队长期工具。

```text
帮我为当前分支即将提交的改动（或我指定的一个新功能需求）生成一份「一次性 Review Brief / 设计决策 Midput」，并提炼成可复用的项目内 skill 模板。

步骤：
1. 先检查当前 git 状态与相对主干分支的 diff（或阅读我指定的目标目录/需求说明），不要编造未读取的文件内容。
2. 生成一份结构化 Markdown 简报（默认放在临时/评审文档路径，不污染业务代码）：
   - 如果是 PR 评审：写「Review Brief」——面向零上下文评审者，包含：改动背景与目标、核心数据流/模块边界变化、刻意没做的范围、高风险改动点（附文件路径和行号）、以及已跑过的验证命令与结果。
   - 如果是新功能动工前：写「Design Midput」——把所有未拍板的设计选择列成决策表（决策项、可选方案、权衡、默认推荐项、影响文件）。
3. 简报完成后，问我是否满意这份结构；如果确认有效，再把这份结构抽离成通用的项目内 skill（或 prompt 模板），去掉本次任务的业务细节，只保留可复用的章节骨架与验收规则。

验收标准：产出基于真实代码/diff 的简报（每个结论附路径或命令输出），并给出精简后的可复用模板草稿。
```

来源：[How the Claude Code team uses Artifacts](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts) · [@ClaudeDevs 原帖](https://x.com/ClaudeDevs/status/2133640119160598638)（Anthropic Claude Code 团队）

---

## 3. Emil Kowalski 发布 `/ui-research` Skill：动工前先做「带出处的真实产品调研」，再给实现 Agent 交接

一句话要点：前 Linear、Vercel 设计工程师 Emil Kowalski 开源 `/ui-research` skill——解决 agent 做功能调研时「靠记忆平均博客文章、只给一堆选项不拍板」的通病，强制先看真实产品和源码，标明证据来源，最终只给**一个**贴合当前项目的方案和交接 prompt。

核心可照做要点（`SKILL.md` 的 5 条硬规则，写任何领域调研 skill 都能照搬）：
1. **记忆只告诉你去哪看，绝不当证据**：靠记忆说「某某菜单动画是 150ms」本质是猜，没打开测过或读过源码就删掉。
2. **每条发现必须标来源和获取方式**：`measured`（实测）/ `read in source`（读源码）/ `documented`（官方文档）/ `seen in a screenshot`（截图看到）。
3. **固定 4–6 个参考对象 + 统一检查维度**：至少包含 1 个跨品类参考和 1 个开源实现；每个对象按同一张清单拆解（states、keyboard、touch、motion、copy）。
4. **取「背后的约束」，不抄表面样式**：一个细节管用往往因为特定使用频率或布局约束；如果当前项目没有那个约束，就别照搬。
5. **只给一个明确建议 + 可选交接 prompt**：不把 5 个方案甩回给人做选择题；可按需产出直接贴给下一个实现 agent 的 handoff prompt。

```text
在你修改任何代码之前，先对我要做的交互/功能问题做一次「带出处的模式调研」，严格遵守以下五条硬规则，不要修改仓库里的任何代码文件：

目标问题：[在这里填你要做的具体 UI 交互或功能问题]

硬规则：
1. 记忆只用来找参考目标，绝不能当事实写进结论；没有实际查阅源码、官方文档或页面验证过的细节一律不写。
2. 调研 4–6 个真实参考实现（至少包含 1 个跨品类产品和 1 个开源实现），按同一组维度逐一拆解：所有状态（空/加载/错误/选中等）、键盘与触控交互、动效反馈、关键文案与边界情况。
3. 每条发现都必须标注出处链接和证据类型（read in source / documented / measured / seen in a screenshot）。
4. 先读取当前仓库的相关组件、设计规范与技术栈约束，分析哪些参考做法适合当前项目的约束、哪些不该照搬。
5. 最终只给出「一个」最贴合本项目的推荐方案（含具体交互规则、状态定义和边界处理），并附一段自包含的 Handoff Prompt，让我可以直接复制给下一个 coding agent 去实现。

验收标准：4–6 个参考的同维度对比表（每条有出处与证据类型）、与本仓库约束的匹配分析、唯一推荐方案、以及可直接执行的 Handoff Prompt。
```

来源：[UI Research Skill](https://aiforui.dev/skills/ui-research) · [SKILL.md](https://github.com/emilkowalski/skills/blob/main/skills/ui-research/SKILL.md) · [@emilkowalski 原帖](https://x.com/emilkowalski/status/2133541558259515411)（Emil Kowalski）

---

## 4. 每周跑一次「本地 RLHF」：从过去 7 天的人工审批/修改记录里提炼高置信度确定性规则

一句话要点：Kun Chen 分享了一个每周定时运行的自进化 prompt——让 agent 回顾过去 7 天你亲自做过的取舍与审批，抽取出反复出现的一致原则，提炼成**确定性规则或常驻指令**，并专门要求**优化精确率（precision）**，确保以后自动跳过的每一步都有高把握。

为什么值得照做：平时给 agent 纠偏都是零散发生在单次会话或 PR 评论里的，过一周又会重复踩坑；但如果不加筛选地把每条纠偏都写进 `AGENTS.md`，规则文件又会迅速膨胀。按周聚合 + 只收「反复出现且精确率高」的规则，刚好在「持续省心」和「规则不臃肿」之间找到平衡。

```text
帮我做一次「过去 7 天的本地 RLHF 规则提炼」：从近期真实的人工纠偏与取舍记录中，找出反复出现的模式，提炼成确定性规则。

步骤：
1. 检查当前仓库过去 7 天的 git 提交历史（尤其是 fixup / review / refactor 提交）、最近的 PR 评审意见（如可用 gh 只读查询）以及现有的 AGENTS.md / CLAUDE.md / lint / hook 配置。不要编造不存在的历史记录；如果某类日志不可访问，直接说明。
2. 聚类出你发现的「重复人工纠偏 / 重复决策模式」（至少出现 2 次才算模式），每条附上对应的 commit hash 或文件路径作为证据。
3. 对每条模式判断最合适的落地形态（按确定性从高到低优先）：① 类型约束 / lint 规则；② pre-commit 或 agent hook；③ CI 检查；④ 实在无法代码化再写进 AGENTS.md / CLAUDE.md。
4. 严格按「精确率优先（optimize for precision）」过滤：评估每条候选规则的误报风险（会不会误伤合法改动）；凡是误报风险高或仅出现过一次的，标为「继续观察」，不要急着加规则。
5. 只对高置信度、低误报风险的候选（最多 5 条）给出最小 diff 草稿，等我逐条确认后再应用。

验收标准：重复模式清单（每条含 ≥2 处真实证据）、精确率/误报风险评估表、以及最多 5 条高置信度规则的 diff 草稿。
```

来源：[@kunchenguid 原帖](https://x.com/kunchenguid/status/2133636717689339941)（Kun Chen）

---

## 5. 【补课 · 8.8 万星】Cloudflare 开源 `security-audit-skill`：从仓库外部启动 + 一次性只读容器，把安全审计做成可复现闭环

一句话要点：Cloudflare 开源了其内部漏洞挖掘框架的单仓起点 `cloudflare/security-audit-skill`（约 8.8 万星，简报此前未覆盖）——核心设计不是靠长 prompt「求 agent 找漏洞」，而是靠 **仓库外部启动 + 只读容器隔离 + 6 阶段独立复现** 把安全审计做成可信工程闭环。

核心可照做要点：
- **必须从目标仓库外部启动 agent**：如果在待审计仓库里面启动 Claude Code / Codex，agent 会自动加载该仓库自带的 `CLAUDE.md`、settings 和 hooks——审计不可信代码时这本身就是提示注入入口。
- **一次性容器四件套**：目标仓库**只读挂载**、只给一个可写输出目录、网络只放行模型 API（防数据外泄）、绝不挂载宿主机 `$HOME`。
- **先报预算再跑 6 阶段**：支持三种入口（全仓审计、分支相对 `main` 增量审查、生成威胁模型）；启动多 agent 前先汇报要开几个 agent、预计耗时和费用并等人确认，再由隔离的子 agent 在沙箱里独立复现漏洞，只输出带复现证据、机器可读的缺陷报告。

```text
帮我为当前仓库搭建一套「增量安全审查 + 威胁模型」工作流（或直接对当前分支相对主干分支的改动做一次安全审查）。不要执行待审计代码里来源不明的脚本，也不要向外网发送任何源码。

步骤：
1. 先读取仓库的架构入口、鉴权/权限边界、外部输入点（API / CLI / Webhook / 文件解析）以及依赖清单，确认项目真实语言与测试命令。
2. 如果仓库里还没有威胁模型文件（如 docs/threat-model.md），先起草一份精简版：列出核心资产、信任边界、入口点与高风险假设（每条附代码路径）。
3. 针对当前分支相对主干分支的 diff（或我指定的模块），重点审计：权限绕过、注入/命令拼接、密钥泄露、不安全反序列化、竞态/越权、以及新增依赖风险。
4. 每一条疑似缺陷都必须给出「攻击路径 + 精确文件路径与行号 + 最小复现步骤或失败测试用例」；无法证实的猜想单独归入「待人工核查」，不要混进已确认缺陷。
5. 如果我要在 CI 或容器里复用这套审查，给出一段最小可用的只读容器运行清单（只读挂载仓库、独立可写输出目录、不挂载宿主机家目录、从仓库外部目录启动 agent 避免加载目标仓库的 agent 规则）。

验收标准：威胁模型草稿（如缺失）、按「已证实 / 待人工核查」分列的带证据审查报告，以及可复用的只读隔离运行方案。
```

来源：[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · [Build your own vulnerability harness](https://blog.cloudflare.com/build-your-own-vulnerability-harness)（Cloudflare）

---

## 本期发现扫描摘要

- **X 列表（Agent 工程，list ID 2114664411323314314）**：拉取近 2 天 98 条帖子。入选：`@ClaudeDevs` 新版最佳实践长文（6580 赞 / 11219 收藏）与 Artifacts 用法长文（2424 赞 / 3876 收藏）、`@kunchenguid` 每周本地 RLHF prompt（399 赞 / 742 收藏）、`@lencx_` 推荐的 Emil Kowalski `/ui-research`（原帖 3068 赞 / 3333 收藏）、`@aiDotEngineer` 发布的 Lydia Hallie 演讲录像。看过未收：Claude Code 桌面端任务中插话回复（产品功能，非工程实践）；`@ArtificialAnlys` Mistral 5 Flash/Nano 榜单与 Optima CLI 预告；`@dotey` 转张涛北大演讲（偏创业/产品）；`@sh_reya` 转合作者 `@SepantaZeighami` 的 Lighthouse 项目（记入候选观察）；`@_jasonwei` APEX-Agents Pro 基准发布（偏通用基准）。
- **GitHub 热门仓库**：扫描近期活跃的高星 skills / AGENTS.md / coding agent 仓库，发现 `cloudflare/security-audit-skill`（88,582★）此前从未覆盖，纳入本期补课并加入 watchlist。其余高星项目（`obra/superpowers`、`affaan-m/ECC`、`Leonxlnx/taste-skill` 等）已收录或已在待评估列表。
- **官方插件市场**：`anthropics/claude-plugins-official` 快照核对仍为 316 个插件，与 12-17 快照（`plugins-snapshot-2026-12-17.txt`）相比无增删（已保存 `plugins-snapshot-2026-12-18.txt`）；`openai/plugins` 为 65 个插件，12-18 仅更新 `daybreak-red-team` 至 0.1.15。
- **Hacker News & 博客 / 会议视频**：HN 近 3 天高分贴里 `Claude Conjectures`（479 分）偏数学研究，`I don't want your Claude output`（1802 分）昨天已介绍；`@aidotengineer` YouTube 频道核对了最新上传，选入 Lydia Hallie 17 分钟完整演讲并已读完字幕（存入 `talks/2026-12-18-lydia-hallie-rethinking-claude-code.md`）。

## 来源变动

- **加入 X 列表「Agent 工程」与 watchlist（2 位）**：
  - **Lydia Hallie**（[@lydiahallie](https://x.com/lydiahallie)，user_id `879696238953865217`）：Anthropic Claude Code 团队一线实践者，近 30 天持续活跃，由 `@ClaudeDevs` 与 `@aiDotEngineer` 两个高信号源同时推荐，产出新版最佳实践长文与 AI Engineer 演讲（[博客](https://claude.dev/blog/rethinking-claude-code-best-practices/) · [演讲](https://www.youtube.com/watch?v=vlfCjWuv4es)）。
  - **Emil Kowalski**（[@emilkowalski](https://x.com/emilkowalski)，user_id `1255500442898964481`）：前 Linear/Vercel 设计工程师，持续发布高质量 UI agent skills（`/fix-layout-shift`、`/ui-research`，单帖 3000+ 收藏），由列表成员 `@lencx_` 推荐且与移动端/UI skill 方向高度契合（[aiforui.dev](https://aiforui.dev/skills/ui-research) · [emilkowalski/skills](https://github.com/emilkowalski/skills)）。
- **加入 watchlist（仓库）**：`cloudflare/security-audit-skill`（[GitHub](https://github.com/cloudflare/security-audit-skill)）。
- **移出**：无。
- **新记入候选（`sources/candidates.md`）**：Sepanta Zeighami / Lighthouse（[@SepantaZeighami](https://x.com/SepantaZeighami)，Shreya Shankar 推荐，单项目先观察）。

## 本期去重用源链接（机器可读）

- https://owasp.org/www-community/Defense_in_depth
- https://claude.dev/blog/rethinking-claude-code-best-practices/
- https://x.com/ClaudeDevs/status/2133677663692947473
- https://www.youtube.com/watch?v=vlfCjWuv4es
- https://x.com/aiDotEngineer/status/2133653469143900178
- https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts
- https://x.com/ClaudeDevs/status/2133640119160598638
- https://aiforui.dev/skills/ui-research
- https://github.com/emilkowalski/skills/blob/main/skills/ui-research/SKILL.md
- https://x.com/emilkowalski/status/2133541558259515411
- https://x.com/kunchenguid/status/2133636717689339941
- https://github.com/cloudflare/security-audit-skill
- https://blog.cloudflare.com/build-your-own-vulnerability-harness
