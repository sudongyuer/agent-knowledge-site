---
title: "别再手把手教强模型步骤：给高层结果、数据源和可量化指标，让它自己端到端迭代到达标"
category: 自主运行
tags:
- 自主运行
- 性能
- 执行/交付
author: "Boris Cherny（@bcherny，Claude Code 创始人）; Addy Osmani（claude.dev 官方博客）"
source_url: https://x.com/bcherny/status/2135821781680509089
date: '2026-12-28'
id: bcherny-outcome-over-steps-and-target
additional_sources:
- https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
variants:
- "Addy Osmani《Getting the most out of Opus 5.6》：有明确分数、失败测试或硬指标要打败时，把指标和验收方式给它，具体做法保持开放，别把步骤写死。"
status: active
---


## 解决什么问题
很多人还沿用一两年前用弱模型的习惯，把 prompt 写得像保姆清单（「第一步扫描哪、第二步写进 results.txt、第三步开子 agent 检查、第四步列出清单等我确认」）。Claude Code 创始人 Boris Cherny 在 2026-12-23 的 8 万赞年度总结长串里专门指出：对新一代强模型（如 Opus 5.6），过度规定步骤反而限制了它找更好解法的空间；只要给它**端到端自检能力 + 明确结果/量化指标**，直接像跟资深同事交办任务一样下指令，效果好得多。

## Prompt
原文（Boris Cherny，英文，反面 vs 正面示范）：
```text
# 过度规定步骤（Bad prompt）：
audit every unit test in tests/unit/ and run them 5 times to find flaky tests. record results in results.txt. then start a new agent to check each result. then give me the list so I can confirm and tell you which tests to fix.

# 给结果 + 数据源 + 彻底度 + 频率（Good prompt）：
fix the root causes for all our flakies. use the data from ci to find flakes. be exhaustive. do it weekly.
```

原文（Boris Cherny，量化性能优化目标，英文）：
```text
optimize 90th percentile ci time to be <5 mins, and keep tuning it weekly
```
```text
make it so when I click the blue button the page loads in <500ms. keep iterating and testing till you hit that
```

中文通用模板（本库整理，非原文）：
```text
目标：[写清最终要达成的结果或量化硬指标，例如：把 P90 CI 耗时压到 5 分钟以内 / 点击 XX 按钮到页面渲染完成 < 500ms / 彻底修掉所有偶发失败测试的根因]。
数据源 / 复现方式：[告诉它去哪拿真实数据，如 CI 历史日志、真机/模拟器、浏览器点击链路]。
要求：不要只做表面绕过，先测出当前基线，自己循环分析、改动、端到端实测，直到指标稳定达标，并附上改动前后的实测数据对比。
```

## 已知坑 & 评论区改进
- 作者前提（Boris Cherny 原串第 4、10 条）：这条写法**必须配合「给 agent 端到端验证手段」**（比如 iOS 模拟器、浏览器扩展、Docker 环境或专门的 `verify` skill）。没有真实测量工具就让它「优化到 <500ms」，它只能靠猜。
- Addy Osmani 补充（claude.dev 官方博客）：给 Opus 5.6 开放式大目标时，它会自动做更多自检，耗时可能变长；如果是小改动，反过来要明确告诉它「做到哪就可以停」，免得过度测试浪费时间。
- 本库提醒：不写死实现步骤，不等于不写**边界和底线**（比如不能删测试来提速、不能改公开 API 签名）。把「不能破的约束」和「要达成的指标」写清，把「怎么实现」留给它。

## 来源
- [Boris Cherny 长串：This is how I use Claude Code today](https://x.com/bcherny/status/2135821781680509089)（@bcherny，2026-12-23，约 8.3 万赞 / 17.1 万收藏）
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)（Addy Osmani，claude.dev，2026-12-21）

## 标签
自主运行、性能、执行/交付
