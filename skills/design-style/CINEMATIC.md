# Style: Cinematic (inspired by spacex.com)

**Feel:** mission control. Every screen is a full-bleed film frame with one headline and one button. The footage does all the talking.
**Use for:** launches, space, aviation, energy, events, and any company whose work is filmable and spectacular.

Measured at 1440×900 and 375×812, Dec 2026.

## Fonts
| Role | Font | License |
|---|---|---|
| Everything | **D-DIN** (Datto, by Charles Nix) | **Free, SIL OFL 1.1.** This is the same font SpaceX uses, so no substitute is needed |
| Countdown / data | **Roboto Mono** | Free (Apache 2.0) |

Fallback if D-DIN isn't available: **Barlow** or **Rajdhani** (both OFL, DIN-like).

## Type scale
| Token | Desktop | Mobile | Use |
|---|---|---|---|
| hero | **70px / 1.05**, 400 | 38px | One headline per full-screen chapter |
| h2 | 56px / 1.08, 400 | 32px | Chapter headlines |
| body | 16px / 1.65, +0.02em | 16px | One short paragraph under the headline |
| nav | **13px / 0.94 / +0.09em, 700, UPPERCASE** | (menu) | Top nav links |
| label | 12px UPPERCASE / 2.0 | 12px | Captions, section tags |
| mono | 16px UPPERCASE Roboto Mono | 16px | **Countdown "T-2D 12:27:01"** above the hero title |

Headlines are **regular weight, not bold**, with normal letter spacing.

## Color
```css
--bg: #000;
--white: rgb(240,240,250);        /* cool blue-white, never pure #fff for text */
--white-90: rgba(240,240,250,.9); /* body text */
--white-10: rgba(240,240,250,.1); /* hairlines */
--btn: #fff; --btn-text: #000;
```
No accent color. Mars red and fire orange come from the footage.

## Layout: the "chapter stack"
- The homepage is about **17 full-viewport chapters** stacked vertically. Each is **100vh**, with a 1920×1080 muted, looping, inline video (13–133s) or a still.
- **Copy sits bottom-left** (or left-middle): an optional mono countdown, a 56–70px headline, an optional one-sentence paragraph (max ~440px), and one button.
- **Scrim on the text side only:** `linear-gradient(to left, rgba(0,0,0,.78), transparent)` for left-aligned copy, plus `linear-gradient(180deg, rgba(0,0,0,.6), transparent)` at the top under the nav, and a fade to black at the bottom.
- **Nav:** a transparent bar on top: wordmark, 7 uppercase 13px links, a right-aligned utility link.

## Buttons
- **White fill, black text, 42px tall, 2px radius,** 16px regular, followed by "→" ("Watch →", "Explore →").
- One button per chapter. There are no secondary buttons.

## Imagery
- **Real footage of real hardware:** launches, landings, the factory, Mars renders. It's cinematic and graded in the file, with no CSS filters.
- **Mobile gets its own square 1:1 cuts** (1080×1080, e.g. `…_1x1.mp4`, `Mobile_v4_…mp4`), not a crop of the 16:9 file.
- Supporting cards are 1.51:1 with 0 radius.

## Motion
- **`0.58s cubic-bezier(0.16, 1, 0.3, 1)`** (expo-out) for text reveals as each chapter enters.
- 0.3s ease for hovers.

## Mobile
- Hamburger menu, with each chapter still a full-height card.
- Headline at **55%** of desktop (70 → 38px). Buttons keep their 42px height.

## ⚠️ Don't copy
- **No pause control** on any of the 4+ autoplaying loops (a WCAG 2.2.2 failure).
- **Empty `alt` on content images**, and **no `<h1>`** (every headline is an `<h2>`).
- SEO plumbing: see the SpaceX rows in the `seo-aeo` skill's RESEARCH.md (client-side rendered with 1 word of HTML, no robots.txt, no sitemap).
