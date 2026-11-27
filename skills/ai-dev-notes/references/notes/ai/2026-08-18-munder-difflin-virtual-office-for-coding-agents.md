---
title: Munder Difflin - a virtual 2D office for multi-agent coding
summary: A free open-source desktop app that runs coding-agent CLIs (Claude Code, Codex, Gemini and more) as characters in a pixel office, with an orchestrator you talk to who delegates work.
tags: [multi-agent, claude-code, codex, orchestration, open-source, harness]
source_url: https://www.instagram.com/reel/DcI6dgsKe0L/
author: "@codvyn"
posted: 2026-08-18
language: hi
use_when: wanting to run several coding agents in parallel on one project; looking for a multi-agent harness or orchestrator; comparing agent-team setups
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Munder Difflin turns your coding agents into a team in an animated pixel-art office. You give tasks to the boss character (Michael), who delegates to the other agents. The reel's creator is unsure whether it is truly useful or "a new way to waste tokens" and asks viewers to try it and report.

## Key points
- A multi-agent harness shown as an office: agents have defined roles (one hunting bugs, one researching), chat, and fetch coffee.
- You can spawn more agents directly from the UI.
- One orchestrator ("Michael", the boss) watches the team and gives orders; you talk to Michael, or enter tasks in the UI, and he delegates.
- Caption: connects Claude Code, Codex, Gemini, Grok, Kimi, Qwen, OpenCode and GitHub Copilot CLI; each agent has its own terminal, identity, mailbox and long-term memory; a "GOD" orchestrator routes tasks; free, open source, local-first; Windows, macOS, Linux.
- Creator was told it was built by an Indian developer. The link is withheld ("comment anything").

## Details
**Tools & links mentioned**: Munder Difflin, Claude Code, Codex and other agent CLIs.

**How to apply**: install at least one agent CLI first, then add Munder Difflin and start with a small task to see the token cost.

Note: multiple parallel agents multiply token use; the creator flags this himself.

## Filled in from research
- Repo: [github.com/HarnessMD/munder-difflin](https://github.com/HarnessMD/munder-difflin) (other listings point to chaitanyagiri/munder-difflin, same project, author Chaitanya Giri). Electron desktop app, MIT source (bundled pixel art licensed separately). Download builds for macOS/Windows/Linux from the releases page or harnessmd.com, or build from source with `npm install` then `npm run dev` (needs Node.js 18+ and a C/C++ toolchain). Needs at least one supported agent CLI installed; supports Claude Code, Codex, Gemini CLI, Grok, Kimi Code, Qwen, OpenCode, Copilot CLI, Cursor and more. Sources: the README via [GitHub](https://github.com/HarnessMD/munder-difflin), [themenonlab overview](https://themenonlab.blog/blog/munder-difflin-office-of-coding-agents). One report says the makers also sell optional cloud/network services.

## Review 2026-11-27
- The current README (this repo is called "Munder Difflin Classic", MIT) says releases ship as **source code**, so you build the app yourself. There are no ready-made downloads. Run `npm install` then `npm run dev`, or package it with `npm run dist`. It needs **Node 22** (Node 20 also works, Node 26 does not), not Node 18+, plus a C/C++ toolchain for `node-pty`. The chaitanyagiri URL redirects to HarnessMD. Source: [HarnessMD/munder-difflin README](https://github.com/HarnessMD/munder-difflin)
