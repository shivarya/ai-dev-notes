---
title: Five Claude skills a beginner should install on day one
summary: A shortlist of five skills: Anthropic's document skills, frontend-design, summarize, canvas-design and skill-creator.
tags: [claude-skills, claude-code, beginners, documents, design, skill-creator]
source_url: https://www.instagram.com/reel/DWx3X6lCe7K/
author: "@askdandonovan"
posted: 2026-04-06
use_when: setting up Claude Code or Claude skills for the first time; generating Word/Excel/PDF/PowerPoint files; making a website look less AI-generated; making a poster or graphic
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
The creator, who says he has used Claude Code for months, picks five skills out of thousands that he would install first. Together they cover office files, web design, summaries, graphics and building your own skills.

## Key points
1. **Anthropic's official document skills** (PDF, Word, Excel, PowerPoint): turns Claude from a chatbot into something that produces files you can send to a client.
2. **Frontend design**: gives Claude "design taste" for websites; the creator claims 50 different styles, real typography and non-template layouts. The on-screen excerpt of the skill talks about distinctive fonts (avoid generic Arial/Inter), cohesive colour with CSS variables, motion, unexpected layouts and atmospheric backgrounds.
3. **Summarize**: drop in a URL, article or YouTube video and get a structured breakdown. Said to be built in, nothing to install.
4. **Canvas design**: describe a poster or social graphic and it builds a PNG or PDF. The creator says it replaced Canva for him.
5. **Skill creator**: interviews you, builds a skill for your business, and tests it. His argument: once you have it you no longer need other people's skill lists.
- The full guide is only sent to people who comment "SKILLS".

## Details
**Tools & links mentioned**: Claude Code, the anthropics skills collection (document skills, frontend-design, canvas-design, skill-creator).

**How to apply**: install the Anthropic skills, then use skill-creator to turn your own repeated workflows into skills.

## Filled in from research
- The official repository `anthropics/skills` holds the document skills (docx, pptx, xlsx, pdf), design skills including `frontend-design` and `canvas-design`, `skill-creator`, and a template for new skills. Sources differ on the count (17 to 21). Install commands in third-party guides: `/plugin marketplace add anthropics/skills` then install the `document-skills` plugin in Claude Code, or `npx skills add anthropics/skills@frontend-design` for a single skill. Source: [overview of the repo](https://codenote.net/en/posts/anthropic-official-skills-catalog-overview/), [skills.sh listing](https://skills.sh/anthropics/skills)
- Licensing: the document skills are reported as source-available under Anthropic's own terms, the example skills as Apache 2.0; check each skill's LICENSE.
- "Summarize" is not part of that repo as far as I found; I could not confirm which built-in command the creator means.

## Review 2026-11-27
- Official install commands from the repo README: `/plugin marketplace add anthropics/skills`, then `/plugin install document-skills@anthropic-agent-skills` (docx, pdf, pptx, xlsx) or `/plugin install example-skills@anthropic-agent-skills` (frontend-design, canvas-design, skill-creator and others). Source: [anthropics/skills README](https://github.com/anthropics/skills).
- For a single skill with the `skills` CLI the flag form is `npx skills add anthropics/skills --skill frontend-design`, not `anthropics/skills@frontend-design`. Source: [vercel-labs/skills README](https://github.com/vercel-labs/skills).
- `frontend-design` and `skill-creator` are also plugins in Anthropic's `claude-plugins-official` marketplace. There is still no "summarize" skill in `anthropics/skills`. Source: [official marketplace manifest](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json).
