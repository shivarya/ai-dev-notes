---
title: A minimal Claude Code setup in five tips - Opus orchestrates, HTML explanations, verifiers first, two subscriptions, cross-agent review
summary: Let Opus orchestrate while smaller models do the tasks, tell Claude in CLAUDE.md to explain things as HTML animations, write verifier tests first and gate "done" on them, keep two AI coding subscriptions, and have a second agent review anything risky.
tags: [claude-code, setup, claude-md, settings, verifiers, testing, codex, gemini, code-review, html]
source_url: https://www.instagram.com/reel/DgVxD_RyVY9/
author: "@techie007.dev"
posted: 2026-11-30
use_when: setting up Claude Code for a new app; writing CLAUDE.md rules; deciding how an agent should know it is finished; choosing whether to pay for a second coding agent
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
A "senior FAANG engineer" says you do not need an elaborate setup for building apps with Claude Code and other agents. Five tips: route models in settings, ask for HTML animations instead of reading docs, build verifiers first, keep two subscriptions, and get a second agent to review risky changes.

## Key points
1. **Model split in `settings.json`:** Opus orchestrates; smaller models such as Sonnet do the actual tasks. (The settings text itself is not shown.)
2. **CLAUDE.md rule (Tip 02, "always on"):** under "Explaining Concepts & Code": whenever Claude needs to explain a feature, system or codebase change, it should always generate an HTML animation. The slogan: never read the docs or the code yourself.
3. **Verifiers first (Tip 03):**
   - Before building, write the test cases that prove the app works (on screen: `auth.verifier.ts`, `payments.verifier.ts`, `api.verifier.ts`, `edge-cases.verifier.ts`).
   - Let the agents iterate until all pass; only then may they report the work as complete ("completion gate").
4. **Two or more subscriptions (Tip 04):** e.g. Claude plus Codex, or Claude plus Gemini. The lead model changes often, and two models give two perspectives.
5. **Cross-agent review:** anything that could hurt production gets reviewed by a different agent, and all verifier tests must pass.

## Details
**How to apply**
- Tip 3 is the most useful: it gives the agent an objective finish line. Put the rule in CLAUDE.md: "Do not report a task as done until `npm test` (or the verifier suite) passes; show the output."
- Tip 2 costs tokens; keep it for unfamiliar systems rather than every answer.

**Caveats**
- "Never read the code" is a slogan; for production code you still need to read the diff.
- A second subscription is a real cost; a free tier or pay-as-you-go API for reviews may be enough.

## Filled in from research
- **For tip 1**, Claude Code has two documented routes:
  - the `opusplan` model alias (Opus in plan mode, Sonnet for execution)
  - `CLAUDE_CODE_SUBAGENT_MODEL` to put subagents on a cheaper model, plus the experimental `/advisor opus` with Sonnet as the main model
  - Details and sources: [Claude Code model split - Sonnet main, Opus advisor, Haiku subagents](2026-12-04-claude-code-advisor-sonnet-main-opus-advisor-haiku-subagents.md).
- **Tip 2** overlaps with [HTML instead of Markdown for reviewing AI output](2026-05-17-html-instead-of-markdown-for-reviewing-ai-output.md) and [Karpathy's four output formats](2026-11-22-karpathy-four-ways-to-get-clearer-llm-output-ste100-diagrams-html-video.md).
