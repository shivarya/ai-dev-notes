---
title: Use find-skills to pick Claude skills, and audit them before installing
summary: A skills directory ranks find-skills as its number-one skill; it finds the right skill for a job, and the site's security audit page shows which skills are safe before you install.
tags: [claude-code, skills, find-skills, skills-sh, security, supply-chain]
source_url: https://www.instagram.com/reel/DZDksUcipwZ/
author: "@liamjohnston.ai"
posted: 2026-06-01
use_when: looking for a Claude Code skill for a task; about to install a skill from GitHub or a marketplace; reviewing the safety of third-party skills
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
There is a site with nearly 10,000 Claude skills. Its top skill, "find-skills", takes a plain description of what you want to do and finds the best matching skill. Before installing anything, check the site's security audit page, because skills can run code on your machine.

## Key points
- The site lists almost 10,000 skills (coding, research, writing). The reel says find-skills is number one with over 1.5 million installs.
- Workflow: tell Claude your goal, find-skills picks the skill, you check safety, then install.
- Do not install random skills from GitHub: the site's audit page shows what is safe, what has alerts and what is high risk.
- Caption warnings: skills can touch files, shell and API keys, and the marketplace does not vet them for you. Install is "one command".
- Commenters pushed back: an audit page cannot truly prove a skill is safe because a skill is instructions telling Claude to run things, and one asked whether it shows what access each skill gets. Treat audit labels as a hint, not a guarantee.

## Details
**Tools & links mentioned**
- find-skills skill (from the skills directory)
- Skills directory with a "security audits" page

**How to apply**
1. Describe the job to Claude and use find-skills.
2. Open the candidate's page and its audit result; read the skill's SKILL.md yourself, especially anything touching shell, network or secrets.
3. Install with the directory's command.

## Filled in from research
- The directory is skills.sh ("The Agent Skills Directory"). Install pattern: `npx skills add <owner/repo>`. find-skills is published by vercel-labs/skills and showed about 4.4M installs, ranked first all-time, when checked (the reel said 1.5M, so the count has grown). The nav includes a "Security audits" section at `/audits`. Source: [skills.sh](https://skills.sh/)
- What exactly the audit page measures was not confirmed.

Note: this knowledge base's own setup already has a find-skills skill installed.

## Review 2026-11-27
- find-skills (vercel-labs/skills) is still ranked first all-time, now with about 4.6M installs. Source: [skills.sh](https://skills.sh/)
- Gap filled: the audit page is [skills.sh/audits](https://skills.sh/audits). It combines ratings from three scanners: Gen Agent Trust Hub, Socket and Snyk. Results show as Safe, Low, Med, High or Critical risk, as Socket alert counts, or as Pending. The page does not explain how each scanner scores, so the commenters' caveat still stands.
