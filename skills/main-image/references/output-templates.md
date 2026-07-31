# Output Templates

Use the user's language. Keep the report useful for operators and visual designers.

For Chinese operator reports, use `stop-slop` style:

- write in plain ecommerce operator language;
- cut AI-like filler and consulting tone;
- default to a readable operator conversation format, not a heavy consulting report;
- keep useful tables, especially the core diagnosis table, but do not turn every section into a table;
- avoid vague words such as "优化构图", "增强质感", "提升点击率" unless paired with a concrete action;
- explain why a problem hurts search behavior when the operator may not agree;
- after separate diagnosis, always give one recommended overall revision example so the operator can picture the final image.
- 型号行只能填写纯型号，例如 `MA60`、`F38`、`MT44`、`MT55 Mini`；不得追加“手机支架”“快装底座”等产品主词。看不清或没有明确型号时留空。
- before giving recommended copy, select and name one structure: `主文案单独表达`、`主文案 + 副文案`、or `主文案 + 标签`. Do not output all three layers together. A two-line main copy still counts as one main copy block.
- use `主文案 + 标签` when the headline gives the use result or scene and one independent, important, evidence-backed selling point still needs a short supplement. 多形态卖点已决定保留，就必须进入 A 版主文案或唯一标签；only use `主文案单独表达` when the headline already covers it and a tag would repeat it.
- give two usable final copy options by default. Mark one as `优先推荐`; make the other a real alternative angle or wording. Keep both within the selected structure, then use the `优先推荐` option in the final overall revision example and the one default sketch.
- keep the default review concise: usually 6-8 sections max. Do not output every possible template block unless the user asks for a full report.
- include one lightweight visual sketch by default for reviews and planning reports, including planning reports without an input image. The sketch should look like a simplified main image: background blocks, product silhouette/placeholder shapes, copy, badges, and visual weight. If the platform can render SVG, use a rendered SVG sketch. If the platform shows raw code, keep the SVG short and clearly labeled as a renderable artifact. Do not replace the sketch with only a layout table or pure text wireframe.
- skip the sketch only when the user explicitly asks not to include one, or when the task is not a review/planning report, such as a tiny copy-only rewrite, a process question, or a status note.
- for existing-image reviews, prefer an image-informed sketch that keeps useful parts of the original image. Use a plain wireframe mainly for new-image planning or heavy rebuilds. Draw only one recommended sketch by default to control cost.
- consider asset constraints, but do not require the user to provide them. Judge likely flexibility from the image first. Do not be overly conservative, but preserve real material logic: do not move or shrink a model in a way that breaks handholding, face direction, arm position, product connection, or action evidence. When a better image needs a clean copy area, simplify/rebuild the background, adjust crop, choose another product angle, or recompose materials in a believable way. Treat the no-move version as a fallback, not the default main plan.
- if a model/generation/upgrade phrase is visually emphasized but the user did not explain it, treat it as a possible search asset and review it conditionally instead of rejecting it as vague copy.

## Default Review Report

Use this by default for normal main-image reviews. It should feel like an experienced operator talking to another operator, with one compact table for scanability.

```markdown
**一句话结论**
[最大优点或最大问题。1-2 句，不要空话。]

**我先判断**
[当用户信息少时写：品牌/产品/主推卖点/人群或场景假设。不确定就标出来。信息充分时可以省略。]

**核心诊断**
| 项 | 判断 | 依据 |
|---|---|---|
| 主体清楚 | [通过/风险/不通过] | [...] |
| 点击理由 | [...] | [...] |
| 文案准确 | [...] | [...] |
| 文案布局 | [...] | [include whether the copy sits on a clean enough background, and whether text covers a model, hand, product, horizon, or busy scene] |
| 场景/人群 | [...] | [if the image has strong gender, age, outfit, outdoor, city, professional, or lifestyle signals, judge whether it fits the likely buyer; if unknown, state assumptions] |
| 卖点堆砌 | [...] | [...] |
| 品牌感 | [...] | [...] |
| 合规 | [...] | [...] |

**保留项**
- [2-4 条。只写真的值得保留的。]

**主要问题**
1. [问题 + 为什么影响搜索/品牌/理解]
2. [...]
3. [...]

**建议改法**
1. [...]
2. [...]
3. [...]

**推荐文案**
- 文案结构：[主文案单独表达 / 主文案 + 副文案 / 主文案 + 标签]
- A｜优先推荐：型号行 [...；只填纯型号，没有则留空]；主文案 [...；需要时可分 2 行，但两行必须表达同一个主锤]；副文案或标签 [...；只填选中的一项，没有则写“无”]
- B｜备选：型号行 [...；必须与 A 为同一纯型号]；主文案 [...]; 副文案或标签 [...；只填选中的一项，没有则写“无”]
- 不建议写：[...]

**卖点取舍**
- 首图保留：[...]
- 移出首图：[...；没有则写“无”]
- 去向与原因：[移到第几张副图或详情页，以及为什么不能占首图；只有卖点重复、空泛、无法证明或无关时，才写“不保留”并说明原因]

**最后建议示例**
[给一个你认可度最高、也最可执行的整体改法。先自主判断素材可动性，不要求用户必须填写。不要过度保守，但必须保留真实素材关系：人物手持、手臂方向、产品连接、脸部视线和动作证据不能为了文案区被硬挪硬缩。如果需要更干净的文案区，优先考虑清理/延展背景、调整裁切、换产品角度或重新组合素材。必须把主文案、产品位置、卖点图取舍、标签/副文案、文案背景干净度和整体布局放到一起说。不要只罗列选项。不要默认同时使用主文案、副文案和标签；如果说要减字，就真的删掉一层，优先选择主文案 + 一个补充层。凡是移出首图的卖点，都要说明去向和原因。]

**简化草图**
[默认必须给 1 张可视化草图。草图要像一张简化主图：有背景色块、产品简化形态/占位、主文案、已选中的副文案或标签、产品区域和视觉重心。不得同时画副文案和标签。能渲染 SVG 时给 1:1 SVG 草图；不能确认渲染时，也要用简化画面式草图，不要只给布局表或纯文字线框。不要裸露很长的 SVG 源码。]
```

## Full Review Report

Use this only when the user explicitly asks for a complete report, audit, or exportable review document.

```markdown
**一句话结论**
[最大优点或最大问题。不要空话。]

**适配判断**
- 品牌/产品适配：
- 搜索场景适配：
- 人群/场景适配：
- 用户理解风险：
- 素材可动性：
- 合规风险：

**核心诊断**
| 项 | 判断 | 依据 |
|---|---|---|
| 主体清楚 | [通过/风险/不通过] | [...] |
| 点击理由 | [...] | [...] |
| 文案准确 | [...] | [...] |
| 文案布局 | [...] | [...] |
| 背景干净 | [...] | [...] |
| 人群场景 | [...] | [...] |
| 场景素材 | [...] | [...] |
| 卖点堆砌 | [...] | [...] |
| 品牌感 | [...] | [...] |
| 合规 | [...] | [...] |

**保留项**
- [...]

**问题项**
- 致命问题：[没有就写无]
- 主要问题：
- 小优化：

**修改优先级**
1. [...]
2. [...]
3. [...]

**具体改法**
- [...]

**最后建议示例**
[给一个你认可度最高、也最可执行的整体改法。]

**简化草图**
[默认必须给 1 张可视化草图。优先给像简化主图的草图；只有平台能渲染或用户明确要求时输出 SVG。不能渲染时，也要用简化画面式草图，不要只给布局表。]

**可选改图方向**
| 方向 | 为什么成立 | 风险 | 素材/执行要求 |
|---|---|---|---|
| A | [...] | [...] | [...] |
| B | [...] | [...] | [...] |
```

## Planning Report

```markdown
**产品判断卡**
| 项 | 判断 |
|---|---|
| 品牌 | [...] |
| 产品类型 | [...] |
| 搜索词/适配关系 | [...] |
| 目标人群候选 | [...] |
| 核心卖点候选 | [...] |
| 差异卖点 | [...] |
| 行业通用卖点 | [...] |
| 当前素材能证明 | [...] |
| 合规风险 | [...] |
| 不确定点 | [...] |

**主图主锤筛选**
- 优先考虑：
- 可测试：
- 不建议作为首图主文案：

**可选方向**
| 方向 | 适合原因 | 成立条件 | 风险 | 文案结构 | 主文案 | 副文案或标签 | 素材要求 | 不建议写法 |
|---|---|---|---|---|---|---|---|---|
| 方向 1 | [...] | [...] | [...] | [...] | [...] | [...] | [...] | [...] |
| 方向 2 | [...] | [...] | [...] | [...] | [...] | [...] | [...] | [...] |
| 方向 3 | [...] | [...] | [...] | [...] | [...] | [...] | [...] | [...] |

**推荐排序**
优先试 [...]; 其次 [...]; 如果素材不足，用 [...] 保底。

**视觉对接稿**
- 主体：
- 文案位置：
- 补充层：[副文案或标签，二选一；没有则写无]
- 人群/场景：
- 场景/素材：
- 细节图/圈选：
- 不要放：
- 合规注意：

**简化草图**
[按推荐方向给 1 张轻量 1:1 可视化草图，帮助视觉理解产品、主文案、已选中的补充层和素材的位置关系。无图策划也必须给草图，而且要像简化主图，不要只给布局表或纯文字线框。]
```

## Copy Rewrite Mini-Output

When the user only asks for copy options:

```markdown
**先判断**
[当前产品/图片最适合哪类点击理由，哪些词不能写。]

**推荐文案**
| 类型 | 文案结构 | 主文案 | 副文案或标签 | 为什么成立 | 风险 |
|---|---|---|---|---|---|
| 差异+场景 | [...] | [...] | [...] | [...] | [...] |
| 场景代入 | [...] | [...] | [...] | [...] | [...] |
| 保守清晰 | [...] | [...] | [...] | [...] | [...] | [...] |

**不建议**
- [...]
```

## Visual Handoff Rules

Make visual handoff concrete:

- say where the product should move;
- say what to delete;
- say which copy becomes the badge;
- when a model needs to appear, place it as a small line above the main copy instead of putting it in the badge;
- say which structure or part needs a callout;
- say what must not cover the product;
- mention bottom-belt or third-party-brand compliance when relevant.
- include a quick layout sketch when the final recommendation changes composition.
- for an existing main image, make the sketch resemble the useful structure of the original image when possible; do not fall back to a generic grid unless the image needs a rebuild.
- do not add vague placeholders to sketches. Every placeholder must map to a concrete material request or visual role.

Do not end with vague advice like "make it more premium" unless paired with a concrete visual action.
