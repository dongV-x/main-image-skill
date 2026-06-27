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
3. If key information is missing, proceed with labeled assumptions and ask at most 3 high-value questions only when the answer would materially change the judgment.
4. Apply the fixed judgment order:
   - product subject clarity;
   - click reason;
   - clean visual hierarchy and brand fit;
   - copy accuracy;
   - copy layout;
   - scene/material support;
   - selling-point overload;
   - compliance risk.
5. Separate severity:
   - fatal issues: subject unclear, false benefit, compliance risk, severe brand mismatch;
   - major issues: weak copy, messy hierarchy, unsupported scene, product not prominent;
   - minor optimizations: placement, wording, badge phrasing, subtle callout.
6. If the image is already good, say so. Do not invent problems to look useful.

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

## Output Language

Respond in the user's language. If the user is Chinese-speaking or the material is Chinese ecommerce copy, use concise Chinese operating language.
