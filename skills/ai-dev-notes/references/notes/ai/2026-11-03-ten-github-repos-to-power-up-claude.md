---
title: Ten free GitHub repos to power up Claude (REA, Ponytail, Hallmark, Humanizer, Onyx, Impeccable, UI UX Pro Max, Last 30 Days, Scrapling, Diagram Design)
summary: A Hindi reel listing ten open-source repos for Claude, each with a one-line purpose; links are DM/Telegram-gated, so the official repos were looked up.
tags: [claude-code, skills, github, rea, ponytail, hallmark, humanizer, onyx, impeccable, ui-ux-pro-max, last30days, scrapling, diagram-design]
source_url: https://www.instagram.com/reel/DfRselJojCB/
author: "@neurobyte96"
posted: 2026-11-03
language: hi
use_when: looking for Claude Code skills or repos for a task (reverse engineering, UI design, de-AI-ing text, chat over documents, trend research, scraping, diagrams); setting up a new Claude Code environment
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
NeuroByte lists ten free GitHub repos that "make Claude 10x more powerful", together over 12 lakh (1.2 million) stars by his count. The reel gives only names and one-liners; the links are sent by DM or, per his pinned comment, via the Telegram link in his bio because DM automation is restricted.

## Key points
1. **REA:** reverse-engineer any app with an agent.
2. **Ponytail:** like a lazy but smart senior dev beside you; less code, more work (183K stars on screen).
3. **Hallmark:** turns boring AI design into human-looking design.
4. **Humanizer:** removes the marks of AI writing (64.1K stars on screen).
5. **Onyx:** your own AI chat over your documents.
6. **Impeccable:** full UI polish in one command.
7. **UI UX Pro Max:** clean professional UI every time (100K stars on screen).
8. **Last 30 Days:** the latest trends from Reddit, X and YouTube in one summary.
9. **Scrapling:** pull data from any website (78.7K stars on screen).
10. **Diagram Design:** technical diagrams in minutes.

Star counts are as shown on screen; directories report very different numbers.

## Details
A commenter asked how to actually use these with Claude; the reel does not say. Most are agent skills or plugins installed into Claude Code; Onyx and Scrapling are standalone apps/libraries.

## Filled in from research
- **REA (Reverse Engineer Anything):** [morluto/rea](https://github.com/morluto/rea), MIT. A CLI plus MCP server for coding agents; the plugin install bundles the skill and registers the `rea` MCP server (skill alone = instructions without tools). Works on native, Electron, firmware and browser targets; the software must be on your machine. Reviewers advise narrow questions rather than "reverse engineer this app". Guide: [chaseai.io](https://chaseai.io/blog/rea-claude-reverse-engineer-anything).
- **Ponytail:** covered in earlier notes; `/plugin marketplace add DietrichGebert/ponytail` then `/plugin install ponytail@ponytail` ([repo](https://github.com/DietrichGebert/ponytail)).
- **Hallmark:** [Nutlope/hallmark](https://github.com/Nutlope/hallmark), MIT, anti-AI-slop design skill; verbs `audit`, `redesign`, `study` (extracts design DNA from a screenshot/URL, can output a design.md); keeps `.hallmark/log.json` so consecutive outputs don't repeat. Install `npx skills add https://github.com/nutlope/hallmark --skill hallmark`.
- **Humanizer:** [blader/humanizer](https://github.com/blader/humanizer), based on Wikipedia's "Signs of AI writing" patterns; install by cloning into the Claude skills folder or copying `SKILL.md` to `~/.claude/skills/humanizer/`. You can give it a sample of your own writing first. ([DEV write-up](https://dev.to/vasughanta09/this-claude-skill-fixed-my-ai-writing-3pko))
- **Onyx:** [onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx) (formerly Danswer). Self-hostable chat over your docs with connectors (Slack, GitHub, Google Drive, Confluence, Notion, Gmail...), any LLM; Community Edition MIT.
- **Impeccable:** [pbakaus/impeccable](https://github.com/pbakaus/impeccable); see [front-end design note](2026-08-04-five-claude-code-plugins-for-better-frontend-design.md).
- **UI UX Pro Max:** [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill); see [token-saving plugins note](2026-11-14-four-token-saving-claude-code-plugins-ponytail-graphify-rtk-ui-ux-pro-max.md).
- **Last 30 Days:** several versions; e.g. mvanhorn/last30days-skill (see [five lesser-known skills note](2026-10-15-five-lesser-known-claude-skills.md)).
- **Scrapling:** [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling), Python 3.10+. `pip install "scrapling[fetchers]"` then `scrapling install` to download browsers; adaptive selectors relocate elements after a site changes. Docs: [scrapling.readthedocs.io](https://scrapling.readthedocs.io/en/latest/). Caution: a third-party Scrapling agent skill on Tessl carries a "Critical" Snyk rating; prefer the official skill or library.
- **Diagram Design:** most likely [cathrynlavery/diagram-design](https://raw.githubusercontent.com/cathrynlavery/diagram-design/HEAD/README.md): editorial-style diagrams as one self-contained HTML+SVG file; `/plugin marketplace add cathrynlavery/diagram-design` then `/plugin install diagram-design@diagram-design`; can be onboarded to a site's brand colours. Not confirmed to be the creator's pick.

## Review 2026-11-27
- **REA:** the README's install is `npx rea-agents setup` (installs the skill and registers the MCP server). Source: [morluto/rea README](https://github.com/morluto/rea).
- **Hallmark:** current install is `npx skills add nutlope/hallmark -g`, or as a plugin `/plugin marketplace add nutlope/hallmark` then `/plugin install hallmark@hallmark`. The README now names the verbs `redesign` and `audit`; the `study` verb and `.hallmark/log.json` are no longer mentioned there. Source: [Nutlope/hallmark README](https://github.com/Nutlope/hallmark).
- **Humanizer:** now ships as a Claude Code plugin: `/plugin marketplace add blader/humanizer` then `/plugin install humanizer@humanizer` (needs Claude Code 2.1.142+; otherwise `npx skills add blader/humanizer --global --agent claude-code`). Copying `SKILL.md` by hand is no longer the documented route. Source: [blader/humanizer README](https://github.com/blader/humanizer).
- **Impeccable:** the README's install is `npx impeccable install`. Source: [pbakaus/impeccable README](https://github.com/pbakaus/impeccable).
- All ten repos checked exist and were updated in Nov 2026; star counts are now well above the on-screen figures.
