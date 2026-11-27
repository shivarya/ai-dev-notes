---
title: A Claude Code status bar showing model, context left, cost and session time
summary: A one-command setup (most likely the ccstatusline tool) that adds a status bar to Claude Code showing the model, remaining context, cost and session length.
tags: [claude-code, statusline, ccstatusline, context-window, cost, beginner-tips]
source_url: https://www.instagram.com/reel/DWgjvcFEiF4/
author: "@brand.nat"
posted: 2026-03-30
use_when: setting up Claude Code; wanting to see context-window use and session cost while working; avoiding surprise context compaction or usage limits
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Part 6 of the creator's "things I wish I knew as a Claude Code beginner". Paste one command into Claude Code, pick which items you want in a small interactive menu, and install; from then on every session shows a status bar with model, context left, cost and elapsed time.

## Key points
- Shows: the model in use, context window remaining, session cost, and how long the session has been running.
- Setup as described: paste the command, "edit line", press enter on line one, then use the right-arrow key to choose which items appear (model, separator, context and so on). When done, exit, then choose "Install to Claude Code".
- After that, each new session shows the bar. The on-screen example reads "Model: Sonnet 4.6 | Ctx: 0.0% | Cost: $0.00" plus git info.

## Details
**How to apply**
- Do the setup once; it applies to every future session.

## Filled in from research
The wording ("Edit lines", "Install to Claude Code") matches the **ccstatusline** TUI, so that is probably the tool, but the reel does not say so:
- Launch: `npx -y ccstatusline@latest` (or `bunx -y ccstatusline@latest`), Node 18+. The TUI's install option writes a `statusLine` command entry into Claude Code's `settings.json`. Settings are stored in `~/.config/ccstatusline/settings.json`.
- Widgets include Model, Session Cost, Session Duration, Context %, Context Bar, Block/Weekly usage timers, git branch and more. Source: [github.com/sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline), [npm page](https://www.npmjs.com/package/ccstatusline).
- Review a package's code before running it with `npx`.
