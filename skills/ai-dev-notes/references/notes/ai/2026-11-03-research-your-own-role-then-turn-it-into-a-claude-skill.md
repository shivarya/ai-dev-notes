---
title: Research your own job with Claude, then turn the research into a skill
summary: Run Claude's Research mode on your role, keep only independent expert sources, convert the findings into a Claude skill, and re-run it on a schedule so the skill stays current.
tags: [claude, research, skills, skill-creator, scheduled-tasks, workflow, google-ads]
source_url: https://www.instagram.com/reel/DfRo42mE1_s/
author: "@isaac.twidale"
posted: 2026-11-03
use_when: wanting Claude to give expert, non-generic advice in a specific job or domain; writing a new Claude skill for a domain you work in; setting up a recurring Claude task that keeps a skill up to date
accuracy: verified
reviewed: 2026-12-06
---

## TL;DR
A short skit with one idea: instead of hoping Claude knows your field, have Research mode collect what independent experts say about your role, then package that as a Claude skill. The creator says he built a skill that runs his Google Ads accounts from the views of "over 600" experts, and schedules the research so the skill keeps updating.

## Key points
1. Turn on Research (deep research) in Claude.
2. Ask it to research your role at work.
3. Tell it to ignore anything not written by an independent third-party expert (his example: skip Google's own Ads documentation as biased).
4. In the same chat, turn that research into a Claude skill.
5. Put the research on a schedule so the skill is refreshed with current practice.

## Details
**How to apply**
- Name the role narrowly ("Google Ads account manager for B2B SaaS", not "marketing") so the research has a clear scope.
- Ask for the sources in the output and skim them before creating the skill; a skill built on bad sources will repeat their mistakes confidently.
- Use the skill-creator skill (`/skill-creator` in Claude Code, or "create a skill from this" in the Claude app) for step 4.

**Caveats**
- "600 experts" and "I came up with this" are the creator's claims; the reel shows no output.
- Excluding official documentation entirely is a judgment call: vendor docs are biased about strategy but are the primary source for settings, limits and policies. A better filter is "independent experts for strategy, official docs for facts".
- A skill that auto-updates from the web can drift; review the diff before accepting each refresh.

Related: [Auditing Claude skills against Anthropic's authoring guide](2026-10-09-auditing-claude-skills-against-anthropic-authoring-guide.md) for checking the generated skill.

## Filled in from research
- In the Claude app, turn on **skill-creator** under Settings → Capabilities → Skills; it is what lets Claude package a described process (or the research in the chat) as a properly formatted SKILL.md. Sources: [Anthropic Help - create a skill through conversation](https://support.claude.com/en/articles/12599426-how-to-create-a-skill-with-claude-through-conversation), [Claude tutorial](https://claude.com/resources/tutorials/how-to-create-a-skill-with-claude-through-conversation).
- No official page was found on running Research on a schedule to refresh a skill; that step is the creator's own setup.
