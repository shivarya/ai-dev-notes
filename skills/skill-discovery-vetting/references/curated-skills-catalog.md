# Curated Community Skills & Repos Catalog

Verified upstream repositories and official install commands for the community skills and tools surfaced in the source roundups (`as of 2026-11-27` / `2026-12-06`).

Before installing, check the official repo or docs and get the user's OK.

## Vetted skills & plugins

| Name | Purpose | Official repo | Install command | Notes / caveats |
|---|---|---|---|---|
| `find-skills` | Match task descriptions to `skills.sh` skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) | `npx skills add vercel-labs/skills --skill find-skills` | Ranked #1 on `skills.sh` (~4.6M installs as of 2026-11-27). |
| `last30days` | Summarise last 30 days on Reddit, HN, GitHub, X, YouTube, TikTok | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | `/plugin install last30days` or `npx skills add mvanhorn/last30days-skill -g` | Reddit, HN, Polymarket, GitHub work out of the box; X, YouTube, TikTok need setup wizard. |
| `marketing-psychology` | 50+ behavioral psychology principles for copy and pricing | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `npx skills add coreyhaines31/marketingskills --skill marketing-psychology` | Located under `skills/marketing-psychology`. |
| `rea` | Reverse-engineer native, Electron, firmware, or browser targets | [morluto/rea](https://github.com/morluto/rea) | `npx rea-agents setup` | MIT. Installs skill + registers `rea` MCP server; target must be local. |
| `ponytail` | Reuse-first coding rules to cut bloat | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `/plugin marketplace add DietrichGebert/ponytail` then `/plugin install ponytail@ponytail` | MIT. See `token-budget` for benchmark caveats. |
| `hallmark` | Anti-AI-slop UI redesign and audit skill | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | `npx skills add nutlope/hallmark -g` (or `/plugin marketplace add nutlope/hallmark` then `/plugin install hallmark@hallmark`) | MIT. Documented verbs: `redesign`, `audit`. |
| `humanizer` | Remove AI writing patterns based on Wikipedia's guide | [blader/humanizer](https://github.com/blader/humanizer) | `/plugin marketplace add blader/humanizer` then `/plugin install humanizer@humanizer` | Needs Claude Code 2.1.142+; fallback: `npx skills add blader/humanizer --global --agent claude-code`. See `anti-ai-writing`. |
| `impeccable` | Frontend UI design polish | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `npx impeccable install` | See `ai-ui-design-polish`. |
| `ui-ux-pro-max` | Searchable UI styles (80 total, 51 active) & 194 palettes | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` then `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` | MIT. CLI alternative: `npm install -g ui-ux-pro-max-cli` (renamed from `uipro-cli`). Avoid incomplete marketplace clones. |
| `diagram-design` | Editorial technical diagrams as self-contained HTML+SVG | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | `npx skills add cathrynlavery/diagram-design` (or `/plugin marketplace add cathrynlavery/diagram-design` then `/plugin install diagram-design@diagram-design`) | Closest match to roundup's "Diagram Design"; creator's exact pick unconfirmed. |

## Standalone tools & unconfirmed leads

- **`onyx` ([onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)):** Self-hostable document chat (formerly Danswer; Community Edition MIT), not a Claude Code skill.
- **`Scrapling` ([D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)):** Python 3.10+ adaptive scraping library (`pip install "scrapling[fetchers]"` then `scrapling install`). Do **not** install the unrelated third-party Scrapling skill on Tessl (flagged `Critical` by Snyk).
- **`Chief of Staff`:** [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) contains a `chief-of-staff` skill under C-level advisors, unconfirmed as the multi-agent background orchestrator described in `@nocode.joshua`'s roundup.
- **`Anatomy`:** the roundup's "interactive machine" explainer skill; no confident match. A repo named [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) exists but is unverified as the one meant.
- **`Teach`:** creator's exact repo not published; no confident match found.
