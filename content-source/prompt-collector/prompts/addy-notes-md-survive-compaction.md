---
title: 长任务让 agent 边做边维护 NOTES.md（目标、决定及理由、试过不行的、下一步），上下文压缩后先回去读它；把「为什么不能改」的决定写进根 CLAUDE.md
category: 自主运行
tags:
- 自主运行
- 复盘沉淀
- 文档输出
author: Addy Osmani（@addyosmani，Anthropic Claude Code 团队），X 长文《How I use Claude Code to build apps》，2026-12-15
source_url: https://x.com/addyosmani/article/2132737146096353512
date: '2026-12-21'
id: addy-notes-md-survive-compaction
status: active
---


## 解决什么问题
长会话里对话变长后，Claude 会把前面的内容压成一份摘要再继续（compaction，上下文压缩；大白话：对话太长装不下时，自动把旧内容总结成短摘要）。摘要会丢掉细节。Addy 做了一个意外测试：一个没看过之前对话、只有游戏文件的新会话，几分钟内就能上手玩这个游戏；**它找不回来的是「为什么」**。比如游戏存档名叫 clawdmus，没人写过原因；如果有人觉得名字和游戏标题对不上就改掉，所有玩家已解锁的内容都会丢。

这条 prompt 让 agent 在长任务里把目标、决定和理由、失败的尝试、下一步写进 NOTES.md，压缩后先回去读它。

## Prompt
原文（Addy Osmani，英文；第二行是他自己项目里的例子，用时换成你项目里「看着奇怪但有原因」的决定）：
```text
On long tasks, keep a NOTES.md with the goal, what we decided and why, what didn't work, and what's next. Go read it after you compact.
Don't rename the clawdmus save key. Existing saves depend on it.
```
中文大意：长任务中维护一个 NOTES.md，写清目标、我们决定了什么以及为什么、哪些做法不行、下一步做什么。压缩之后先回去读它。不要改 clawdmus 这个存档键名，已有存档依赖它。

作者补充（原文）：根目录的 CLAUDE.md 在每次压缩后都会重新加载，所以值得在里面留一条这样的说明。这些笔记在转到云端会话、或者周一回来接着干时也有用。

通用版（本库整理，非原文）：
```text
这是一个长任务。请在仓库里维护 NOTES.md，随时更新：
- 目标
- 我们决定了什么，以及为什么这样决定（尤其是看起来奇怪、但改了会出事的地方）
- 试过但行不通的做法
- 下一步
每次上下文压缩之后，先重新读一遍 NOTES.md 再继续。
另外，把 [某个不能随便改的决定] 和它的原因写进根目录 CLAUDE.md，因为 CLAUDE.md 在压缩后会重新加载。
```

## 已知坑 & 评论区改进
- 作者提醒（原文）：有时一段弯路走得太远，没法撤销，那就丢掉这次的成果，让 Claude 把学到的写下来，带着更好的第一段需求开一个新会话。
- 作者建议（原文）：想一开始就少走弯路，旁支问题用 /btw 问，走偏了用 /rewind 撤回，而不是跟它争辩；也可以提前告诉它接下来要做什么，例如 `/compact keep the carving and camera decisions, the trailer is next`。
- 本库在这篇文章的回复区按相关度读了前 25 条，没有读到针对这条 prompt 的具体修正。
- 本库提醒：和 [anthropic-hard-rules-to-enforcement](anthropic-hard-rules-to-enforcement.md) 配合看：NOTES.md 解决「别忘了为什么」，真正不能破的规则仍然要交给 deny 规则、hook 或 CI。

## 来源
- [Addy Osmani：How I use Claude Code to build apps（X 长文，第 9 节 Let it compact）](https://x.com/addyosmani/article/2132737146096353512)

## 标签
自主运行、复盘沉淀、文档输出
