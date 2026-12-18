# Style: Terminal (inspired by x.ai, now spacexsi.com)

**Feel:** a frontier AI lab's console. Pure black, dense small type, square everything, hairline grids, and data rendered as glowing particle fields.
**Use for:** AI models, APIs and developer platforms, research labs, infrastructure and compute.

Measured at 1440×900 and 375×812, Dec 2026. (`x.ai` redirects to `spacexsi.com`.)

## Fonts (free substitutes)
| Role | Original (custom) | Use instead |
|---|---|---|
| Text + headings | "Greek Tau" / variable "xVf" (200–800) | **Inter** or **Geist** |
| Code / mono accents | "cursorDisplay" | **Geist Mono** or **JetBrains Mono** |

## Type scale
Small and dense. Most text on the page is 14px.
| Token | Desktop | Mobile | Use |
|---|---|---|---|
| h1 / h2 | **32px / 1.25, 500** | 24px | Every heading is this size. Hierarchy comes from position, not size |
| lead | 20px / 1.6, 400 | 18px | Hero sub-line |
| body / UI | **14px / 1.43–1.71, 500** | 14px | Almost everything |
| eyebrow | 14px, 60% white, with a coloured square marker | 14px | "■ Latest news", "■ Enterprise" |
| tag | 11px UPPERCASE, +0.025em, 600 | 11px | "NEW" badge |

Use 16px for body if readability matters more than density. The original's 14px body is below the skill's 16px rule.

## Color
```css
--bg: #000;
--panel: #141414;                     /* cards, sections */
--text: #fff;
--text-2: rgba(255,255,255,.6);       /* most secondary text */
--fill-1: rgba(255,255,255,.16);      /* secondary buttons */
--fill-2: rgba(255,255,255,.24);      /* hover */
--hairline: rgba(255,255,255,.08);    /* grid lines, borders */
--btn-dark: #3A3A3A;                  /* "Contact sales" */
--marker-red: #FF1A1A;                /* tiny square markers and dots only */
--marker-blue: #0055FF;               /* "NEW" badge, section markers */
```

## Shape, space, grid
- **0px radius everywhere:** buttons, cards, badges, images.
- **Hairline grids:** a `1px` grid gap over a hairline-coloured background, so cells are separated by 1px lines.
- Max-width **1280px**. Gaps of 8 and 16px.
- **Stats rows:** big numbers (400M+, 200K, 122) in cells separated by hairlines, each with a small label.

## Buttons
- **32px tall, 14px / 500, 0 radius,** with "›" or "↗" after the label.
- Primary: **white fill, black text** ("Open Grok"). Secondary: **16% white fill** ("Learn more"), or `#3A3A3A` ("Contact sales"). Tertiary: 1px `#292929` outline.
- Fast **0.15s** transitions (`cubic-bezier(.4,0,.2,1)`).

## Imagery
- **No photography.** The page uses one image (a product banner at 3.54:1).
- **Particle dot-field canvases:** about six WebGL canvases. Thousands of tiny dots form a horizon arc, a wave, or a terrain, in blue and white with **red highlight dots**. They're used for the hero, section backdrops, and card art.
- **Text on a particle field sits on solid black highlight boxes** (`background:#000` on inline spans, `box-decoration-break: clone`) to stay readable without a scrim.
- Customer **logo marquee** in grayscale.

## Mobile
- Logo, a "Try Grok" button (32px), and a **32×32** menu button. That passes the 24px minimum but is under the skill's 44px target.
- Headings drop only **25%** (32 → 24px). Body stays 14px.
- Fewest undersized tap targets of any reference (3 of 60).

## Why it works
Density says "this is a tool for builders, not a brochure". The particle fields make an invisible product (a model) feel enormous, without stock photos.
