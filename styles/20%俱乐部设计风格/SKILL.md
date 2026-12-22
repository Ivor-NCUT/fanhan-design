---
name: 20percent-club-design-style
description: 「20%俱乐部设计风格」——使用 extract-taste 提炼的真实代码品味画布。以暖白网格纸底、纯黑大圆角面板、五色高饱和几何玩具与 Chivo 900 粗黑展示字为核心，适用于品牌宣言页、社群招募长页、活动站点与高反差编辑型落地页。
---

# 20%俱乐部设计风格

本风格由 [`Ivor-NCUT/20percent-club-poster`](https://github.com/Ivor-NCUT/20percent-club-poster) 视觉重塑版通过 [`extract-taste`](https://github.com/ibelick/skills/tree/main/skills/extract-taste) 方法提炼而成。风格真理不在抽象形容词里，而在可运行、可测量、可复用代码的品味画布中：

- **品味画布（核心源文件）**：[`taste/index.html`](taste/index.html)（含 `:root` 角色变量、规则头与 11 组真实组件样板；画布运行脚本 [`canvas.js`](taste/canvas.js) 与 [`annotate.js`](taste/annotate.js) 原样保留）。

## 使用本风格构建前的必读顺序

1. 先读取 [`taste/index.html`](taste/index.html) 的 `:root` 变量块与 `<body>` 顶部 `Feels / Rules / Swaps / Avoid` 规则头。
2. 再查看 `Palette`、`Fonts`、`Type scale` 与 `Signature` 四张基准画板，确认色面占比、字阶对比与首屏网格结构。
3. 按页面需要直接复用对应元素画板（`Controls`、`Card`、`Data`、`Typography`、`Components`、`Motion`）的 CSS 数值与交互状态。
4. 遇到源页面没有的新界面场景（如表单、弹窗、报名卡、设置面板）时，以 `Application` 画板的克制方式延展。
5. 所有新产出必须使用当前项目的原创文案、原创图形与已授权素材；不得沿用源站的个人照片、截图、二维码或品牌标识。

## 核心视觉语法速览

| 维度 | 实测规则 |
| --- | --- |
| 底色与明暗交替 | 暖白纸底 `#f6f6f4` 承载阅读，纯黑圆角大面板 `#0a0a0a`（`36px` 超椭圆圆角）制造强停顿与叙事转场 |
| 文字层级 | 浅底主墨 `#0a0a0a`、次级 `#5c5c55`；深底主白 `#f6f6f4`、次级 `#b9b9b2` |
| 五枚高饱和点缀色 | 钴蓝 `#1034fd`（重点词/链接焦点/主按钮悬停）、荧光绿 `#defb03`（暗底高亮/引用竖条/节奏圆）、珊瑚橙 `#ff5a36`（警示标签/几何块/列表圆点）、天蓝 `#5dc0fb`、翠绿 `#04b749` |
| 字体与字重 | `Chivo` 900 + 粗黑中文无衬线承担数字、大标题与宣言；`Noto Serif SC`（原版 macOS 为 `Songti SC`）仅用于首屏竖排题词、引用语与 `6%` 暗底水印 |
| 线条、圆角与阴影 | `1px` 低透明细线（`#0a0a0a` 8–12%，深底 `#2a2a2a`），章节顶线 `2px` 实黑；超椭圆圆角梯队 `12 / 20 / 24 / 28 / 36px`；**零投影**（依靠明暗色场与细线分层） |
| 留白与动效 | 章节间距约内部间距 3 倍（`clamp(96px, 12vw, 176px)`）；卡片微抬与圆点弹跳采用弹性曲线 `cubic-bezier(0.34, 1.56, 0.64, 1)`（400–450ms），并支持 `prefers-reduced-motion` |

## 本地预览与校验

- 直接在浏览器打开 `styles/20%俱乐部设计风格/taste/index.html` 可交互缩放、拖拽并单卡查看（`?solo=<id>`）。
- 后续若要继续贴近参考或演化自有分支，可使用 `extract-taste` / `refine-taste` 的 `measure.mjs check` 校验画布后再提交。
