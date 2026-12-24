---
title: Hub - Claude Code tokens, cost and usage limits
summary: Compares every saved tip and tool for spending fewer tokens and staying under Claude Code usage limits, from free habits to add-ons.
tags: [hub, claude-code, tokens, usage-limits, cost, context]
use_when: hitting Claude Code usage limits; sessions feel expensive or context fills up; deciding whether a token-saving plugin is worth installing
updated: 2026-12-24
---
## Start here

Measure first, then fix: run **claude-token-counter** or the usage dashboard to see where tokens go ([claude-token-counter, a local tool to see what Claude Code usage would cost](../notes/ai/2026-06-18-claude-token-counter-fable-5-cost-check.md)), add the **status bar** so context use is always visible ([A Claude Code status bar showing model, context left, cost and session time](../notes/learning/2026-03-30-claude-code-status-bar-ccstatusline.md)), and adopt the free **tier-one habits** (clear between tasks, trim MCP servers, plan mode) ([Nate Herk's tier-one Claude Code token hacks for avoiding usage limits](../notes/ai/2026-04-07-claude-code-token-limit-tips-tier-one.md)). If you run Opus all day, the biggest official lever is the model split: Sonnet as main model with the experimental **advisor tool** consulting Opus on hard moments ([Claude Code model split - Sonnet main, Opus advisor, Haiku subagents](../notes/ai/2026-12-04-claude-code-advisor-sonnet-main-opus-advisor-haiku-subagents.md)); measure it with `/usage`, since advisor calls cost extra. Only then try one add-on at a time: **Graphify** for large repos and **RTK** for noisy terminal output are the most concrete. Treat Ponytail's headline numbers with care (independent tests show much smaller gains). Skip the "edit the session log to reset limits" trick: unverified and likely wrong.

## Compared

The accuracy column comes from each note's review.

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| Tier-one habits | free habits: /clear, fewer MCP servers, plan mode | mostly-right | [note](../notes/ai/2026-04-07-claude-code-token-limit-tips-tier-one.md) |
| Advisor split | Sonnet main model, Opus as advisor, Haiku subagents (official, experimental) | mostly-right | [note](../notes/ai/2026-12-04-claude-code-advisor-sonnet-main-opus-advisor-haiku-subagents.md) |
| Handoff file + /clear | reset a long session without carrying wrong assumptions forward | verified | [note](../notes/ai/2026-12-01-handoff-file-then-clear-instead-of-compact.md) |
| claude-token-counter | token use and list-price cost per model from transcripts | mostly-right | [note](../notes/ai/2026-06-18-claude-token-counter-fable-5-cost-check.md) |
| ccstatusline | always-visible context and cost | verified | [note](../notes/learning/2026-03-30-claude-code-status-bar-ccstatusline.md) |
| Graphify | knowledge graph of the repo instead of re-reading files | mostly-right | [note](../notes/ai/2026-06-11-graphify-codebase-knowledge-graph-for-claude-code.md) |
| SpannerCG | Google Cloud code graph over MCP; Google reports up to 50% fewer tokens and 65% fewer tool calls on big repos | verified | [note](../notes/ai/2026-12-22-spannercg-code-graph-mcp-for-coding-agents.md) |
| Ponytail, Graphify, RTK, UI UX Pro Max | four add-ons with install commands | mostly-right | [note](../notes/ai/2026-11-14-four-token-saving-claude-code-plugins-ponytail-graphify-rtk-ui-ux-pro-max.md) |
| Ponytail | reuse existing code, write less (benchmarks disputed) | verified | [note](../notes/ai/2026-06-21-ponytail-claude-code-skill-benchmarked-with-opus.md) |
| OmniRoute, Claude Mem, Headroom | fallback gateway, memory, context compression | mostly-right | [note](../notes/ai/2026-08-04-five-claude-code-plugins-omniroute-claude-mem-headroom.md) |
| OmniRoute, Headroom, Task Observer | same tools, shorter list | mostly-right | [note](../notes/ai/2026-08-05-three-claude-code-skills-omniroute-headroom-task-observer.md) |
| Code Mode / programmatic tool calling | why big MCP tool lists eat context; worked 190K to 17K example; Claude Code's experimental Code Mode | verified | [note](../notes/ai/2026-11-20-cloudflare-code-mode-and-programmatic-tool-calling.md) |
| Prompt audit | drop forced subagents, per-step reviewers and MUST tags that add cost with no gain | mostly-right | [note](../notes/ai/2026-12-11-prompt-audit-ten-habits-that-make-claude-code-worse.md) |

## Overlaps and conflicts

- Graphify and SpannerCG both give the agent a code graph instead of file searches. Graphify is a local skill; SpannerCG is Google's MCP server backed by Spanner (Spanner Omni in Docker for one machine). Try one on a large repo before adding both.
- OmniRoute and Headroom appear in two lists by different creators; the 08-04 note is the fuller one.
- Graphify appears in 5 notes, which makes it the most-repeated token saver.
- Dario and OmniRoute route around plan limits or billing; check Anthropic's terms before relying on them.
- The advisor reel's "cuts usage by 50%" is the creator's figure; Anthropic's docs only say it typically costs less than running the stronger model throughout. `opusplan` (Opus plans, Sonnet executes) is the simpler alternative.
- Code Mode is now covered by three reels in one note; Claude Code has its own experimental version (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`), which some tools may not support yet.

## Open gaps

- RTK's Windows install is untested.
- Base's repo URL was never found.
- Nate Herk's tier-two and tier-three hacks are not in the note.
