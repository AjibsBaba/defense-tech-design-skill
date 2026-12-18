# Mobile (researched Dec 2026 via ui-research)

Measured on palantir.com, anduril.com, scale.com, spacex.com and x.ai (which redirects to spacexsi.com) at a 375×812 viewport.

**Summary:** all five look great on phones. Copy their mobile patterns, not their tap targets.


## What they do
| | Palantir | Anduril | Scale |
|---|---|---|---|
| Nav | Logo at top. **Menu, search and "Get Started" in a fixed bottom bar** (square 40px buttons, thumb zone) | Logo + **28×28 hamburger** (too small) | 70px bar: logo, "Get Started" (153×40), **40×40 menu** |
| Display type | Product-name rows 80 → **72px** (type is the visual, so it barely shrinks) | 56 → **36px** (≈64%) | 64 → **32px** (50%) |
| Body | 18px (unchanged) | 18px | Lead 24 → **20px** |
| Hero media | **A dedicated portrait video file** (1080×1920) | **A dedicated portrait video** (406×722) | The same video in a rounded inset card, cropped portrait |
| Grids | News cards become a **horizontal swipe row with the next card peeking in** | Bento becomes **one column of 1:1 square cards** (335px), each with an added tagline and ↗ | 12-col becomes 1 column. Cards stack |
| Gutters | 20px | 20px | 16px (hero inset), 32px text |
| Tap targets under 24px | 74 of 207 | 13 of 44 | 31 of 66 |
| Extras | — | **A preloader** (neon bar on black) before content | WebGL still runs on phones |

## Rules
1. **Nav:** logo plus one primary CTA plus a menu button **of at least 44×44px**. Institutional may use Palantir's **bottom thumb bar** (menu · search · CTA, fixed, with `padding-bottom: env(safe-area-inset-bottom)`). Never use a 28px icon button.
2. **Type:** display sizes go to about **50% of desktop** (AI Minimal) or **about 64%** (Industrial). Type-as-visual rows (Institutional) stay large (≥64px) but must fit the longest word at 375px. Body text stays 16–20px. Never go below 16px for reading text.
3. **Use `clamp()` instead of breakpoint jumps:** `font-size: clamp(32px, 4.4vw + 16px, 64px)` covers 375→1440px smoothly.
4. **Gutters are 20px.** Cards run edge to edge inside them.
5. **Shoot or cut a portrait version of the hero video** (9:16, about 720×1280, under 2MB) and switch with `<source media="(max-width: 767px)">` (or two `<video>` elements toggled in CSS). Don't rely on `object-fit: cover` cropping a 16:9 file.
6. **Grids collapse by style:**
   - Industrial → one column of **square 1:1 tiles**, with a tagline and ↗ added because there's no hover on touch.
   - Institutional → a **swipe row** (`scroll-snap-type: x mandatory`, next card peeking ~12%).
   - AI Minimal → stacked cards.
7. **Tap targets of at least 24×24px** (the WCAG 2.5.8 minimum; aim for 44). All three sites fail this on small text links. Pad inline links with `padding-block` instead.
8. **No preloaders.** Show the poster frame instantly, and let video and WebGL arrive afterwards.
9. **WebGL on phones:** use a static render or poster below 768px, or when `navigator.connection.saveData` is on.
10. Test at **375 and 390px**, in portrait, with the notch (`viewport-fit=cover` plus safe-area insets).

---

## SpaceX and xAI on mobile
| | SpaceX (Cinematic) | xAI (Terminal) |
|---|---|---|
| Nav | Wordmark + hamburger | Logo, "Try Grok" (32px), **32×32 menu** |
| Display type | 70 → **38px** (55%) | 32 → **24px** (75%) |
| Body | 16px | **14px** (below the 16px rule) |
| Hero media | **A separate square 1:1 video cut** (1080×1080) | Particle canvases still run (5 of them) |
| Tap targets under 24px | 6 of 17 | **3 of 60 (best of all five)** |
| Notable | Full-height chapters remain, with a mono countdown above the title | Text over particles sits on **solid black highlight boxes** |

**Added rule:** the mobile hero video may be **portrait 9:16** (Palantir, Anduril) or **square 1:1** (SpaceX). Square is the safer single cut if it has to cover both phones and tablets.

