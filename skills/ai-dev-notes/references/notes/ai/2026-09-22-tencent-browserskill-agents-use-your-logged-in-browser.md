---
title: Tencent BrowserSkill: let AI agents drive your already logged-in browser
summary: Tencent's open-source BrowserSkill lets coding agents like Claude Code use your existing signed-in browser session instead of a fresh Playwright browser, with the install commands and the prompt-injection risk.
tags: [browser-automation, tencent, browserskill, claude-code, playwright, security, prompt-injection]
source_url: https://www.instagram.com/reel/DdmEc41hn_T/
author: "@remoteree"
posted: 2026-09-22
use_when: automating a website that needs login or captcha; choosing between Playwright and a real-browser agent; considering security risks of giving an agent my browser session
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Playwright launches a clean browser, so agents hit login walls and captchas. Tencent's BrowserSkill instead borrows the browser you are already signed into, hands captchas and confirmation dialogs back to you, and connects agents such as Claude Code, Cursor and Codex to it. The caption stresses the flip side: an agent acting with your cookies is exposed to prompt injection from pages you visit.

## Key points
- Playwright problem: new Chromium session each time, so authentication fails or you hand a script your credentials.
- BrowserSkill: takes over an existing authenticated browser session; the login state is already there.
- Human handoff: captchas and confirmations are passed to the person instead of ending the run.
- Works with Claude Code, Cursor, Codex and some other agents.
- Caption install steps (as shown): `curl -fsSL .../BrowserSkill/main/install.sh | sh`, then `bsk install-skill`, then `bsk doctor`.
- Risk: the repo reportedly has an open issue about prompt injection; hidden instructions in a page could steer an agent that is logged in as you.
- A Chrome Web Store listing for BrowserSkill is shown on screen (about 20,000 users, 5.0 rating, 13 ratings, flagged "item currently unavailable" at capture time).

## Details
**Tools & links mentioned**
- Tencent BrowserSkill, `bsk` CLI, Playwright, Claude Code.

**How to apply**
- Prefer a separate browser profile with only the accounts the task needs, and avoid sensitive logged-in sites (banking, email) while an agent is attached.

## Filled in from research
- Official repo (per search results): github.com/Tencent/BrowserSkill. Three parts: the `bsk` CLI, a browser extension (Chrome Web Store, installed manually), and the skill installed into your agent harness. Windows uses a PowerShell installer rather than the curl script.
- `bsk install-skill` opens an interactive picker of supported agents (Cursor, Claude Code, Codex, OpenClaw, CodeBuddy and others); `bsk install-skill --list` shows targets; `bsk doctor` checks setup and needs the extension connected.
- Secondary sources call it early (v0.3.0) with fast-changing settings, and advise installing only from the official repo. Sources: https://pyshine.com/BrowserSkill-Let-Your-Coding-Agent-Use-Your-Logged-In-Browser/ , https://www.besthub.dev/articles/tencent-browserskill-ai-automates-your-logged-in-browser-with-human-in-the-loop-26891677be87 , https://llmbase.ai/skills/tencent/browser-skill/
- Not verified against the repo itself; review the install script before running it.
