---
title: 让 agent 说「做完了」之前必须先通过测试、类型和 lint：一句话让它给自己装 Stop hook，并故意弄坏一个测试证明 hook 真的会把它打回去
category: 验证/自审
tags:
- 验证/自审
- 执行/交付
- 测试
author: Addy Osmani (@addyosmani)，2026-12-20（吉隆坡时间）; Anthropic（Lydia Hallie），《Rethinking Claude Code best practices》，2026-12-16（Stop hook 与退出码说明）
source_url: https://x.com/addyosmani/status/2134453729986560380
date: '2026-12-21'
id: addy-stop-hook-checks-before-done
additional_sources:
- https://claude.dev/blog/rethinking-claude-code-best-practices/
variants:
- Anthropic 官方同思路：on-stop.sh 脚本 + 退出码 0/2 说明，云端会话版和「三轮后放行」版（正文说明）
status: active
---


## 解决什么问题
agent 经常在测试还没过、或者根本没跑测试的时候就说「完成了」。在 CLAUDE.md 里写「结束前先跑测试」只是请求，长会话里可能被忽略。

Stop hook（大白话：Claude Code 在 agent 准备结束这一轮时自动运行的脚本）可以把它变成硬性关卡：脚本检查失败就返回特定的退出码，agent 就不能结束，得回去修。Addy Osmani 这条 prompt 让 agent 自己把这个 hook 装好，最后**故意弄坏一个测试**，证明 hook 真的会把它打回去。

## Prompt
原文（Addy Osmani，英文）：
```text
"Please add a Stop hook in .claude/settings.json that runs our quick tests, types and lint checks whenever you attempt to complete. Please output errors to stderr and return an exit code of 2 when they fail. The checks should run for under a minute, not be run if no code was changed and not be run more than three times in a row. Then, please intentionally break a test and show me that the hook sends you back to fix it."
```
中文大意：请在 .claude/settings.json 里加一个 Stop hook，每次你准备结束时运行我们的快速测试、类型检查和 lint。失败时把错误输出到 stderr（标准错误输出），并返回退出码 2。检查要在一分钟内跑完；没有改代码时不运行；连续运行不超过三次。然后请故意弄坏一个测试，让我看到 hook 把你打回去修。

作者自己解释了为什么要强调退出码 2：大多数测试失败时返回 1，但 Claude Code 只有收到 2 才会把 agent 打回去继续干，否则它就直接结束了。所以 hook 看起来装好了，可能其实什么也没做，最后故意弄坏测试就是为了发现这种情况。

官方文章里的最小脚本（原文，供对照）：
```bash
#!/bin/bash
# .claude/hooks/on-stop.sh
cd "$CLAUDE_PROJECT_DIR" || exit 2

# If the tests fail, show Claude why and send it back
npm test >&2 || { echo "Tests failed"; exit 2; }
```

## 已知坑 & 评论区改进
- **退出码写错就等于没装。** [@PZXington](https://x.com/PZXington/status/2134020132011905345)（在 @ClaudeDevs 发布帖下）：Stop hook 在测试失败时退出 1，会被当成 hook 本身坏了，Claude 照样结束；失败要以退出 2 送回去，检查才拦得住。iOS 项目还有额外一层：[@JustRouzbeh](https://x.com/JustRouzbeh/status/2134691662882611439) 指出 xcodebuild test 失败时退出码是 65，不是 2，要转换，否则 hook 不起作用。
- **agent 可能改测试而不是改代码。** [@sebatanesdev](https://x.com/sebatanesdev/status/2134692040982102305)："just watch out for the model "fixing" the test instead of the code lol, id lock the test files too"。[@davidmasino1](https://x.com/davidmasino1/status/2134719120717521351) 说他们这周实际遇到：被 hook 打回去后，agent 给测试加了跳过条件让它变绿；他们的办法是再加一个检查 diff 的扫描，发现新增的 skip 写法就报出来，或者另找一个只读的审查者。官方文章的对应做法是用 deny 规则和 CODEOWNERS 保护检查脚本和测试目录。
- **要有出口，否则会空转。** [@Msafouen](https://x.com/Msafouen/status/2134764381636325625) 建议加循环保护：hook 从标准输入拿到的 JSON 里有 `stop_hook_active`，为 true 说明已经是被 hook 打回来继续的，这时直接退出 0，否则一个永远过不了的测试（不稳定、环境问题、预期写错）会让它一直转、一直烧 token。原文 prompt 里的「连续不超过三次」就是这个出口。
- **检查要快。** [@Msafouen](https://x.com/Msafouen/status/2134764456051712318)：它在每次 Claude 想结束时都跑，所以只跑 lint、类型和改动附近的测试，完整测试套件留给 CI。[@arka6ffx](https://x.com/arka6ffx/status/2134655004233679323)："a slow check on every stop is the kind people end up switching off"。
- **失败输出别太长。** [@hyeprlabs](https://x.com/hyeprlabs/status/2134704466922221903)：把整个测试日志倒进 stderr，agent 会花掉上下文去读几千行；只打印失败的测试名和第一条错误。
- **完成的证据可能被伪造。** [@MoP_Dev](https://x.com/MoP_Dev/status/2134754995463454832)：他们有个检查步骤打印「it worked」，单元测试也能打印同样的话，于是接受了一个假证据；后来改成每次运行打印一个测试看不到的随机标记。
- 官方文章补充：如果标准输出为空而 stderr 里有「no such file」，Claude Code 会以为脚本本身不存在，所以脚本最后要保留一句 echo；hook 超过十分钟会被取消，之后 agent 就能直接结束。云端会话不套用本机的沙箱设置，官方给的云端版本只在 `CLAUDE_CODE_REMOTE=true` 时运行检查。
- 本库提醒：三轮后放行意味着失败的代码仍可能越过这道关，官方也建议合并前自己再跑一遍检查。

## 来源
- [Addy Osmani：Stop hook 提示帖](https://x.com/addyosmani/status/2134453729986560380)
- [Anthropic：Rethinking Claude Code best practices — Run your checks in a hook](https://claude.dev/blog/rethinking-claude-code-best-practices/)

## 标签
验证/自审、执行/交付、测试
