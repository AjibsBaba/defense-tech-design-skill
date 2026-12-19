---
name: ask-dtd
description: Ask which skill in the defense-tech design set fits your situation. A router over design-style, review-page and seo-aeo.
disable-model-invocation: true
---

# Ask DTD

Before you describe or recommend a skill, read that skill's SKILL.md. The summaries here are only for orientation. Then recommend **one** skill (or one short sequence), say why in one sentence, and name the skill to use next. Don't recite this whole map back.

## The main flow: idea → shipped page

1. **Don't know which look fits?** Run **`/design-style`** and let it choose from the product type: government or enterprise software → Institutional, hardware → Industrial, AI or SaaS → AI Minimal, filmable work → Cinematic, models, APIs and developer platforms → Terminal. If two styles both fit, build both with **`/prototype`** (Emil Kowalski's set) and pick.
2. **Need a component the style files don't cover** (mega-menu, data table, pricing table, search)? Run **`/ui-research`** (Emil Kowalski's set) first for the behaviour, then restyle it with `design-style`.
3. **Build it** with **`/design-style`**. Start from its `TOKENS.md`, which has every token as a CSS variable, look at the live demo for layout, then swap in the project's own imagery and copy.
4. **Check it** with **`/review-page`**. It measures the page at desktop and phone widths against the rules and returns ranked fixes.
5. **Publish it** with **`/seo-aeo`**: server rendering, one H1, meta, JSON-LD, robots.txt, llms.txt and quotable copy.
6. **Polish it** with **`/emil-design-eng`**, `better-typography` or `review-animations` if they're installed.

## Standalone
- **An existing site has search or AI-visibility problems, whatever its look** → `/seo-aeo` on its own.
- **A finished page just needs a verdict** → `/review-page` on its own.
