---
title: Kronos, an open foundation model for candlestick (K-line) forecasting
summary: A reel promotes Kronos, a free open-source model trained on candlestick data from 45-plus exchanges, and says you can run it from Claude Code to get stock breakdowns with price targets; the creator's skill and guide are DM-only.
tags: [kronos, stocks, forecasting, time-series, github, claude-code, finance]
source_url: https://www.instagram.com/reel/DY6Rlhmt66h/
author: "@cooper.simson"
posted: 2026-05-29
use_when: experimenting with financial time-series or candlestick forecasting models; looking for open models on Hugging Face for market data; evaluating hype claims about AI stock prediction
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The reel says a developer "cloned" Wall Street style AI price prediction and gave it away: Kronos, trained on over 12 billion candlesticks from over 45 exchanges. Install the repo, open Claude Code, give it a ticker, and after a few minutes you get a breakdown with a price target and technical analysis. The reel itself says it is not financial advice, and the hedge-fund framing is hype.

## Key points
- Name: Kronos. Claimed training data: over 12 billion candlesticks, 45-plus exchanges; claimed to beat other stock-prediction models (the caption says by 93%).
- Claimed workflow: install the GitHub repo, open Claude Code, enter a ticker, wait a few minutes.
- Claimed output: full breakdown, price target recommendation, technical analysis, how news might move the price, and reading of company filings and quarterly earnings.
- The on-screen GitHub profile is shiyu-coder (ShiYu), showing Kronos with about 27.2k stars.
- A commenter doubts it beats billionaires' systems.

## Details
**Tools & links mentioned**
- Kronos: https://github.com/shiyu-coder/Kronos
- Claude Code

**How to apply**
Use the model for experiments with price series; do not treat it as a trading signal. The news and filings analysis described in the reel is not something the model itself does, per the research below.

## Filled in from research
From the [Kronos README](https://github.com/shiyu-coder/Kronos) (fetched):
- Kronos is a family of decoder-only foundation models pretrained on K-line (candlestick) sequences. A tokenizer turns OHLCV data into discrete tokens and an autoregressive Transformer predicts them. Training data: candlesticks from over 45 global exchanges.
- Models: Kronos-mini (4.1M parameters, context 2048), Kronos-small (24.7M), Kronos-base (102.3M), all open; Kronos-large (499.2M) is not open-source. Weights are on Hugging Face, e.g. `NeoQuasar/Kronos-small` with `NeoQuasar/Kronos-Tokenizer-base`.
- Use: Python 3.10+, `pip install -r requirements.txt`, build a `KronosPredictor`, call `predict` with a DataFrame of open/high/low/close (volume and amount optional) plus timestamps; `predict_batch` for several series. A Qlib finetuning example on A-share data is included, described by the authors as a demonstration, not a production trading system. Licence MIT.
- Important difference from the reel: Kronos forecasts price series from candlesticks. The "news impact", "filings" and "price target report" come from the creator's own Claude Code skill wrapped around it, which I could not find (DM-only), not from the repo itself. The 93% and 12 billion figures were not verified here.
