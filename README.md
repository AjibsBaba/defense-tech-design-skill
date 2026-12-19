<img src="docs/ind.jpg" alt="The Industrial style: a black hero with a large uppercase headline over a hardware render" width="100%">

# Defense-Tech Design Skills

Agent skills for the clean "US defense-tech / frontier-tech" web look. Ask for a page and get one of five measured styles, a review against the rules, and a site that search engines and AI answer engines can actually read.

Agents left alone reach for the same template every time: a purple gradient, bold headlines, rounded everything. The sites people actually admire in this genre do the opposite. They use regular-weight type at huge sizes, near-monochrome UI, one radius, hairlines instead of shadows, and imagery that comes from the product. These skills write those choices down as exact values, measured in December 2026 from palantir.com, anduril.com, scale.com, spacex.com and x.ai, so your agent doesn't have to guess.

They also fix what those sites get wrong. Most send almost no HTML before JavaScript runs, several have no `<h1>`, and few have a pause button on their background video.

## Install

```bash
npx skills@latest add AjibsBaba/defense-tech-design-skill
```

Or, in Claude Code, install it as a plugin:

```
/plugin marketplace add AjibsBaba/defense-tech-design-skill
/plugin install dtd@ajibsbaba
```

Plugin skills are namespaced, so you call them as `/dtd:design-style`, `/dtd:review-page` and so on. Claude still picks up `design-style` and `seo-aeo` on its own when your request matches.

For claude.ai or the Claude desktop app, download a skill's zip from [Releases](https://github.com/AjibsBaba/defense-tech-design-skill/releases) and upload it under Settings → Capabilities → Skills.

## The five styles

| | Style | Learned from | Use it for |
| --- | --- | --- | --- |
| <img src="docs/inst.jpg" width="220" alt="Institutional style"> | **Institutional** | palantir.com | Government and enterprise software. Editorial, white, type-led |
| <img src="docs/ind.jpg" width="220" alt="Industrial style"> | **Industrial** | anduril.com | Hardware and manufacturing. Black bento grids, uppercase, spec labels |
| <img src="docs/ai.jpg" width="220" alt="AI Minimal style"> | **AI Minimal** | scale.com | AI and SaaS. Calm sentences, rounded grey cards |
| <img src="docs/cine.jpg" width="220" alt="Cinematic style"> | **Cinematic** | spacex.com | Launches, aviation, energy, events. Full-screen film chapters |
| <img src="docs/term.jpg" width="220" alt="Terminal style"> | **Terminal** | x.ai | Models, APIs, developer platforms. Black, dense, hairline grids |

Every style uses free fonts only (Inter, Archivo, Manrope, Barlow, D-DIN, Geist Mono and others). None of the reference companies' logos, imagery, copy or paid fonts are included.

## Reference

- **design-style**: the main skill. It picks a style from what you're building, then builds with that style's exact type scale, colour, radius, spacing, grid, buttons, imagery and mobile rules. See every style in the [live demo](https://ajibsbaba.github.io/defense-tech-design-skill/). Every token is included as a CSS variable.
- **review-page**: audits a finished page against the rules at desktop and phone widths. It measures instead of eyeballing, and returns a verdict plus ranked fixes. It only runs when you call it.
- **seo-aeo**: makes any site readable by Google and by ChatGPT, Claude and Perplexity. It covers server rendering, one H1, meta tags, a JSON-LD graph, robots.txt with Content-Signal, and a spec-compliant llms.txt. It works on any site, whatever the look.
- **ask-dtd**: not sure where to start? Describe your situation and it points you to the right skill, or the right sequence of them.

These pair well with [Emil Kowalski's skills](https://github.com/emilkowalski/skills): `ui-research` for components the styles don't cover, `prototype` to compare two styles, and `emil-design-eng` for the final polish.

## What it runs

Nothing on its own. The plugin is Markdown instructions only. It has no hooks, scripts, MCP servers, package installs, network calls or data collection. When you ask for an SEO check, `seo-aeo` and `review-page` tell Claude to fetch the page you named, using its normal web tools or a browser. Those requests go only to the site you're checking, and Claude's normal permission prompts apply.

See [PRIVACY.md](PRIVACY.md) for the full privacy policy: the plugin collects no data.

## Keeping it current

The sites change. `design-style` → "Keeping the references fresh" explains how to re-measure them.

## Disclaimer

This project is not affiliated with, or endorsed by, Palantir, Anduril, Scale AI, SpaceX or xAI. Their names are used only to describe where the measurements came from. All trademarks belong to their owners.

## License

MIT
