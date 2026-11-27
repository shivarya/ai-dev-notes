---
title: Building a daily AI-news agent in Make.com with RSS and an LLM
summary: A five-step Make.com automation that reads RSS feeds from AI news sources, loops over the articles, summarises them with an LLM and sends the digest to WhatsApp, Slack or email every day at 10 AM.
tags: [make-com, automation, ai-agent, rss, no-code, llm]
source_url: https://www.instagram.com/reel/DMnLySQxTDP/
author: "@parasmadan.in"
posted: 2025-07-27
use_when: wanting a daily news or content digest; building a no-code automation or simple AI agent; keeping up with AI news
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Day 2 of a 7-day series on building useful AI agents. Using Make.com, you pull RSS feeds from a few AI news sites, summarise the articles with an LLM and push the summary to your messaging app on a schedule.

## Key points
- First choose a few top-level sources. The creator reads MIT Technology Review, some subreddits and a site the transcript renders as "verse.com" (unclear; possibly a different name).
- Convert each source to an RSS feed (he says to read up on RSS if you do not know it, calling it a game changer).
- Scenario steps in Make.com:
  1. RSS node: add the feed URLs.
  2. Iterator: loop over the many articles the feeds return.
  3. LLM node: any model (GPT, Gemini and so on) to summarise the news.
  4. Delivery node: send to WhatsApp, Slack or email.
  5. Schedule the scenario to run every day at 10 AM.

## Details
**Tools & links mentioned**
- Make.com
- An LLM of your choice (GPT, Gemini)
- RSS feeds; WhatsApp, Slack or email for delivery

**How to apply**
Build the scenario in the order above. Note: with many articles per feed, limit how many items the iterator passes on, so the LLM step does not run over a large number of items; the reel does not discuss limits or cost.
