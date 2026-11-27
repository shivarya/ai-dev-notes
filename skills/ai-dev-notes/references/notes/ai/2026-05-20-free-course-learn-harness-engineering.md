---
title: Free course on harness engineering for Claude Code and Codex
summary: A free 12-lecture open-source course with hands-on projects on making coding agents reliable, with copy-ready AGENTS.md templates and feature lists; found on GitHub as walkinglabs learn-harness-engineering.
tags: [harness-engineering, claude-code, codex, agents-md, course, github]
source_url: https://www.instagram.com/reel/DYjWsOZThR5/
author: "@builders.central"
posted: 2026-05-20
use_when: making Claude Code or Codex finish tasks reliably; writing AGENTS.md or CLAUDE.md; agents that lose continuity or declare victory early
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
The creator recommends a free course that synthesises the recent OpenAI and Anthropic blogs on harness engineering into 12 lectures with hands-on projects. It teaches constraining a coding agent with rules and boundaries so it finishes what you asked.

## Key points
- Lecture titles shown or named: "Why capable agents still fail", "Why one giant instruction file fails", "Why agent declares victory too early", plus long-running tasks losing continuity.
- Gives copy-ready agents.md templates and feature lists you can drop into a repo.
- Framing: harness engineering is to AI coding what prompt engineering was early on.
- Link is sent to people who comment "harness".

## Details
**How to apply:** work through the lectures, then reuse the templates in your own projects (Note: my suggestion).

## Filled in from research
- Best match: the open-source "Learn Harness Engineering" course by WalkingLabs on GitHub, 12 lectures and hands-on projects, MIT license; mirror found at [kanjseok/walkinglabs-learn-harness-engineering](https://github.com/kanjseok/walkinglabs-learn-harness-engineering) (a fork or copy, look for the original under the walkinglabs organisation). Lecture 1 is "why capable agents still fail". Search results disagree on project counts (6 or 8). Match is likely, not certain.

## Review 2026-11-27
- The original repo is [github.com/walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) (about 26k stars, updated Nov 2026, MIT). Use it rather than the kanjseok mirror, which is a one-star copy last updated in May 2026.
- The course has grown since the reel: 14 lectures and 8 projects now. Lecture 13 is on loop engineering and lecture 14 on graph engineering. It also ships a `skills/harness-creator/` skill that scaffolds AGENTS.md, feature lists, init.sh and verification workflows. Source: [repo README](https://github.com/walkinglabs/learn-harness-engineering).
