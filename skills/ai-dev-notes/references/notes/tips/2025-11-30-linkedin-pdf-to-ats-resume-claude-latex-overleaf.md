---
title: Make a one-page ATS resume from your LinkedIn PDF with Claude, LaTeX and Overleaf
summary: Export your LinkedIn profile as a PDF, have Claude write LaTeX for a resume from it, and compile that in Overleaf to get a one-page resume.
tags: [resume, ats, linkedin, claude, latex, overleaf, jobs]
source_url: https://www.instagram.com/reel/DRqm57Wjksq/
author: "@blurred_ai"
posted: 2025-11-30
language: hi
use_when: writing or updating a CV or resume; applying for jobs; asked how to use Claude for documents
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
A short workflow: save your LinkedIn profile as PDF, give it to Claude with the instruction to write LaTeX for a resume, paste the result into a new Overleaf project and recompile. The creator says the result is a single-page, ATS-friendly resume.

## Key points
1. On LinkedIn, open the three-dot menu on your profile and choose "Save to PDF" (this contains all your profile details).
2. Open Claude, attach that PDF, and select **Sonnet 4.5** only (the creator is firm on the model choice).
3. Prompt, quoted from the reel: "write the latex code to generate this resume".
4. Copy the LaTeX that Claude generates.
5. Go to Overleaf.com, create a new blank project, paste the code, and recompile.
6. Download the compiled one-page PDF and use it for applications.

## Details
**Tools & links mentioned**
- LinkedIn "Save to PDF"
- Claude (Sonnet 4.5 at the time of the reel)
- Overleaf (online LaTeX editor)

The creator also offers a "tips and tricks" document by DM for people who comment "PDF". No comments with its contents exist, and it is not needed for the steps above.

**Caveats**
- The "multiple times better than your own resume" and "ATS-friendly" claims are the creator's; review the output yourself and tailor it to each job.
- Note: you only have the single prompt line from the reel, so it may help to add your target role and a one-page limit in the same message.

## Review 2026-11-27
- Sonnet 4.5, the model the reel insists on, is deprecated and retires on the Claude API on 30 November 2026. Use a current model instead, for example Claude Sonnet 5.5 or Opus 5.5; the workflow and prompt do not depend on the exact model. Sources: [Anthropic model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations), [Claude models overview](https://platform.claude.com/docs/en/about-claude/models/overview).
- LinkedIn's Save to PDF is reported under the profile's More (or Resources) button on desktop. Guides disagree on whether the mobile app has it. Source: [Lever help: saving a LinkedIn profile as PDF](https://help.lever.co/hc/en-us/articles/20087299944733).
