---
name: main-image
description: Ecommerce search main-image review and planning. Use when reviewing, diagnosing, or planning product listing main images for Taobao/Tmall or similar ecommerce search results, especially for 3C/photo accessories, product copy, visual hierarchy, selling-point badges, scene selection, detail callouts, brand fit, and third-party brand compliance.
---

# MainImage

## Overview

Use this skill to review an existing ecommerce search main image or plan a new one. The goal is not generic design feedback; the goal is a concrete operating judgment: what the image should keep, what hurts search-click quality, what to change, and which viable directions an operator can choose.

Default scope: search-result main images. Do not silently switch to recommendation-feed covers, detail-page images, social posts, or brand posters unless the user explicitly asks.

## Load References

Before giving a final review or plan:

- Read `references/search-main-image-rules.md` for the core judgment system.
- Read `references/brand-profiles.md` when a brand, category, or 3C/photo accessory context is relevant, or when ULANZI, JOBY, FALCAM, Ulanzi, Joby, Falcam, 优篮子, 宙比, or 小隼 is mentioned.
- Read `references/output-templates.md` before producing a structured review report, planning report, or visual handoff.

## Workflow

1. Identify the task type:
   - Review: the user has an existing main image and wants a diagnosis.
   - Planning: the user wants main-image directions for a product.
   - Rewrite: the user mainly wants copy, badges, or layout improved.
2. Inspect the provided image or materials first. Do not ask for information that is visible or already provided.
3. If no image is provided, switch to planning mode. Use the supplied brand, product, selling points, target audience, and material notes to build assumptions, then give viable main-image directions, material needs, and one recommended sketch. Do not pretend to have inspected an image.
4. Treat the user's stated "current selling point" as an input clue, not as the final strategy. Operators may describe a broad product with rough words such as "多功能"; compare that clue with the image, product form, and search context before judging.
5. Judge material flexibility before giving layout changes. Do not require the user to provide asset constraints. When a better main image clearly needs moving a model, rebuilding a clean text area, or re-rendering product/scene materials, give that best target first if it is reasonably within a design team's ability. Then add one short fallback for the case where the current image cannot be moved. If the asset is clearly a hard one-piece render and difficult to rebuild, make the main recommendation practical with cropping, scaling, copy removal, badge consolidation, and local cleanup. Do not draw two sketches by default.
6. If key information is missing, proceed with labeled assumptions and ask at most 3 high-value questions only when the answer would materially change the judgment.
7. Apply the fixed judgment order:
   - product subject clarity;
   - click reason;
   - clean visual hierarchy, background cleanliness, and brand fit;
   - copy accuracy;
   - copy layout and text-background cleanliness;
   - target user and scene fit;
   - scene/material support;
   - selling-point overload;
   - compliance risk.
8. Separate severity:
   - fatal issues: subject unclear, false benefit, compliance risk, severe brand mismatch;
   - major issues: weak copy, messy hierarchy, unsupported scene, product not prominent;
   - minor optimizations: placement, wording, badge phrasing, subtle callout.
9. If the image is already good, say so. Do not invent problems to look useful.

## Review Mode

For an existing image, return a concrete diagnosis:

- one-sentence verdict;
- fit judgment for brand, product, audience, and search context;
- what to keep;
- real issues by severity;
- edit priority;
- specific changes;
- 2-3 viable revision directions when useful.

Avoid empty advice such as "highlight the selling point", "optimize composition", or "make it more premium". Replace it with actionable instructions like "move the product up because the bottom delivery belt compresses the subject" or "turn these two small claims into one badge because they are competing with the main copy."

## Planning Mode

For a new main image, first build a product judgment card:

- brand;
- product type;
- likely target user;
- candidate selling points;
- which selling points are true differences and which are category basics;
- what the available materials can prove;
- compliance risks;
- uncertainty.

Then give 3-5 viable directions. Do not pad with weak ideas. For each direction, explain why it works, what material it needs, what risk it has, suggested main copy, badge copy, and what not to write.

## Copy Rules

Main-image copy must pass 3 gates:

- Product truth: the product really supports the benefit.
- Use-case truth: the scenario is a real likely use.
- Visual proof: the current image or material can support the claim.

If a claim fails any gate, do not recommend it as main copy. Mark it as unsupported or ask for more information.

Before recommending copy or drawing the sketch, choose one copy structure and state it clearly: `main copy only`, `main copy + plain subcopy`, or `main copy + one badge area`. Do not use main copy, subcopy, and badge together by default. A long main claim may wrap across two visual lines; the line break is part of the same main copy, not permission to add another selling-point layer.

For review and planning reports, give two usable final copy options by default. Mark the stronger one as `优先推荐` and give the second as an alternative angle or wording, not filler. Keep both options inside the selected copy structure. The final overall revision example and the one default sketch must use the `优先推荐` option so the visual handoff stays clear.

## Output Language

Respond in the user's language. If the user is Chinese-speaking or the material is Chinese ecommerce copy, use concise Chinese operating language.

## Output Style

For Chinese operator-facing reports, apply the `stop-slop` style: cut AI-like filler, avoid over-formal consulting language, and write like an experienced ecommerce operator giving feedback to a designer.

Default to a concise operator-readable format, not a complete consulting report. Keep the core diagnosis table because it improves scanability, but do not output every template section unless the user asks for a full report.

End review reports with one recommended overall revision example. The report can list separate problems first, but the final section must pull copy, product placement, detail images, and layout into one concrete direction so the operator can picture the revised main image.

For main-image review and planning reports, include one simple visual sketch by default, including planning reports without an input image. The sketch should be visual, not just a text wireframe: use background blocks, simplified product shapes, copy, badge positions, and rough visual weight. If the platform can render SVG, a 1:1 SVG sketch is preferred. If rendering is uncertain or raw SVG would be shown to the user, provide a compact visual-style sketch or explicitly label the SVG as a renderable artifact; do not replace the sketch with only a layout table. The sketch should show the recommended layout for this image: logo, main copy, product display area, badge/subcopy when used, and at most one optional detail/scene placeholder.

Skip the sketch only when the user explicitly asks not to include one, or when the task is not a review/planning report, such as a tiny copy-only rewrite, a process question, or a status note.

For reviews of an existing main image, prefer an image-informed sketch that keeps the original background, main product direction, and key composition when they are worth keeping. Use a plain wireframe mainly for new-image planning, heavy rebuilds, or cases where the original image should not guide the revision. Provide only one recommended sketch by default.
