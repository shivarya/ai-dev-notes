---
title: The Council, a Claude skill that pressure-tests decisions with five advisors
summary: A Claude skill (the "LLM Council") that counters Claude's tendency to agree with you by running five differently-minded advisors, a peer review, and a chairman who gives one verdict and one next step.
tags: [claude-skills, decision-making, prompting, sycophancy, llm-council]
source_url: https://www.instagram.com/reel/DYpiAIFoF7z/
author: "@tafdydy.pro.ai"
posted: 2026-05-22
use_when: making a real decision (product, pricing, hiring, architecture, career) and wanting Claude to argue against it; asking Claude "is this a good idea?"; building or installing Claude skills
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Claude tends to be a yes-man: ask whether an idea is good and you get a case for it, ask whether it is bad and you get a case against it. The reel presents "The Council", a Claude skill by Ole Lehmann (the reel says "Olly Lehman/Layman"), that forces five opposing viewpoints, a peer review and a single verdict.

## Key points
- The problem: Claude will argue either side of the same idea, so its opinion on a decision is not trustworthy on its own.
- Five advisors attack the question from different angles:
  - **Contrarian**: hunts for fatal flaws.
  - **First Principles**: asks what you are actually trying to solve.
  - **Expansionist**: spots the upside you are missing.
  - **Outsider**: has zero context, so it catches the obvious things you have stopped seeing.
  - **Executor**: only cares what happens next.
- **Peer reviewers** check the advisors' work, then a **chairman** gives one verdict and one next step.
- The creator's link is only sent to people who comment "council".
- Caveat from a commenter: the example shown in the reel says the idea is bad in both scenarios, which undercuts the demo. Another commenter's cheap alternative is to end every prompt with "be completely honest".

## Details
**Tools & links mentioned**
- Claude (skill-capable: Claude Code, Cowork or claude.ai Skills)
- The Council / LLM Council skill by Ole Lehmann (based on Andrej Karpathy's multi-model "LLM council" idea, but using sub-agents with different thinking styles instead of different models)

**How to apply**
1. Install the skill (see research below).
2. Put your decision to it in one message with the context it needs.
3. Read the chairman's verdict and next step, and treat the advisor disagreements as the useful part.

## Filled in from research
The reel's DM link was not available (the comments contain no link). Public sources found:
- Ole Lehmann's LLM Council skill is described as built on Karpathy's council method, with five advisors, anonymised responses (shuffled letters) for peer review, then a chairman synthesis. Source: [search overview of the skill and its copies](https://github.com/aiwithremy/claude-skills-llm-council)
- A third-party copy of the skill, `aiwithremy/claude-skills-llm-council` (not the original author's repo, as far as I could tell), says to ask Claude to install `SKILL.md` from the repo, or download `SKILL.md` and ask Claude to set it up. Trigger phrases listed: "council this", "run the council on [question]", "pressure-test this", "stress-test this", "war room this". Source: [README](https://raw.githubusercontent.com/aiwithremy/claude-skills-llm-council/main/README.md)
- That README does not name the five advisors; the names above come from the reel. Other copies exist (e.g. `tenfoldmarc/llm-council-skill`); read any `SKILL.md` before installing it.

Note: skills from strangers are instructions your Claude will follow, so skim the file first.
