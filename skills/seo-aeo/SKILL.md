---
name: seo-aeo
description: Make a marketing site or landing page readable by search engines and AI answer engines (ChatGPT, Claude, Perplexity, Google AI Overviews). Covers server rendering, one H1, titles and meta, canonical and Open Graph tags, a JSON-LD @graph, sitemaps, robots.txt with Content-Signal, a spec-compliant llms.txt, and copy that answer engines can quote. Use before publishing any page, when asked about SEO, AEO, GEO, llms.txt, structured data or AI crawlers, or when a JavaScript-heavy site shows up badly in search. Rules come from measuring palantir.com, anduril.com, scale.com, spacex.com and x.ai.
---

# SEO and AEO

## Initial Response

If the user runs this skill on its own, with no request attached, reply only with:

> I'm ready to make your site readable by search engines and AI answer engines. My rules come from measuring how palantir.com, anduril.com, scale.com, spacex.com and x.ai are served to crawlers.

Otherwise, start on the request.

Beautiful sites in this genre are often invisible to crawlers. In December 2026, Palantir and Anduril sent 4–9 words of HTML before JavaScript ran, SpaceX sent 1, and three of the five had no `<h1>`. xAI was the best built: server-rendered, one H1, a JSON-LD graph, and a `Content-Signal` line in robots.txt. The measurements are in [RESEARCH.md](RESEARCH.md). **Follow the rules below, not the sites.**

## SEO rules
1. **Render the content into the HTML on the server** (SSR or static generation: Next.js App Router, Astro, Remix, Nuxt). Every headline, paragraph, link and image `alt` must be in the first HTML response. Animations and WebGL then add to that markup, never replace it. Test it by fetching the raw HTML without running JavaScript and counting the words left after stripping the tags. That count should match the page's real word count.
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


## AEO rules (answer-engine optimisation)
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

## Templates
- [LLMS-TEMPLATE.md](LLMS-TEMPLATE.md): an llms.txt that follows llmstxt.org. Swap in the project's name, one-sentence summary and real links.
- [ROBOTS-TEMPLATE.md](ROBOTS-TEMPLATE.md): a robots.txt with a sitemap plus a `Content-Signal` line. **Ask the user for the `ai-train` value.** It's a policy choice, not a technical one.

## Workflow
1. Read the page or project, and find out how it renders (SSR, static or client-only).
2. Check what a crawler gets. Run these yourself; don't trust the framework's defaults:
   - Fetch the raw HTML the server sends, without running JavaScript. Strip the tags and count the words. That's the real word count without JavaScript.
   - Count `<h1>` tags, read `<title>` and the meta description length, and check canonical, `og:*` and `<html lang>`.
   - Parse every `application/ld+json` block. It must be valid JSON, and a `FAQPage` must match the visible FAQ.
   - Request `/llms.txt` and read the status and content type. It must be a text type with status 200, or a real 404. Never an HTML page with status 200.
   - Read robots.txt and the sitemap.
   - If a firewall blocks non-browser requests, check the HTML from a browser instead, and note that real crawlers may be blocked too (rule 10).
3. Fix in this order: rendering → headings → title and meta → JSON-LD → robots.txt, sitemap and llms.txt → quotable copy.
4. Report what you changed and what still needs the user: the `ai-train` choice, real `sameAs` profile links, and the OG image.

Pairs with **`design-style`** (this set) for the look, and **`review-page`** (this set) for a final audit.
