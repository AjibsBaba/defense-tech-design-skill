# SEO and AEO findings (researched Dec 2026 via ui-research)

Measured from the raw HTML each server sends (what a crawler gets before any JavaScript runs), plus robots.txt, sitemaps and llms.txt, on palantir.com, anduril.com, scale.com, spacex.com and x.ai (spacexsi.com). The rules drawn from this are in [SKILL.md](SKILL.md).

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
| Stack | Angular single-page app on Azure storage. **a 3KB near-empty page, 1 word of HTML** | Next.js App Router, **rendered on the server: 304 words, 73 links** |
| `<title>` | "SpaceX" (brand only) | "SpaceX Super Intelligence" |
| Meta description | ✓ but 209 chars, plus an obsolete `keywords` tag | ✓ 113 chars, says what it builds |
| Canonical / OG / Twitter | **No canonical**, `og:url` is `http://`, no twitter card | ✓ all three |
| H1 | none | **Exactly one H1**, clean H2/H3 order |
| JSON-LD | none | WebSite + Organization |
| robots.txt / sitemap | **Both 404** | ✓ robots + 93-URL sitemap |

**xAI is the best-built example of all five sites.** Server-rendered, one H1, a full set of meta tags, schema, a sitemap, and an explicit AI policy. Use it as the model.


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

