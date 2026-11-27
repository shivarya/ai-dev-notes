---
title: Auditing your Claude skills against Anthropic's skill-authoring guidance
summary: Rules from Anthropic's skill-writing guide (SKILL.md under 500 lines, references one level deep, contents list on long reference files, degrees of freedom) and an idea to have Claude audit all installed skills against them.
tags: [claude-skills, claude-code, skill-authoring, prompt-engineering, audit]
source_url: https://www.instagram.com/reel/DeQYD7-CXLk/
author: "@vibe_withkevin"
posted: 2026-10-09
use_when: writing or editing a Claude skill; cleaning up a large collection of skills; a skill is being followed inconsistently
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator ran all 89 of his installed skills against Anthropic's skill-authoring guide and every one, even those used to write the scripts, failed at least one rule. The rules are about file structure and how specific instructions should be. His audit prompt is withheld behind a comment-to-get, but the guide itself is public and the same audit can be requested in plain words.

## Key points
- **Keep the main skill file under 500 lines.** Put detail into reference files; the main file is an overview that points to them, like a table of contents.
- **Reference files link one level deep from the main file.** If a file is only linked from another reference file, Claude may preview just the first ~100 lines and miss important parts.
- **Reference files over 100 lines should start with a contents list**, so even a partial read shows what is inside and where to jump. He found most of his long reference files lacked one.
- **Degrees of freedom:** match how specific the instructions are to how fragile the task is. Narrow bridge with cliffs = exact guardrails; open field = general direction. Examples: code review gets written instructions, a report gets an adjustable template, a database migration gets one exact script run as is.
- **The audit prompt (as described):** checks every installed skill against these rules, shows a table of failures, and changes nothing until you approve.

## Details
**Tools & links mentioned**
- Anthropic's guide (creator says he will send it to commenters of "skills"). Public version: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

**How to apply**
1. Ask Claude Code to scan your skills folders and report, per skill: SKILL.md line count, reference files not linked directly from SKILL.md, reference files over 100 lines with no contents list.
2. Have it present the results as a table and make no edits until you confirm.
3. Fix items one at a time; for fragile tasks prefer an exact script over prose.

## Filled in from research
Source: Anthropic, "Skill authoring best practices" (https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices). It confirms the reel's rules: keep the SKILL.md body under 500 lines; keep references one level deep because Claude may use partial reads (e.g. `head -100`) on nested files; add a table of contents to reference files longer than 100 lines; and set degrees of freedom by task fragility (narrow bridge vs open field, with the database-migration "run exactly this script" example). The guide also covers third-person descriptions, name limits (64 chars, lowercase/hyphens), and a checklist, useful extra audit criteria. The creator's own prompt text could not be found.
