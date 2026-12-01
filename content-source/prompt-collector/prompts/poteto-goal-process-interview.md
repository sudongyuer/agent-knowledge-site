---
title: 自动化任何事：先让 agent 采访你定目标，再口述流程、复述确认，最后补“你没告诉我的决策”
category: 需求对齐
tags:
- 需求对齐
- 运营
- 自主运行
author: lauren (@poteto)，文章《Automate Anything with Grok Bot》，2026-11-18
source_url: https://x.com/poteto/status/2123159537016533493
date: '2026-11-23'
id: poteto-goal-process-interview
status: active
---


## 解决什么问题
想把一件重复的事（排预约、整理反馈、做周会材料……）交给 agent 长期做，但不知道怎么交代。这篇文章把它拆成“目标 + 流程”两步，给了四句可直接复制的话：定目标、交代流程并要求先复述、让 agent 反过来问你漏了什么、事后复盘改进。不限于写代码，适合运营/日常事务；原文以 Grok Bot 产品为例，同样的话换到别的 agent 也能用。

## Prompt
以下均为原文引用（英文），按使用顺序；`<goal>`、`<process>` 换成你自己的内容。

1）交代目标：
```text
Hi Potato, this is the goal I want you to be responsible for: <goal>. Pick out a name and picture for yourself based on it.
```
（Potato 是文中给 bot 起的占位名，换成你的 agent 名字；命名取图那句可删。）

2）说不清目标时，让它采访你：
```text
Hi Potato, I'd like you to be responsible for a goal, but I'm not sure how to best describe it. Can you ask me some questions and interview me until we have a goal that I'm happy with?
```

3）口述流程（文中建议用语音输入讲一大段，别整理），并要求它先复述、先别执行：
```text
Potato, this is how I usually do this goal myself: <process>

I want you to think about how you can take this over completely from me. Before you begin, restate what you think my goal and process is in simple English so I can give you feedback and confirm it. I don't want you to start executing on this yet, let's focus on getting the process planned first.
```

4）让它对照目标优化流程：
```text
Review our process against my original goal, and if you see a way to make it better or more efficient, let me know.
```

5）让它反过来问你漏了什么（一次一个问题）：
```text
Potato, help me figure out what I haven't told you about this process yet. Ask me questions about how I make decisions, where I get my information, how I check the work, and when you should ask me for help. Ask one question at a time, then walk me through a few examples so I can give you feedback before we automate this.
```

文中建议口述流程时覆盖的六项（原文要点，中文概括）：你平时的步骤；你留意什么；用哪些应用和工具；怎么检查做对了；信息从哪来（邮件、Slack/Teams、工单、网站）；反馈从哪来（客户评价、同事反馈）。

## 已知坑 & 评论区改进
- 原文提醒：别把“流程”当“目标”——目标不是“填表单/发邮件”，那只是步骤；先想最终为了什么（增收或降本）。
- 原文提醒：任务没“做完”的标准要写清，例如发了邮件不等于预约成功，要保存正确并给客户确认；两个来源冲突时（邮件 vs 预订系统）要说明信谁；信息没到齐时让它记着以便之后接着做，避免重复创建。
- 原文提醒：先用几个真实例子（包括出过错的）让它试答再纠正，不必一开始穷尽所有情况。
- 不同看法（中文转述，评论区之外的引用帖）：@dotey 引用这篇文章，说他和作者的做法有点不同——作者把更多功夫花在“教 agent 做事”上，他认为（后半句原帖被截断，本库未读全）。见 [@dotey 2026-11-20](https://x.com/dotey/status/2123667995570413718)。
- 本库未读到这篇文章评论区的具体修正（回复约 1.2k 条，本次未翻）。
- 本库提醒：第 3 条的“先复述、先别执行”与 [kz-clarify-then-three-options](kz-clarify-then-three-options.md)、[cc-analyze-before-implement](cc-analyze-before-implement.md) 同一思路，但它面向“长期交给 agent 的任务”，且多了“让 agent 采访你”和“补漏决策”两步，所以单独收。
- 热度：该文 X 上约 1.75 万赞、3.2 万收藏（2026-11-23 快照）。

## 来源
- [lauren (@poteto)：Automate Anything with Grok Bot（X Article）](https://x.com/poteto/status/2123159537016533493)

## 标签
需求对齐, 运营, 自主运行
