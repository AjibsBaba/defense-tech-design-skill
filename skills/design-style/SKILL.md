---
name: design-style
description: Design system and rules for the clean, modern "US defense-tech / frontier-tech" web look, distilled from measurements of palantir.com, anduril.com, scale.com, spacex.com and x.ai. Use when designing or building a landing page, marketing site, or UI that should feel like Palantir, Anduril, Scale AI, SpaceX, xAI, or similar serious enterprise, defense, space, hardware or AI companies, or when the user asks for a "defense tech", "institutional", "industrial", "AI minimal", "cinematic" or "terminal" look. Gives five styles with exact tokens (type scale, color, radius, spacing, grid, buttons, motion) using free fonts only.
---

# Design Style

## Initial Response

If the user runs this skill on its own, with no request attached, reply only with:

> I'm ready to build in one of five measured styles: Institutional, Industrial, AI Minimal, Cinematic or Terminal. My values come from measuring palantir.com, anduril.com, scale.com, spacex.com and x.ai.

Otherwise, start on the request.

Five measured styles share one set of principles. **Pick one style per project. Don't mix them.**

| Style | Inspired by | Feel | Read |
|---|---|---|---|
| **Institutional** | Palantir | Trusted institution, editorial, square, white and gray | [INSTITUTIONAL.md](INSTITUTIONAL.md) |
| **Industrial** | Anduril | Hardware maker, black and paper, uppercase, spec labels | [INDUSTRIAL.md](INDUSTRIAL.md) |
| **AI Minimal** | Scale AI | Modern AI/SaaS, calm sentences, rounded gray cards | [AI-MINIMAL.md](AI-MINIMAL.md) |
| **Cinematic** | SpaceX | Mission control: stacked full-screen film chapters, one headline and one white button each | [CINEMATIC.md](CINEMATIC.md) |
| **Terminal** | xAI | Frontier-lab console: pure black, dense 14px type, 0 radius, hairline grids, particle fields | [TERMINAL.md](TERMINAL.md) |

**Choosing:** software for governments or enterprises → Institutional. Physical products, hardware or manufacturing → Industrial. AI products or SaaS for business buyers → AI Minimal. Spectacular, filmable work (launches, aviation, energy, events) → Cinematic. Models, APIs and developer platforms for builders → Terminal. If it's unclear, ask the user with one question showing the options.

After choosing, **read that style's file** and use its tokens exactly.

---

## Shared rules (apply to every style)

### Typography
1. **Use one sans family, plus at most one mono for labels.** Never add a third face.
2. **Use few weights.** Big headlines are usually **regular (400)**. Size creates hierarchy, not boldness. Industrial is the only exception, using 700 for product names.
3. **Track by size:** headlines ≥32px get **negative** tracking (-0.01 to -0.05em). Uppercase labels ≤13px get **positive** tracking (+0.04 to +0.05em).
4. **Line height by size:** display 1.0–1.1, headings 1.1–1.25, body 1.3–1.5.
5. **Use a micro-label layer:** 10–13px UPPERCASE (often mono) for eyebrows, categories, dates and sources. This is the "spec sheet" signature of the whole genre.
6. **Use big size jumps:** a hero of 64–80px next to body of 16–18px. Avoid timid in-between scales.

### Color
7. **Keep the UI near-monochrome:** black, white and 4–6 grays. Color comes from **photography and video**, not from UI chrome.
8. **Use at most one accent**, sparingly, for highlighted text, a status dot or a panel. Never for big gradient fills.
9. **Avoid pure #000 on huge areas** where the style says otherwise. Use the style's exact ink values.

### Shape and space
10. **Use one radius family per style** (Institutional 0–6px, Industrial 2px, AI Minimal 4–16px, Cinematic 2px, Terminal 0px). Apply it everywhere consistently.
11. **No decorative shadows or gradients.** Use flat fills and hairlines (1px) instead.
12. **Use a 12-column grid, max-width 1440px.** Reading text is capped at about 400–600px wide.
13. **Generous section padding** (≥48px, often 72–112px). White space is what makes it look premium.

### Components
14. **Buttons are 40px tall,** with 14–16px **regular-weight** text and one primary per view. Hover only changes color (0.25–0.3s).
15. **Nav:** logo on the left, 4–6 text links, one CTA on the right. It's transparent over a full-bleed hero, then sticky or fixed.
16. **Hero:** full-bleed photo or video, plus one short sentence or word in very large light type. Use no stock illustrations or 3D blobs.
17. **Cards:** an image (style ratio) plus a micro label plus a headline. No borders and shadows together.

### Imagery (researched via ui-research, Dec 2026; per-style details in each style file)
- **First, choose the visual by what the product is:**
  - **Physical product → the product is the image.** Use hero renders plus field photos (Industrial).
  - **Software → show the people and places it serves.** Use cinematic photo or video, with product names set as type (Institutional).
  - **Data or AI → turn the data into an object.** Use 3D glass panes or data grids, plus footage of where the data comes from (AI Minimal).
- **No flat vector illustrations or stock people.** None of the five references used any. Use photography, CGI renders or real-time 3D.
- **Abstract concepts get a single render set.** If you need visuals for ideas, use one material, one lighting setup, one camera angle and one background for all of them (Teenage Engineering does this with white clay on `#D3D4D7`, all 1:1). Never mix icon packs and illustrations.
- **Grade inside the image file, not with CSS.** None of the references use `filter` on images. Darken only *under text*, with a scrim: an eased multi-stop gradient for labels on tiles, or a flat 40–60% black over a hero video.
- **Icons are UI only:** 16–20px, one family, filled *or* 1px stroke. Never use decorative icon grids as content.
- **Rounding:** images take the style's radius, or 0 radius inside a rounded card that clips them.
- **Background video:** `autoplay muted loop playsinline`, a `poster` frame, no controls, **and a visible pause button** (WCAG 2.2.2 requires one for anything moving for more than 5s; only Palantir has it). Under `prefers-reduced-motion`, show the poster instead. Hero loops can be 20–50s at 1080p. Card loops should be 6–10s at 720p.
- **WebGL or 3D heroes** are a signature move (Anduril, Scale), but they're optional. Always build a static fallback image first.
- **Delivery:** AVIF or WebP at quality ~75, `srcset` up to 3840w (the Next.js defaults are 640–3840 device sizes, WebP, quality 75), `loading="lazy"` below the fold, and `fetchpriority="high"` on the hero poster. Never ship 8000px PNGs (Palantir does).
- **Alt text:** describe what the image shows. Use `alt=""` when it's decorative or just repeats the headline next to it. Never use "image of…" or generic labels.
- **Placeholders when building:** use clearly-marked placeholder photos or renders and list the shots needed (subject, ratio, light). Never use the reference companies' own imagery.

### Motion
18. Use 0.3s ease for hovers and 0.6–1s expo-out for reveals. Motion should be slow, cinematic or absent, never bouncy. Respect `prefers-reduced-motion`.

### Copy
19. Write short, declarative, mission-level headlines ("Reliable AI systems for critical decisions."). Use no exclamation marks or emoji. Write numbers as numerals.

---

## Fonts and licensing (must follow)
The original sites use **paid or custom** fonts: Alliance (Degarism), Helvetica Now (Monotype), Elios (ATK Studio), Aeonik Pro and Mono (CoType), and xAI's custom faces. **The exception is SpaceX's D-DIN, which is free (SIL OFL 1.1).** Cinematic uses it directly, self-hosted from datto.com/fonts/d-din or Font Squirrel. **Never download, self-host or link the paid or custom font files.** Use the free (OFL) substitutes from each reference, loaded from Google Fonts:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<!-- Institutional --> <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap" rel="stylesheet">
<!-- Industrial -->    <link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;500;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<!-- AI Minimal -->    <link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600&family=Geist+Mono&display=swap" rel="stylesheet">
<!-- Cinematic -->     D-DIN self-hosted (OFL) + <link href="https://fonts.googleapis.com/css2?family=Roboto+Mono&family=Barlow:wght@400;500&display=swap" rel="stylesheet"> (Barlow = fallback)
<!-- Terminal -->      <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500&family=Geist+Mono&display=swap" rel="stylesheet">
```
If the user owns a license for the original font, they can swap it in. Mention that option, but don't assume it.

## Originality (must follow)
Learn from the **system**, not the brand. Never copy logos, product names, photography, copy text, or a page layout one-to-one. Use placeholder imagery and the user's own content, so the result looks like *this genre* and not like a clone of one company.

## Workflow
1. Choose the style (ask if unclear), then read its style file.
2. Put the tokens into CSS custom properties (or a Tailwind theme) before writing any components.
3. Build in the order: nav → hero → one content section → buttons and cards → footer.
4. Check against the shared rules above: count fonts, weights, radii and accent uses.
5. Check at 1440px and 375px. **Read [MOBILE.md](MOBILE.md) before building any real page.** For anything that will be published, also run the **`seo-aeo`** skill. In short:
   - **Mobile:** display type at about 50–64% using `clamp()`, 20px gutters, a menu button of at least 44px (or a bottom thumb bar for Institutional), a dedicated portrait hero video, grids collapsing by style, and no preloader.
   - **SEO:** render on the server so all text is in the first HTML response, one `<h1>`, a "Phrase | Brand" title, canonical and OG tags, and an Organization/WebSite/WebPage JSON-LD `@graph`.
   - **AEO:** a spec-compliant `/llms.txt`, an AI-crawler policy that matches the firewall, plain one-sentence answers next to every slogan, specs as real text, and FAQ blocks.

   These three sites look great on phones, but Palantir and Anduril send only 4–9 words of HTML before JavaScript runs, and none of the three has an `<h1>`. Follow MOBILE.md and `seo-aeo`, not the sites, on this.

## Demo (start from it, don't rebuild it)
- [TOKENS.md](TOKENS.md): every style's tokens as CSS custom properties. Start the stylesheet from these.
- **Live demo:** https://ajibsbaba.github.io/defense-tech-design-skill/ ([source](https://github.com/AjibsBaba/defense-tech-design-skill/blob/gh-pages/index.html)). One page shows all five styles with a switcher, plus mobile layouts at ≤800px, a WCAG 2.2.2 pause control, an SEO head, a JSON-LD @graph, and an FAQ. If you can fetch it, read its source for layout patterns. Replace the CSS placeholder images and the "Meridian" copy with the project's own.
- The `llms.txt` and `robots.txt` templates live in the `seo-aeo` skill.

## Working with other skills
This skill covers the **look** (tokens and page-level patterns). It doesn't cover how every component **behaves**. Combine it with these:

- **`ui-research` (Emil Kowalski): use before building any component the references don't cover.** Examples: mega-menus, data tables, filters, search, forms, map or dashboard UI, careers pages, product spec pages.
  - Run its workflow with this genre as the context. Include at least one of palantir.com, anduril.com or scale.com among its 4–6 references (whichever matches the chosen style), plus a product from outside the genre, an open-source implementation, and the WAI-ARIA pattern.
  - Its rule "memory tells you where to look, never what you saw" also applies here. Measure values with `getComputedStyle`. Never quote them from memory.
  - Take the **behavior** from its recommendation (states, keyboard, motion, copy). Then restyle with **this skill's tokens**. If the two conflict on looks, this skill wins. On behavior or accessibility, ui-research wins.
  - When it finds a new repeated pattern worth keeping, add it to the matching style file (for example `INDUSTRIAL.md`) with its source and date.
- **`review-page`** (this set): audit the finished page against these rules and the chosen style. **`seo-aeo`** (this set): the publishing checklist.
- **`emil-design-eng`, `better-typography`, `better-layout`**: a polish pass after building.
- **`review-animations` / `animate`**: when adding the hero reveals or hover motion.
- **`prototype`**: when choosing between two of the styles for a project. Build both and compare.

## Keeping the references fresh
The values were measured in Dec 2026 and the sites will change. To update a style, re-measure the live site at a 1440px viewport. Use `getComputedStyle` histograms of font size, weight, line height, tracking, colors, radii, gaps and grid columns. Then update the style file and its date.
