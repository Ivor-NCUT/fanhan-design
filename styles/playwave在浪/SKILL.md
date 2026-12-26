---
name: playwave-zailang-ppt-style
description: 「playwave 在浪」视觉风格与泛函 PPT 排版体系。尤其适用于 16:9 演讲稿、分享 PPT、在浪社区内容物料：尤加利绿 + 冷雾白 + 深林暮色五色体系，长虹玻璃竖棱、同心水波、2.5% 颗粒，绿墙/浅雾/深暮/白底苹果风卡片四种页面底的明暗节奏。含官方品牌指南参数、93 页实战 PPT 沉淀出的 CSS 设计系统、版式片段与完整可运行 HTML 模板。
---

# playwave 在浪 · 视觉风格与 PPT 排版

本风格有两层来源，都已落成可运行代码与结构化参数：

1. **品牌层**：官方《playwave 在浪品牌视觉指南 2026 / V1.0》（14 页）及品牌素材包参数。
   - 文字版规范摘要：[`references/brand-guide-digest.md`](references/brand-guide-digest.md)
   - 结构化参数 JSON（色值/RGB/对比度/字阶/网格/光影/玻璃水波/物料尺寸）：[`assets/playwave-brand-tokens.json`](assets/playwave-brand-tokens.json)
   - 官方官网 CSS Token（窗影/长虹/颗粒/磨砂玻璃）：[`assets/playwave-official-tokens.css`](assets/playwave-official-tokens.css)
2. **PPT 排版层**：泛函《业务经营者的 AI 实战指南｜playwave 在浪风格》93 页线上终稿沉淀下来的版式规则与完整源码。
   - 实测排版规则：[`references/ppt-layout-system.md`](references/ppt-layout-system.md)
   - 完整 93 页可运行 HTML 源码：[`../../assets/html-starters/playwave-ai-guide-deck/`](../../assets/html-starters/playwave-ai-guide-deck/)
   - 93 页逐页文案与排版描述：[`../../PPT文案/业务经营者的AI实战指南-逐页文案与排版描述.md`](../../PPT文案/业务经营者的AI实战指南-逐页文案与排版描述.md)

## 必读顺序

1. 品牌摘要 `references/brand-guide-digest.md` 与参数 `assets/playwave-brand-tokens.json`：五色、字体、光影三态、玻璃与水波、标志规则。
2. 排版规则 `references/ppt-layout-system.md`：画布、字阶、页面骨架、明暗节奏、每类页面怎么排。
3. 直接复用代码：
   - [`assets/design-system.css`](assets/design-system.css)：完整 `:root` 变量与 `.pw-*` / `.apple-*` / `.ak-*` 类（来自线上稿的真实 CSS）。
   - [`assets/playwave-official-tokens.css`](assets/playwave-official-tokens.css)：官网原版光影与玻璃 CSS Token。
   - [`assets/layout-snippets.html`](assets/layout-snippets.html)：六种高频页面的精简 HTML 片段。
   - [`../../assets/html-starters/playwave-ai-guide-deck/`](../../assets/html-starters/playwave-ai-guide-deck/)：93 页完整 HTML + `deck-stage.js` 舞台运行时，可直接复制整套或按页抽取。
4. **做 PPT 且用户没给文案时**，再读顶层 [`../../PPT文案/README.md`](../../PPT文案/README.md) 与 [`../../references/ppt-copy/README.md`](../../references/ppt-copy/README.md)：按泛函的文案风格与排版对应关系写。用户给了定稿文案就原样排版，不改字。

## 风格要点（一句话版）

- **底色**：白底读正文，冷雾 `#F4F7F6` 做过渡，深林 `#101916` 做停顿，尤加利绿 `#546F64` 做品牌主色与重点词。没有第六种强调色；警示只用赤陶/琥珀（`#9E473D` / `#C97D55`），且只在深底「错误 / 风险」处用。
- **字体**：英文与数字 `Plus Jakarta Sans`，中文首选苹方、备选 `Noto Sans SC`，代码与序号 `JetBrains Mono`。标题字重 600，字距收紧（`-0.02em` 到 `-0.03em`），正文 400。
- **形**：大圆角（壳 28px、卡 24px、小元素 16px），细线 `1px #DFE7E4`，柔影而不黑重；不要描边 + 重投影。
- **光**：深色与绿墙页必须有层次：渐变光斑 + 纹理层 + 长虹玻璃竖棱（`.pw-fluted-strip`）+ 同心水波（`.pw-ripples` SVG）+ 2.5% 颗粒（`.pw-grain`）。
- **标志**：右上角 `pw-mark`，浅底用深色标，深底/绿墙用白标；不描边、不发光、不加渐变，四周至少留 1 个「在浪」字高。
- **节奏**：93 页实测分布为 绿墙 2 / 深暮 30 / 浅雾 18 / 白底 43（按底色容器实测）。情绪页、章首页、金句页用深暮或浅雾整页铺满；信息页用白底卡片。**连续 7 页同一种底是错的**。

## 与其他风格的关系

- 这是**独立风格**，不要和「20%俱乐部」（粗黑框、网格纸底、五色玩具）混用。泛函 PPT 曾从后者整套换肤成在浪，换肤时必须清除 `club-*` 类与粗黑描边。
- 通用设计流程（Gate、素材链、审阅）仍走仓库根 `SKILL.md` 的执行框架；本目录只提供「在浪」的具体视觉与排版答案。

## 交付与检查

- 画布 1920×1080；一页一个 `<section class="ak-slide">`，放在 `<deck-stage width="1920" height="1080">` 里。完整运行时 `deck-stage.js` 已归档在 `assets/html-starters/playwave-ai-guide-deck/`。
- 交付前逐页渲染，检查：零溢出、标题不单字孤行、深色页文字对比 ≥ 4.5:1、同一页最多一种强调色。
- 背景纹理（`--tex-day` / `--tex-fluted` / `--tex-dusk`）与 `pw-mark` 标志 SVG 原件属于内部品牌素材包，不直接入公开仓；新项目从品牌指南交付包取，或先用本目录 CSS 内置渐变底与文字标 `playwave 在浪`。
