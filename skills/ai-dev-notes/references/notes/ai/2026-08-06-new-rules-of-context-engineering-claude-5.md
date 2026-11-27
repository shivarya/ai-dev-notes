---
title: Six new rules of context engineering for Claude (judgment over rules, progressive disclosure)
summary: A short pointer to Anthropic's post on how to prompt and set up Claude 5-era models, listing six old habits and what replaces each.
tags: [context-engineering, prompting, claude-code, claude-md, auto-memory, progressive-disclosure]
source_url: https://www.instagram.com/reel/DbtN_PdkdcV/
author: "@therobertta"
posted: 2026-08-06
use_when: writing or trimming a CLAUDE.md or system prompt; designing an agent or skill setup; deciding how much instruction/context to put in a prompt
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The reel summarises an Anthropic blog post ("The new rules of context engineering for Claude 5 ..." per the on-screen page) as six swaps. The caption's one-line version: stop spelling everything out up front, hand the model judgment and let it pull what it needs when it needs it. The skill shifts from writing the perfect prompt to designing an environment the model can navigate by itself.

## Key points
The six shifts, as shown on screen ("old" struck through, then "new"):
- Give Claude rules -> give Claude **judgment**
- Give Claude examples -> **design interfaces**
- Put it all upfront -> use **progressive disclosure**
- Repeat yourself -> **simple tool descriptions**
- Memory in CLAUDE.md files -> **auto-memory** (the creator calls it amazing)
- Simple specs -> **rich references**, e.g. HTML artifact files

## Details
**Tools & links mentioned**
- The Anthropic blog post on claude.com (the reel says "take a look at this article"; exact URL not shown or given).
- Claude Code auto memory; Claude HTML artifacts.

**How to apply**
- When writing a CLAUDE.md or system prompt, prefer short statements of intent and constraints over long rule lists and example dumps.
- Put detail in skills/reference files that Claude loads on demand instead of in an always-loaded prompt.
- Keep tool descriptions short and non-repetitive.

Note: the creator is summarising someone else's post and does not claim authorship; this note records the reel's version, not the full article.

## Filled in from research
- Secondary write-ups dated July 2026 describe the same Anthropic post and attribute it to Thariq Shihipar of Anthropic; their common explanation is that the old habits over-constrain newer models. I could not reach the original post, so check it directly on claude.com/blog before relying on details. Examples: [aifire.co summary](https://www.aifire.co/p/context-engineering-for-claude-code-6-rules), [eWeek coverage](https://www.eweek.com/news/anthropic-context-engineering-building-ai-workflows/).

## Review 2026-11-27
- The original post is now reachable: "The new rules of context engineering for Claude 5 generation models" by Thariq Shihipar (Anthropic), 24 July 2026, [claude.com/blog](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) (redirects to claude.dev/blog). It confirms the six shifts in the order the reel gives them. Details from the post: TodoWrite's tool description shrank from about 9,100 characters of examples to a short description with a status enum; detailed instructions moved into skills and deferred tools; Claude now saves memories itself, so you no longer write to CLAUDE.md with the `#` hotkey; CLAUDE.md should stay light (what the repo is for, plus codebase gotchas); an HTML mockup generally works better as a spec than a written description or a screenshot.
