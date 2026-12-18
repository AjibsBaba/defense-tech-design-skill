# Style: Institutional (inspired by palantir.com)

**Feel:** a serious, trusted institution. Editorial and newsroom-like. Calm, white, gray, and square.
**Use for:** enterprise platforms, government or public-sector software, consultancies, data companies, annual-report style pages.

Measured at 1440px viewport, Dec 2026.

## Fonts (free substitutes)
| Role | Original (paid) | Use instead |
|---|---|---|
| Text + headlines | Alliance No.1 | **Inter** or **Hanken Grotesk** |
| Display + micro labels | Alliance No.2 | Same family. Keep to one family. |

Use **only weight 400** almost everywhere. Use 600 sparingly for tiny emphasis. Never use bold headlines.

## Type scale
| Token | Size / line-height / tracking | Use |
|---|---|---|
| display | 80px / 1.0 / **-0.05em** | Single hero word or phrase over imagery |
| h1 | 68px / 1.2 / -0.04em | Page titles |
| h2 | 48px / 1.33 / -0.042em | Section statements |
| h3 | 34px / 1.06 / -0.05em | Card and feature headlines (white on image) |
| lead | 20px / 1.1 | Nav and large links |
| body-lg | **18px / 1.39** (the most common size) | Default reading size |
| body | 16px / 1.43 | Card descriptions |
| button | 12px UPPERCASE / -0.02em | Ghost buttons ("SEE ALL") |
| label | **10px UPPERCASE / 1.6 / +0.05em** | Eyebrows, dates, sources ("THE TIMES, JUNE 9") |

## Color
```css
--ink: #1E1F2B;          /* primary text, slightly blue-black */
--ink-ui: #1E2124;       /* button borders, dark fills */
--ink-deep: #0D0E10;     /* darkest sections */
--text-2: #666666;       /* secondary text */
--text-3: #B9B9B9;       /* tertiary on dark */
--surface: #F3F3F3;      /* cards and alternating sections */
--surface-2: #EFEFEF;
--line: #AAAAAA;         /* outlines */
--line-soft: #DBDBDB;
--glass: rgba(255,255,255,.2); /* chips over imagery */
--bg: #FFFFFF;
```
No brand accent color. The photography supplies all the color.

## Shape, space, grid
- Radius: **4px** default, **6px** images and cards, **2px** chips, **0px** primary CTA (square).
- Gaps: 10, 20, 30px (a 10-based rhythm).
- Section padding: ~72px top / 58px bottom × 30px sides, with big sections at 100px.
- Grid: 12 columns, **30px gutter**, max-width **1440px**. Text columns are capped at **600px**.
- Card rows: 4 columns. Card image ratio is about **1.64:1** with 6px radius.
- Shadows: almost none (`0 2px 10px rgba(0,0,0,.1)` only on overlays).

## Components
- **Primary CTA:** 40px tall, white fill, **1px solid --ink-ui, 0 radius**, 16px regular, ~12px horizontal padding. On hover it inverts to a dark fill with white text.
- **Ghost CTA:** 12px UPPERCASE, 1px --ink border, 4px radius, 18px horizontal padding.
- **Chips / tabs row:** a horizontal strip of 18px text chips on white, 2px radius, with a gray active state.
- **News card:** a 6px-radius image (1.64:1) with a 10px uppercase source and date label above a 34px headline at -0.05em.
- **Nav:** sticky, transparent over the hero, logo on the left, then one outlined CTA, a search icon and a menu icon on the right. Adds a thin announcement bar on top for key news.

## Motion
- `0.3s ease` for color and background. `0.35s ease-in-out` for menus and panels.
- No bouncy motion. Use slow fades.

## Layout recipe
1. An announcement bar, then the nav over a full-bleed photo or video hero with one huge light-weight word.
2. A chip row of product names.
3. A "Featured News" 4-up card grid on white.
4. Alternate white and #F3F3F3 sections, with statement h2s at 48px.
5. A dark footer (#1E2124) with 10px uppercase column labels.

## Imagery (researched Dec 2026 via ui-research)
**Why this style looks the way it does:** the product is software, so there's nothing physical to photograph. Palantir shows **the people and places the software serves**, and uses **type as the visual** for product names.

- **Hero:** cinematic, **low-key (very dark) live-action video**. A lone figure backlit in a doorway, factories, ships, dusk. Mostly near-black with one strong light source. Measured: 2560×1440 MP4, 51s, muted, looping, inline, with a poster frame and **a visible "Pause background video" button**.
- **Brand render:** one 3D render of the logo mark under a volumetric blue-violet spotlight, used as a section divider. Use one per page at most.
- **Product names as images:** Foundry / Ontology / Apollo are set as huge text rows (~80px) with a one-line description and a small index number on the right. There are **no screenshots on the homepage**.
- **News cards:** editorial photos at **1.64:1, 6px radius**, with alt text. A lone 1.5:1 dusk or twilight photo is used for the careers block.
- **Testimonials:** text only, with company name in uppercase. **No headshots or logos.**
- **No illustrations, no icons in content**, and no CSS filters. Icons are UI only: 16px, 1px stroke, or 12px filled.
- **Grading:** baked into the footage (cool, desaturated, crushed blacks). The light sections use no scrim. Text over video sits in the dark areas.
