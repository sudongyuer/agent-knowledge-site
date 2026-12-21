---
title: 改代码之前，先让 agent 把「怎样才算做完」写成一小套验收测试，跑一遍看哪些现在失败，然后停下等你审
category: 需求对齐
tags:
- 需求对齐
- 验证/自审
- 测试
author: Anthropic（Lydia Hallie），《Rethinking Claude Code best practices》，2026-12-16
source_url: https://claude.dev/blog/rethinking-claude-code-best-practices/
date: '2026-12-21'
id: anthropic-acceptance-tests-before-code
variants:
- 同一篇文章的长任务 prompt.txt 模板：写清要做什么、为什么、不做什么，「scripts/check.sh 通过才算完成」，PR 里写清怎么测的、做了哪些决定、风险和怎么回滚，合并留给人（正文已收）
status: active
---


## 解决什么问题
让 agent 做一个改动（尤其是迁移、重构这类「看起来做完了、其实漏了一块」的活）时，它可能交回好几种都「看起来合理」的结果。官方文章举的例子：让它把登录认证迁到新接口，一次运行迁完了但旧接口还留着，另一次只迁了新登录，还有一次迁完把所有人都登出了。

这条的做法是：**动代码之前**，先让 agent 把「做完」的标准写成验收测试（acceptance tests，大白话：从用户角度检查结果对不对的测试，比如「迁移后大家不用重新登录」），你花几分钟审完这些测试，再让它开工。测试比最后整个改动短得多，审起来省力；之后哪次运行跑偏了，测试会先失败，它得自己换办法。

和 [cmt-freeze-acceptance-criteria](cmt-freeze-acceptance-criteria.md) 是同一思路的不同落法：那条把验收标准写成一份文字文件（ACCEPTANCE.md）并冻住；这条把标准直接写成**能跑的测试**，而且要求先看到测试在改之前失败。按去重规则第 3 条分开，互相参考。

## Prompt
原文（官方文章，英文）：
```text
We're going to [the change, and why]. Before we change any code, write the tests that tell us when it's done, and put them in [folder].
Focus on what could look fine and still be wrong, like [what you're worried about]. Test real flows from the outside, so any good solution passes. Where the behavior has to stay the same, run generated inputs through today's code and save the results to compare against later.
I'm going to read every test, so keep the set small. Show me which ones fail today and why, and then stop so I can review them.
```
中文大意：我们要做 [改动内容和原因]。改任何代码之前，先写出能告诉我们「什么时候算做完」的测试，放进 [文件夹]。重点覆盖那些看起来没问题、其实错了的情况，比如 [你担心的事]。从外部测真实流程，这样任何正确的实现都能通过。行为必须保持不变的地方，用自动生成的输入跑一遍现在的代码，把结果存下来，之后拿来对比。我会逐条读这些测试，所以数量要少。告诉我哪些测试现在就失败、为什么失败，然后停下，等我审。

通用版（本库整理，非原文；把官方后续步骤并进来，不绑定 Claude Code）：
```text
我们要做 [改动内容和原因]。改任何代码之前，先写出能判断「做完了没有」的验收测试，放进 [文件夹]。
- 重点覆盖「看起来没问题、其实错了」的情况，比如 [你担心的事]。
- 从外部测真实的用户流程，不要绑定某一种实现方式。
- 行为必须保持不变的地方，用自动生成的输入跑现在的代码，把结果存下来作为对照。
- 测试数量要少，我会逐条读。
写完后运行一遍，告诉我哪些测试现在失败、为什么，然后停下等我审。
我确认并提交这些测试之后再开始改代码。改的过程中不要修改这些测试；如果觉得某条测试本身写错了，停下来告诉我。
```

**变体：长任务的 prompt 模板（同一篇文章原文）**
```text
[What needs to happen, why, and what's out of scope.]
You're done when scripts/check.sh passes, including the tests in [folder]. Those tests check the work, so solve the real problem and not just the cases they cover.
I won't be around, so make the small decisions yourself and commit as you go. If you can't reach something you need or a test looks wrong, push what you have and tell me what's blocking you.
Open a PR with how you tested it and the output, the decisions you made, the risk, and how to revert it. Leave the merge to me.
```
中文大意：[要做什么、为什么、哪些不做。] scripts/check.sh（项目里统一跑检查的脚本）通过、包括 [文件夹] 里的测试通过，才算完成。这些测试是用来检查工作的，所以要解决真正的问题，而不是只照顾测试覆盖到的情况。我不在旁边，小决定你自己做，边做边提交。如果你拿不到需要的东西，或者觉得某条测试不对，把已有的改动推上去，告诉我卡在哪里。开一个 PR（合并请求），写清你怎么测的和输出、你做了哪些决定、有什么风险、怎么回滚。合并留给人来做。

## 已知坑 & 评论区改进
- **官方提醒：审完测试后要防止 agent 改测试。** 文章建议提交测试后，在 deny 列表里加一条类似 `Edit(/tests/acceptance/**)` 的规则，让它不能改测试来让测试通过；但沙箱设置不会带到云端会话，所以合并前要对这个文件夹跑一次 `git diff` 对照你提交的版本。（deny 规则：写在设置里、由工具强制禁止某类操作的规则。）
- **官方提醒：单元测试可能全过，功能却是坏的。** 文章推荐更难糊弄的三类：端到端测试（走一遍真实流程）、性质测试（自动生成大量输入，检验一条永远该成立的性质）、对比测试（同一输入分别给新旧代码，比较输出，适合迁移）。
- **官方提醒：长会话里写在对话中的约束可能丢失。** 文章说你在对话里讲的「没看过之前别推送」这类边界，经过一次上下文压缩（compaction）后可能就不在了，所以真正不能破的规则要落到 deny 规则、hook 或 CI 上。
- 本库提醒：agent 自己写测试、自己写实现，两边可能朝同一个错误方向理解需求（Addy Osmani 本周的《Testing for coding agents》举的例子：把「超过 $100 打折」理解成「$100 及以上」，代码和测试一起写错，测试照样通过）。所以这一步的价值主要在「你亲自读一遍测试」，别跳过审阅。
- 本库提醒：「从外部测真实流程」这句很关键，否则测试可能绑死在某一种实现上，换个正确写法就失败。

## 来源
- [Anthropic：Rethinking Claude Code best practices（Lydia Hallie，2026-12-16）](https://claude.dev/blog/rethinking-claude-code-best-practices/)
- [Claude Devs 发布帖](https://x.com/ClaudeDevs/status/2133677663692947473)

## 标签
需求对齐、验证/自审、测试
