---
title: 提示词要带点「妄想」：把目标拔高一个数量级，但每条都要能被客观验证
category: 需求对齐
tags:
- 需求对齐
- 性能
- 重构/降复杂度
- 验证/自审
author: lauren (@poteto)，2026-11-28; Dan McAteer (@daniel_mac8)，/be-delusional skill（受该帖启发）
source_url: https://x.com/poteto/status/2126754224843473374
date: '2026-11-29'
id: poteto-delusional-prompts
additional_sources:
- https://github.com/DannyMac180/skills/tree/main/be-delusional
variants:
- Cred (@CryptoCred)：别管人类团队要多久、别先做成缩水的 v1，直接给出完整大胆的终态和一次做成它要什么
- David K. Piano (@DavidKPiano)：把所有隐式状态机变成显式状态机，以便看懂代码并堵住整类 bug
- kaito (@cu30rry_)：几句「别客气、做 120/200 分、像一流专家一样再好 100 倍」的日文提示
status: active
---


## 解决什么问题
你给 agent 的目标太保守、它就只做一点点局部优化时用。lauren（@poteto）的说法是：your prompts should feel a little delusional（你的提示词要听起来有点「妄想」，也就是高到不太真的目标）。她给了四句可直接复制的例子：快 100 倍、删掉一半代码还不能坏、把修过的 bug 全做成属性测试（property test：不是只测某个例子，而是用随机输入反复检查一条必须永远成立的规则）、找出所有隐式不变量（invariant：代码里始终必须为真、但没写明也没检查的假设）并正式证明或找出反例。和 [anthropic-be-ambitious-scope](anthropic-be-ambitious-scope.md) 都在对抗「模型只做最小能交差的版本」，但那条是把要覆盖的状态（空/错/加载）列清楚；本条是把同一根轴上的目标拔高一个数量级，并且每条都带得上客观验收。

## Prompt
原文（英文，四句可按场景单用或一起用）：
```text
your prompts should feel a little delusional

• make this 100x faster
• delete half the codebase without breaking anything
• turn every bug we've ever fixed into a property test
• find all implicit invariants, formally prove them or find counterexamples
```
中文大意：让提示词带点妄想。把这个快 100 倍；删掉一半代码还不能弄坏任何东西；把我们修过的每一个 bug 都做成属性测试；找出所有隐式不变量，正式证明它们，或者找出反例。

通用套用版（本库整理，非原文；把评论区和 skill 里反复出现的「验证栏」补进去，`<metric>`、`<baseline>` 换成你的数字）：
```text
Make this 100x faster than the current baseline of <metric>: <baseline>.
Do not break any existing behavior: the full test suite must pass, and do not rewrite the benchmark to invent the speedup.
If 100x is physically or architecturally impossible, measure and prove the true ceiling, then stop there; do not fake the number.
```

同一思路的改写流程，来自 Dan McAteer（@daniel_mac8）的 `/be-delusional` skill（受该帖启发，不是 poteto 本人所写）。给它任何任务，它先简要回答这四问，再把提示词改写成可复制的一版，然后停下来等你确认，默认不直接开干：
1. The tame ceiling（当前请求其实在将就的保守目标，以及它会诱出的局部小改）。
2. The order-of-magnitude lever（同一根轴上的数量级杠杆，四选一或互相加强的两样：快/省 10–100 倍；激进删减 50%+ 代码或步骤；把整段历史或整个面系统化成自动化检查；穷尽证明或找出反例）。
3. The hard invariant（不能打破的硬约束，防止靠砍功能、漏边界或改测试来作弊）。
4. The proof bar（用什么客观测量、测试套件、diff 统计或反例搜索来证明成功；并写明 honest floor：若 10x–100x 撞上真实物理/算法/架构上限，要用证据证明天花板，而不是造假）。

改写后的提示词必须包含：数量级目标、用来对照的基线、不能违反的硬约束、验证标准（以及目标达不到时要证明真实天花板）。skill 原文还强调：Push the same axis by an order of magnitude; don't add scope.（沿同一根轴拔高一个数量级，不要加无关功能。）[skill 全文](https://github.com/DannyMac180/skills/blob/main/be-delusional/SKILL.md)

## 已知坑 & 评论区改进
- 评论区最一致的提醒：这四句能用，是因为每句都自带裁判。[@misselvexu](https://x.com/misselvexu/status/2126994972692086908) 原话：Every prompt on this list comes with its own referee: a benchmark, the existing tests, property tests, a proof or a counterexample. That's why "delusional" works here. Point the same ambition at a goal nobody can check, and you mostly get a bigger diff to review.（这张清单上的每句都自带裁判：基准测试、现有测试、属性测试、证明或反例。所以这里的「妄想」才有效。同样的野心如果对准一个没人能检查的目标，你多半只得到一份更大、等你审的 diff。）[@XgXg47735](https://x.com/XgXg47735/status/2126992011907518698)、[@jacklin_1202](https://x.com/jacklin_1202/status/2126760126581469689) 也是同一判断：缺的不是野心，是终点线。
- 先有能自动判定对错的机制，再提妄想目标。[@tekitoo_T_cher](https://x.com/tekitoo_T_cher/status/2127001685910257844) 验证：对一个慢实现说「测试不能坏，再快 10 倍」，测试全过，速度约 3600 倍；他的结论是，合否能自动判定，比指示本身有多大更重要。[@foyonaczy](https://x.com/foyonaczy/status/2126946349497135377) 原话：ambition goes in the prompt, safety lives in the oracle（野心写在提示词里，安全放在判定标准里）；测试不可信时，「删一半代码还不坏」是很吓人的指令。
- 防止 agent 靠改裁判作弊。[@ailinkmarket](https://x.com/ailinkmarket/status/2126994058623279293) 原话："Make it 100× faster" is a great prompt. "Show me the benchmark you didn't rewrite" is the follow-up.（「快 100 倍」是好提示；后续要补一句「把你没改写过的那份基准测试给我看」。）[@liamhberg](https://x.com/liamhberg/status/2126794976050954495) 提醒：没有确定的停止门禁时，agent 可能连测试套件一起删掉，再报告 Done。
- 到不了 100 倍也不算失败。skill 原文写：Even landing a third of the way to a 100x goal beats a 20% goal by an order of magnitude（即使只走到 100 倍目标的三分之一，也比 20% 的目标高出一个数量级）。[@referlearns](https://x.com/referlearns/status/2126795652680343855) 说只要求「再快点」，延迟降了 83.4%（约 6 倍），质量几乎没掉。
- 费 token、结果可能被拒或被编造。多条回复提到额度有限时不要这样用（如 [@soyank_76](https://x.com/soyank_76/status/2126999610434719975)）。两条高赞回复是截图玩笑：模型对「make this 100x faster」回 hell no（[@qflen00](https://x.com/qflen00/status/2126772887411704180)，约 1222 赞），另一条是粗鲁拒绝（[@motatoeshq](https://x.com/motatoeshq/status/2126894616515576225)）；当成段子即可，不能当成真实失败案例。
- [@CryptoCred](https://x.com/CryptoCred/status/2126995481259647427) 补充了一句可直接用的（英文）：
  ```text
  Ignore how long a human team would take or how they'd phase this into a watered-down v1. Show me the full, ambitious end-state and what it takes to build that directly.
  ```
  中文大意：别管人类团队要花多久，也别先做成缩水的第一版；直接给我完整、大胆的终态，以及一次性做成它需要什么。他还说，模型经常预估要几天几周，结果一小时就做完，说明它们并不清楚自己有多强。
- 同方向的其它可复制句子：[@DavidKPiano](https://x.com/DavidKPiano/status/2126778120820982070) 的 turn all implicit state machines into explicit state machines so I can actually understand what the code is doing & prevent entire classes of bugs（把所有隐式状态机变成显式的，好真正看懂代码在干什么，并堵住整类 bug）；[@meln1k](https://x.com/meln1k/status/2126999694543077763) 把第 4 句改成再写一个 DST oracle（确定性模拟测试里的判定器）来检查这些不变量；[@cu30rry_](https://x.com/cu30rry_/status/2126999613815353773) 另给三句日文：遠慮せずに本気を出してください / 100点でなく120点・200点の仕事をしてください / 一流のスペシャリストのように考え、今の100倍よくしてください（别客气，拿出真本事；别做 100 分，做 120、200 分；像一流专家那样思考，再好 100 倍）。
- 本库提醒：和已有的 [poteto-goal-process-interview](poteto-goal-process-interview.md) 不是同一条——那条是先采访你、对齐长期流程再执行；本条是把单次技术目标拔高并配上验证。
- 热度：原帖约 2.0 万赞、1.5 万收藏、约 680 条回复、333 条引用（2026-11-29 上午快照，美国西部时间）。本库未逐条读完全部回复和引用。

## 来源
- [lauren (@poteto)：your prompts should feel a little delusional](https://x.com/poteto/status/2126754224843473374)
- [Dan McAteer (@daniel_mac8)：/be-delusional skill](https://github.com/DannyMac180/skills/tree/main/be-delusional)（介绍帖：[X](https://x.com/daniel_mac8/status/2126853908005876195)）

## 标签
需求对齐, 性能, 重构/降复杂度, 验证/自审
