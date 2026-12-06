---
title: Build an anti-AI-writing skill from Wikipedia's "Signs of AI writing" page
summary: Instead of asking Claude to "humanize" text, have it read Wikipedia's Signs of AI writing page, list every pattern, and turn that list into a skill with skill-creator so all later writing avoids those tells.
tags: [claude, skills, skill-creator, writing, humanizer, wikipedia, prompts]
source_url: https://www.instagram.com/reel/DgkZmTZty1x/
author: "@nick.knows.ai"
posted: 2026-12-05
use_when: Claude's drafts for posts, captions, emails or docs sound like AI; writing a style or tone skill; deciding between building a writing skill yourself and installing Humanizer
accuracy: verified
reviewed: 2026-12-06
---

## TL;DR
Asking Claude to "humanize" a draft still leaves it sounding like AI. The creator's fix: two prompts in one chat. First Claude reads Wikipedia's page on signs of AI writing and lists every pattern; then skill-creator turns the list into a skill that loads whenever you write.

## Key points
1. Prompt 1 (as spoken): "Go to Wikipedia and find the page on signs of AI writing. List every pattern you find."
   - Claude pulls out the tells: em dashes, overused words such as "delve" and "tapestry", and structures such as "It's not about X, it's about Y".
2. Prompt 2, in the same chat: `/skill-creator`, then "create a skill based on everything we just found."
3. From then on, any caption, post or email Claude writes is meant to come out without those patterns.

The caption gates "both prompts" behind a comment, but the reel speaks both of them, so nothing essential is missing.

## Details
**Tools & links mentioned**
- Wikipedia's project page [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), written by editors to spot AI-generated text
- Claude's skill-creator skill

**How to apply**
- Ask Claude to keep the examples from the page in the skill, not just the pattern names; examples make the rules usable.
- Add a sample of your own writing to the skill so it has a target voice, not only a list of things to avoid.

**Caveats**
- A banned-patterns list removes the obvious tells but does not make text good; read the result.
- The Wikipedia page changes over time; re-run prompt 1 now and then.

## Filled in from research
- The page is maintained by WikiProject AI Cleanup, volunteer editors who catalogue patterns seen in thousands of AI-written submissions (promotional wording like "stands as a testament", formulaic "moreover"/"In summary", em dashes only alongside other signs). The page itself says the signs point to possible problems and are not bans on words. Source: [TechCrunch, Nov 2025](https://techcrunch.com/2025/11/20/the-best-guide-to-spotting-ai-writing-comes-from-wikipedia/).
- A ready-made version of the same idea exists: **Humanizer** ([blader/humanizer](https://github.com/blader/humanizer)), a Claude skill based on the same Wikipedia patterns, installable as a plugin (`/plugin marketplace add blader/humanizer`, then `/plugin install humanizer@humanizer`). A commenter on this reel suggested it too. Install details and review are in [Ten free GitHub repos to power up Claude](2026-11-03-ten-github-repos-to-power-up-claude.md).
- Building your own takes two prompts and gives you a skill you can edit; Humanizer is maintained and tested by others. Either is fine; do not install both at once, or they will give overlapping instructions.
