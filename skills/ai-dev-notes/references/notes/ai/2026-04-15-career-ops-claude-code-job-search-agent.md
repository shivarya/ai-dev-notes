---
title: Career-Ops, an open-source Claude Code agent that scans, scores and tailors job applications
summary: Santiago's open-source Career-Ops agent scans company job portals, scores each listing against your profile and rewrites your CV and PDF for it; the reel says it applies automatically, but the repo says you press Submit yourself.
tags: [career-ops, claude-code, job-search, agents, resume, open-source]
source_url: https://www.instagram.com/reel/DXKI64qAclw/
author: "@thevarunmayya"
posted: 2026-04-15
use_when: job hunting or updating a CV; tailoring a resume to a job posting; looking for an example of a multi-step Claude Code agent
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
An X user, Santiago, built an agent called Career-Ops and open-sourced it. It scans company job portals, scores listings, rewrites the CV around each job and produces a tailored PDF. The reel says it also submits applications; the repo says it never does.

## Key points
- Scans 45+ company job portals (reel's number), such as Anthropic, OpenAI and Stripe.
- Reads each listing and scores it on salary, tech stack and experience to decide if it is worth applying.
- Rewrites the resume around what the job asks for and generates a customised PDF aimed at passing automated (ATS) filters.
- You can paste a specific job link instead.
- Handles gaps sensibly: if a job wants five years of Python and you have three, it checks whether your projects show equivalent skill.
- Results the creator reports: 12 interviews from 66 carefully filtered applications. The job he accepted actually came from a CEO who saw his agent, not from mass applying.
- The creator says his team tested it and it works as intended.

## Details
**Tools & links mentioned**
- Career-Ops (open source), Claude Code

**How to apply**
- See the research section for setup. Keep applications targeted; the creator stresses quality over mass applying.

## Filled in from research
The repo is [github.com/santifer/career-ops](https://github.com/santifer/career-ops) (now under career-ops-hq), by Santiago Fernandez de Valderrama; write-up at [santifer.io/career-ops-system](https://santifer.io/career-ops-system).
- Quick start: `npx @santifer/career-ops init`, `cd career-ops`, `claude`. Manual: clone the repo, `npm install`, `npx playwright install chromium` (needed for PDF generation). Your CV goes in `cv.md`. Needs Node.js and an AI CLI (Claude Code, Codex, OpenCode and others).
- Commands include `/career-ops scan`, `pipeline`, `apply`, `tracker`, `pdf`, `cover`, `interview-prep`. MIT licence.
- Correction to the reel: the README says it "drafts and fills; it never submits". The `apply` mode fills forms with you and stops before Submit.
- Scores each job 1 to 5 against your CV and advises skipping below 4.0. Current README claims 100+ companies and 55+ job-board modules (more than the reel's 45+).
- README warnings: review every generated CV (AI can hallucinate skills), follow each portal's terms, do not spam employers.
