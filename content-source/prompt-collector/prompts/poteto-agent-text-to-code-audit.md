---
title: 给 AGENTS.md / skills「减肥」：能写成代码、类型、lint、测试的规则就别留成文字，剩下的用盲评消融实验证明它值得占上下文
category: 复盘沉淀
tags:
- 复盘沉淀
- 验证/自审
- 重构/降复杂度
author: lauren (@poteto)，2026-12-04（吉隆坡时间）; lauren (@poteto)，同串首帖
source_url: https://x.com/poteto/status/2128595523787431957
date: '2026-12-07'
id: poteto-agent-text-to-code-audit
additional_sources:
- https://x.com/poteto/status/2128593148456898836
status: active
---


## 解决什么问题
仓库里的 AGENTS.md、CLAUDE.md、skills、cursor rules、架构/规范 markdown 越堆越多，互相重复甚至矛盾，agent 每次都要读（占上下文，也就是占它的「工作记忆」，还费 token），但你说不清哪些真的有用时用。poteto 同串首帖的观点：代码库里的非结构化文字（用自然语言写给人或 agent 看的说明，而不是代码）越来越像负债；讲纪律的话应该跑 eval（评测：用固定任务和评分标准衡量效果），你可能会发现这些文字反而拉低了模型表现；最好让代码本身把事情表达清楚，不再需要文字。

这条 prompt 让 agent 做三件事：盘点所有给 agent 看的文字并逐条分类 → 能机械检查的规则改成 lint（代码检查工具）、类型、测试，然后删掉文字 → 对剩下的文字做盲评消融实验（ablation：一次只拿掉一部分，看结果变好还是变差；盲评：打分时看不到是哪一组），证明它值得留下。

和 [pchat-skill-maintenance-audit](pchat-skill-maintenance-audit.md) 的区别：那条只读体检、出报告；本条要动手把规则变成代码，并用对照实验决定删不删。和 [kz-retro-to-rules](kz-retro-to-rules.md) 互补：那条把踩过的坑沉淀成规则或 hook；本条定期清理沉淀下来的文字，能自动执行的那部分改成检查。

## Prompt
原文（英文，原样）：
```text
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
```

中文大意：审查本仓库里所有给 agent 看的非结构化文字（AGENTS.md、skills、cursor rules、架构/规范 markdown），尽量把它们换成可执行的代码、类型、lint 和测试。然后用实验证明哪些文字真的值得占上下文窗口。
1. 盘点：列出每个文档、规则、skill 文件和它的字节数，把每条说法分成三类：只是在复述代码或类型（删）；能机械检查（改成 linter、编译检查、带类型的 API 或测试，再删掉文字）；无法化简的判断（候选保留，前提是写得精简）。
2. 删减和落地：先把能自动检查的规则搬进 CI / lint / 测试，删掉没用的文字，把根目录的说明压到只剩自动检查抓不到的内容。
3. 留下任何说明或 skill 之前，先跑一轮盲评消融实验：从仓库里挑 1–2 个有客观评分标准和压力测试的真实任务；运行前先写死删减规则（例如：除非文字多的那组中位数比文字少的那组高至少 2 分，否则删掉多的那组）；每种条件在干净的提交上各跑 3 次全新、互相隔离的运行，几组之间只有被测文字不同——A：现有全部说明和 skills；B：只留领域相关说明；C：只留最少的根说明（0 个 skill、没有额外文档）；检查运行记录有没有「泄漏」（核对哪些文件真的被打开过，哪些只是挂在系统提示里）；只给去掉分支名、SHA 和备注的 diff 和构建产物打分，用另一个评审模型加自动探测测试。
4. 汇报计分表：哪些文档/skill 从没被打开过，多出来的文字在哪里有害、在哪里有用；删掉所有没过预先写好删减规则的内容。反复出现的失败模式要变成测试或 lint，而不是再写新的文字。

轻量版（本库整理，非原文；额度有限或还没有能客观打分的任务时，先只做第 1、2 步；「安全规则不删」取自评论区 @ajmairbuilds 的建议）：
```text
Audit all unstructured agent-facing text in this repo (AGENTS.md, CLAUDE.md, skills, rules, architecture/spec docs). List every file with its byte size, and classify each claim as: restates code or types (delete), mechanically enforceable (name the lint, type, or test that would replace it), or irreducible judgment call (keep only if concise).
Do not prune safety rules or rules about irreversible actions (deleting data, pushing, publishing, migrations).
Give me the table first and change nothing until I approve. Then move the approved rules into lints/tests/CI, delete the prose they replace, and show that CI still passes.
```

## 已知坑 & 评论区改进
- **没有好评测，第 3 步就是空转。** [@maciejb](https://x.com/maciejb/status/2128949848212693121)：the trick is, obviously, having a good eval in order to run this. kind of pointless without one?（关键显然是先要有好的评测，没有的话做这个有点没意义？）
- **两个改进：安全规则别删、样本量要够。** [@ajmairbuilds](https://x.com/ajmairbuilds/status/2128979523211567463)：(1) exempt safety and irreversible-action rules from pruning, since 1 to 2 tasks can't surface rare, costly failures. (2) With 3 runs per condition, a 2 point gap is mostly noise, so I'd raise n before cutting any judgment-based text.（1. 安全和不可逆操作的规则不参与删减，1–2 个任务测不出罕见但代价大的失败；2. 每组只跑 3 次，2 分的差距多半是噪声，删判断类文字前要加大样本。）已写进轻量版。
- **「没被用到」不等于「没用」。** [@akaisenghor](https://x.com/akaisenghor/status/2128964069407457445) 质疑：agent 本该用某个 skill 却没去用，按这个实验会被记成 skill 没价值，其实可能是触发问题。[@ankrgyl](https://x.com/ankrgyl/status/2129717939536609690) 也指出消融只能靠结果去猜哪些 skill 被用了，想直接知道可以给 agent 加调用追踪（他推荐自家的 Braintrust）。
- **真实反馈。** 陈成 [@chenchengpro](https://x.com/chenchengpro/status/2128701769312305296)：「这个是真有用，跑了几个手上的项目，有理有据得删了很多 SKILL 和 AGENTS.md。」[@victorocke](https://x.com/victorocke/status/2129001780281504199)：「Agents.md从13k降为244字节」。[@yeemio](https://x.com/yeemio/status/2129486279750594895) 跑完全套 18 场隔离对照，token 省了约 40%，但他自己说「主要是我那套旧仓原本堆了 60 处重复规则，换别的模型或本来就精简的仓库跑，降幅肯定没这么夸张」；他[只盯了通过率和工具调用次数](https://x.com/yeemio/status/2129485860848738571)，跨天交接这类低频手册的召回率还没测；全套大约花了 4000 万 token（[原回复](https://x.com/yeemio/status/2129594135233622032)）。
- **思路一句话。** [@JianfengQiu](https://x.com/JianfengQiu/status/2129001744570970249)：every "please remember to…" paragraph in a prompt is a bug I never fixed. If a rule matters, it goes in code or a test.（prompt 里每一段「请记得……」都是一个我没修的 bug。规则重要，就写进代码或测试。）
- poteto 在同串回复里提到，她的 pstack 有个 /no-comments skill 可以清掉代码注释（[原回复](https://x.com/poteto/status/2128596544651927852)）。
- 本库提醒：全套是 3 组条件 × 每组 3 次 × 1–2 个任务，也就是 9–18 次独立运行，很费额度。请在单独分支或 worktree 里跑；删文字前确认替代它的 lint/测试已经在 CI 里跑起来；分好类的表先给人看一遍再删。本库没有在 lobehub-mobile 上实测。
- 热度：约 2.0 万赞、5.1 万收藏、约 500 条回复、380 条引用（2026-12-07 上午吉隆坡时间快照）。本库读了按相关度排的前 25 条回复和最近约 25 条引用，没有读完全部。

## 来源
- [lauren (@poteto)：here's a prompt you can try](https://x.com/poteto/status/2128595523787431957)（同串首帖：[increasingly feel like most if not all of the unstructured text you have in your codebase is a liability](https://x.com/poteto/status/2128593148456898836)），2026-12-04 吉隆坡时间

## 标签
复盘沉淀, 验证/自审, 重构/降复杂度
