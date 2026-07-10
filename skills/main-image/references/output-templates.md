# Output Templates

Use the user's language. Keep the report useful for operators and visual designers.

For Chinese operator reports, use `stop-slop` style:

- write in plain ecommerce operator language;
- cut AI-like filler and consulting tone;
- avoid vague words such as "优化构图", "增强质感", "提升点击率" unless paired with a concrete action;
- explain why a problem hurts search behavior when the operator may not agree;
- after separate diagnosis, always give one recommended overall revision example so the operator can picture the final image.
- include one lightweight SVG visual layout sketch by default for main-image review and planning reports. Use a rendered wireframe, not ASCII text. The sketch only shows placement and hierarchy, not final visual design.
- skip the sketch only when the user explicitly asks not to include one, or when the task is not a review/planning report, such as a tiny copy-only rewrite, a process question, or a status note.
- for existing-image reviews, prefer an image-informed sketch that keeps useful parts of the original image. Use a plain wireframe mainly for new-image planning or heavy rebuilds. Draw only one recommended sketch by default to control cost.
- consider asset constraints, but do not require the user to provide them. Judge likely flexibility from the image first. Do not be overly conservative, but preserve real material logic: do not move or shrink a model in a way that breaks handholding, face direction, arm position, product connection, or action evidence. When a better image needs a clean copy area, simplify/rebuild the background, adjust crop, choose another product angle, or recompose materials in a believable way. Treat the no-move version as a fallback, not the default main plan.
- if a model/generation/upgrade phrase is visually emphasized but the user did not explain it, treat it as a possible search asset and review it conditionally instead of rejecting it as vague copy.

## Review Report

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
| 文案布局 | [...] | [include whether the copy sits on a clean enough background, and whether text covers a model, hand, product, horizon, or busy scene] |
| 背景干净 | [...] | [judge whether the overall image and especially the text background are clean enough for search thumbnails] |
| 人群场景 | [...] | [if the image has strong gender, age, outfit, outdoor, city, professional, or lifestyle signals, judge whether it fits the likely buyer; if unknown, state assumptions] |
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
[给一个你认可度最高、也最可执行的整体改法。先自主判断素材可动性，不要求用户必须填写。不要过度保守，但必须保留真实素材关系：人物手持、手臂方向、产品连接、脸部视线和动作证据不能为了文案区被硬挪硬缩。如果需要更干净的文案区，优先考虑清理/延展背景、调整裁切、换产品角度或重新组合素材。必须把主文案、产品位置、卖点图取舍、标签/副文案、文案背景干净度和整体布局放到一起说。不要只罗列选项。不要默认同时使用主文案、副文案和标签；如果说要减字，就真的删掉一层，优先选择主文案 + 一个补充层。]

**简化草图**
[用 1:1 SVG 视觉草图表达整体改法。评审已有主图时，优先画贴近原图的简化改图草图，保留原图里值得保留的背景、产品方向、主视觉关系和关键形态；新图策划或需要重做时，再用抽象线框。草图不能为了排版把真实素材关系画崩：人物手持、手臂方向、产品连接和脸部视线要符合原图逻辑。草图里的主文案、标签和占位必须和“最后建议示例”一致。不要用 ASCII 文字框，不要照搬固定设计规范，不要在图里写解释性说明。不要放用户看不懂的泛占位。默认只画 1 张最推荐草图，不给每个备选方向都画，也不生成精致成品图。]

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
| 方向 | 适合原因 | 成立条件 | 风险 | 主文案 | 标签/补充卖点 | 素材要求 | 不建议写法 |
|---|---|---|---|---|---|---|---|
| 方向 1 | [...] | [...] | [...] | [...] | [...] | [...] | [...] |
| 方向 2 | [...] | [...] | [...] | [...] | [...] | [...] | [...] |
| 方向 3 | [...] | [...] | [...] | [...] | [...] | [...] | [...] |

**推荐排序**
优先试 [...]; 其次 [...]; 如果素材不足，用 [...] 保底。

**视觉对接稿**
- 主体：
- 文案位置：
- 标签：
- 人群/场景：
- 场景/素材：
- 细节图/圈选：
- 不要放：
- 合规注意：

**简化草图**
[按推荐方向给 1 张轻量 1:1 视觉线框草图，帮助视觉理解产品、文案、标签和素材的位置关系。]
```

## Copy Rewrite Mini-Output

When the user only asks for copy options:

```markdown
**先判断**
[当前产品/图片最适合哪类点击理由，哪些词不能写。]

**推荐文案**
| 类型 | 主文案 | 标签 | 为什么成立 | 风险 |
|---|---|---|---|---|
| 差异+场景 | [...] | [...] | [...] | [...] |
| 场景代入 | [...] | [...] | [...] | [...] |
| 保守清晰 | [...] | [...] | [...] | [...] |

**不建议**
- [...]
```

## Visual Handoff Rules

Make visual handoff concrete:

- say where the product should move;
- say what to delete;
- say which copy becomes the badge;
- say which structure or part needs a callout;
- say what must not cover the product;
- mention bottom-belt or third-party-brand compliance when relevant.
- include a quick layout sketch when the final recommendation changes composition.
- for an existing main image, make the sketch resemble the useful structure of the original image when possible; do not fall back to a generic grid unless the image needs a rebuild.
- do not add vague placeholders to sketches. Every placeholder must map to a concrete material request or visual role.

Do not end with vague advice like "make it more premium" unless paired with a concrete visual action.
