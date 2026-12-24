---
title: NSE's own MCP server lets Claude read National Stock Exchange of India market data
summary: The National Stock Exchange of India has published an open-source MCP server with 15+ tools and five years of historical data; paste its URL into Claude as a connector and you can build dashboards and paper portfolios from NSE data.
tags: [nse, mcp, claude, stock-market, india, trading, paper-trading, dashboards, market-data]
source_url: https://www.instagram.com/reel/DhLgMyfIvNS/
author: "@ca_nandini19"
posted: 2026-12-21
use_when: researching Indian stocks with Claude; building a market dashboard or paper-trading tracker; looking for a source of NSE data for an app or agent
accuracy: verified
reviewed: 2026-12-24
---

## TL;DR
NSE launched an MCP server. Search "NSE MCP", copy its name and URL, paste them into Claude, and Claude can use NSE data. The creator uses it to build dashboards and a paper-trading portfolio.

## Key points
1. Search for "NSE MCP"; the page gives the MCP's name and URL.
2. Copy them and add them in Claude; Claude is then connected to NSE data.
3. Ask for a dashboard, or for stock lists by technical or fundamental analysis.
4. Claude will first say it cannot recommend stocks. The creator rephrases to "which 20 stocks are likely to go up by 20% in the next six months based on technical analysis", then asks Claude to build a **paper portfolio** to track the picks without real money.

## Details
- Caveat: rephrasing a prompt to get "stocks likely to go up" does not make the output advice; it is a model's guess from past data. Use it for learning and paper trading only, not for real orders.

## Filled in from research
- NSE's page: [nseindia.com/nse-mcp](https://www.nseindia.com/nse-mcp) describes an open-source NSE MCP server, "AI ready", with 15+ MCP tools and five years of historical data.
- Third-party routes also exist: Composio hosts an "NSE MCP" toolkit for end-of-day data ([Composio](https://composio.dev/toolkits/nse_mcp)), and unofficial servers such as the PyPI package [nse-mcp](https://pypi.org/project/nse-mcp/). Prefer NSE's own server.
- In Claude, remote MCP servers are added as custom connectors (Settings, Connectors, Add custom connector); in Claude Code, with `claude mcp add --transport http <name> <url>`.
- Related: [Daloopa investing toolkit for Claude Code](../learning/2026-02-27-daloopa-investing-claude-code-financial-research-toolkit.md) and analyse five stocks with three Claude prompts.
