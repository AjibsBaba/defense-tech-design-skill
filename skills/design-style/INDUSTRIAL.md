# Style: Industrial (inspired by anduril.com)

**Feel:** a hardware maker or manufacturer. Black, military-paper tones, spec-sheet labels, and big uppercase statements.
**Use for:** hardware, robotics, aerospace, energy, manufacturing, and product launch pages for physical things.

Measured at 1440px viewport, Dec 2026.

## Fonts (free substitutes)
| Role | Original (paid) | Use instead |
|---|---|---|
| Everything | Helvetica Now Display | **Archivo** (or Inter Display) |
| Micro labels / toggles | Elios | **Geist Mono** or **JetBrains Mono** |

Weights: 400 for body and large light statements, **700 for product names**, 500 for labels.

## Type scale
| Token | Size / line-height / tracking | Use |
|---|---|---|
| hero | 80–120px **UPPERCASE** / 1.0 / -0.02em | Hero manifesto, often rendered or animated |
| display-light | 64px / 1.05 / -0.02em, 400 | Section statements |
| display-bold | 56px / 1.10 / -0.02em, **700** | Product names ("ProductOS™") |
| h2 | 40px / 1.15 / -0.02em | |
| h3 | 32px / 1.15 / -0.01em | |
| card-title | 24px / 1.15 / -0.01em, **700** | Product cards |
| body-lg | 18px / 1.3 / -0.01em | |
| body | 15px / 1.2 / -0.01em | |
| label | **12px UPPERCASE / 1.05 / +0.04em, 500** | Category, dates, "EST. 2017" |
| label-mono | 12px UPPERCASE mono, +0.03rem | Toggles, header links |

Labels sometimes break into **staggered two-line pairs** ("AUTONOMY / FOR" next to "EVERY / MISSION") laid out across the grid.

## Color
```css
--black: #010101;        /* main background, not pure #000 */
--white: #FFFFFF;
--paper: #F1F0EA;        /* warm off-white sections */
--olive: #505544;        /* military olive panels */
--steel: #8E9291;        /* neutral grey cards */
--line: rgba(1,1,1,.3);  /* hairlines on light */
--signal: #DFF140;       /* neon yellow-green accent, very sparing */
--signal-glow: 0 0 10px #DFF140, 0 0 5px #DFF140;
```
Use `--signal` only for live or status indicators and tiny dots, always with the glow. It should never be a fill for large areas.

## Shape, space, grid
- Radius: **2px on everything**: cards, images, buttons. It should look almost square but not harsh.
- Grid: **12 columns, 18px column gap, 20px row gap**, max-width **1440px**, edge-to-edge feel.
- Gaps: 4, 8, 16, 32, 48px.
- Section padding: 48–64px top, up to **112px bottom**. Sections often run full-bleed with no side padding, and the grid handles the edges.
- Image ratios: **1:1 squares**, **1.8:1**, and **ultra-wide 3:1 to 4.3:1 panoramas**.
- Shadows: none, except the signal glow.

## Components
- **CTAs are text, not buttons:** `→ FUTURE`, uppercase 12px label plus an arrow. Avoid filled pill buttons.
- **Product card:** a 2px-radius image with a 24px bold title and a 12px uppercase descriptor ("THE DIGITAL BACKBONE OF…").
- **Badge cluster:** a small emblem or logo mark centered between label pairs, with "EST. YEAR" in mono.
- **Nav:** a thin 13px top bar: logo on the left, domain links centered (Sea · Land · Air · Space), Search and Company on the right. Transparent over the hero.
- **News row:** a 12px uppercase date (`10/06/2026`) and a 15–18px title, separated by hairlines.

## Motion
- `0.3s ease-out` for hovers.
- **`1s cubic-bezier(0.19, 1, 0.22, 1)`** (expo-out) for reveals and large-image transitions.
- A cinematic hero: full-bleed looping video under the uppercase manifesto, with a preloader allowed.

## Layout recipe
1. A full-viewport black hero with looping footage and a centered UPPERCASE manifesto, with staggered label pairs and an emblem below.
2. A product showcase: alternating paper and black sections, with 56px bold product names and 1:1 or panorama imagery.
3. A domain grid (12-col): steel or olive cards with 2px radius.
4. A news list with uppercase dates.
5. A black footer with mono labels.

## Imagery (researched Dec 2026 via ui-research)
**Why this style looks the way it does:** the product is physical and impressive, so **the product is the visual**. It's shown as hero renders *and* proven in the field.

- **Hero:** full-viewport **WebGL canvas** (1440×900) plus muted looping MP4s (720p, 31–34s, with poster frames). Uppercase type sits on top.
- **Product bento:** a black background, **~8px gaps**, tiles of mixed size. Each tile is one product, labelled **bottom-left in white** (24px bold), over an **eased 13-stop scrim** from `rgba(1,1,1,0)` to `#010101`:
  ```css
  background: linear-gradient(180deg, rgba(1,1,1,0) 0%, rgba(1,1,1,.02) 9%, rgba(1,1,1,.08) 20%,
    rgba(1,1,1,.2) 35%, rgba(1,1,1,.4) 52%, rgba(1,1,1,.65) 72%, rgba(1,1,1,.85) 88%, #010101 100%);
  ```
- **Mix two media on purpose:** **CGI hero renders** (aircraft in a hangar, a factory at dusk, a missile on a dark blueprint grid) next to **real field photos** (a vehicle on a hillside, a sub underwater). Renders show ambition, and photos prove it exists.
- **Ratios:** 1:1 squares, 1.8:1, **3:1 and 4.3:1 ultra-wide panoramas** (also used for video). **2px radius on everything.**
- **Software product** (e.g. an OS): an abstract glowing UI fragment, teal or blue on dark, not a literal screenshot.
- **News:** aerial renders of facilities at 16:9 next to the headline.
- **Glass:** `backdrop-filter: blur(8px)` up to `blur(64px)` on overlays and menus over imagery.
- **No illustrations, no icons in content**, no CSS filters. The one bright color is the `--signal` glow.
- ⚠️ The original leaves 11 of 12 images with empty alt text and has **no pause control** on its looping video. Don't copy that. See the shared imagery rules in SKILL.md.
