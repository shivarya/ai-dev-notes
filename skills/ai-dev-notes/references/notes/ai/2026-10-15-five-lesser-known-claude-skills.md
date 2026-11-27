---
title: Five lesser-known Claude skills (Chief of Staff, Anatomy, Teach, Marketing Psychology, Last 30 Days)
summary: A list of five Claude skills the creator says few people use, each with a one-line description; the reel gives no install links, so repo leads were looked up separately.
tags: [claude-skills, claude, marketing, learning, research, agents]
source_url: https://www.instagram.com/reel/Deg8OIdjEg1/
author: "@nocode.joshua"
posted: 2026-10-15
use_when: looking for Claude skills to install; wanting Claude to tutor me on a topic; researching what people said about a topic recently; doing marketing copy or pricing work
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
The creator argues everyone installs the same popular skills and lists five less-known ones. He says the Chief of Staff skill "came out last week" (relative to posting). He does not name any repos or install steps; the reel just tells viewers to follow for how-to content.

## Key points
1. **Chief of Staff:** give Claude one big goal and it runs a team of AI agents in the background to complete it.
2. **Anatomy:** ask Claude to explain something technical and, instead of text, it builds an interactive machine you can play with.
3. **Teach:** say what you want to learn; it acts as a personal tutor, writes lessons, makes cheat sheets, and remembers where you left off.
4. **Marketing Psychology:** supplies 50+ psychology principles (loss aversion, pricing tricks) and applies them to your marketing.
5. **Last 30 Days:** give it a topic and it searches Reddit, X, YouTube and TikTok to report what people said in the last month.

## Details
**Tools & links mentioned**
- Only skill names above; no links in the reel or caption.

**How to apply**
- Find each skill in a skills directory or repo and read its SKILL.md before installing (skills run with Claude's permissions).

## Filled in from research
Leads only; the creator's exact versions are not confirmed.
- **Marketing Psychology:** a widely listed version is in coreyhaines31/marketingskills; one search snippet gives the install form `npx -y skills add coreyhaines31/marketingskills --skill marketing-psychology` (not verified, not run). See https://claudemarketplaces.com/skills/coreyhaines31/marketingskills/marketing-psychology
- **Last 30 Days:** several versions exist, e.g. mvanhorn/last30days-skill (https://claudemarketplaces.com/skills/mvanhorn/last30days-skill) and jdrhyne/agent-skills (https://claudemarketplaces.com/skills/jdrhyne/agent-skills/last30days).
- **Chief of Staff:** a possible match is a Chief of Staff orchestration skill in alirezarezvani/claude-skills (https://claudeskills.info/plugins/alirezarezvani/claude-skills/); unclear if it is the one described.
- **Anatomy, Teach:** no confident match found.

## Review 2026-11-27
- Last 30 Days: [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) is active and widely used. Install with `/plugin install last30days` in Claude Code, or `npx skills add mvanhorn/last30days-skill -g`. Reddit, HN, Polymarket and GitHub work with no setup. X, YouTube and TikTok need its setup wizard.
- Marketing Psychology: the skill exists at `skills/marketing-psychology` in [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills). The README's install form is `npx skills add coreyhaines31/marketingskills --skill <name>`, so `--skill marketing-psychology`.
- Chief of Staff: [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) has a `chief-of-staff` skill, but it sits under its C-level-advisor set. It may not be the "team of agents" skill the reel means.
