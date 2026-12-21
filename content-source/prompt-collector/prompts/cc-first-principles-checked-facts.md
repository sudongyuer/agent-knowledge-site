---
title: 卡住或事关重大的问题，从核实过的事实出发重新推：列出所有信念并标「事实 / 假设」，拆掉最关键的假设，只用事实给出三个方案，再设计最便宜的证伪测试
category: 方案评审
tags:
- 方案评审
- 找根因
- 需求对齐
author: 陈成（GitHub sorrycc，@chenchengpro），sorrycc/skills 的 first-principles skill，2026-12-19 新增
source_url: https://github.com/sorrycc/skills/blob/master/skills/first-principles/SKILL.md
date: '2026-12-21'
id: cc-first-principles-checked-facts
status: active
---


## 解决什么问题
一个问题卡住了、决定很大且难以撤回，或者「大家都这么做但没人说得清为什么」时用。它不让 agent 照抄现成做法，而是先把关于这个问题的所有信念列出来，区分哪些是这次真的核实过的事实、哪些只是假设，再拆掉影响最大的假设，最后只用事实推出三个不同方案，并设计一个最便宜的测试去检验最优方案最依赖的那个信念。

和 [kz-root-cause-first-principles](kz-root-cause-first-principles.md) 都叫「第一性原理」，但用法不同：那条是一句短指令，用来查 bug 的根因再修；这条是一套完整的决策流程，面向方案和取舍，而且明确说日常问题直接给常规答案就停。和 [kz-challenge-problem-definition](kz-challenge-problem-definition.md) 也有交集（都质疑前提），那条更短，重点是指出「你可能问错了问题」。

## Prompt
原文（skill 正文，英文；`$ARGUMENTS` 是调用时传入的问题）：
```text
Solve this problem from first principles, not by copying how others handle it: $ARGUMENTS

If it's an everyday problem where the usual answer works, say so, give the usual answer, and stop. Dig only when the problem is stuck, the decision is big and hard to undo, or everyone does it one way and nobody can say why.

1. State the real goal in one sentence that names no solution: "a hole in the wall", not "a drill".
2. List everything believed about the problem, one belief per line, including what the question itself takes for granted. Mark each one fact or assumption. A fact is something checked in this session: read the code, ran it, measured it, or found a primary source. "Everyone does it" and "it's always been done this way" are assumptions. When only I can confirm a belief (my goals, constraints, numbers), ask me with AskUserQuestion, batching the questions.
3. Break the assumptions that carry the most weight. Put each one through five questions: How do I know it's true? Where did it come from? Who gains if I believe it? What would prove it wrong? What would I do if it weren't true? For a problem that keeps recurring, ask why until you reach a cause you can change directly. For a limit that's "just how it's done", find who set it and why, and drop it if the reason no longer applies.
4. Split the problem into parts and price each in time, money or effort; the costliest part is often not the one expected. Work out the smallest version that would still meet the goal, and name the gap between it and how it's done now.
5. Using only the facts, build three different solutions. Look at how others do it only after that.
6. Find the one belief the best option depends on most, and design the cheapest test that could prove it wrong before anyone commits. Run it if you can.

Write in plain words. Where a step needs jargon to explain, it isn't broken down far enough yet, so go back.

Finish with: the goal; a table of each belief, fact or assumption, and how it was checked; the assumptions that fell and what replaced them; the three options with trade-offs; your pick and why; and the test to run before committing.
```
中文大意：从第一性原理解决这个问题，不要照抄别人的做法：[问题]。如果是常规办法就能解决的日常问题，直接说明并给出常规答案，然后停止。只有在问题卡住、决定重大且难以撤回、或者大家都这么做却没人说得清为什么时，才深入挖。①用一句不包含解决方案的话写出真正的目标：「墙上要有个洞」，而不是「要一把电钻」。②把关于这个问题的所有信念逐行列出，包括问题本身默认成立的东西，每条标成事实或假设。事实是本次会话里核实过的：读了代码、跑过、测量过，或找到一手来源。「大家都这么做」「一直都是这样做的」属于假设。只有我能确认的信念（我的目标、约束、数字），把问题合并起来问我。③拆掉影响最大的假设，每条过五个问题：我怎么知道它是真的？它从哪来？谁会因为我相信它而受益？什么能证明它错了？如果它不成立我会怎么做？反复出现的问题，一直追问为什么，直到找到能直接改变的原因；对「本来就这样」的限制，找出是谁定的、为什么，理由不再成立就丢掉。④把问题拆成几部分，分别估算时间、金钱或精力成本，最贵的部分往往不是预想的那个。想出仍能达成目标的最小版本，并指出它和现在做法之间的差距。⑤只用事实构造三个不同的方案，之后再去看别人怎么做。⑥找出最优方案最依赖的那个信念，设计一个在投入之前就能证明它错的最便宜的测试，能跑就跑。用平实的话写；哪一步需要靠术语才能解释，说明还没拆够，回去重拆。最后给出：目标；每个信念、是事实还是假设、如何核实的表格；被推翻的假设及替代它的认识；三个方案及取舍；你的选择和理由；投入前要做的测试。

不用 skill 时，把上面原文里的 `$ARGUMENTS` 换成你的问题，直接发给 agent 即可。

## 已知坑 & 评论区改进
- skill 自己写了适用范围：日常问题别用，直接给常规答案就停。这和库里评论区对卡兹克第 3、6 条的提醒一致：小改动别上重流程。
- 本库提醒：第 2 步把「事实」限定为本次会话里核实过的东西，这一条是防止 agent 把记忆里的常识当成已核实事实的关键，别删。
- 本库提醒：这个 skill 设置了 `disable-model-invocation: true`，要手动输入 /first-principles 调用。本周没有找到这个 skill 的评论区讨论。

## 来源
- [sorrycc/skills：first-principles/SKILL.md](https://github.com/sorrycc/skills/blob/master/skills/first-principles/SKILL.md)

## 标签
方案评审、找根因、需求对齐
