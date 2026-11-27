---
title: Use HTML instead of long markdown for reviewing AI output (three-bucket framework)
summary: A reel summarising an engineer's argument that agents should produce HTML for things you must judge (plans, architecture, strategy) while markdown stays for the agent's own notes, plus an Anthropic playground plugin for feel-based work.
tags: [claude-code, html, markdown, code-review, workflow, plugins, context]
source_url: https://www.instagram.com/reel/DYcclWBx-oC/
author: "@designwithdonkeys"
posted: 2026-05-17
use_when: asking Claude Code for plans, specs or design options you need to review; reading long markdown plans; building review or prototyping workflows with agents
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The reel (about a post by Thariq, a Claude Code team member) says markdown won early because context windows were tiny; now context is big and the bottleneck is human review. Long markdown walls get skimmed. Use HTML for what you must judge, accepting that it costs more tokens.

## Key points
Three buckets:
1. **Markdown:** the agent's own stuff you trust without opening: its plans, specs, internal notes. Cheap and fast.
2. **HTML:** things you must judge: implementation plans, architecture decisions, product strategy. It is interactive, with inline annotations, rendered blocks and options side by side, so your judgment engages more.
3. **Playground:** things you must feel. Anthropic shipped a free playground plugin where you can critique a design, map code and play with design; you click, drag and comment and it writes the prompt back for you.
- Trade-off stated: HTML costs more tokens than markdown, but output quality depends on your judgment, not tokens: "markdown makes you fast and HTML makes you good."
- Claim in the reel: the Claude Code team builds Claude Code with Claude Code and has stopped writing markdown (the creator's framing).

## Details
**Tools & links mentioned** (from the caption)
- https://x.com/trq212/status/2052809885763747935
- https://thariqs.github.io/html-effectiveness/
- https://x.com/trq212/status/2017024445244924382
- Anthropic's playground plugin (name not given in the reel)

**How to apply**
- Ask for plans, design options and PR explanations as a single HTML file; keep agent scratch notes in markdown.

## Filled in from research
From https://thariqs.github.io/html-effectiveness/ (20 demos in 9 categories, each a single HTML file):
- Ask for several approaches side by side, pick one, then turn it into a plan.
- Ask for annotated diffs and architecture diagrams for reviews; throwaway HTML prototypes for motion and interaction; SVG figures and flowcharts; explainers with collapsible sections and tabs.
- Build small custom editors for the task and include an export button that returns the result to the agent or version control.
- The page does not give exact prompts. Gap: the exact name of the playground plugin was not confirmed.

## Review 2026-11-27
- The playground plugin is `playground` in Anthropic's official marketplace. It builds interactive single-file HTML playgrounds with visual controls, a live preview and a prompt output with a copy button. Install with `/plugin install playground@claude-plugins-official`. Source: [official marketplace manifest](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json).
