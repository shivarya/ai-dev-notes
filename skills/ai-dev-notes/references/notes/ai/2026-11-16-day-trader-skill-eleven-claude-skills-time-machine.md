---
title: Day Trader skill, 11 open-source Claude skills for day trading with a Time Machine that replays a trade 10,000 times
summary: An MIT-licensed set of 11 Claude skills scans charts, tracks news, times entries and exits, sizes risk and, before any trade, replays the rest of the session 10,000 times from the stock's own bars; paper trading is the default and no order goes out without your yes.
tags: [claude-skills, claude-code, trading, day-trading, backtesting, monte-carlo, paper-trading, alpaca, us-stocks]
source_url: https://www.instagram.com/reel/DfD8HJAB3Po/
author: "@shashwat___agarwal"
posted: 2026-11-16
language: hi
use_when: exploring AI-assisted trading research or backtesting; wanting an example of a multi-skill Claude plugin with approval gates; checking the odds of a trading rule before using it
accuracy: verified
reviewed: 2026-12-24
---

## TL;DR
"Day Trader skill" (Trader Skill v2) packages 11 Claude skills, each with one job. The standout is the Time Machine, which simulates a trade's outcomes before you risk money. The creator's own example came out close to a coin flip, which is the point of checking first. Setup is pasting the GitHub link into Claude and asking it to install.

## Key points
- Free, MIT licensed, no API key.
- Skills named in the caption: **Chart Scanner** (scans thousands of charts for setups), **News Monitor** (breaking news on your watchlist), **Entry Timer** (watches a setup bar by bar), **Exit Planner** (stop and target before entry), **Budget and Risk** (sizes each trade to your max loss and blocks anything over your limits).
- **Time Machine:** replays the rest of the session 10,000 times from the stock's own recent bars, re-runs the same rule on past sessions and gives "the honest odds". In the repo's TSLA example the verdict was close to a coin flip.
- Nothing places an order without your yes; paper trading is the default.
- The caption ends: educational only, not investment advice, the creator is not SEBI-registered, and most day traders lose money.

## Details
- Caveat: a replay of past bars is not a forecast. The comments say it plainly: the market moves forward, and simulated odds are not trading evidence.

## Filled in from research
- Repo: [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill), MIT, about 13k stars (last push 2026-10-20). Install as a Claude Code plugin:
  ```text
  /plugin marketplace add Jakeschincariol/day-trader-skill
  /plugin install day-trader-skill@day-trader-skill
  ```
  The tools are plain Python 3.8+ with nothing to pip install.
- Skill commands include `/trader-timemachine` ("10,000 simulated sessions plus every past time the setup fired") and `/trader-broker` (sends approved orders, paper by default, through Alpaca's MCP server and Claude's own Allow/Deny prompt).
- **US stocks only.** Data comes from free, unofficial public sources: Yahoo Finance charts, Nasdaq Trader symbol lists (about 5,900 US stocks) and SEC EDGAR; the broker is Alpaca. It does not cover NSE or BSE without a rewrite, which a commenter also points out. The README warns that Yahoo's chart endpoint is not an official API.
- An independent review labels it "use with caution": useful for research and disciplined practice, not proof that a strategy works. [Orca Router review](https://www.orcarouter.ai/blog/claude-day-trader-skill-what-it-actually-does)
- Related: [NSE MCP for Indian market data](../tips/2026-12-21-nse-mcp-connect-claude-to-nse-market-data.md).
