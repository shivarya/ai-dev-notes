---
title: Build a self-fixing loop in Claude Code with /spec, /build and /review skills
summary: Instead of prompting and re-prompting, create three Claude Code skills (spec, build, review) and let build and review loop until the review passes clean.
tags: [claude-code, skills, loops, workflow, spec-driven, agents]
source_url: https://www.instagram.com/reel/DZebMX1vZx6/
author: "@cooper.simson"
posted: 2026-06-12
use_when: starting a non-trivial build with Claude Code; tired of iterating prompt by prompt; wanting Claude to check its own work against a plan; writing a spec before coding
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
A "loop" means the AI does the work, grades itself against a checklist, fixes the weak parts and repeats until it cannot improve, instead of you doing the feedback round after round. The reel shows a page with three prompts that create a spec skill, a build skill and a review skill; once installed you tell Claude to use all three.

## Key points
- Normal use: prompt, output, feedback, repeat. Loop: state the goal once, the AI starts, self-grades against a checklist, fixes, and repeats.
- **Spec skill:** helps write better plans.
- **Build skill:** follows the plan explicitly, no scope creep.
- **Review skill:** checks what was actually built against the plan and loops the fixes back to build, until everything matches.
- To run it: start a project and tell Claude to use these three skills.
- The creator claims Karpathy and Boris Cherny (creator of Claude Code) use loops. Treat that as the creator's framing; no source was given.
- The page on screen is titled "Build a loop that fixes its own work" with a diagram: /spec then /build and /review in a repeat-until-clean cycle, then done.
- Free skill and starter guide are offered for a comment "LOOPS".

## Details
**Tools & links mentioned**
- Claude Code skills (/spec, /build, /review)
- Page shown on screen: ai-basic-series.vercel.app/build-a-loop

**How to apply**
1. Paste the three skill-creating prompts into Claude Code once (see research below).
2. Run /spec and answer its questions to produce a spec file.
3. Tell Claude to loop /build and /review against the spec until review passes.

## Filled in from research
The page shown in the reel is public ([ai-basic-series.vercel.app/build-a-loop](https://ai-basic-series.vercel.app/build-a-loop)). Its content, summarised in my words:
- **/spec** interviews you one question at a time (goal, must-haves, constraints, what "done" means), builds nothing, and saves a spec to `specs/<name>.md` with objective, exact requirements, edge cases and a checkable definition of done.
- **/build** reads the spec and builds exactly it: no extra features, unrelated refactors or invented requirements, then lists which requirements it covered.
- **/review** compares the build to the spec requirement by requirement, lists each gap or bug with the spec item it fails, writes the fixes for /build, and passes only when everything is met.
- Running it: do /spec, then prompt Claude to loop build and review until review is clean. The page recommends high effort and leaving it to run.
- Optional extras on the page: a prebuilt "plan-optimizer" skill (installed by a terminal command that downloads a zip from the packager's site, so inspect it before running anything) and a no-install paragraph that makes Claude write a 0-100 rubric, score its work, rewrite the weakest parts and repeat until the score plateaus.
- The page also upsells a paid bundle. The verbatim prompt text was not retrievable.

Note: the page is a marketing funnel; the three-skill idea itself is simple enough to write yourself from the descriptions above.
