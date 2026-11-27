---
title: Google Code Wiki turns a GitHub repo into an interactive guide with chat
summary: Google's free Code Wiki tool generates diagrams, explanations and a built-in chatbot for a GitHub repository so you can understand an unfamiliar codebase without reading every file.
tags: [google, code-wiki, github, documentation, codebase-understanding, gemini]
source_url: https://www.instagram.com/reel/DRrzloXD26X/
author: "@nick_saraev"
posted: 2025-11-30
use_when: onboarding to an unfamiliar GitHub repo or open-source library; trying to understand how a codebase fits together; evaluating a dependency before using it
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Google launched Code Wiki, a free tool where you paste a GitHub repo link and it builds an interactive wiki for the project: diagrams, plain-language explanations, and a chat box that answers questions about the code. The creator withholds the link behind a "comment GOOGLE" DM, but the address is public (see research).

## Key points
- Paste a repo link and the whole project becomes an interactive guide, so you do not have to dig through files.
- Output (per the reel and caption): architecture, class and workflow diagrams; breakdowns of tricky parts; short videos explaining code ideas.
- Built-in chatbot that knows the whole codebase ("what does this function do?").
- Caption claims: handles up to about 1.4 million lines, refreshes when the code changes, open-source repos only for now, free during public preview.
- The caption suggests trying it on a big repo such as TensorFlow.
- Screen shows a "Code Wiki" landing page with a "Find repos" search box and the tagline "Gemini-generated documentation, always up-to-date".

## Details
**Tools & links mentioned**
- Google Code Wiki (link only sent by DM; see below)
- GitHub repositories as input

**How to apply**
1. Open Code Wiki and search for or paste the GitHub repo.
2. Read the generated overview and diagrams first, then use the chat for specific questions.

Note: the caption is partly AI-style marketing copy, and the 1.4 million line figure is the creator's claim, not confirmed here.

## Filled in from research
- The tool lives at **codewiki.google**. For a public GitHub repo you can also use the direct form `codewiki.google/github.com/<owner>/<repo>`. Public repos need no account. Source: [It's FOSS](https://itsfoss.com/news/google-code-wiki/), [Kartaca deep dive](https://kartaca.com/en/stop-documenting-start-understanding-a-deep-dive-into-googles-code-wiki/).
- Reported public preview launch: 13 November (2025). It is Gemini-powered, regenerates the wiki after commits, and has a Gemini chat agent grounded in the wiki. Source: [Geeky Gadgets](https://www.geeky-gadgets.com/google-gemini-code-wiki/), [SmartScope](https://smartscope.blog/en/generative-ai/google-gemini/google-code-wiki-repository-documentation-guide/).
- Private repos: most sources say they need a separate Gemini CLI extension that was still on a waitlist; sources disagree, so check codewiki.google. All sources are secondary blogs, not a Google page.
- Advice from commentary: treat the output as an entry map, not an authoritative design document.

## Review 2026-11-27
- Primary source: Google's own announcement (13 Nov 2025) confirms codewiki.google as a public preview for public repos, with continuously regenerated wikis, architecture, class and sequence diagrams, a Gemini chat agent, and a Gemini CLI extension for private repos behind a waitlist. It does not mention the "short videos" the reel claims, so treat that as unconfirmed. Source: [Google Developers Blog](https://developers.googleblog.com/introducing-code-wiki-accelerating-your-code-understanding/)
