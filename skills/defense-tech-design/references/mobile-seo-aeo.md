# Mobile, SEO and AEO (researched Dec 2026 via ui-research)

Measured on palantir.com, anduril.com, scale.com, spacex.com and x.ai (which redirects to spacexsi.com). Mobile was measured at a 375×812 viewport. SEO and AEO were measured from the raw HTML the server sends (what a crawler gets before any JavaScript runs), plus robots.txt, sitemaps and llms.txt.

**Summary:** the three sites look great on phones, but two of them are almost invisible to crawlers that don't run JavaScript. Copy their mobile patterns. Don't copy their rendering, headings or tap targets.

---

## 1. Mobile

### What they do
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

### Rules for the skill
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

### SpaceX and xAI on mobile
| | SpaceX (Cinematic) | xAI (Terminal) |
|---|---|---|
| Nav | Wordmark + hamburger | Logo, "Try Grok" (32px), **32×32 menu** |
| Display type | 70 → **38px** (55%) | 32 → **24px** (75%) |
| Body | 16px | **14px** (below the 16px rule) |
| Hero media | **A separate square 1:1 video cut** (1080×1080) | Particle canvases still run (5 of them) |
| Tap targets under 24px | 6 of 17 | **3 of 60 (best of all five)** |
| Notable | Full-height chapters remain, with a mono countdown above the title | Text over particles sits on **solid black highlight boxes** |

**Added rule:** the mobile hero video may be **portrait 9:16** (Palantir, Anduril) or **square 1:1** (SpaceX). Square is the safer single cut if it has to cover both phones and tablets.

## 2. SEO

### What they do
| | Palantir | Anduril | Scale |
|---|---|---|---|
| Stack | Next.js + Contentful, **pages built in the browser** (459KB JSON blob, 4 words of HTML) | Vite single-page app + Sanity, **built in the browser** (9 words of HTML) | Next.js App Router, **rendered on the server** (686 words, 62 links, 64 imgs in HTML) |
| Inner page (e.g. a product) | 3 words in server HTML | 3 words | — |
| `<title>` | "Home \| Palantir" (weak) | "Transforming U.S. Defense Capabilities with Advanced Technology \| Anduril" | "Scale: Reliable AI Systems for Critical Decisions" |
| Meta description | ✓ (~110 chars) | ✓ (~200 chars, too long) | ✓ (~100 chars) |
| Canonical, OG image, `summary_large_image` | ✓ | ✓ | ✓ |
| H1 in HTML | **none** | **none** | **none** (the hero is an `<h2>`) |
| JSON-LD | **none** | WebPage → WebSite → Organization + ImageObject (an `@graph`), also on product pages | Organization + WebSite |
| Sitemap | 624 URLs + separate /docs sitemap | 327 URLs | **A sitemap index of 14**, split by section (blog, careers, customers, docs, events, …) |
| robots.txt | Allow all | Allow all | Allow all, but **disallows `/*?*`** (query-string duplicates), drafts, studio and internal paths |
| Bot protection | — | — | Cloudflare blocks non-browser clients, including a request pretending to be Googlebot |

### SpaceX and xAI
| | SpaceX | xAI (spacexsi.com) |
|---|---|---|
| Stack | Angular single-page app on Azure storage. **3KB shell, 1 word of HTML** | Next.js App Router, **rendered on the server: 304 words, 73 links** |
| `<title>` | "SpaceX" (brand only) | "SpaceX Super Intelligence" |
| Meta description | ✓ but 209 chars, plus an obsolete `keywords` tag | ✓ 113 chars, says what it builds |
| Canonical / OG / Twitter | **No canonical**, `og:url` is `http://`, no twitter card | ✓ all three |
| H1 | none | **Exactly one H1**, clean H2/H3 order |
| JSON-LD | none | WebSite + Organization |
| robots.txt / sitemap | **Both 404** | ✓ robots + 93-URL sitemap |

**xAI is the best-built example of all five sites.** Server-rendered, one H1, a full set of meta tags, schema, a sitemap, and an explicit AI policy. Use it as the model.

### Rules for the skill
1. **Render the content into the HTML on the server** (SSR or static generation: Next.js App Router, Astro, Remix, Nuxt). Every headline, paragraph, link and image `alt` must be in the first HTML response. Animations and WebGL then add to that markup, never replace it. Test it: `curl -s URL | sed 's/<[^>]*>//g' | wc -w` should show the page's real word count.
2. **Exactly one `<h1>` per page.** The hero headline *is* the H1, then use H2 for each section and H3 for cards. If styling demands it, keep the visual size but use the correct tag.
3. **Title:** `Primary phrase people search for | Brand`, 50–60 characters. Never "Home | Brand".
4. **Meta description:** 140–160 characters, one sentence of who it's for plus what you do.
5. **On every page:** canonical URL, `og:title`, `og:description`, `og:image` (1200×630, the hero still plus the H1), `twitter:card=summary_large_image`, `<html lang>`.
6. **JSON-LD as an `@graph`:** `Organization` (name, logo, `sameAs` social links), `WebSite`, `WebPage`. Add `Product` for hardware pages, `SoftwareApplication` for platforms, `Article`/`NewsArticle` for news, `JobPosting` for careers, and `BreadcrumbList` on inner pages.
7. **Sitemap index split by section**, with `lastmod`. Reference it in robots.txt.
8. **robots.txt:** allow everything public. Disallow query-string duplicates, drafts and the CMS preview. Never block CSS or JS.
9. **Core Web Vitals:** the hero poster is the LCP element (`fetchpriority="high"`, preloaded, AVIF/WebP). No preloader. Reserve image and video dimensions to avoid layout shift. Fonts use `font-display: swap` with a size-adjusted fallback.
10. **Bot protection must allow real search and AI crawlers.** Verify them by reverse DNS or IP lists, rather than challenging every non-browser client.

---

## 3. AEO (answer-engine optimisation: ChatGPT, Claude, Perplexity, Google AI Overviews)

### What they do
| | Palantir | Anduril | Scale |
|---|---|---|---|
| `/llms.txt` | **Returns the HTML homepage with status 200** (a soft 404) | ✓ 205KB, generated from the CMS, but **off-spec**: no summary blockquote, the page list has **no links**, image alts like "test" and "Image" | 404 |
| AI bots in robots.txt | Not mentioned (so allowed) | Not mentioned (so allowed) | Not mentioned, but the **firewall blocks non-browser clients**, so in practice AI crawlers may be blocked |
| Content without JavaScript | ~4 words | ~9 words | ~686 words |

| | SpaceX | xAI (spacexsi.com) |
|---|---|---|
| `/llms.txt` | 404 | Real 404 (correct status) |
| AI policy | No robots.txt at all | **`Content-Signal: ai-train=yes, search=yes, ai-input=yes`** in robots.txt ([contentsignals.org](https://contentsignals.org/)), the only site that states its AI preferences explicitly |
| Bot protection | — | Cloudflare blocks non-browser clients on `x.ai` |

### Rules for the skill
1. **Server-rendered text is the foundation.** Answer engines quote what's in the HTML. A page built entirely in JavaScript gives them a title and nothing else.
2. **Publish a spec-compliant `/llms.txt`** ([llmstxt.org](https://llmstxt.org/)):
   ```markdown
   # Meridian Systems
   > Meridian builds autonomous sensing and decision software for public-sector and industrial operators. Founded 2019, HQ in Austin, TX.

   ## Products
   - [Orbit OS](https://example.com/orbit-os): satellite tasking and imagery fusion
   - [Fieldlink](https://example.com/fieldlink): secure mesh networking for remote teams

   ## Company
   - [About](https://example.com/about): mission, leadership, history
   - [Newsroom](https://example.com/news): press releases and announcements

   ## Optional
   - [Careers](https://example.com/careers)
   ```
   It must return `text/plain` or `text/markdown`, **a real 404 if it's missing** (never an HTML fallback), and every list item must be a `[name](url)` link.
3. **Declare AI usage with a Content-Signal line** (xAI does this) in addition to per-bot rules:
   ```
   User-agent: *
   Allow: /
   Content-Signal: search=yes, ai-input=yes, ai-train=no
   Sitemap: https://example.com/sitemap.xml
   ```
   `search` = search indexing, `ai-input` = quoting in AI answers (RAG and grounding), `ai-train` = model training.
4. **Decide AI-crawler access on purpose** in robots.txt (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended, Applebot-Extended). Allowing search and answer bots while opting out of training is a valid split. Make sure the firewall matches robots.txt.
5. **Write content that can be quoted:**
   - Each section opens with a one-sentence plain answer ("Fieldlink is a mesh radio network that…") before any slogan.
   - Specs are real HTML text or tables (range, endurance, dimensions), not pictures of text.
   - Add a short FAQ block on product pages, in Q&A form, plus `FAQPage` JSON-LD.
   - Facts like name, founding year, HQ, leadership and products should be consistent across the site, the JSON-LD `Organization`, and `sameAs` profiles.
6. **Alt text and captions count:** answer engines read them. Describe the subject ("Kestrel autonomous aircraft in a hangar"), never "Image" or "test".
7. **Slogan headlines need a plain sibling.** "Fight unfair." means nothing to an answer engine, so pair it with an H2 or intro sentence saying what the product is.
