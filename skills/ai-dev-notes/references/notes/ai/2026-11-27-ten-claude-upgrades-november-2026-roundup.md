---
title: Ten Claude upgrades from November 2026 in one list (install as app, MCP skills and tasks, Code Mode, /ship, Whiteboards, Sheets, Data, Meetings, advisor, monthly recap)
summary: A news roundup of ten Claude and Claude Code features released in mid-to-late November 2026, with corrected official names and availability.
tags: [claude, claude-code, anthropic, news, mcp, artifacts, code-mode, claude-ship]
source_url: https://www.instagram.com/reel/DgMJbHzBm3a/
author: "@chase.h.ai"
posted: 2026-11-27
use_when: catching up on what changed in Claude or Claude Code in late 2026; deciding whether a new Claude feature (desktop apps, /ship, Code Mode, Meetings) fits a task; asked "can Claude do X now?"
accuracy: mostly-right
reviewed: 2026-11-29
---

## TL;DR
Chase AI lists ten Claude upgrades from the last two weeks of November 2026. Most are real, but several names in the reel are not the official ones ("Claude Apps", "MCP 2.0", "Fable Advisor"); the corrected names and availability are in the research section.

## Key points
1. **Claude Apps:** turn an artifact into an installable desktop app on Mac and Windows.
2. **MCP 2.0:** MCP servers can ship skills that teach Claude how to use them; tasks that run in the background; elicitation, so the server checks with you before risky actions (his example: deleting a GitHub repo); and file transfer to the server without filling your context.
3. **Code Mode:** instead of one tool call at a time, Claude writes a small JavaScript program that runs several tool calls together and filters the output, using fewer tokens and often finishing faster.
4. **/ship:** opens a PR, sends it to GitHub, and Claude watches it and fixes issues (he says for seven days).
5. **Whiteboards:** a new artifact type, an infinite canvas (he compares it to Excalidraw) you can build on with Claude and other people.
6. **Claude Sheets:** "baby Excel" for rows and columns of data, not heavy modelling.
7. **Claude Data:** the upgrade to Claude Dashboards; dashboards that update automatically from data such as a Claude Sheet.
8. **Claude Meetings:** Claude joins Google Meet calls, takes notes and builds docs.
9. **Fable Advisor:** the most powerful model advises smaller models (Opus, Sonnet, Haiku) doing the work.
10. **Monthly recap:** a month-over-month breakdown of how you used Claude chat and Claude Code.

## Details
Note: the "comment ROADMAP / ANIMATE" offers are for the creator's paid masterclass, not needed for this note. One commenter claimed the features are "not for real"; the research below confirms most of them exist.

## Filled in from research
Checked against [Releasebot's Claude release-notes feed](https://releasebot.io/updates/anthropic/claude), [its developer-platform feed](https://releasebot.io/updates/anthropic/claude-developer-platform), [TechCrunch on Claude Ship](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/), [TechCrunch on Claude Meetings](https://techcrunch.com/2026/11/10/anthropic-launches-claude-meetings-to-turn-workplace-discussions-into-plans-and-tasks/) and the [Claude Code Code Mode docs](https://code.claude.com/docs/en/code-mode):
1. **Install as app** (beta, 24 Nov 2026, all plans): artifacts install as Mac and Windows apps. Not every artifact type can be installed (Docs, Slides and Sheets cannot).
2. **Not called "MCP 2.0".** The 24 Nov 2026 update "MCP servers can now ship skills, run tasks, and more" added skills over MCP (public beta), tasks and elicitation (generally available on Pro, Max and Ultra, rolling out to Team and Enterprise); file uploads were "rolling out soon".
3. **Code Mode** in Claude Code is experimental and off by default: set the environment variable `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`. A commenter notes some tools may not work with it on.
4. **Claude Ship** (beta, announced 23 Nov 2026, Team and Enterprise, GitHub only): `/ship` pushes the change, opens the PR, reviews it and works on feedback and failing checks. The seven-day watch was not found in the sources; approvals are a separate policy-driven feature.
5. **Claude Whiteboards** (beta, 10 Nov 2026, paid plans). "Infinite canvas" was not confirmed.
6. **Claude Sheets** (beta, 10 Nov 2026, paid plans).
7. **Claude Data**, formerly Claude Dashboards (10 Nov 2026).
8. **Claude Meetings** (beta for Team and Enterprise, Google Meet only); Claude joins as a visible participant.
9. **Not "Fable Advisor"**: the developer platform's **advisor tool** (beta, 9 Nov 2026) lets Claude Fable 5.2 or Mythos 5.2 act as advisor to an executor model.
10. **Monthly recap** ("Reflect", in Settings) left beta on 24 Nov 2026 and can include Claude Code sessions.
- Code Mode and the token problem it solves: [Cloudflare Code Mode and programmatic tool calling](2026-11-20-cloudflare-code-mode-and-programmatic-tool-calling.md).

## Review 2026-11-29
- **/ship "for seven days":** not supported. Claude Code's own `/ship` skill description says it commits and pushes, opens a pull request if there is none, reviews it, fixes real problems, then watches CI failures, conflicts and review comments until the PR is merged or closed (and never merges it itself). Sources: the skill description in Claude Code (seen 29 Nov 2026) and [TechCrunch](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/).
- **Names:** "Claude Apps", "MCP 2.0" and "Fable Advisor" are the creator's labels; the official names are "Install as app", "skills, tasks and more for MCP servers" and the "advisor tool" (see the research section above).
