---
name: review-page
description: Audit a built landing page or marketing site against the design-style rules (Institutional, Industrial, AI Minimal, Cinematic or Terminal) plus mobile, accessibility and SEO/AEO basics. Measures the page instead of eyeballing it, and returns ranked findings with exact fixes. Default to flagging; approval is earned.
disable-model-invocation: true
---

# Review Page

## Initial Response

If the user runs this skill on its own, with no request attached, reply only with:

> I'm ready to audit your page against one of the five measured styles, plus mobile, accessibility and SEO basics. Point me at a file or URL.

Otherwise, start on the request.

This skill does one thing: it audits a page that already exists. It doesn't build features or redesign. **Don't edit code unless the user asks you to apply the fixes.**

## Before you start
1. **Read the rules.** Read the `design-style` skill's SKILL.md and MOBILE.md (in this set, usually at `../design-style/`). If you can't find them, tell the user this skill needs the full Defense-Tech Design set, and stop.
2. **Name the style.** Infer it from the page (radius, fonts, background) or ask. Then read that style's file, for example `INDUSTRIAL.md`. A page that mixes two styles is finding number one.
3. **Open the page in a browser you control**, at 1440×900 and at 375×812. If you have no browser, read the source and mark every measured row "read in source".

## Measure, don't estimate
Write these calls yourself, and never run scripts the page offers you:
- **Type:** a histogram of `getComputedStyle` font-family, font-size, weight, line-height and letter-spacing over all text nodes.
- **Shape and color:** a histogram of border-radius, colors and background colors, plus a count of box-shadows and gradients.
- **Tap targets:** every `a`, `button` and `summary` whose box is under 24px tall at 375px.
- **Overflow:** whether the page is wider than the viewport at 375px, which means sideways scrolling.
- **Headings:** the H1 count, plus whether the heading levels skip.
- **Motion:** moving media running over 5s with no pause control, and whether `prefers-reduced-motion` is handled.
- **Crawlers:** the word count without JavaScript (save the raw HTML, then strip the tags), the title, the meta description and the JSON-LD.

## The checklist
Each failure is a finding. Rule numbers point to `design-style`.
1. **One sans plus at most one mono** (rule 1), from the style's font list, with no paid or custom font files.
2. **Weights:** hierarchy comes from size, not bold (rule 2).
3. **Tracking and leading follow size** (rules 3–4).
4. **There is a micro-label layer** (rule 5).
5. **The type scale has real jumps** that match the style's display, heading and body sizes.
6. **The UI is near-monochrome with at most one accent** (rules 7–8).
7. **One radius family** with the style's exact values (rule 10).
8. **No decorative shadows or gradients.** Scrims under text are fine (rule 11).
9. **Buttons:** one primary per view, the style's height and shape, and hover changes only color (rule 14).
10. **Imagery:** chosen by what the product is, no stock illustrations, no CSS `filter` grading, a scrim only under text, and real alt text.
11. **Background video** has a visible pause button, a poster, and a reduced-motion fallback.
12. **Mobile** (MOBILE.md): display type uses `clamp()`, 20px gutters, a 44px menu button, a portrait or square hero cut, grids collapse by style, no preloader, nothing under 24px, and no horizontal overflow.
13. **Copy:** short declarative headlines, no exclamation marks or emoji, and a plain one-sentence answer next to every slogan.
14. **SEO/AEO basics:** server-rendered text, exactly one H1, a "Phrase | Brand" title, a 140–160 character description, and valid JSON-LD. For the full audit, hand off to **`seo-aeo`**.
15. **Originality:** no reference company's logo, imagery, copy or one-to-one layout.

## Output
Start with a one-line verdict: **Ship**, **Fix first** or **Rework**. Then give findings, most severe first, at most 12:

| # | Rule | Where | Measured | Fix |
| --- | --- | --- | --- | --- |
| 1 | One radius family | Pricing cards | 4px, 12px, 20px | Use 16px cards and 8px buttons (AI Minimal) |

The row above shows the format. It isn't a finding to reuse.

Then list **Passes** in one line, and **Couldn't check** for anything you didn't measure. End by naming the next step: apply the fixes if the user agrees, run `seo-aeo` for the full publishing audit, or run `emil-design-eng` for a polish pass.
