---
title: Modern Web Guidance — a skill that stops AI writing outdated web code
summary: A free GitHub repo/skill for Claude Code and GitHub Copilot with about 250 browser-vendor guides, so the AI uses built-in browser features instead of installing packages for pop-ups, menus and transitions.
tags: [claude-code, github-copilot, skills, web-development, html, accessibility, github-repo]
source_url: https://www.instagram.com/reel/DfuzpzwBsa4/
also_from: [https://www.instagram.com/reel/Dfvc0whjDKH/]
author: "@thebotfather.ai"
posted: 2026-11-14
use_when: starting or reviewing any website or web UI built with an AI coding tool; before asking AI for modals, menus, tooltips or page transitions
accuracy: mostly-right
reviewed: 2026-11-29
---

## TL;DR
AI coding tools learned from years of old websites, so they often install a library and write a lot of code for things browsers now do natively. "Modern Web Guidance" is a free skill for Claude Code or GitHub Copilot that makes the AI read an expert guide before it writes web code. The reel says the guides were written by the teams behind Chrome, Edge and Firefox.

## Key points
- **The problem:** ask an AI for a simple pop-up and it adds a dependency plus a pile of code. Extra code makes the site slower and worse for keyboard and screen-reader users.
- **Native replacements named in the caption:**
  - Pop-ups and modals → `<dialog>`
  - Tooltips and menus → `popover`
  - Smooth page transitions → View Transitions
- **What the repo is:** a skill with about 250 guides (pop-ups, menus, page animations and more) that the AI consults before writing web code.
- **Audit mode:** it can scan an existing site and point out old patterns worth fixing.
- **Setup:** one command to install, runs locally, no account or API key.
- **Popularity claim:** over 12,000 GitHub stars at the time of the reel.

## Details
**Tools & links mentioned**
- Repo name as spoken: "Modern Web Guidance". The exact GitHub URL is not shown or said; the creator sends it to people who comment "WEB".
- Works with: Claude Code, GitHub Copilot.

**How to apply**
- Quick check from the caption: ask your AI for a pop-up, dropdown or page transition and look at the code. If it installs a package for it, the browser could probably do it alone.
- Even without the skill, telling the AI to prefer `<dialog>`, `popover` and View Transitions over libraries covers the three examples given.

Note: the vendor collaboration, guide count and star count are the creator's claims and were not verified here. The install command is not given in the reel.

## Filled in from research
- **Repo:** https://github.com/GoogleChrome/modern-web-guidance (posted by a commenter on the reel; matches Chrome's own documentation). It is in the GoogleChrome organisation and Chrome's docs say the CLI was built by the Chrome team.
- **Install for Claude Code** (from Chrome's get-started page):
  ```
  claude plugin marketplace add GoogleChrome/modern-web-guidance
  claude plugin install modern-web-guidance@googlechrome
  ```
- **Install for GitHub Copilot CLI:**
  ```
  /plugin marketplace add GoogleChrome/modern-web-guidance
  /plugin install modern-web-guidance@googlechrome
  ```
- **Other routes seen in search results** (not checked against the docs page): `npx modern-web-guidance@latest install`, `npx skills add GoogleChrome/modern-web-guidance`.
- **How it works:** it is an agent skill that tells the coding agent to call the `modern-web-guidance` CLI to look up guidance before writing web code.
- **Corrections to the reel:** Chrome's page says "over 100 web development use cases", not 250 guides, and does not describe a general "scan my existing site" audit feature. Treat those two claims, and the Edge/Firefox involvement, as unconfirmed.

Sources: [Chrome docs: Get started with Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance/get-started), [freeCodeCamp walkthrough](https://www.freecodecamp.org/news/how-to-stop-your-ai-coding-agent-from-writing-outdated-code-with-modern-web-guidance/)

## Review 2026-11-27
- **Vendor claim confirmed:** the README says the project is stewarded by the Google Chrome, Microsoft Edge, Mozilla Firefox and MDN teams, so the reel was right and the research note calling it unconfirmed is outdated.
- **Audit mode confirmed:** the CLI has `npx modern-web-guidance@latest legacy-scan .` to scan a project for outdated patterns.
- **Guide count:** the README lists 206 developer use cases (the count grows), not 250.
- **Main install:** `npx modern-web-guidance@latest install` (interactive, needs Node.js 22+); the Claude Code plugin commands above are still listed as an alternative.
- Source: [GoogleChrome/modern-web-guidance README](https://github.com/GoogleChrome/modern-web-guidance).

## Update 2026-11-29 (from @tjrobertsondigital)
A web agency owner makes the same case from the agency side ([reel](https://www.instagram.com/reel/Dfvc0whjDKH/), posted 15 Nov 2026):
- AI-built sites are usually fast and mostly follow best practice, but an expert reviewing the code closely finds practices that are out of date, because the models learned from decades of web code.
- Agencies like his have had to write and maintain their own best-practice skills for the AI. Modern Web Guidance hands that job to experts in HTML, CSS, JavaScript and accessibility who maintain it, for free.
- He says the CLI works with Claude Code, Codex/ChatGPT and Antigravity, and points to Google's announcement for setup: `developer.chrome.com/blog/modern-web-guidance-v1`.
- His opinion: this removes another reason to build new sites on WordPress.

**Filled in from research (2026-11-29)**
- The announcement is "Modern Web Guidance 1.0: The web platform expertise your coding agent is missing" ([Chrome blog](https://developer.chrome.com/blog/modern-web-guidance-v1)). Version 1.0 adds a modernization workflow that analyses existing HTML, CSS, JavaScript and `package.json` for safe upgrades.
- **Codex install** ([Chrome docs](https://developer.chrome.com/docs/modern-web-guidance/get-started)):
  ```
  codex plugin marketplace add GoogleChrome/modern-web-guidance
  codex plugin add modern-web-guidance@googlechrome
  ```
- The docs recommend `npx modern-web-guidance@latest install` because only that route updates automatically; Antigravity install commands differ between Chrome's pages, so check the current docs.
