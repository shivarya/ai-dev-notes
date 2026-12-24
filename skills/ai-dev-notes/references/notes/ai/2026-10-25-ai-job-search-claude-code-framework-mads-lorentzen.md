---
title: ai-job-search, an open-source Claude Code framework that finds jobs, ranks fits and tailors your CV
summary: A geophysicist who was laid off built ai-job-search, a Claude Code framework that scrapes job postings, ranks them against your profile, tailors a LaTeX CV and cover letter and preps interviews; he says it got him an AI-engineer job.
tags: [ai-job-search, claude-code, job-search, resume, cover-letter, interview-prep, open-source, career]
source_url: https://www.instagram.com/reel/De4Lyf7JYqG/
author: "@an.idiotic_soul"
posted: 2026-10-25
language: hi
use_when: job hunting or switching jobs; tailoring a CV and cover letter to a posting; comparing Career-Ops with other Claude Code job-search agents
accuracy: verified
reviewed: 2026-12-24
---

## TL;DR
A Hindi reel tells the story of Mads Lorentzen, a geophysicist who was laid off, automated his job search with Claude Code, got an AI-engineer job and open-sourced the repo. You attach your CV, state your specialisation, and it finds jobs, matches them to job descriptions and rewrites your resume for each.

## Key points
- Repo name as given in the reel: "AI Job Search", 64.3K stars at the time of the reel.
- Input: your CV and your specialisation. Output: matching jobs and a resume modified for each job description.
- The reel says that if you give it access, it applies on your behalf (see research: the repo describes drafting, not submitting).
- Needs Claude access. Setup guide and commands are offered by DM for a comment (not read).

## Details
**Tools & links mentioned**
- AI Job Search repo (link not given in the reel; found below).

## Filled in from research
- Repo: [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) (moved from MadsLorentzen/ai-job-search), MIT, about 77k stars, active (pushed 2026-12-24). The README tells the same story: his position was cut in late 2025; 69 tailored applications led to 20 first interviews and one contract, and he started as an AI engineer in June 2026.
- Workflow commands: `/setup` (builds your profile), `/scrape` (finds new postings), `/rank` (shortlists fits), `/apply` (tailors a CV and cover letter), `/interview` (preps each round), `/outcome` (tracks results and drafts follow-ups, "drafts only, never sends").
- Needs Python 3.10+, Bun (for job-portal CLIs copied from a community-portals repo) and a minimal LaTeX install (Basic MiKTeX on Windows) with `lualatex` and `xelatex`.
- Start from a **private** copy, because a GitHub fork is always public and would expose your profile:
  ```bash
  gh repo clone ai-job-search-dev/ai-job-search
  cd ai-job-search
  gh repo create ai-job-search --private --source=. --remote=origin --push
  ```
- Applying "on your behalf": the README describes tailoring materials and tracking applications; it does not describe submitting them, so plan to press Submit yourself.
- Related: [Career-Ops](2026-04-15-career-ops-claude-code-job-search-agent.md) is a similar Claude Code job-search agent (scans portals, scores, tailors the CV, never submits).
