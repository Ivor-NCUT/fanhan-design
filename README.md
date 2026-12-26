# 泛函设计风格

本仓库是三仓 Context OS 的**视觉设计层**。跨仓发现入口为 [`context-os.json`](context-os.json) 和 [`AGENTS.md`](AGENTS.md)；当前个人与业务事实由私有 [all-about-fanhan](https://github.com/Ivor-NCUT/all-about-fanhan) 维护，写作规则由 [fanhan-content-style](https://github.com/Ivor-NCUT/fanhan-content-style) 维护。私有上下文不进入本公开仓库。

仓库地址：[Ivor-NCUT/fanhan-design](https://github.com/Ivor-NCUT/fanhan-design)。本机安装版每次使用前运行 `python3 scripts/sync_from_github.py`，通过 `gh api` 检查并更新到默认分支的最新版本；被替换的本地文件会留在 `.sync-backups/`。Skill 迭代验证后将改动同步回本仓库。

本仓库包含四套具名风格，由根目录 [`SKILL.md`](SKILL.md) 统一路由：

| 风格 | 用途 | 可编辑示例 |
| --- | --- | --- |
| [洛言](styles/洛言/SKILL.md) | 暖白、深绿、书写感标题的 16:9 演示与 400px 长图 | [横屏](styles/洛言/examples/luoyan-landscape.html) · [竖屏](styles/洛言/examples/luoyan-portrait.html) |
| [泛函个人网站设计](styles/泛函个人网站设计/SKILL.md) | 从网站 HTML/CSS 与动效提炼设计语言的原版 Skill | 原版资料与脚本在该目录完整保留 |
| [20%俱乐部设计风格](styles/20%25俱乐部设计风格/SKILL.md) | 暖白网格纸底、纯黑超椭圆面板、五色高饱和几何色块与粗黑展示字的编辑型网页视觉 | [品味画布](styles/20%25俱乐部设计风格/taste/index.html) |
| [playwave 在浪](styles/playwave%E5%9C%A8%E6%B5%AA/SKILL.md) | 尤加利绿 + 冷雾白 + 深林暮色的 16:9 演讲 PPT 风格：绿墙/浅雾/深暮/白底卡片节奏，含官方品牌参数、CSS 设计系统与 93 页完整 HTML 模板 | [参数 JSON](styles/playwave%E5%9C%A8%E6%B5%AA/assets/playwave-brand-tokens.json) · [CSS](styles/playwave%E5%9C%A8%E6%B5%AA/assets/design-system.css) · [93 页完整 HTML](assets/html-starters/playwave-ai-guide-deck/) |

**PPT文案与完整源码**：
- 逐页文案与排版描述：见根目录 [`PPT文案/`](PPT%E6%96%87%E6%A1%88/README.md)（[93 页逐页文案与排版描述](PPT%E6%96%87%E6%A1%88/%E4%B8%9A%E5%8A%A1%E7%BB%8F%E8%90%A5%E8%80%85%E7%9A%84AI%E5%AE%9E%E6%88%98%E6%8C%87%E5%8D%97-%E9%80%90%E9%A1%B5%E6%96%87%E6%A1%88%E4%B8%8E%E6%8E%92%E7%89%88%E6%8F%8F%E8%BF%B0.md)）及写作规律 [`references/ppt-copy/`](references/ppt-copy/README.md)（[特征与句式](references/ppt-copy/features.md) · [93 页全文案例](references/ppt-copy/cases.md)）。
- 完整可运行 HTML PPT 源码：见 [`assets/html-starters/playwave-ai-guide-deck/`](assets/html-starters/playwave-ai-guide-deck/README.md)（含 93 页 `index.html` 与 `deck-stage.js` 运行时，可直接复用或按页抽取）。

洛言公开示例保留 HTML/CSS 布局与组件，人物、产品界面、私聊和二维码使用原创占位素材。阿里妈妈东方大楷字体文件未随仓库分发；使用时请在本机安装获授权的字体版本。

本地安装时将仓库内容放入 Codex 技能目录 `泛函设计风格`，入口为根目录 `SKILL.md`。本仓库保留 Victor Design 的通用执行框架与原 MIT 许可说明。

## A25 绿调模板

[10 页原尺寸模板与来源说明](references/green-a25-templates.md) · [预览 / HTML 编辑](assets/html-starters/green-a25/index.html)。每页保存 JPEG 原图及同名 PNG / SVG / HTML。文字为矢量轮廓，照片保留为局部图像；不宣称是原始 PPT 或全矢量照片。

## 既有品牌体系

本仓库沿用 Victor Design 的目录与执行框架；泛函的品牌判断和已确认样式以以下文件为准：

- [已认可设计资产索引](references/approved-design-assets.md)：18 组横屏、竖屏、标题与 PPT 样板的 PNG、SVG、HTML 对照。新设计先选相近样板修改；用户不满意或不适用时再做新版式。
- [视觉设计体系（文字版 v2）](references/fanhan-brand-system.md)：品牌情绪、排版、字体角色、颜色 token、摄影和四类载体规则。
- [已选标题样式](references/title-styles.md)：D 小标题与 E PPT 标题页的适用场景和颜色。
- [标题样式 D/E](references/title-styles.md)：各自的 PNG、SVG、HTML 存在 [`assets/html-starters/title-styles/`](assets/html-starters/title-styles/)；原[两款合并 HTML 参考](assets/html-starters/fanhan-title-styles.html)保留。
- [已认可的 PPT 样板与反馈](references/approved-ppt-examples.md)：第 1 页 A、第 2 页 E「双 Bento」、第 3 页 A、第 4 页 B「灵感轨道」；每款的 [PNG/SVG/HTML](assets/html-starters/brand-ppt/) 同名同目录。第 3 页公开样板已将账号截图换成示意界面。

设计物料需要创作或修改文案时，调用 [泛函内容风格 Skill](https://github.com/Ivor-NCUT/fanhan-content-style)；当前环境未安装时，先从该仓库根目录安装。两套规则各自在原仓库维护。

新任务先以这些已确认的品牌材料为依据。下方保留上游 Victor Design 的通用框架说明。

## 上游框架

Victor Design 原项目：[victorzhang016-code/victor-design](https://github.com/victorzhang016-code/victor-design)。本仓库的安装地址应使用 `Ivor-NCUT/fanhan-design`；下方原项目安装示例仅用于说明来源。

# Victor Design

Victor Design is a human-centered visual design workflow for AI agents. It understands the subject and the task first, then chooses the form, content, and visual language before delivering work that can be reviewed and edited.

In a recorded four-track evaluation, it outperformed most of seven world-class design skills and received a first-place public-vote finish.

## Use it for

- Posters and key visuals
- Social media graphics
- Product UI
- Presentations and decks

## What makes it different

1. **Form before styling** — A design brief is classified before production: one poster, a graphic set, a multi-state UI flow, or a presentation.
2. **Real material first** — Workspace material and project facts come before generation. Generated images are approved supplemental material, never a substitute for authored structure.
3. **A complete production and review chain** — Layout constraints, three hard delivery gates, and visual review keep the output accountable. Built-in guardrails also reject generic AI visual and copy patterns.
4. **Editable delivery** — Posters and graphic sets ship as editable Figma frames by default; product UI keeps its HTML interaction flow.
5. **HTML to Figma** — The companion DOM Migrate v3 plugin converts Victor Design's controlled UI HTML into editable Figma Frames, Auto Layout, Grid, Text, Image, components, and valid Hug / Fill / Fixed sizing. Complex CSS effects are rasterized only at the smallest necessary layer while the main structure stays editable.

DOM Migrate v3 is designed for controlled Victor Design UI HTML. It does not promise lossless migration for arbitrary websites.

## Install

```bash
git clone https://github.com/victorzhang016-code/victor-design.git ~/.agents/skills/victor-design
```

Windows PowerShell:

```powershell
git clone https://github.com/victorzhang016-code/victor-design.git "$HOME\.agents\skills\victor-design"
```

The entry point is `SKILL.md`. MIT License.

## First run

The skill ships with the author's default style evidence, so it has a real
voice immediately. If you have approved work of your own, open
`references/style-evidence.md` and replace the default base with evidence
from your own finished pieces — the "Make it yours" section walks through
it. Teams adopting the system should treat this swap as onboarding step one,
not an advanced option.

## SkillHub release

The repository includes development and test files. Prepare a clean SkillHub source directory first:

```bash
python scripts/prepare_skillhub_release.py --output /tmp/victor-design-skillhub
```

Then pass that directory to `redskillhub-upload` for dry-run, review, and submission.
