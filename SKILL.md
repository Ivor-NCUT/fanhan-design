---
name: fanhan-design-style
description: 泛函的跨载体视觉设计 Skill。按任务选择「洛言」、「playwave 在浪」、「20%俱乐部设计风格」或「泛函个人网站设计」方法，做 PPT 且未给文案时调用「PPT文案」模块，再使用证据驱动的设计与交付框架制作可编辑物料。
---

# 泛函设计风格

## 跨仓 Context OS

本仓库只负责“怎么呈现”。设计中涉及泛函当前事实时，按 [`context-os.json`](context-os.json) 找到私有 `Ivor-NCUT/all-about-fanhan`，只读取相关且已核实的事实；公开物料只能使用该仓 `public/` 中再次核实的信息。读不到私有仓时使用用户给出的本次事实，不从旧样板推断当前业务状态。需要新写或改写文案时按清单调用 `Ivor-NCUT/fanhan-content-style`；用户定稿可直接排版。跨仓隐私与写回边界见 [`AGENTS.md`](AGENTS.md)。

首次读取本 Skill 时，先运行 `python3 scripts/sync_from_github.py`。它用 `gh api` 对照 [Ivor-NCUT/fanhan-design](https://github.com/Ivor-NCUT/fanhan-design) 的默认分支和本地文件；有差异时先备份并更新，再重新读取本文件。以后每次调用也执行此检查。迭代完成并验证后，把本 Skill 的实际改动同步到该仓库，回读远端文件和提交；公开前检查私有图片、账号资料和授权。

## 默认编码式视觉生产

用户已选择以后优先使用 HTML/CSS 与 SVG 生成设计。涉及参考拆解、长图、素材生成或连续精修时，先读取 [`references/operations/coding-visual-loop.md`](references/operations/coding-visual-loop.md)，执行「逐段设计—生成素材—真实渲染—看图调整」闭环。该模块也规定本次已授权改稿的执行边界；不把内部检查冒充用户认可，不把这次未确认的海报登记为已认可模板。

## 风格选择

- **生活感丰富的长海报参考**：课程、社群和人物 IP 长海报优先查看用户指定的 [体验派 IP 视觉参考](references/experience-long-poster.md)，并打开其中登记的本地原图与分段。学习情绪、字体层级、场景和装饰关系，按新主题重构；它是外部栅格参考，不是可直接复制的自有模板。

- **20%俱乐部设计风格**：品牌宣言页、社群招募长页、活动站点需要暖白网格纸底、纯黑超椭圆面板、五色高饱和几何玩具与 `Chivo 900` 粗黑展示字时，先读取 [`styles/20%俱乐部设计风格/SKILL.md`](styles/20%25俱乐部设计风格/SKILL.md) 与品味画布 [`styles/20%俱乐部设计风格/taste/index.html`](styles/20%25俱乐部设计风格/taste/index.html)（含 `:root` 变量、规则头与 11 组真实代码组件）。
- **playwave 在浪（PPT / 社区分享 / 在浪物料）**：尤加利绿 + 冷雾白 + 深林暮色、长虹玻璃与水波质感，绿墙/浅雾/深暮/白底卡片的明暗节奏；泛函 93 页《业务经营者的 AI 实战指南》就是这套风格的终稿。读取 [`styles/playwave在浪/SKILL.md`](styles/playwave%E5%9C%A8%E6%B5%AA/SKILL.md)（含官方品牌指南摘要、结构化参数 JSON、官网 CSS Token 与 PPT 排版规则），完整 93 页可运行 HTML 源码在 [`assets/html-starters/playwave-ai-guide-deck/`](assets/html-starters/playwave-ai-guide-deck/)。
- **PPT文案（模块）**：用户让你做 PPT 但**没有指定文案**或需要对照单页文案与排版结构时，先读 [`PPT文案/README.md`](PPT%E6%96%87%E6%A1%88/README.md)（含 93 页逐页文案与排版描述）和 [`references/ppt-copy/README.md`](references/ppt-copy/README.md)（`features.md` 特征与句式、`cases.md` 93 页全文案例）。用户给了定稿文案则原样排版，不改字。
- **洛言**：职业服务、演示和长图需要暖白、深绿、阿里妈妈东方大楷、真实证据与黑绿价格场时，读取 [`styles/洛言/SKILL.md`](styles/洛言/SKILL.md)。横屏和竖屏分别重排；公开示例的私密图片已换成占位素材。
- **泛函个人网站设计**：用户提到个人网站视觉、网页源码分析或原版 `fanhan-design-style` 时，读取 [`styles/泛函个人网站设计/SKILL.md`](styles/泛函个人网站设计/SKILL.md)。该目录完整保留旧 Skill 的参考资料和文案检查脚本。
- 其他泛函视觉任务先读 `references/fanhan-brand-system.md`，再按下方执行框架选择对应载体。不得把任一具名风格当成所有任务的默认皮肤。

## 设计与交付框架

以下通用方法沿用 Victor Design，并由用户当前目标、已确认风格与具体素材约束决定实施范围。

## 泛函品牌层

涉及李知遇时，先读 [`references/li-zhiyu-ip.md`](references/li-zhiyu-ip.md) 和其中的固定形象主图。李知遇是泛函团队第一个 AI 员工的虚拟 IP；人物、随身设备与办公室场景以该参考为准。

处理「泛函」或「引力边缘」的视觉任务时，先读
`references/fanhan-brand-system.md`；涉及文章小标题或 PPT 标题页时再读
`references/title-styles.md` 和可编辑参考
`assets/html-starters/fanhan-title-styles.html`。这两款样式已获用户认可：
D 用于小标题（绿色已加深），E 用于 PPT 标题页。它们在对应场景下优先于
`references/style-evidence.md` 中的 Victor 默认视觉证据。其他任务继续使用下述通用框架。

所有已认可样板先查 [`references/approved-design-assets.md`](references/approved-design-assets.md)。新任务若有相同载体、相近内容结构的已认可样板，先复制其 HTML/SVG 版式并替换当前任务的文案、图片和品牌色，保留构图关系；直接给用户看首版修改稿，无需为沿用版式再次求批准。用户不满意该版式，或现有样板确实不适用，再设计新版式。用户明确要求全新方案时直接按新方案做。

用户确认喜欢我们制作的可编辑新设计时，在该设计的同一目录保存同名 `HTML + PNG + SVG` 三份实际文件：PNG 为所见画面，HTML 与 SVG 为可编辑源；在 [`references/approved-design-assets.md`](references/approved-design-assets.md) 和对应专项参考中把三份文件互相链接并标明用途、版本。运行 `python3 scripts/check_approved_visual_assets.py` 并目视核对三者。不得只保存风格描述、截图或单份 HTML；历史文件若不能完整复原，明确标注补制预览与原件的区别。

用户提供的外部栅格参考另行登记原图、来源和风格拆解，不受上述三份源文件规则约束；不得为满足格式而伪造可编辑源，也不得把参考认可扩大为其素材的公开授权。

用户认可的「A25 高级简约绿调」10 页参考与原尺寸编码复刻见 [`references/green-a25-templates.md`](references/green-a25-templates.md)，预览入口在 `assets/html-starters/green-a25/index.html`。复刻保留轮廓文字、局部照片及几何图层；不要把其轮廓源称为原生字体文本或原始 PPT 文件。

PPT 的本轮已认可样板见 [`references/approved-ppt-examples.md`](references/approved-ppt-examples.md)：第 1 页 A、第 2 页 E「双 Bento」、第 3 页 A、第 4 页 B「灵感轨道」。对应 PNG、可编辑 SVG 与 HTML 位于 `assets/html-starters/brand-ppt/`。

泛函设计物料需要生成、改写或筛选文案时，先检查当前环境是否已安装
[`fanhan-content-style`](https://github.com/Ivor-NCUT/fanhan-content-style)。已安装就读取并调用；
未安装就用当前环境的 Skill 安装器从该仓库根目录安装，再读取其 `SKILL.md`。
文案语气以该 Skill 为准，视觉与版式仍由本 Skill 负责。用户给出不可改的定稿时直接排版；
不为纯视觉任务安装写作 Skill，也不把对方的规则复制进本仓库。

## First principle — the richness chain

Understand the person, situation, tension, material world, and irreplaceable
soul of the subject before choosing a visual direction. Then, in order:

1. **Subject and emotion first.** Let what is true about the subject decide
   composition, typography, color, imagery, material, and production method.
2. **Every technique has a cause** — subject cause or benchmark cause — and
   can state its viewer effect. "It looks designed" is not a cause.
3. **Enough techniques, not few.** Richness and justification are co-equal
   requirements. A draft that passes every veto but feels thin has failed;
   do not answer AI slop with austerity.
4. **Reference-level before user-visible.** Compare against strong human-made
   work of an adjacent family; a shown draft is already a designed artifact.

`references/workflow/density-and-care.md` owns the full method: what to add
when the brief is thin, the benchmark obligation, and the density targets.
For Fanhan work, begin from an applicable user-approved template as directed above; otherwise do not begin from a style label, asset recipe, generic template, or AI spectacle.

## Form sanity backstop — run before every adapter

Never let a model-written concept declaration decide its own deliverable form.
Treat it as a hypothesis that must lose to user language, a task controller,
platform convention, and ordinary reader sense.

1. Read the user request and any controlling `RUN.md`, round control, or
   acceptance criteria. Quote the source that fixes the form, count, and
   editable delivery requirement.
2. State the intended reader action in plain language.
3. Counterfactual: if this carrier were the only thing the reader received,
   could it perform that action without the author explaining it? If not,
   reclassify before designing.
4. Fallbacks when underspecified: social graphic-text/article → cover plus
   body pages; product task → related states including feedback;
   methodology/case/tutorial/pitch → narrated deck; poster/key visual → one
   canvas only when explicitly requested.
5. Stop if the proposed form conflicts with a controller.

## Task-grounding backstop

Before any new visual decision, establish a concise task brief per
`references/workflow/task-brief.md` (`TASK_BRIEF.md` for substantial or
unattended work). The brief fixes the authority for scope and facts, reader
action and viewing conditions, content that must remain true, allowed
materials, asset necessity, and the task-specific visual mother object. A
prior result, a style name, or an attractive generated image cannot fill a
missing answer. An unattended runtime records uncertainty and takes the
least-assumptive path; it never invents user approval, facts, assets, or
visual preferences.

## Image-role preflight — zero step when an image is attached

An uploaded image does not determine the task type. Before form classification
or any production, load `references/workflow/image-role-routing.md` and ask
whether the image is the base/hero, project evidence, supporting material, or
a reference/benchmark. Only `Image role: base` plus `poster`/`key visual`
activates the image-as-carrier branch in `references/adapters/poster.md`.

## Evidence, not a preset

Read `references/style-evidence.md` for every task. It ships the author's
distilled visual grammar as a default evidence base; an adopter with approved
work replaces it as step one of onboarding. It is a record of judgment, never
a palette, font pair, or layout template. Use only evidence that fits the
confirmed task, and name any exception. The default voice — its color courage,
scale force, and materiality — always yields to the user's stated aesthetic
preference; a user who asks for quieter, softer, or different is the highest
authority on voice.

## Required execution chain

1. Image attached → image-role preflight above. Then the form sanity and
   task-grounding backstops.
2. Read `references/aesthetic-core.md`, `references/style-evidence.md`,
   `references/copy-discipline.md`, `references/workflow/density-and-care.md`.
3. Classify the form, then read exactly one adapter:
   `references/adapters/poster.md` (user-specified single canvas),
   `graphic-text.md` (cover-plus-body editorial/social), `product-ui.md`
   (product surfaces), `slides.md` (cases, methods, tutorials, pitches).
4. Read `references/operations/execution.md` and
   `references/operations/three-gates.md` — blocking rules, not paperwork to
   complete afterward.
5. Conduct the design dialogue through the native structured prompt when
   callable; otherwise ask in grouped plain prose. For explicitly authorized revision work, apply the scoped exception in
   `operations/coding-visual-loop.md`; otherwise never infer missing Gate 1 approval.

Conditional tools — load only for the named need:

| Need | Load |
| --- | --- |
| Asset sourcing, cutout, generation, SVG, perspective | `operations/production-toolkit.md` (after Gate 1 release) |
| Figma/PPTX/interactive-HTML build pipelines | `operations/delivery-implementations.md` (at Gate 3) |
| Editable translation, font/material/perspective drift | `operations/figma-fidelity.md` |
| Any master review or completion claim | `operations/review.md` |
| References to decompose, or revision-led work | `optional/reference-synthesis.md` |
| Multi-format communication surfaces | `optional/communication-surfaces.md` |
| Long-running project governance | `workflow/project-governance.md` |

Precedence: user-confirmed subject and acceptance criteria → truth, safety,
accessibility, primary task → approved project/surface decisions → this file,
aesthetic core, style evidence → adapter and operations → optional references
and external defaults.

## Non-negotiable defaults

- Asset source chain, in order: local workspace material → licensed web →
  user-approved AI generation → code (CSS/SVG/HTML, material/graphic roles
  only). Generation is never the default hero and never factual evidence.
- A generated or found object is input material, not a poster. Process, crop,
  grade, mask, and seat it inside an authored canvas that still works with
  the object hidden.
- Derive palette and type voice from current-subject evidence. The user has
  approved template-first reuse for comparable Fanhan designs; adapt colors
  and content to the current task, and do not carry over stale facts.
- Title, required copy, source evidence, and refusal list are source of
  truth. No filler metadata or uncaused devices; factual inscriptions are
  carried as crafted small type.
- Never batch-produce a multi-page deliverable before user-approved pilot
  pages. A page below the recorded density target is unfinished.
- Use HTML to judge masters; obtain explicit render approval before any
  translation. Every category ships its native editable deliverable unless
  the user explicitly accepts flattened-only.
- The approved render is Gate 3's golden source. Inventory custom fonts,
  masks, blends, and perspective composites before translation.
- A control record proves a decision happened; it never replaces user
  approval or authored visual judgment.

## Review order

Subject specificity, material relation, and residue first; hierarchy, type,
color, space, crop, and task clarity second; technical checks last.
Deterministic checks find concrete risks but cannot certify taste.

## Architecture

This file is the runtime entry point. The default chain is `aesthetic-core`,
`style-evidence`, `density-and-care`, one adapter, `execution`, and
`three-gates`. Keep detailed rules in the referenced module that owns them;
each rule lives in exactly one place.
