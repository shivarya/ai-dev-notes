---
title: Nine product and startup books as Claude skills (wondelai/skills - Mom Test, Lean Startup, Hooked and more)
summary: The open-source wondelai/skills repo turns product books (The Mom Test, Jobs to Be Done, Inspired, Lean Startup, Sprint, Hooked, Tiny Habits, Lean Analytics, Continuous Discovery Habits) into Claude skills you can use to test an idea before building it.
tags: [claude, skills, product-management, startups, mom-test, lean-startup, jobs-to-be-done, retention, plugins]
source_url: https://www.instagram.com/reel/DghmI2utNeX/
author: "@joanna.stoffregen"
posted: 2026-12-04
use_when: validating a side-project or app idea before building; planning customer interviews; working on retention or onboarding; choosing a metric to track for a product
accuracy: verified
reviewed: 2026-12-06
---

## TL;DR
Someone turned nine well-known product and innovation books into Claude skills, so Claude applies their frameworks instead of you just reading them. The reel groups them by four founder problems. The caption names the repo (wondelai/skills); the reel's "comment shelf" gate is not needed.

## Key points
- **Knowing what to build:**
  - *The Mom Test*: talk to customers without getting false validation.
  - *Competing Against Luck*: why people really buy (jobs to be done).
  - *Inspired*: how the best tech companies discover what to build.
- **Validating the idea:**
  - *The Lean Startup*: test assumptions before months of building.
  - *Sprint*: from idea to prototype tested with real customers in five days.
- **Getting users back:**
  - *Hooked*: why products become daily habits.
  - *Tiny Habits*: make the behaviour almost effortless.
- **Knowing what to improve:**
  - *Lean Analytics*: find the one metric that matters.
  - *Continuous Discovery Habits*: turn weekly customer conversations into product decisions.
- Use: ask Claude to validate your idea, improve retention, or decide what to build next with these frameworks.

## Details
**Tools & links mentioned**
- [wondelai/skills](https://github.com/wondelai/skills) on GitHub (MIT, about 3k stars)

## Filled in from research
From the repo README:
- The repo holds about 66 skills from business, marketing, UX and coding books, plus guided "metaskills"; it works with Claude, Codex, Cursor and other agentskills.io-compatible agents.
- **Skill names for the books in the reel:**

  | Book | Skill folder |
  |---|---|
  | The Mom Test | `mom-test` |
  | Competing Against Luck | `jobs-to-be-done` |
  | Inspired | `inspired-product` |
  | The Lean Startup | `lean-startup` |
  | Sprint | `design-sprint` |
  | Hooked | `hooked-ux` |
  | Tiny Habits | `improve-retention` (no dedicated folder) |
  | Lean Analytics | `lean-analytics` |
  | Continuous Discovery Habits | `continuous-discovery` |

- **Install in Claude Code** as plugins:
  ```
  /plugin marketplace add wondelai/skills
  /plugin install product-strategy@wondelai-skills
  /plugin install product-innovation@wondelai-skills
  /plugin install ux-design@wondelai-skills
  ```
  `product-strategy` includes mom-test and jobs-to-be-done; `product-innovation` includes lean-startup, design-sprint, inspired-product and continuous-discovery; `ux-design` includes hooked-ux.
- **Or with skills.sh**, one at a time: `npx skills add wondelai/skills/mom-test --global` (same pattern for each folder), or `npx skills add wondelai/skills --all --global` for everything.
- Installing all 66 skills at once adds many descriptions to every session; install only the plugins you need.
