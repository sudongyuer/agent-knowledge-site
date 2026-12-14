---
title: 给 CLAUDE.md / AGENTS.md / skills 做「换代体检」：找出为老模型写的规则（大写 MUST、"double-check"、写死的步骤、强制派子 agent），只出报告和 diff，不擅自改
category: 复盘沉淀
tags:
- 复盘沉淀
- 重构/降复杂度
- 验证/自审
author: Anthropic（Lance Martin），《Unhobbling agent harnesses》，2026-12-08; Anthropic 官方 claude-api skill 的 prompt-audit 说明文件; @StalwartCoder，可直接粘贴的 KEEP / CUT / REWRITE 通用版; Claude Devs (@ClaudeDevs)，官方发布帖
source_url: https://claude.dev/blog/unhobbling-agent-harnesses/
date: '2026-12-14'
id: anthropic-prompt-audit-dated-patterns
additional_sources:
- https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md
- https://x.com/StalwartCoder/status/2131592773870477463
- https://x.com/ClaudeDevs/status/2130377920824877172
variants:
- '@StalwartCoder：KEEP / CUT / REWRITE 三标签粘贴版，Claude Code、Codex 都能用（正文已收）'
- '@daniel_mac8：把官方 /harness-audit、/prompt-audit 改写成不绑定 Claude 的通用 skill（帖子列了检查清单，本库未读到 skill 全文）'
- '@zujingpgg：中文三步版（claude update → /doctor prompt-audit → /claude-api prompt-audit、harness-audit）'
status: active
---


## 解决什么问题
CLAUDE.md、AGENTS.md、skills、自定义命令越写越长，里面很多话是给老模型「打补丁」的：全大写的 IMPORTANT / MUST、"double-check your work"、"think step by step"、写死的 1-2-3 步骤、「每一步都要派子 agent 复核」。Anthropic 12 月 8 日的文章说，新模型自己会检查、会规划，这些补丁现在只会多烧钱，有时还把它带偏：Claude Code 自己的系统提示删掉了 80% 以上，编码评测没有可测量的下降。

这条就是让 agent 给你的规则文件做一次「换代体检」：逐条判断哪些还有用、哪些是过时补丁，**先出报告和改动草案（diff），你点头才改**。Claude Code 里有官方命令；用 Codex 或别的 agent，就用下面的通用粘贴版。

和 [poteto-agent-text-to-code-audit](poteto-agent-text-to-code-audit.md) 的区别：poteto 那条重点是把能机械检查的规则改成 lint / 测试，再用盲评消融决定留不留；本条重点是认出「为老模型写的过时写法」，按官方清单删或改。两条可以先后跑：先本条清掉过时补丁，再用 poteto 那条把剩下的硬规则变成代码。

（harness：模型外面那层「壳」，包括系统提示、工具、调度代码。Claude Code、Codex 本身就是一种 harness，你自己写的 agent 也是。）

## Prompt
**官方命令（原文，Claude Code 里跑）**
审自己的 Claude Code 配置（CLAUDE.md、skills 等）：
```text
$ claude update
$ claude
> /doctor prompt-audit
```
审自己用 Claude API 搭的 agent（提示词、工具描述、skills），在那个 agent 的工作目录里跑：
```text
> /claude-api prompt-audit
> /claude-api harness-audit
```
官方说明文件里写明：这个审查一定产出两样东西——带 `文件:行号`、对应哪种过时写法、为什么过时、置信度的**报告**，和一份**只提议、不直接应用**的 diff；「一次审查什么都没找到，就什么都不该改」。

**通用粘贴版（@StalwartCoder 原文，Codex 等也能用）**
```text
audit CLAUDE.md, AGENTS.md and any rules files in this repo.
label every instruction:
- KEEP: a repo-specific fact you can't infer (commands, paths, conventions, gotchas)
- CUT: generic advice you already follow (double-check your work, think step by step, write clean code)
- REWRITE: a fixed rule that should be a judgment call (e.g. 'never add comments' → 'match the surrounding code')
show a table with a one-line reason for each, then propose the shorter file. don't edit anything until i approve.
```
中文大意：审查仓库里的 CLAUDE.md、AGENTS.md 和所有规则文件，给每条指令打标签——KEEP：你推断不出来的仓库专属事实（命令、路径、约定、坑）；CUT：你本来就会做的泛泛建议（再检查一遍、一步步想、写干净代码）；REWRITE：应该交给判断的死规则（例如「永远不加注释」→「跟周围代码保持一致」）。用表格列出，每条一句理由，然后给出精简后的文件。我批准之前什么都不要改。

**增强版（本库按官方文章、prompt-audit.md 和评论区整理，非原文）**
```text
暂时不要修改任何文件。审查这个项目里所有给 agent 看的文字：CLAUDE.md / AGENTS.md、规则文件、skills、自定义命令、子 agent 定义。

逐条给标签，并写一句理由：
- KEEP：你自己推断不出来的项目事实（命令、路径、约定、踩过的坑），以及背景、读者、质量标准这类上下文。
- CUT：泛泛的仪式性要求（"double-check your work"、"think step by step"、"be extra careful"），以及全大写的 IMPORTANT / MUST / CRITICAL 这类加压词——要保留的规则改成正常语气。
- REWRITE：写死的做法，改成「目标 + 原因 + 完成标准」，或改成「什么情况下适用、为什么」。
- TEST：真正重要、能机械检查的规则，改成一条 agent 能跑的命令（lint、测试、脚本）来证明它遵守了。
同时找出：已经过时的路径或命令（去代码里核对）、文件之间互相矛盾的说法、「每一步都要找人复核」「必须派子 agent」这类强制流程。

不要动这些：危险操作（删除、鉴权、合规）的固定步骤；工具的参数和限制说明；在当前模型上还能复现的失败对应的禁令。拿不准的标「低置信」，只写进报告，不进 diff。

输出：1）表格：文件:行号 / 原文 / 标签 / 理由 / 置信度；2）一份 diff 草案。如果没发现问题，就直说没问题，不要为了有产出硬改。
等我确认后再改。改完挑 3 个最近的真实任务，改前改后各跑一次，对比结果和 token 用量。
```

## 已知坑 & 评论区改进
- **别把「变短」当目标。** 官方说明文件原话：The audit's job is therefore to find specific instructions that no longer fit ... not to make prompts shorter.（审查是找「已经不合适的具体指令」，不是把提示词变短。）它还列了一份「不要标记」清单：背景上下文永远不算多余；危险操作保留精确脚本；工具的参数、限制、失败方式要留、甚至要补；当前模型上还能复现的失败对应的禁令要留。[来源](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md)
- **改前改后要量。** 官方文章：To measure the effect on your own harness, run evals before and after applying the audits' suggested changes, and compare score and cost.（改前改后跑评测，比较得分和成本。）文章里的「平均省约 23% 成本」是在他们自己故意埋了 8 种反模式的玩具客服基准上测的，官方自己说 treat this as illustrative（仅作示意）。[来源](https://claude.dev/blog/unhobbling-agent-harnesses/) [@afzal_lakdawala](https://x.com/afzal_lakdawala/status/2131678903119057240)：只看省了多少 token 会误导，要拿真实仓库任务、工具失败、指令冲突来测。[@MUMUAI66](https://x.com/MUMUAI66/status/2130615975326425088)：先跑一遍留个底，拿同一个任务删前删后对比；删之前一定备份，有些「土规则」当年救过火。
- **加一个 TEST 标签。** [@Omololu_issy](https://x.com/Omololu_issy/status/2131746900273443093)：I'd add one more label: TEST. If a rule matters, there should be a command the agent can run to prove it followed it（重要的规则，应该有一条 agent 能跑的命令证明它照做了）——增强版已加入，这正好接上 [poteto-agent-text-to-code-audit](poteto-agent-text-to-code-audit.md)。
- **每次换模型都重跑。** [@George_Vasi_](https://x.com/George_Vasi_/status/2131747143472099509)：这些文件里很多规则是给老模型的 bug 打的补丁，新模型不需要，所以每次升级模型后都值得重跑。
- **看得见的预算本身就是指令。** 文章里的实验：给 12 张工单只留 6,000 token 预算并显示倒计时，没人强制，Claude 也会提前停下写交接说明，最后 5 张只解决了 41%（40,000 token 时是 100%）。[@RodriguesM26](https://x.com/RodriguesM26/status/2131375172112593325) 的总结：A budget the agent can see becomes an instruction. 所以规则文件里写的时间、token 上限要符合真实情况，别写得太小。
- **官方没说「全删」。** 文章的建议是：给目标、原因和完成标准；顺序或完整性真的重要时才写死步骤；留下的规则写清什么时候适用、为什么；agent 提前停下时，点名要避免哪种停法，但必要的审批照留。
- 本库提醒：X 上同期有大量「Anthropic 内部清理 prompt」「5 阶段 SCANNER / SURGEON」之类的帖子，把官方数字套在自己写的长 prompt 上，并非官方内容；官方给的只有上面的命令和文章。

## 来源
- [Anthropic（Lance Martin）：Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)，2026-12-08；[官方发布帖 @ClaudeDevs](https://x.com/ClaudeDevs/status/2130377920824877172)
- [anthropics/skills：claude-api/shared/prompt-audit.md](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md)（同目录还有 harness-audit.md）
- [@StalwartCoder：KEEP / CUT / REWRITE 粘贴版](https://x.com/StalwartCoder/status/2131592773870477463)，2026-12-12
- 变体：[@daniel_mac8 通用版 /harness-audit、/prompt-audit 清单](https://x.com/daniel_mac8/status/2130646545242398771)；[@zujingpgg 中文三步版](https://x.com/zujingpgg/status/2130510199056408774)

## 标签
复盘沉淀, 重构/降复杂度, 验证/自审
