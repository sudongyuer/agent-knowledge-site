---
title: 把规则文件里的「硬规则」挑出来，逐条判断该交给 deny 规则、hook 还是 CI 强制执行，先只出清单
category: 复盘沉淀
tags:
- 复盘沉淀
- 范围控制
- 验证/自审
author: Anthropic（Lydia Hallie），《Rethinking Claude Code best practices》，2026-12-16
source_url: https://claude.dev/blog/rethinking-claude-code-best-practices/
date: '2026-12-21'
id: anthropic-hard-rules-to-enforcement
variants:
- 同一篇文章：列出项目里收不回来的命令（发布、部署、删数据），每条提议一条 deny 规则，并指出哪些别的写法匹配不上这条规则（正文已收）
status: active
---


## 解决什么问题
CLAUDE.md、AGENTS.md、skills 里写了不少「永远不要」「必须」之类的硬规则，但这些话终究靠模型自觉，长会话里还可能在上下文压缩后被忘掉。官方文章的说法：CLAUDE.md 里的 never / always 仍然取决于模型；如果一条规则真的不能破，它应该变成 deny 规则、hook 或 CI 检查（deny 规则：工具层面直接禁止某类操作；hook：在特定时刻自动运行的脚本；CI：每次提交或开 PR 时自动跑的检查）。

这条 prompt 让 agent 把所有硬规则列出来，逐条判断能不能交给这些「确定性」机制，哪些需要判断、只能留在文字里，**先只给清单，不动手改**。

和 [anthropic-prompt-audit-dated-patterns](anthropic-prompt-audit-dated-patterns.md) 互补：那条找「为老模型写的过时规则」并建议删改；这条不管过不过时，只管「必须遵守的规则有没有被真正强制」。和 [poteto-agent-text-to-code-audit](poteto-agent-text-to-code-audit.md) 也相近，但 poteto 那条范围更广（能写成代码、类型、lint、测试的都换掉，再用消融实验决定留不留），本条只针对硬规则和权限/拦截机制。

## Prompt
原文（官方文章，英文）：
```text
I want to enforce my hard rules. Go through my CLAUDE.md files, rules, skills and subagents, and list every hard rule, like the lines that say never, always, must or don't.
For each one, tell me if it could be a deny rule, a hook or a CI check, or if it needs judgment and should stay. If it only counts for one skill or subagent, say so, because a deny rule counts all the time. Keep one plain sentence in CLAUDE.md too, because auto mode and Project threads read it. Just give me the list for now.
```
中文大意：我想让我的硬规则真正被执行。检查我的 CLAUDE.md 文件、rules、skills 和子 agent 定义，列出每一条硬规则，比如写着 never、always、must 或 don't 的句子。对每一条，告诉我它能不能做成 deny 规则、hook 或 CI 检查，还是需要判断、应该保留。如果它只对某一个 skill 或子 agent 生效，要说明，因为 deny 规则是一直生效的。CLAUDE.md 里也保留一句平实的话，因为自动模式（auto mode）和 Project 线程会读它。现在只给我清单。

**变体：找出收不回来的命令（同一篇文章原文）**
```text
Go through our scripts, CI config and README, and list the commands that can't be undone here, so anything that publishes, deploys or deletes data. For each one, propose a deny rule for .claude/settings.json and tell me which other ways to run it wouldn't match. Don't run any of them, and leave my .env files closed. Just give me the list for now.
```
中文大意：检查我们的脚本、CI 配置和 README，列出这里收不回来的命令，也就是任何会发布、部署或删除数据的命令。对每一条，提议一条写进 .claude/settings.json 的 deny 规则，并告诉我还有哪些执行方式不会被这条规则匹配到。不要运行其中任何一条，也不要打开我的 .env 文件。现在只给我清单。

## 已知坑 & 评论区改进
- **官方提醒：deny 规则是一直生效的。** 所以只在某个 skill 或子 agent 里成立的规则，不适合直接做成 deny 规则，原文专门要求标出来。
- **官方提醒：别把规则从 CLAUDE.md 里删干净。** 原文要求保留一句平实的话，因为 auto mode（由另一个模型判断命令是否安全的权限模式）和 Project 线程会读 CLAUDE.md。
- **官方提醒：Bash 类 deny 规则只看命令文本。** 文章举例：`Bash(git checkout -- *)` 能拦住 `git checkout -- .`，但拦不住 `git checkout .` 或 `sh -c 'git checkout -- .'`，效果却一样。变体里「告诉我哪些别的写法匹配不上」就是为了这个。
- **官方判断标准：** 一条规则要不要变成硬性机制，看「如果 Claude 错一次，能不能撤回」：写错代码可以回滚；丢掉未提交的改动、读到密钥进了对话记录，就撤不回。
- 本库在 @ClaudeDevs 发布帖（约 481 条回复）的评论区按相关度读了前 25 条，没有读到针对这条 prompt 的具体修正。

## 来源
- [Anthropic：Rethinking Claude Code best practices（Lydia Hallie，2026-12-16）](https://claude.dev/blog/rethinking-claude-code-best-practices/)
- [Claude Devs 发布帖](https://x.com/ClaudeDevs/status/2133677663692947473)

## 标签
复盘沉淀、范围控制、验证/自审
