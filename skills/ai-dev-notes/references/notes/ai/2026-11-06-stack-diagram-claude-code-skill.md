---
title: Stack Diagram, a Claude Code skill that draws architecture diagrams from one sentence
summary: The stack-diagram skill turns a one-line description of your tech stack into an architecture diagram with official logos, in light and dark themes.
tags: [claude-code, skills, architecture-diagram, documentation, diagrams]
source_url: https://www.instagram.com/reel/DfaY_zBvE88/
author: "@maherjilani"
posted: 2026-11-06
use_when: documenting or planning a system architecture; preparing a tech-stack slide or README diagram; starting a new SaaS build and wanting a quick visual of the stack
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
A Claude Code skill called Stack Diagram generates a complete architecture diagram with official logos and clean connections from a single sentence naming your stack. The reel says the output includes an interactive version in light and dark themes. The creator withholds the repo link (comment "DIAGRAM"); the repo was found by research.

## Key points
- Old way (shown on screen): explain the system (about 2 days), a designer draws it (about 3 days), a developer makes it interactive.
- New way: type one sentence. Example shown: `/stack-diagram Next.js on Vercel, Hono API, Postgres on Neon, Clerk auth, Stripe payments, GitHub Actions deploys`.
- The on-screen run reports three steps: `fetch_icons.py` (9 official logos from svgl and devicon), `build.py` (a self-contained `stack.html`), `render_png.py` (light and dark checked).
- Output has official logos for each service (Next.js, Vercel, Hono, Neon, Clerk, Stripe, GitHub Actions).

## Details
**Tools & links mentioned:** Claude Code, the Stack Diagram skill, and the services in the example above.

**How to apply:** invoke `/stack-diagram` followed by a plain-language list of your services.

## Filled in from research
- Repo: https://github.com/caru-ini/stack-diagram (MIT for code and docs; fonts under SIL OFL 1.1).
- Install (per the README): `npx skills add caru-ini/stack-diagram`; in Claude apps upload `stack-diagram.zip` from the Releases page. Works with Claude Code, Codex, Cursor and similar.
- Outputs per the README: a self-contained HTML file (default, works offline), PNG images, a dependency-free React component, or a Claude Artifact; every diagram is rendered in light and dark. Optional posting to a public gallery (stacks.caru.moe) asks for confirmation twice.
- Requirements: Python 3.9+, network access to fetch logos (logos are downloaded at build time, not bundled), Playwright with Chromium for PNG export.
- Note: I matched the repo by name and description; the creator did not confirm the link, and the comments file was empty. Inspect the skill before running it.
