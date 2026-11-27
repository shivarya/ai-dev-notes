---
title: Three levels of AI automation, from Make/Zapier to n8n to Python
summary: A learning path for building automations: no-code (Make, Zapier), low-code (n8n, Pipedream), then full Python, starting with one small task.
tags: [automation, n8n, make, zapier, pipedream, python, agentic-ai, learning-path]
source_url: https://www.instagram.com/reel/DSIG3f2icQy/
author: "@nijatchats"
posted: 2025-12-11
use_when: starting to automate a repetitive task; choosing between Zapier, Make, n8n or code; looking for ready-made n8n workflows
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Learn automation in three steps and start at the easiest. Automate one boring task, get comfortable with one tool, then move up when you want more control (custom code, schedules, triggers).

## Key points
- **Level 1, beginner, no-code:** Make.com or Zapier. Drag and drop; connect apps (e.g. Gmail to Notion, Slack to Google Sheets). Both have free tiers that can run daily automations; pay if you like it.
- **Level 2, intermediate, low-code:** n8n or Pipedream. Combine APIs, small code snippets and AI logic. n8n is called the market leader, open source and loved by the AI community; he mentions a GitHub repo of n8n automations you can copy and paste.
- **Level 3, advanced, pure code:** Python. His example: as a product manager he wrote a script that pulls stories from Jira and uses OpenAI to write sprint release notes. The caption claims it used to take an hour and now takes 30 seconds.
- He says he could have used n8n or Make but chose code as a challenge.
- Advice: master one tool before moving up.

## Details
**Tools & links mentioned**
- Make.com, Zapier, n8n, Pipedream, Python, Jira, OpenAI.
- The "full guide" document is only sent by DM.

**How to apply**
1. Pick one repetitive task.
2. Build it in Make or Zapier first.
3. Move to n8n or Python when you hit limits.

## Filled in from research
The guide itself is not public and no commenter posted it. The n8n repo is not named; likely candidates from search (not confirmed to be his):
- [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates): 280+ free templates as importable .json files (download, then import into n8n).
- [wassupjay/n8n-free-templates](https://github.com/wassupjay/n8n-free-templates): about 200 workflows focused on AI and vector databases.
- Zie619/n8n-workflows: reported to hold 2,000+ workflows (unverified).

Note: n8n templates are imported as JSON rather than pasted, and counts in blog sources disagree. Check each repo's licence before commercial use.

## Review 2026-11-27
- Pipedream was acquired by Workday (agreement announced 19 Nov 2025). Its pricing page now centres on Pipedream Connect: the free plan is for development only, and production use starts at the Startup plan (USD 99 a month billed annually). Check this before picking it as the low-code step. Sources: [Workday press release](https://investor.workday.com/news-and-events/press-releases/news-details/2025/Workday-Signs-Definitive-Agreement-to-Acquire-Pipedream-11-19-2025/default.aspx), [Pipedream pricing](https://pipedream.com/pricing)
- Repo counts checked: [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows) holds 4,343 workflow JSON files (about 57k stars), not "2,000+"; [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) confirms 280+ templates.
