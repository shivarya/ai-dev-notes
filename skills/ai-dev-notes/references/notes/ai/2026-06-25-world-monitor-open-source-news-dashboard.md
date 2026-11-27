---
title: World Monitor, an open-source real-time global news and intelligence dashboard
summary: A repo and website that aggregate news from many sources across topics; you can use the hosted site or clone and extend the code.
tags: [news, dashboard, open-source, osint, github, geopolitics]
source_url: https://www.instagram.com/reel/DaBm_DETqe0/
author: "@techie007.dev"
posted: 2026-06-25
language: hi
use_when: wanting a single place to follow world news instead of social feeds; looking for an open-source dashboard to fork or extend; building a news, finance or geopolitics monitoring tool
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator uses "World Monitor" instead of Twitter for news. It pulls news from about 15 different sources on different topics every day. You can clone the repo and extend it, or just use the website and follow categories over 7 to 14 days. The repo link was in a pinned comment and his Instagram broadcast channel (not available here).

## Key points
- Name: World Monitor.
- Two ways to use it: clone and extend the repository, or use the hosted site.
- Described as bringing news from 15 sources across topics daily (per the translation; on-screen text shows a larger feature set, see below).
- The on-screen README (a GitHub page with about 60k stars, AGPL v3, TypeScript) describes a "real-time global intelligence dashboard: AI-powered news aggregation, geopolitical monitoring, and infrastructure tracking". It lists web variants: main, tech, finance, commodity, happy and energy, plus Windows, macOS and Linux downloads, and shows a world map with layers and live news/webcam panels.

## Details
**Tools & links mentioned**
- World Monitor repository and website (links not in the caption; see research)

**How to apply**
- Open the hosted site for a topic variant and check it regularly, or clone the repo to customise sources.

## Filled in from research
- Official repo: https://github.com/koala73/worldmonitor (AGPL-3.0-only). Many forks and mirrors exist under other accounts; use the official one.
- Run locally (from the README): requires Node.js 24; `git clone https://github.com/koala73/worldmonitor.git`, `cd worldmonitor`, `npm install`, `npm run dev`, then open localhost:3000. Some data sources need credentials listed in `.env.example`. Source: https://github.com/koala73/worldmonitor
- Features per the README: curated feeds with AI-synthesized briefs, 3D globe plus flat map, Country Instability Index for 31 countries, finance radar, optional local AI via Ollama, an MCP server and REST API. Variant sites: worldmonitor.app, tech., finance., commodity., happy. and energy. subdomains.
- A search result mentions a paid "Pro" tier; not verified on the official page. Source: https://www.worldmonitor.app/docs/about
