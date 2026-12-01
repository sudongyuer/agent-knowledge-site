---
title: 「口味文件」taste.md：把技术栈偏好写成带置信度的一条条规则给 agent 读，React Native / Expo 版
category: 移动端
tags:
- 移动端
- 复盘沉淀
- 执行/交付
author: Fatih Kadir Akın（prompts.chat 站长 @f）; Fatih Kadir Akın（prompts.chat 站长 @f，Mobile
  App Release taste）; Fatih Kadir Akın（prompts.chat 站长 @f，Design System taste）
source_url: https://prompts.chat/prompts/cmvoygrib0007l8072m0qg0wx_react-native-app-taste
date: '2026-11-29'
id: pchat-react-native-taste
additional_sources:
- https://prompts.chat/prompts/cmwyoshay000pjn07vg5bmit0_mobile-app-release-taste
- https://prompts.chat/prompts/cmw1tjxb9000cl808x8314cqr_design-system-taste
variants:
- Mobile App Release taste（同作者）：移动端发版节奏、分阶段放量、崩溃率阈值自动暂停、OTA 只发合规小修
- Design System taste（同作者）：token 按用途命名、换主题只换语义 token 的值、组件里禁止写死数值并用 lint 拦
status: niche
---


## 解决什么问题
想让 agent 写代码时默认按你的技术栈习惯来（用 Expo Router 还是 React Navigation、状态放哪、列表用什么组件），又不想每次都重复交代时用。prompts.chat 有一个专门的「Taste」板块（站内说明："Tastes are single markdown files that define your coding style and preferences. They help AI coding agents learn how you write code"），每份是一个 markdown 文件：一行一条偏好，末尾标 `Confidence: 0.xx`（置信度，表示这条偏好有多硬）。站内列出 143 份，绝大多数由站长按技术栈批量发布，其中 React Native App taste 和你的 Expo 栈最贴近。

## Prompt
原文（React Native App taste 全文，英文）：
```markdown
# React Native App taste of a cross-platform mobile engineer
- Start new apps with Expo and the prebuild workflow instead of a bare React Native project, and eject only when a native module truly needs it. Confidence: 0.90
- Write everything in TypeScript with strict mode on, including navigation params and native module bindings. Confidence: 0.95
- Use Expo Router for file-based navigation and keep typed routes enabled so broken links fail at compile time. Confidence: 0.80
- Keep server state in TanStack Query and limit global client state to a small Zustand store for session and preferences. Confidence: 0.85
- Never store tokens in AsyncStorage; use expo-secure-store or the Keychain and Keystore for anything sensitive. Confidence: 0.95
- Render long lists with FlashList or a well-tuned FlatList with stable keys, never a ScrollView with map. Confidence: 0.90
- Run animations on the UI thread with Reanimated and gestures with react-native-gesture-handler, not the old Animated API. Confidence: 0.85
- Enable the New Architecture and Hermes by default and treat libraries that block it as tech debt. Confidence: 0.75
- Keep a single theme module for colors, spacing and typography, and support dark mode from the first screen. Confidence: 0.85
- Respect safe areas with react-native-safe-area-context instead of hardcoded padding for notches. Confidence: 0.90
- Put platform-specific code in .ios.tsx and .android.tsx files rather than scattering Platform.OS checks. Confidence: 0.70
- Ship JavaScript fixes through EAS Update with a runtime version policy, and use store releases for native changes. Confidence: 0.80
- Build and sign in CI with EAS Build so no release depends on a single laptop. Confidence: 0.85
- Test components with React Native Testing Library and query by role and text, not by testID first. Confidence: 0.80
- Cover the critical flows end to end with Maestro or Detox on real simulators in CI. Confidence: 0.75
- Add accessibilityLabel and accessibilityRole to every touchable and keep tap targets at least 44 points. Confidence: 0.90
- Handle offline as a normal state: show cached data, queue writes and retry when the connection returns. Confidence: 0.80
- Report crashes and JavaScript errors with Sentry including source maps for every release. Confidence: 0.85
- Optimize images with expo-image and caching instead of the default Image component. Confidence: 0.80
- Profile with the React Native DevTools before guessing at performance fixes. Confidence: 0.70
- Ask for permissions only at the moment a feature needs them, with a short explanation screen first. Confidence: 0.90
```
中文大意（节选几条）：新项目用 Expo + prebuild，只有原生模块确实需要时才 eject；全量 TypeScript strict；Expo Router 加类型化路由；服务端状态用 TanStack Query，全局客户端状态只放一个小 Zustand store；token 不存 AsyncStorage，用 expo-secure-store；长列表用 FlashList 或调好的 FlatList，不用 ScrollView + map；动画用 Reanimated 跑在 UI 线程；默认开新架构和 Hermes；一个主题模块管颜色、间距、字体，第一屏就支持深色模式；安全区用 react-native-safe-area-context；平台差异放 .ios.tsx / .android.tsx；JS 修复走 EAS Update（带 runtime version 策略），原生改动走商店；每个可点元素加 accessibilityLabel 和 accessibilityRole，点击区域至少 44pt；离线当作正常状态处理；权限在用到的那一刻再申请，并先给一屏说明。

变体 A（同作者 Mobile App Release taste，原文节选）：
```markdown
# Mobile App Release taste of a developer who ships iOS and Android apps on a calm, regular train
- Use staged rollouts: start at 1 to 5 percent on Google Play and use phased release on the App Store. Confidence: 0.90
- Define crash-free sessions and ANR thresholds up front and pause the rollout automatically when they are crossed. Confidence: 0.85
- Support a minimum-version check that can show a soft or forced update prompt for broken old versions. Confidence: 0.85
- Keep the backend compatible with at least the last few app versions, since users update slowly. Confidence: 0.90
- Use over-the-air JavaScript updates (for React Native or Expo) only for fixes that follow store rules, never to ship big features. Confidence: 0.75
```
中文大意：用分阶段放量（Google Play 从 1–5% 开始，App Store 用 phased release）；事先定好无崩溃会话率和 ANR 阈值，超了自动暂停放量；后端至少兼容最近几个 App 版本；做一个最低版本检查，可以弹软更新或强制更新；RN / Expo 的 OTA 热更新只用来发符合商店规则的修复，不发大功能。

变体 B（同作者 Design System taste，原文节选）：
```markdown
# Design System taste of a pragmatic design systems engineer
- Name tokens by purpose, such as color-text-muted or space-inset-md, not by raw value like gray-500 or 16px. Confidence: 0.85
- Support light and dark themes by swapping semantic token values, never by overriding individual component styles. Confidence: 0.90
- Keep the component API small: a few well-named variants and sizes beat dozens of boolean props. Confidence: 0.85
- Never hard-code colors, spacing or font sizes inside components; lint for raw values with Stylelint or an ESLint rule. Confidence: 0.85
```
中文大意：token 按用途命名（color-text-muted），不按取值命名（gray-500）；深浅色靠替换语义 token 的值来实现，不去逐个覆盖组件样式；组件里禁止写死颜色、间距和字号，用 Stylelint 或 ESLint 规则拦；组件 API 保持小，几个命名清楚的 variant 胜过一堆布尔属性。

## 已知坑 & 评论区改进
- **本库提醒：这些是站长按技术栈批量生成的「通用好习惯」，不是某个团队在用的规则。** 本库扫到的 138 份 taste 里有 135 份出自站长，几乎都是 2026 年 10–11 月集中发布的，格式、长度、口吻高度一致，站内几乎都是 0 票、0 评论；`Confidence` 数值也没有说明是怎么得出来的。标 niche，用法是当作「起草自己 taste 文件的清单」：逐条删改成你项目真实的选择，不要整份照搬。
- **本库提醒：和你项目已有的选择冲突的条目要删掉。** 例如 taste 里写的是 Zustand、Sentry、Maestro/Detox；如果项目用的是别的方案，留着这些条目只会让 agent 往错的方向改。改好的版本放进 CLAUDE.md / AGENTS.md 或单独的 `taste.md`，并在入口文件里引用它。
- **本库提醒**：写成文档的偏好仍然只是建议，必须遵守的（比如不许写死颜色、不许用 ScrollView 渲染长列表）要做成 lint 或 CI 检查，见 [emil-design-system-for-agents](emil-design-system-for-agents.md)、[kz-retro-to-rules](kz-retro-to-rules.md)。设计系统部分和 [expo-design-system-drift-audit](expo-design-system-drift-audit.md) 搭配：先体检，再把结论写进 taste。
- **本库提醒**：prompts.chat 的 GitHub 仓库里有 `.commandcode/taste/taste.md`，说明这个格式和 Command Code 这个工具有关；本库没有进一步核实格式的出处。

## 来源
- [React Native App taste（prompts.chat）](https://prompts.chat/prompts/cmvoygrib0007l8072m0qg0wx_react-native-app-taste) — Fatih Kadir Akın（@f）
- [Mobile App Release taste（prompts.chat）](https://prompts.chat/prompts/cmwyoshay000pjn07vg5bmit0_mobile-app-release-taste) — Fatih Kadir Akın（@f）
- [Design System taste（prompts.chat）](https://prompts.chat/prompts/cmw1tjxb9000cl808x8314cqr_design-system-taste) — Fatih Kadir Akın（@f）

## 标签
移动端、复盘沉淀、执行/交付
