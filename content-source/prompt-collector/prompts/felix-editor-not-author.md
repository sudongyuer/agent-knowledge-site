---
title: 把 AI 当编辑，不当作者：先让它逼问你想说什么，再给 3–4 种结构，初稿自己写，最后新开会话让它当第一次读的读者挑刺
category: 文档输出
tags:
- 文档输出
- 需求对齐
- 验证/自审
author: Felix Rieseberg（Anthropic 工程经理，带过 Claude.ai、Cowork、Claude Code Desktop 的工程团队），2026-12-04; Felix Rieseberg (@felixrieseberg)，介绍帖; 宝玉 (@dotey)，中文转译与提示词模板
source_url: https://felixrieseberg.com/the-slop-machine-is-a-great-editor/
date: '2026-12-07'
id: felix-editor-not-author
additional_sources:
- https://x.com/felixrieseberg/status/2128930123604959707
- https://x.com/dotey/status/2129078824780378514
status: active
---


## 解决什么问题
要写一份 PRD、技术方案、复盘、博客或一封难写的信，让 AI 直接写出来却满篇「电梯音乐」（四平八稳、没有灵魂的套话）时用。Felix Rieseberg 的观点：今天的模型当作者一般，当编辑和思考陪练很强。他的流程是四步：先让 AI 逼你想清楚要说什么、写给谁、读完要他们做什么 → 让它给几种结构方案，不写正文 → 自己写一版「扔掉也不心疼」的初稿 → 新开一个会话，让 AI 像第一次读的读者一样挑毛病。文中说这些建议不限模型。

## Prompt
**提示词一：理清思路（原文，英文原样）**
```text
I want to write about [topic], but I don't know exactly what I'm trying to say. Help me understand my own thoughts, beliefs, and opinions. Regularly explain my own thoughts to me in your own words so I gain perspective on what I'm actually trying to say. Bring up perspectives I may have missed, and challenge me the way a skeptical reader would. Make sure we pin down who the audience is, why we want them to read our text, and what we'd like them to do. For now, don't write any prose for me.

Here's what I'm thinking: [word salad]
```
宝玉中文译版：
```text
我想写关于【主题】的内容，但我还不清楚自己到底想说什么。请帮我弄明白我自己的想法、立场和观点。时不时用你自己的话把我的想法复述给我，让我看清自己真正想表达什么。指出我可能忽略的角度，并像一个持怀疑态度的读者那样质疑我。一定要和我一起确定：读者是谁，为什么要让他们读这篇文章，我们希望他们读完做什么。现在先不要替我写任何正文。

我的想法是：【把零散的想法直接贴进来或口述】
```
（`[word salad]` 指你脑子里一团乱的想法，Felix 建议直接语音口述贴进去。）

**提示词二：给结构方案（原文）**
```text
I'm trying to articulate [my broader points]. Propose three to four structure options for this piece, each built on a different approach, like an inverted pyramid, a narrative, or problem and solution. For each one, give me a one-line outline per section and tell me what the reader should know or feel at the end of it. Don't write any prose yet.
```
宝玉中文译版：
```text
我想表达的是【你的主要观点】。请为这篇文章提出三到四种结构方案，每种用不同的思路，比如倒金字塔、讲故事、先提出问题再给出解决办法。每种方案里，每一部分用一句话列出大纲，并说明读者读完这一部分应该知道什么、有什么感受。先不要写正文。
```
（倒金字塔：最重要的信息放最前面，读者读到哪里停下都不会错过要点。）

**提示词三：新开会话当编辑。** 原文不是单独的 prompt 块，是 Felix 描述自己怎么问，下面按原文顺序摘句、没改字：
```text
Read my draft the way a first reader would: Where did you get lost? What do you think I'm claiming? Which paragraph would you skip? Where is the grammar odd, metaphors overused, or the flow just bad? Flag every hedge, every "very", every sentence that merely announces the next one.
```
宝玉整理成的中文模板：
```text
请像第一次读到这篇文章的读者一样读我的草稿，然后告诉我：你在哪里读迷糊了？你认为我在主张什么？你会跳过哪一段？哪里语法别扭、比喻用得太多，或者读起来不顺？把每一处含糊其辞的话、每一个“非常”、每一句只是在预告下一句的话都标出来。
```

**提示词四：局部改写（原文，Felix 说自己常用）**
```text
I don't like the flow here, can you give me five variations that are better?
```
（中文大意：这里读着不顺，给我五个更好的改写版本。只把那几句贴过去，不要让它通篇重写。）

## 已知坑 & 评论区改进
- **编辑这一步一定要新开会话。** Felix 原文：I recommend giving this task to a new session, one that was not involved in crafting the text itself.（交给一个没参与写这篇的新会话。）[@milhouscc](https://x.com/milhouscc/status/2129001444737200574) 补了原因：帮你搭论点的那个会话已经知道读者不知道的上下文，所以要另外检查纸面上到底写了什么。
- **初稿别外包。** Felix 不建议让模型写初稿：写初稿本身就是在想清楚自己的立场；文章越重要，他越少让 Claude 替他改写。他甚至先自己写大纲再问 AI，避免被它带偏。删减的标准借用 Stephen King：第二稿 = 第一稿减 10%。
- **告诉它哪些要保留。** [@jurlycat](https://x.com/jurlycat/status/2128936038760579188)：Telling them what to preserve makes the edits much sharper.（告诉它哪些要保留，改得会准很多。）[@veliorix](https://x.com/veliorix/status/2128954511154938156)：the move is never letting it rewrite. ask which sentences it would skip and why（诀窍是永远不让它重写，只问它会跳过哪几句、为什么。）
- **先给读者和目的。** [@GuillaumeRamare](https://x.com/GuillaumeRamare/status/2128982783548907864)：告诉模型谁会读、读完要做什么决定，这份简报就做了大部分工作；还可以让它读你的邮件或 Slack，学你的写法。
- **反对意见。** [@writesdavid](https://x.com/writesdavid/status/2128936139603976484)：better mechanics is not the same as finding your voice（写得更顺不等于找到了自己的声音）。[@wehdata](https://x.com/wehdata/status/2128960707219886160) 说自己整天用 Claude，它写不出一段连贯的话——这恰好是 Felix 不让它当作者的原因。
- 本库提醒：写 PRD 或技术方案时，提示词一里的「读者是谁、读完要他们做什么」最值钱，可以和 [kz-challenge-problem-definition](kz-challenge-problem-definition.md)（质疑问题定义）连着用。

## 来源
- [Felix Rieseberg：The slop machine is a great editor](https://felixrieseberg.com/the-slop-machine-is-a-great-editor/)，2026-12-04（[X 介绍帖](https://x.com/felixrieseberg/status/2128930123604959707)）
- [宝玉 (@dotey)：《垃圾内容制造机也可以是绝佳的文字编辑》转译与三段提示词模板](https://x.com/dotey/status/2129078824780378514)

## 标签
文档输出, 需求对齐, 验证/自审
