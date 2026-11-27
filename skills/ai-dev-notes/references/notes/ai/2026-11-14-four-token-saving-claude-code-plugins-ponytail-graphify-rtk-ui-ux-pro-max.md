---
title: Four free Claude Code add-ons to cut token use (Ponytail, Graphify, RTK, UI UX Pro Max)
summary: A list of four free tools with their install commands in the caption, three aimed at spending fewer tokens (shorter code, a knowledge graph instead of re-reading files, compressed terminal output) and one design library.
tags: [claude-code, plugins, token-saving, ponytail, graphify, rtk, ui-ux-pro-max, skills]
source_url: https://www.instagram.com/reel/DfuzWxQEg1d/
author: "@nathanhodgson.ai"
posted: 2026-11-14
use_when: Claude Code is burning tokens or hitting usage limits; long terminal output fills the context; setting up a new Claude Code project and choosing plugins; wanting a design-style library for UI work
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Nathan Hodgson lists four free add-ons he says cut Claude Code token use by up to 50%. Unusually, the caption gives every install command, so nothing important is gated behind the "PLUGINS" comment.

## Key points
1. **Ponytail:** makes Claude write the shortest code that works. Ponytail's own benchmark: 54% less code (creator's figure).
2. **Graphify:** turns a whole folder into a searchable knowledge graph so Claude stops re-reading every file.
3. **RTK:** strips noisy terminal output before Claude reads it; claimed 60 to 90% fewer tokens on everyday commands.
4. **UI UX Pro Max:** gives Claude a design library with 84 styles to build from.

## Details
**Install commands (quoted from the caption)**
- Ponytail: `/plugin marketplace add DietrichGebert/ponytail` then `/plugin install ponytail@ponytail`
- Graphify: `pip install graphifyy && graphify install`, then `/graphify .` inside Claude Code
- RTK: `brew install rtk`, then `rtk init -g` and restart Claude Code
- UI UX Pro Max: `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` then `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`

Note: the savings percentages are the tools' own claims.

## Filled in from research
- **Ponytail and Graphify** are already in this knowledge base with repos and caveats: [Ponytail benchmark note](2026-06-21-ponytail-claude-code-skill-benchmarked-with-opus.md), Ponytail reuse note, [Graphify note](2026-06-11-graphify-codebase-knowledge-graph-for-claude-code.md). The Graphify package really is `graphifyy` (double y); the README prefers `uv tool install graphifyy && graphify install`.
- **RTK ("Rust Token Killer"):** official repo [rtk-ai/rtk](https://github.com/rtk-ai/rtk) ([README](https://raw.githubusercontent.com/rtk-ai/rtk/HEAD/README.md)). `rtk init --global` (`-g`) adds a PreToolUse hook to `~/.claude/settings.json`; `rtk init --show` checks it; `rtk gain` shows savings. Limits: the hook only filters **Bash** tool calls, not Claude's built-in Read/Grep/Glob, and token counts are estimated as bytes/4. Install pitfall: an unrelated crate called "rtk" exists on crates.io, so without Homebrew use `cargo install --git https://github.com/rtk-ai/rtk`. Many lookalike forks exist; check the owner name. Guide: [DEV hands-on guide](https://dev.to/max_quimby/cut-claude-code-token-costs-60-90-with-rtk-hands-on-guide-42op).
- **UI UX Pro Max:** official repo [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT, site uupm.cc). Alternative installs: `npx skills add https://github.com/nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max`, or the CLI `npm install -g uipro-cli`. Catalogues describe the style/palette counts differently from the reel (e.g. "50+ styles, 97 palettes"), so the "84 styles" figure depends on version. Many marketplaces repackage it without the full data; install from the original repo.

## Review 2026-11-27
- **UI UX Pro Max:** the CLI package is now `npm install -g ui-ux-pro-max-cli` (not `uipro-cli`). The README counts 80 searchable UI styles (51 active) and 194 colour palettes. The plugin commands in the caption are still correct. Source: [nextlevelbuilder/ui-ux-pro-max-skill README](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill).
- **Graphify:** the repo now lives at [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify); `uv tool install graphifyy` (or `pipx install graphifyy`) then `graphify install` is the documented route, needing Python 3.11.5 to 3.14.
