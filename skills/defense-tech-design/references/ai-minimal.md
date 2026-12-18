# Style: AI Minimal (inspired by scale.com)

**Feel:** a modern AI or software company. Large calm sentences, soft grays, rounded cards, and mono category tags.
**Use for:** AI products, developer tools, SaaS, data platforms, and research labs.

Measured at 1440px viewport, Dec 2026.

## Fonts (free substitutes)
| Role | Original (paid) | Use instead |
|---|---|---|
| Text + headlines | Aeonik Pro | **Manrope** or **Geist** |
| Tags / eyebrows | Aeonik Mono | **Geist Mono** |

Weights: **400 for nearly everything, including 64px headlines.** Use 500 and 600 only for 14px labels and buttons.

## Type scale
| Token | Size / line-height / tracking | Use |
|---|---|---|
| display | **64px / 1.0–1.05 / -0.01em, 400** | Hero sentence, section statements |
| h2 | 40px / 1.25 / -0.01em | |
| h3 | 32–36px / 1.1–1.2 / -0.01em | Feature titles, stats |
| lead | **24px / 1.5 / -0.01em** (the most-used size) | Large body copy |
| body-lg | 20px / 1.5 | |
| body | 16px / 1.5 (or 1.3 in UI) | |
| small | 14px / 1.43 | Nav, captions |
| label | 14px / 1.5, **600** | Card labels |
| tag | **11–13px mono UPPERCASE / +0.05em** | "PUBLIC SECTOR", "COMPANY" |

**Signature move:** two-tone sentences. One clause is in the accent color (`--accent`) and the rest is black or gray, all at 24–32px.

## Color
```css
--black: #000000;
--ink: #212121;
--text-2: #575757;
--text-3: #929292;
--text-4: #C7C7C7;      /* also outline-button borders */
--surface: #EAEAEA;     /* secondary buttons, cards */
--surface-2: #F2F2F2;
--bg: #FFFFFF;
--accent: #72CE7B;      /* soft green, used for highlighted text */
--accent-deep: #193A29; /* dark green panels */
--earth: #A8927C;       /* warm tan accent panels */
```

## Shape, space, grid
- Radius scale: **4 (small) · 6 (secondary buttons) · 8 (primary buttons) · 12 · 16 (cards)**.
- Gaps: **8, 12, 16, 24, 64px** (a 4/8 base).
- Card padding: **32px** all round (40px for large cards).
- Grid: **12 columns with an 8px gap** (also 8, 4 and 3 columns). Max-width 1440px, with 1024px for reading sections. Text blocks are capped at ~**404px**.
- Shadow: only Tailwind-style `0 1px 3px rgba(0,0,0,.1), 0 1px 2px -1px rgba(0,0,0,.1)` on raised cards. Otherwise use flat gray fills.

## Components
- **Primary button:** 40px tall, **black fill**, white 16px regular text, **8px radius**, 16px horizontal padding.
- **Secondary button:** 36–37px tall, #EAEAEA fill, black text, 6px radius ("Learn More").
- **Outline button:** 1px #C7C7C7 border, #929292 14px text, 8px radius ("Log in").
- **Card:** #EAEAEA or #F2F2F2 fill, 16px radius, 32px padding, a mono uppercase tag on top and a 24px title.
- **Nav:** **fixed, 88px tall, transparent**. Logo, then 4 menu triggers (Products, Solutions, Research, Resources), then Log in (outline) and Get Started (black) on the right.
- **"Scroll to explore" affordance:** small text plus a square arrow button at the bottom-right of the hero.

## Motion
- `0.3s cubic-bezier(0.4, 0, 0.2, 1)` (standard ease) for colors.
- 0.6–1s for scroll reveals. Hero 3D or WebGL moments are allowed, but keep everything else still.

## Layout recipe
1. A full-bleed video hero (rounded inset frame) with a centered 64px white sentence, the fixed transparent nav, and "Scroll to explore".
2. A logo wall of customers.
3. A large two-tone statement paragraph at 24–32px.
4. A use-case card grid (12-col, 8px gap, 16px radius cards with mono tags).
5. A research or blog row, then a dark green or black CTA band, then a minimal footer.

## Imagery (researched Dec 2026 via ui-research)
**Why this style looks the way it does:** the product is *data and models*, which are invisible. Scale visualises **data as physical objects** (stacked glass panes) and shows **the real world the data comes from** (first-person footage).

- **Hero:** a full-bleed live-action interview or video in a **rounded 16px inset frame**. Measured: 1920×1080, 22s, muted loop, under a flat **42→58% black scrim** (`linear-gradient(rgba(0,0,0,.42), rgba(0,0,0,.58))`).
- **Signature visual:** a **scroll-driven WebGL scene** (full 1440×900 canvas, black). Translucent **wireframe "glass" panes** are stacked in 3D, each holding a dataset, an image grid or a map, with thin white annotation lines. Each scroll step is one pane plus a small mono label, a 40px title, one sentence and an outline button.
- **Short loops in cards:** 6–9s, 720–1080p clips (e.g. **first-person footage of hands doing a task**) paired with a solid **dark-green `#193A29` stat panel** ("90% of …" at 32px).
- **Image cloud:** small square thumbnails floating at varied sizes on `#EAEAEA`, to show breadth (models, customers, domains).
- **Ratios:** **1:1 and 16:9**. Images have 0 radius and get rounded by their 16px card.
- **Icons:** **filled, 16–20px**, centered in a **white rounded tile** (~40px, 8px radius) at the top of gray cards. A thin 2px stroke is used only for arrows.
- **Delivery:** every image goes through automatic format conversion (WebP/AVIF) and is **lazy-loaded with srcset**. The largest image source is only 720px wide, because cards are small.
- **No illustrations**, no CSS filters, no photo grading in CSS.
- ⚠️ The original's alt text is generic ("Impact image") and there's **no pause control** on its WebGL or video. Don't copy that.
