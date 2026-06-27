# MainImage Skill

MainImage is an ecommerce search main-image review and planning skill for AI agents.

It helps an agent diagnose or plan product listing main images with an operator mindset: product subject clarity, click reason, copy accuracy, visual hierarchy, scene support, selling-point overload, brand fit, and third-party brand compliance.

The first bundled specialist profile focuses on 3C/photo accessories and includes practical rules for ULANZI, JOBY, and FALCAM-style products.

## What It Does

- Reviews existing ecommerce search main images.
- Plans new product main-image directions.
- Rewrites main-image copy and selling-point badges.
- Checks whether product benefits are true, visually supported, and not overclaimed.
- Flags third-party brand wording risks such as missing `适用 / 适配 / 专为...设计`.
- Produces operator-facing and designer-facing handoff notes.

## What It Is Not

- Not a generic image critique prompt.
- Not a landing-page, poster, or social-cover design skill.
- Not a final image generator.
- Not a replacement for platform legal review.

## Skill Structure

```text
skills/main-image/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── brand-profiles.md
    ├── output-templates.md
    └── search-main-image-rules.md
```

`SKILL.md` stays short so agents can load it quickly. Detailed rules live in `references/` and are loaded only when needed.

## Installation

Copy the skill folder into your agent's skills directory:

```bash
cp -R skills/main-image ~/.codex/skills/main-image
```

Then start a new agent session and invoke it with:

```text
Use $main-image to review this ecommerce search main image.
```

If your agent platform uses a different skills directory, copy `skills/main-image/` to that platform's expected location.

## Example Prompts

Review an existing image:

```text
Use $main-image to review this ULANZI search main image. Focus on product prominence, copy hierarchy, selling-point badge use, and whether the scene supports the click reason.
```

Plan a new image:

```text
Use $main-image to plan 3-5 search main-image directions for a FALCAM F38 quick-release accessory. Use the detail-page selling points below and explain which direction should be tried first.
```

Rewrite copy:

```text
Use $main-image to rewrite the main copy and badge copy for this product image. Give three viable directions and explain the risk of each.
```

See `examples/` for fuller sample tasks.

## Design Principles

1. Search main images are judged differently from recommendation covers or detail-page images.
2. Product subject clarity is the entry ticket, not a bonus.
3. Copy must provide a click reason, but it must not invent product benefits.
4. A good output gives several viable directions with reasons, not one forced answer.
5. Brand rules matter: a consumer accessory brand and a professional system-accessory brand should not use the same copy logic.

## Repository Notes

This repository packages the skill for sharing. The runnable skill is under `skills/main-image/`.

Do not add extra documentation inside the skill folder unless the agent needs to load it. Keep user-facing GitHub docs at the repository root.

