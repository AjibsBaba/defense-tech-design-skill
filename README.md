# defense-tech-design

An agent skill for designing in the clean "US defense-tech / frontier-tech" web style. The values were measured in December 2026 from five public sites, and the skill turns them into five reusable styles:

| Style | Learned from | Feel |
| --- | --- | --- |
| Institutional | palantir.com | Editorial, white, type-led |
| Industrial | anduril.com | Black bento grids, hardware renders |
| AI Minimal | scale.com | Soft rounded cards, research-lab calm |
| Cinematic | spacex.com | Full-screen footage chapters |
| Terminal | x.ai | Black, hairline grids, particle fields |

Every style comes with exact tokens: type scale, colour, radius, spacing, grid, buttons and motion. The skill also includes imagery rules, mobile patterns, SEO and AEO (answer-engine) rules, and a live demo page (`skills/defense-tech-design/assets/style-demo.html`).

It uses **free fonts only** (Inter, Archivo, Manrope, Barlow, D-DIN under the OFL, and others). It never ships the reference companies' logos, imagery, copy or paid fonts. It teaches their patterns, not their assets.

## Install

**Any agent that supports skills (Claude Code, Cursor, Codex, …):**
```bash
npx skills add AjibsBaba/defense-tech-design-skill
```

**Claude Code plugin marketplace:**
```
/plugin marketplace add AjibsBaba/defense-tech-design-skill
/plugin install defense-tech-design@defense-tech-design
```

**Manual (Claude Code):** copy `skills/defense-tech-design` into `~/.claude/skills/` for all projects, or into `.claude/skills/` for one project.

**Claude.ai / Claude desktop:** upload `defense-tech-design.zip` under Settings → Capabilities → Skills.

## Use
Ask for the look by name, for example: "build a landing page in the Industrial style", "make this feel like Palantir", or "terminal-style pricing page". You can also call it directly with `/defense-tech-design`.

Works well alongside Emil Kowalski's `ui-research` and `emil-design-eng` skills.

## Keeping it current
The sites change. `SKILL.md` → "Keeping the references fresh" explains how to re-measure them.

## Disclaimer
This project is not affiliated with Palantir, Anduril, Scale AI, SpaceX or xAI. All trademarks belong to their owners.
