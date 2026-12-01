---
title: 浮层避让：菜单、气泡、提示、弹窗在窗口边缘、长内容、吸顶吸底栏旁边不被截断——先诊断成表，在组件里修根因
category: 设计
tags:
- 设计
- 交互细节
- 设计审查
- 找根因
- 范围控制
author: 枯白 Kubai（@Kubai087）; 枯白 Kubai（@Kubai087，同串 Prompt 回复）
source_url: https://x.com/Kubai087/status/2127034023092605166
date: '2026-11-30'
id: kubai-overlay-collision
additional_sources:
- https://x.com/Kubai087/status/2127034293885321653
status: active
---


## 解决什么问题
AI 生成的界面里，菜单在列表最后几行被窗口截掉、Tooltip 跑出屏幕、长弹窗把标题和按钮挤出去、浮层盖住吸顶栏或底部栏时用。枯白 Kubai《999 个小技巧》第 026 期「让浮层学会避让」，附了一条英文 prompt：先盘点每个浮层组件怎么定位、在哪些极端情况坏掉，追到组件里的根因，出表让你勾选，再改。
和 [kubai-overlay-kind-picker](kubai-overlay-kind-picker.md)（该用哪种浮层）配套：那条管「选哪种」，这条管「放在哪、怎么不被截断」。

术语：portal（传送门渲染）——把浮层渲染到页面最外层，避免被父容器的裁剪/滚动截断。flip / shift——空间不够时翻到另一侧 / 沿边平移进可见区域。Floating UI——常用的浮层定位库。

## Prompt
作者正文规则（中文原文）：
```text
1. 当菜单过长且超出视窗时，应使其翻转至另一方向。若菜单长度依然超出视窗高度，应使其容器渲染在视窗内，并设定好外边距，其内部内容滚动显示。唤起菜单后，若光标在菜单外滚动，应使菜单即刻淡出。
2. 当弹窗内容较多时，需始终保持标题行、底部操作行可见，只在弹窗中滚动显示内容。若内容经常较多，推荐使用抽屉代替弹窗——移动端建议直接使用通栏抽屉，自下而上延展内容。
3. 当 Tooltip 超出视窗外时，应使其翻转至另一方向。如果 Tooltip 存在箭头，可设置八个方向，基于距离边缘的距离动态选择。
4. 任意浮层，特别是 Tooltip，应该避开固定吸底和吸顶的元素容器。
```

原文 Prompt（英文，原样）：
```text
Check the overlay components my product already has (menus and dropdowns, popovers, tooltips, toasts and dialogs), find where each one breaks at the extremes (by an edge of the window, low on a long page, under a sticky header, above a fixed bottom bar, with long content), and fix the cause in the component, so every place that uses it gets the fix. Diagnose first, and change only what I approve. Work inside my code and components, and do not add a dependency without asking. Every value below is a default to start from.

0. Diagnose
- List each overlay component, where it is defined (my own, or a library: Floating UI, Radix, MUI, Ant Design), and how it is placed today: preferred side, offset, whether it flips, shifts or caps its height, what it measures against, whether it is rendered in a portal, and when it places itself again.
- Find what stays fixed on screen (sticky headers, bottom bars) and any clipping or scrolling container between an overlay and the window.
- Find the places where each one fails: the last rows of a long list, the right end of a header, inside a scrolling panel, a dialog with its longest content. Trace each failure to its cause in the component, not to the page it shows up on.

1. The room
- Every overlay stays inside the window less 16px on each side. In the page, also less the sticky header and any fixed bottom bar; modal layers cover the bars. Render overlays in a portal.
- Place it again on open, on scroll, on resize and when its own size changes, not once only.

2. Menus and dropdowns
- 8px from the trigger. When the preferred side has no room, flip to the other side, then shift along it into the room.
- When it is still too tall, cap it to the room and let it scroll inside.
- When the page scrolls while the pointer is outside the menu, fade it out and close it.
- With Floating UI: offset(8), flip, shift and size with padding 16, and autoUpdate.

3. Dialogs
- No taller than the window less 16px. The title bar and the button bar stay put; only the content between them scrolls, with a 1px line where it passes under them.
- Where the content is often long, suggest a side drawer on desktop and a full-width bottom sheet on phones, and ask me before changing.

4. Tooltips
- By an edge, flip to the opposite side or shift along it; the arrow keeps pointing at the trigger.
- With an arrow, choose among 8 placements (above, below, left, right and the four corners) by the room on each side.
- A tooltip that follows the pointer sits clear of the cursor, moves to its other side by an edge, and comes back only once the pointer is 24px further in.

5. Fixed bars
- No overlay, tooltips above all, covers a sticky header or a bottom bar. Toasts sit 16px above the bottom bar. An overlay whose trigger scrolls under the header hides with it.

6. Report and check
- Before changing anything, give me one table, one row per component: | Component | Used in | Today | Cases that fail | Cause | Fix | Values |. Ask me which rows to change.
- Afterwards, go back to every failing case and check that it opens whole, inside the room.
```
中文大意：检查产品里已有的浮层组件（菜单/下拉、气泡、提示、toast、弹窗），找出每个在极端情况下（贴窗口边、长页面底部、吸顶栏下、底部固定栏上、内容很长）怎么坏，在组件里修根因，让所有用到它的地方一起修好。先诊断，只改我批准的；在现有代码和组件里改，加依赖要先问。所有数值只是起点。0 诊断：列出每个组件的定义位置和当前定位方式、固定元素和裁剪容器、失败场景并追到根因。1 空间：浮层留在窗口内每边 16px，再扣掉吸顶/底部栏；用 portal；打开、滚动、缩放、自身尺寸变化时都重新定位。2 菜单：离触发器 8px，放不下先翻转再平移，还太高就限高内部滚动，指针在菜单外滚动页面时淡出关闭。3 弹窗：不超过窗口高减 16px，标题栏和按钮栏固定，只滚中间；内容常常很长时建议桌面用侧抽屉、手机用通栏底部抽屉，先问我。4 提示：贴边翻转或平移，箭头始终指向触发器；有箭头时在 8 个方位里按剩余空间选。5 固定栏：任何浮层不盖住吸顶栏和底部栏，toast 在底部栏上方 16px。6 报告：改之前给一张表（组件｜用在哪｜现状｜失败场景｜原因｜修法｜数值），问我改哪几行；改完回到每个失败场景确认能完整打开。

## 已知坑 & 评论区改进
- 评论区只有寒暄，暂无补充（2026-11-30 读）。
- **本库提醒（移动端）**：原 prompt 偏 Web（光标、hover、Floating UI）。RN / Expo 项目里「窗口」换成 safe area，「底部固定栏」包括 Tab Bar 和键盘；底部弹层用 sheet；去掉光标跟随那条。
- **本库提醒**：「在组件里修根因，而不是在出问题的页面打补丁」是这条最值钱的约束，和 [kz-root-cause-first-principles](kz-root-cause-first-principles.md) 一致。

## 来源
- [枯白 Kubai：999 Design Tips · 026 让浮层学会避让](https://x.com/Kubai087/status/2127034023092605166)，@Kubai087，2026-11-29
- [同串 Prompt 回复](https://x.com/Kubai087/status/2127034293885321653)，@Kubai087

## 标签
设计、交互细节、设计审查、找根因、范围控制
