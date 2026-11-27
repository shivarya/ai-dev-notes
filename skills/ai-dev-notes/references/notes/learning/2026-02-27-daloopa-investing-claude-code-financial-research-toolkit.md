---
title: Daloopa investing starter kit, a financial research toolkit for Claude Code
summary: A GitHub repo (daloopa/investing) that adds slash commands to Claude Code for AI-assisted fundamental equity research: earnings reviews, DCF, comps, tearsheets and more.
tags: [claude-code, finance, equity-research, mcp, daloopa, github, slash-commands]
source_url: https://www.instagram.com/reel/DVP4Zr8EXzI/
author: "@sarang.tech"
posted: 2026-02-27
use_when: doing company or stock fundamental analysis with Claude Code; building a DCF, comps sheet or earnings summary; looking for finance-oriented Claude Code skills or MCP data sources
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator, who says he is not a trader himself, points to a repo he calls the go-to financial analysis toolkit inside Claude Code, enabling AI-powered fundamental research. He asks finance-savvy viewers to judge whether it is any good. The repo path is in the caption: `GitHub.com/daloopa/investing`.

## Key points
- Screen shows the README's command table: `/setup` (interactive wizard), `/earnings` with guidance tracking, `/tearsheet` (one-page company overview), `/industry` (cross-company comparison), `/bull-bear` (scenarios), `/guidance-tracker`, `/inflection`, `/capital-allocation`, `/dcf` (with sensitivity analysis), `/comps`, `/comp-sheet`, plus an "Investment Deliverables" section (.docx, .xlsx, .pdf).
- Example arguments on screen are tickers such as AAPL, MSFT, TSLA, NVDA.
- README text on screen says OAuth prompts a browser login on the first Daloopa tool call, with no API key files needed.
- The creator explicitly asks others for a verdict; he does not vouch for accuracy. Treat generated financial analysis as a starting point, not investment advice.

## Details
**Tools & links mentioned**
- Repo: github.com/daloopa/investing
- Claude Code; Daloopa (financial data provider)

**How to apply**
1. See the research section for the install steps.
2. Run `/setup`, then try a command on a ticker you know to sanity-check the output against filings.

## Filled in from research
Source: [github.com/daloopa/investing](https://github.com/daloopa/investing) (Daloopa Starter Kit for Claude Code, Apache-2.0).
- **What it is:** connects Claude Code to Daloopa's financial data via MCP, aimed at hedge-fund-style fundamental research. Outputs: HTML reports, Word research notes, Excel models, PDF pitch decks.
- **Prerequisites:** Claude Code, a Daloopa account (daloopa.com), Python 3.9+.
- **Install:** clone the repo, `pip3 install -r requirements.txt`, run `claude`, then `/setup`. Two MCP servers (`daloopa`, `daloopa-docs`) are preconfigured in `.mcp.json`; login is OAuth in the browser. The `DALOOPA_API_KEY` is optional for headless use. The repo also says the skills are available as a standalone plugin (daloopa/plugin or the Claude Code marketplace) but gives no exact command.
- **More commands than shown in the reel:** `/earnings-review`, `/earnings-prep`, `/earnings-flash`, `/precedent-transactions`, `/supply-chain`, `/unit-economics`, `/working-capital`, `/research-note`, `/build-model`, `/initiate`, `/update`, `/ib-deck`, `/port-replicate-model`, `/fix-debug-audit`.
- **Optional:** a FRED API key for the risk-free rate in DCF; otherwise it defaults to 4.5%.
- **Caveat:** the data comes from a commercial provider, so a Daloopa account is required; pricing is not stated on the page. Run only after reading the repo and `.mcp.json` yourself.
