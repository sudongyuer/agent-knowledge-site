---
title: 消灭布局偏移：慢网、禁缓存、手机和桌面两种宽度逐页加载，记录每一次「内容跳动」，修根因而不是遮掩，每处修复给前后对比录屏
category: 设计
tags:
- 设计
- 交互细节
- 设计审查
- 验证/自审
- UI
author: Emil Kowalski (@emilkowalski)，2026-12-02（吉隆坡时间）; Emil Kowalski，/fix-layout-shift skill（在这条 prompt 基础上扩写）; 枯白 Kubai（@Kubai087），999 Design Tips · 028; 枯白 Kubai（@Kubai087，同串 Prompt 回复）
source_url: https://x.com/emilkowalski/status/2127799873571336547
date: '2026-12-07'
id: emil-fix-layout-shift
additional_sources:
- https://github.com/emilkowalski/skills/tree/main/skills/fix-layout-shift
- https://x.com/Kubai087/status/2128290620401697210
- https://x.com/Kubai087/status/2128294096821481956
variants:
- 枯白 Kubai（@Kubai087）999 Design Tips 028：长版改造 prompt，按 10 类场景排查，先给一行一处的诊断表，只改我批准的行
status: active
---


## 解决什么问题
界面里的东西出现后又被挤动时用：字体、图片或数据晚到把文字顶走，按钮在你点下去前一刻挪开，数字从 9 变 10 时整行变宽，表单报错把提交按钮往下推。这叫布局偏移（layout shift）；网页上有个对应指标 CLS（Cumulative Layout Shift，累计布局偏移分数，Google 的网页体验指标，一般要求小于 0.1）。开发者自己很难看到，因为本机缓存是热的、网速快、字体装在本地。Emil 的做法是让 agent 扮演慢网用户逐页加载，把每次跳动记下来，修原因，再录屏证明修好了。

和 [kubai-loading-states-audit](kubai-loading-states-audit.md)（每处等待该用哪种加载形态）、[kubai-overlay-collision](kubai-overlay-collision.md)（浮层避让）是同一类「先诊断、再修根因」的界面体检，本条只管「东西被挤动」。

## Prompt
原文（Emil Kowalski，英文，原样；他说这是自己常跑的一条）：
```text
Load every page in my app with a slow connection and cache disabled, at mobile and desktop widths.

Record every layout shift: content that jumps when fonts, images, or data arrive, buttons that move right before you click them, text that changes width when a number updates.

Then click through the main flows and check for shifts after interaction too, not just on load. Fix the cause of each one, not the symptom. Reserve space, set dimensions, use tabular numbers, and keep skeletons the same size as the content they stand in for.

Record a before and after video of every fix so I can see the jump is gone, and send me a list of what you changed and why.
```
中文大意：用慢网、禁用缓存，在手机和桌面两种宽度下加载 app 的每个页面。记录每一次布局偏移：字体、图片或数据到达时跳动的内容，你点之前一刻挪开的按钮，数字更新时宽度变化的文字。然后把主要流程点一遍，交互之后的偏移也要查，不只是加载时。每处都修原因，不修表面：预留空间、写明尺寸、用等宽数字（tabular numbers：每个数字一样宽），骨架屏（加载时的灰色占位块）和它替代的内容一样大。每处修复都录前后对比视频，让我看到跳动没了，再给我一份改了什么、为什么改的清单。

Emil 第二天把它扩写成了 skill [/fix-layout-shift](https://github.com/emilkowalski/skills/tree/main/skills/fix-layout-shift)（[发布帖](https://x.com/emilkowalski/status/2128144147479708045)）。skill 里几条硬规则值得单独记住（原文摘录）：
- Slow, cold, and two widths, every time.（每次都要慢网、冷缓存、两种宽度；skill 里写的是手机 390px、桌面 1440px。）
- Fix the cause, not the symptom. … Never hide, fade, or delay content to mask a shift.（修原因不修表面，绝不用隐藏、淡入或延迟渲染来掩盖跳动。）
- Expected movement is not a shift.（用户自己触发、当下发生的移动，比如展开手风琴，不算偏移。）
- Measure, then look.（Layout Instability API 会漏掉 transform、跨域 iframe 里的内容、屏幕外的东西，测完还要看录像。）

### 变体：枯白 Kubai 的长版改造 prompt（999 Design Tips · 028）
同一思路、规定更细：先读产品，按媒体、加载内容、文字、数字、带状态的控件、表单、插入的 UI、页面本身 8 类找跳动；修法分 1a–1j；先给一张一行一处的表，只改你批准的行；最后逐项验收。英文原样：
```text
Remove layout shift from my product: every place where something already on screen moves after it has appeared, whether because something near it changed size, something was inserted before it, or a font or style arrived late. Text being read gets pushed away; the button about to be pressed moves out from under the pointer. The rule behind every fix is the same: an element takes the same room in every state it can be in (loading, loaded, empty, chosen, busy, done, with an error, translated, in another theme), and changes happen inside that room; where a size really has to change, it eases to the new size instead of jumping. Diagnose first, and change only what I approve.

Work only on my product, with what it already has. This is a change to my code, not a demo, a redesign or a new system:
- Fix things where they are built: in my shared components, styles and tokens first, so every use gets the fix, then in the screens that build their own.
- Use my own components, libraries and conventions (my image component, my skeletons, my button, my form field, my tabs, my toast, my design tokens). Use the platform (CSS, HTML attributes) before adding code.
- Do not add a dependency, a new component library, a skeleton system or a layout-shift monitor unless I ask. Do not change how anything looks or behaves once it has settled; change only how much room it takes while it changes.

0. Read the product first
Find what changes size or appears after the first paint, and what moves because of it. Look through, at least:
- Media: images, avatars, logos, thumbnails, background images, video and audio players, iframes and embeds (maps, social posts, payment and video widgets), ad slots, charts and canvases that size themselves after their data arrives, icons that load as images or fonts.
- Content that loads: lists, tables, grids and feeds; cards; search results and their counts; comment threads; dashboards' widgets; pages that render on the server and change on the client (hydration, feature flags, A/B tests, user-specific content); infinite scroll and "load more"; empty states that turn into content; skeletons and spinners that are replaced.
- Text: web fonts swapping in; translated strings longer than the original; labels that change ("Follow" / "Following", "Copy" / "Copied", "Show more" / "Show less"); relative times ("just now" / "2 minutes ago"); names and titles that load; text that turns bold or changes size when chosen or hovered; truncation that kicks in late.
- Numbers: prices and totals, counts and badges (9 becoming 10), likes and views, timers and countdowns, progress percentages, scores, stock or rate figures, chart axes and legends.
- Controls with states: buttons with loading, success or copied states; toggles such as follow, like, save and subscribe; tabs, segmented controls, navigation and filters marked by weight; dropdowns and selects whose label is the chosen option; chips and tags added or removed; steppers; accordions and "read more"; search fields that widen.
- Forms: validation errors, helper text, character counters, password-strength meters, success messages, fields that appear depending on another, autofill.
- Things inserted into the flow: cookie and consent banners, announcement bars, "new posts" bars, install prompts, toasts and alerts placed in the flow, sticky or hiding headers whose height changes, the on-screen keyboard on phones.
- The page itself: scrollbars appearing, scroll locking for dialogs, layout that changes after a font, a stylesheet or a script arrives, breakpoints decided by script, hover and focus styles that add borders or padding.
For each, note what triggers it and what moves. If the product runs in a browser, record a page load and the main flows with Chrome DevTools (Performance panel's Layout shifts track; Rendering > Layout shift regions, which flashes what moved) and note the worst ones and the page's CLS. Tell me in a few lines what you found.

1. Fixes, most common and most harmful first
a. Media. Give every img and video width and height attributes, or its box aspect-ratio and object-fit; give embeds, maps, players, charts and ad slots a fixed size or aspect-ratio before they load. Show my existing placeholder or skeleton in the reserved room (a pale surface, a slow light sweep, or a small blurred preview) and fade the content in over it. Avatars and logos keep their size whether the image loaded or a fallback shows.
b. Buttons and controls whose label or icon changes. Do not reserve the width of the longest label: the shorter ones would sit in empty room. While the control is busy (saving, sending, following), hold the width it had when pressed, set from its own measured width, and show only a spinner, centred, in place of the label; keep the height too. When it settles on a label of another length (Follow / Following, Save / Saved, Show more / Show less), measure the new label and ease the control's width to it over about 240ms on an ease-out, cross-fading the old label out and the new one in, so what sits beside it glides instead of jumping; with reduced motion, change at once. Controls that flip often (play/pause, like) use labels of about the same length, or change only icon and colour. Where a control's width changes, put it at the end of its row, next to free room, when the layout allows.
c. Messages under fields. Keep a line under each field that can show one: a hint when there is one, empty room otherwise, replaced by the error in the same place. Counters and strength meters have their room from the start. A message longer than its room wraps inside room planned for it, or goes in a tooltip. Fields that appear depending on another reveal with an animated height, not a jump.
d. Numbers. Give every number that changes, and every column of numbers, font-variant-numeric: tabular-nums. Where the number of digits can change (9% to 10%, 99+ badges, prices), give its box a min-width in ch for the longest value and right-align it when what follows must stay put. Badges keep one size from 1 to 99+.
e. Text marked by weight or size. Keep each tab, filter or nav item at its bold width: .tab { display: inline-grid; } .tab::after { content: attr(data-label); font-weight: 700; height: 0; visibility: hidden; overflow: hidden; }, or mark the chosen item with colour, a background, an underline or a variable font's grade instead. Hover and focus never add borders or padding that change size: use outline, box-shadow or a border that is always there but transparent.
f. Content that loads. Skeletons and placeholders match what replaces them: the same line heights, image ratios and number of rows, using my components in their loading state. Lists that update while being read keep the reader's position (overflow-anchor, or anchor the scroll on the item in view) and add new items at the end or behind a "show new" control. Empty states take about the room of the content that replaces them. What the server renders matches the first client render.
g. Inserted UI. Banners, cookie notices, "new posts" bars and toasts float over the content, or have their room reserved from the start, or are inserted only below what the reader can see. Sticky headers keep one height; if they shrink on scroll, the content does not move with them.
h. Fonts. Match the fallback to the web font with @font-face size-adjust, ascent-override, descent-override and line-gap-override (or the font tooling my framework already has), preload the main font, and use font-display: optional where a late font is not worth a jump.
i. Scrollbars and scroll locking. Use scrollbar-gutter: stable on scrolling elements (html for the page); when a dialog locks scrolling, keep the gutter so the page does not move sideways.
j. Movement that is meant. An accordion opening, a list item added or removed, toasts stacking: the elements around them should move, so animate that movement (height, grid rows or a transform) on my motion tokens instead of letting it jump.

2. Rules
- Decide every element's room from its largest state, not its first one; controls whose label changes are the exception (1b).
- Change size only on purpose, and animate it when it is on purpose.
- Use transforms and opacity for things that appear or move; they do not push other elements.
- Never switch an element between display: none and shown inside the flow without reserving its room.
- Check text against my longest translation, not only the language I write in.

3. The report
Before changing anything, give me one table, one row per jump:
| Where | Component | Triggered by | What moves, and how far | Fix (1a-1j) | Shared or local |
Then list the shared changes (in which components, styles or tokens) separately from the per-screen ones, and say what each shared change also fixes elsewhere. Ask me which rows to change, and change only those.

4. Check the result
- Throttle the network (Slow 4G) and the CPU, and reload each main page: nothing below an image, an embed, a font or loaded data moves when it arrives.
- Go through every tab bar, filter and navigation: nothing moves when another item is chosen or hovered.
- Watch every updating number: nothing beside it moves, including when the number gains a digit.
- Press every control that changes its label: it keeps its width while busy, and its neighbours glide, never jump, when the label changes.
- Submit every form with errors and with success: what is below stays put.
- Open and close dialogs and menus: the page does not move sideways.
- Try the longest translation and a narrow phone width.
- Each page's CLS is under 0.1. CLS leaves out shifts that come within half a second of a click or key press, so it does not show a button that widens when pressed, an error that appears on submit or a tab that grows when chosen, though they move what is under the pointer. Check those with Rendering > Layout shift regions on (the main flows should flash nothing) and by eye, one by one.
```
帖子正文的中文要点（枯白原话摘录）：按钮「进入加载状态时锁定当前宽度，只用加载图标替换文案」，「不要预留最长文案的宽度，以免短文案两侧留白」；表单「提示与报错共用输入框下方的同一行，并始终保留这一行的高度」；会变化的数字「使用等宽数字（tabular-nums）」；选中态「不应改变元素的宽度」。

两版怎么选（本库提醒）：想快速扫一遍、能接受 agent 直接改，用 Emil 的短版；产品大、怕它乱改共享组件，用枯白的长版（先出表、只改批准的行）。

## 已知坑 & 评论区改进
- **CLS 分数会漏掉点击后的跳动。** 枯白长版最后一条写明：CLS 不计入点击或按键后半秒内的偏移，所以按下变宽的按钮、提交时冒出的报错、选中变宽的 tab 都不会体现在分数里，要打开 DevTools 的 Rendering > Layout shift regions 逐个用眼看。
- **看是哪个元素动了，不只看分数；字体替换常是大头。** [@DarshanD3v](https://x.com/DarshanD3v/status/2128010911772258417)：在 Performance 面板里看是哪个元素动了；他的偏移大多来自网页字体替换，给备用字体的 font-face 加 size-adjust 比预留空间修好的更多。[@dev_faizan](https://x.com/dev_faizan/status/2128431023193297167)：大多数 CLS 回归只在冷缓存时出现，让 agent 同时报出偏移元素的选择器，修起来几乎是机械活。
- **补两个容易漏的场景。** [@Rachel_hkz](https://x.com/Rachel_hkz/status/2127991976226386039)（日文）：故意让表单报错，报错文字插入时提交按钮会移位，只查首次加载抓不到。[@MinWubr0p](https://x.com/MinWubr0p/status/2127948784239853697)：测滚动位置恢复，点返回后晚到的卡片会把目标挤走。
- **原生 App 一样有这问题。** [@VuNguyenDev](https://x.com/VuNguyenDev/status/2127923890429260200)：Mac 菜单栏里的计时器每秒跳一下，换成 monospacedDigit（SwiftUI 的等宽数字）才好。
- **「推开旁边内容的面板算不算？」**（[@lucasolsson](https://x.com/lucasolsson/status/2128059714034688485) 的提问，Emil 未回复）skill 的第 3 条规则给了答案：用户刚触发的移动不算偏移，但应该做成动画；枯白长版 1j 也要求这种「有意的移动」用动效过渡，不要跳。
- **会跑很久。** [@benjamin_ACD](https://x.com/benjamin_ACD/status/2127966782732304664)：claude says this will take 6 hours（Claude 说要 6 小时）。本库提醒：先限定 3–5 个主要页面和流程。
- 本库提醒（未实测）：Emil 的原文和 skill 都面向网页（浏览器限速、DevTools、CLS）。React Native / Expo 没有 CLS 和布局偏移面板，可以改成：在 iOS 模拟器用 Network Link Conditioner、在 Android 模拟器限速后录屏对比；数字用 `fontVariant: ['tabular-nums']`；图片给固定宽高或 `aspectRatio`；按钮加载态锁住宽度。
- skill 还规定：不让 agent 在聊天里要密码，也不让它往浏览器里输密码；需要登录的页面由你自己登录，脚本保存会话。

## 来源
- [Emil Kowalski：I hate layout shift, so here's a good prompt I run often](https://x.com/emilkowalski/status/2127799873571336547)，2026-12-02 吉隆坡时间
- [Emil Kowalski：/fix-layout-shift skill](https://github.com/emilkowalski/skills/tree/main/skills/fix-layout-shift)（[发布帖](https://x.com/emilkowalski/status/2128144147479708045)）
- [枯白 Kubai：999 Design Tips · 028 消除界面里的布局偏移](https://x.com/Kubai087/status/2128290620401697210)（[同串 Prompt](https://x.com/Kubai087/status/2128294096821481956)），2026-12-03 吉隆坡时间

## 标签
设计, 交互细节, 设计审查, 验证/自审, UI
