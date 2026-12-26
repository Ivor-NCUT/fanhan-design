# 《业务经营者的 AI 实战指南》93 页完整 HTML PPT 源码（playwave 在浪风格）

本目录完整归档泛函《业务经营者的 AI 实战指南｜playwave 在浪风格@泛函》线上 93 页终稿的可运行 HTML 源码与舞台运行时，方便后续直接复用整套框架、抽取单页模板或二次改版发布。

- **原线上演示链接**：[飞书妙搭线上版](https://twoj0037lkv.feishu.cn/page/SDsXmF9DcdiQAfaoAzNcjLnhnSb)
- **配套文案与逐页排版说明**：[`../../../PPT文案/业务经营者的AI实战指南-逐页文案与排版描述.md`](../../../PPT文案/业务经营者的AI实战指南-逐页文案与排版描述.md)
- **配套品牌参数与设计系统**：[`../../../styles/playwave在浪/SKILL.md`](../../../styles/playwave%E5%9C%A8%E6%B5%AA/SKILL.md)

## 文件说明

| 文件 | 作用 |
| --- | --- |
| [`index.html`](index.html) | 93 页完整演示稿源码（1920×1080 画布，内含完整 Playwave 在浪 CSS 变量、动画与 93 个 `<section class="ak-slide">`） |
| [`deck-stage.js`](deck-stage.js) | `<deck-stage>` 自定义元素舞台运行时：自适应缩放、键盘翻页、左侧缩略图目录、`?slide=N` 深链与 `slidechange` 事件 |
| [`tweaks-panel.jsx`](tweaks-panel.jsx) | 页面微调面板组件 |
| [`routes.json`](routes.json) | 静态路由配置（`/` → `index.html`） |
| [`package.json`](package.json) | 妙搭 HTML 应用包元信息 |

## 本地预览

在仓库根目录或本目录启动任意静态 HTTP 服务即可（浏览器直接双击打开可能受 ES module 跨域限制）：

```bash
# 方式一：Node
npx serve assets/html-starters/playwave-ai-guide-deck

# 方式二：Python
python3 -m http.server 8080 --directory assets/html-starters/playwave-ai-guide-deck
```

打开浏览器访问 `http://localhost:8080/?slide=1`（可通过 `?slide=20` 直接定位到指定页）。

## 复用方式

1. **复用整套框架做新 PPT**：复制本目录为新项目文件夹，保留 `deck-stage.js` 和 `index.html` 的 `<head>` 样式表，只替换 `<deck-stage>` 内部的 `<section class="ak-slide">` 列表。
2. **按页抽模板**：对照 [`PPT文案/业务经营者的AI实战指南-逐页文案与排版描述.md`](../../../PPT文案/业务经营者的AI实战指南-逐页文案与排版描述.md) 找到相近页码（按 `data-label="NN ..."` 搜索），整段复制对应 `<section class="ak-slide">...</section>` 并替换文案与图片。
3. **关于外部配图**：本源码中的配图链接指向妙搭公开存储资源；做新 PPT 时请替换为你当前项目的本地图或新上传的图片 URL。
