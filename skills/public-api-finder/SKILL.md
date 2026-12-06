---
name: public-api-finder
description: Finds free public REST APIs (public-apis list), live real-time and streaming data feeds (bytewax awesome-public-real-time-datasets), and sets up Agent-Reach so an agent can search or read Reddit, X/Twitter, YouTube, Bilibili and GitHub without paid platform API keys, with checks for auth, HTTPS, CORS, rate limits and install safety. Use when the user asks "is there a free API for X" (weather, currency, news, crypto, ML, maps), needs WebSocket or event-stream data (earthquakes, finance, cybersecurity, IoT, transit) for a dashboard or pipeline, or says Claude cannot open a Reddit, X or YouTube link. For choosing a whole app stack, see oss-stack-selector.
---

# Public API Finder and Social Web Access

Choose the right open directory or CLI reader for external data—curated free REST APIs (`public-apis/public-apis`), live streaming feeds (`bytewax/awesome-public-real-time-datasets`), or zero-API-fee social and video reading (`Panniantong/Agent-Reach`)—while checking auth, HTTPS, CORS, rate limits, and install safety before depending on any source.

## When to use / when not to

**Use when:**
- Looking for a free public REST API to power a side project, SaaS prototype, dashboard, or automation (e.g., currency exchange, weather, news, dev tools, ML).
- Building a streaming pipeline or live dashboard that needs WebSocket, SSE, or event-stream data (earthquakes, crypto, cybersecurity feeds, transit, IoT).
- An AI agent cannot fetch a Reddit, X/Twitter, YouTube, or Bilibili link directly and needs a local CLI reader without paid API keys.

**Do not use when:**
- Integrating with a commercial service via official authenticated SDKs, OAuth apps, or enterprise API keys.
- Installing general Claude Code workflow plugins (`coding-agent-bootstrap`) or auditing arbitrary community skills (`skill-discovery-vetting`).

## Steps and decision rules

### 1. Pick the right source type

| If you need... | Use | Format |
|---|---|---|
| Request/response JSON endpoints (weather, currency, maps, games) | `public-apis/public-apis` | Curated directory by category |
| Continuous live feeds (WebSockets, event streams, telemetry) | `bytewax/awesome-public-real-time-datasets` | Curated list split into Free and Paid |
| An agent to search or read social posts, threads, or video subtitles | `Panniantong/Agent-Reach` | Local CLI (`agent-reach`) + agent skill |

### 2. Vet a free REST API from `public-apis`

1. Open [public-apis/public-apis](https://github.com/public-apis/public-apis) and jump to the matching category (about 50 categories including Currency Exchange, Weather, Finance, Development, Machine Learning, and Entertainment).
2. Inspect all three compatibility columns in the README table before coding:
   - **Auth**: `No`, `apiKey`, or `OAuth`.
   - **HTTPS**: `Yes` or `No` (avoid plain HTTP for browser or production apps).
   - **CORS**: `Yes`, `No`, or `Unknown` (browser-only frontends fail on `No` without a backend proxy).
3. Send a quick test request before building around the endpoint to confirm it is still live and check rate limits and terms of use:

```bash
curl -i "https://api.example.com/endpoint"
```

### 3. Pick a live stream from `awesome-public-real-time-datasets`

1. Open [bytewax/awesome-public-real-time-datasets](https://github.com/bytewax/awesome-public-real-time-datasets) and check the **Free** categories first (finance/crypto, transportation, information, health, IoT, cybersecurity, development/testing, AI/ML, sports, other) before **Paid** feeds.
2. Known free feeds listed in the repository include:
   - **Information & weather**: Wikimedia EventStreams, USGS earthquake feed, NOAA buoy/weather data, UK flood data, US energy grid data, EPA air quality, OpenWeather (the list describes a limited free tier; check current limits on openweathermap.org), News API, NYT Newswire.
   - **Cybersecurity & IoT**: Certstream, URLhaus, ThingSpeak IoT channels.
3. Confirm the delivery mechanism (WebSocket, HTTP streaming, or polling) and rate limits in each provider's docs before starting a pipeline.

### 4. Set up `Agent-Reach` for social and video reading

Before installing, check the official repo or docs and get the user's OK.

1. Read [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) and its [`docs/install.md`](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md) yourself first. Avoid letting an agent blindly fetch and execute remote install instructions without reviewing the commands first.
2. Install `uv` if missing (see [Astral uv docs](https://docs.astral.sh/uv/)), then install `agent-reach` directly from the GitHub release archive and run setup and diagnostics:

```bash
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
agent-reach setup
agent-reach doctor
```

If `agent-reach` is not found in your shell after installing, run `uv tool update-shell` and open a new terminal.

3. Check available channels and enable optional or experimental ones as needed:

```bash
agent-reach channels
agent-reach add reddit
agent-reach add twitter
```

- **Default channels** (work after `setup`): Web (Jina Reader), YouTube (metadata, subtitles, speech-to-text), GitHub, Bilibili, V2EX.
- **Optional channels**: Reddit, XiaoHongShu, LinkedIn, Xueqiu, Boss Zhipin, Xiaoyuzhou.
- **Experimental channels**: Twitter/X, Facebook, Instagram (anti-scraping measures can break these; they need a login).
- **Logins**: login channels run in Agent-Reach's own background browser, and the first time a site is used it copies that site's login from your Chrome (usually your main account). Tell the agent to switch to a secondary account before using these channels.

4. Search or read URLs from the CLI (`agent-reach <channel> <action> [args]`; output is JSON):

```bash
agent-reach <channel> search "<query>"
agent-reach read "<url>"
agent-reach configure browser-port <port>   # only if port 9222 is taken
```

5. Link the skill into a host agent skills directory if needed via `agent-reach skill link <dir>` (setup keeps one copy at `~/.agents/skills/agent-reach/SKILL.md` and links it into supported agents such as Claude Code).

## Options compared

| Tool / Directory | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| `public-apis/public-apis` | Collective list of free REST APIs across about 50 categories | Building an app or demo needing standard JSON endpoints | [public-apis/public-apis](https://github.com/public-apis/public-apis) |
| `bytewax/awesome-public-real-time-datasets` | Curated directory of real-time and streaming data feeds (CC0-1.0) | Building dashboards, alerts, or stream-processing pipelines | [bytewax/awesome-public-real-time-datasets](https://github.com/bytewax/awesome-public-real-time-datasets) |
| `Panniantong/Agent-Reach` | Local CLI + agent skill for reading social, video and web platforms (MIT) | Agent needs to read Reddit, X, YouTube, or Bilibili without API fees | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) |

## Caveats

- **PyPI typosquat & token warning (as of 2026-12-06)**: per the `Agent-Reach` docs, the PyPI package named `agent-reach` is **not** this project, and the project has no official crypto token. Install only from the GitHub release URL.
- **Unverified security allegations on `Agent-Reach` (as of 2026-12-06)**: commenters on the source reel alleged "suspicious code" and urged scanning before installing; no independent security audit is verified here. Because `Agent-Reach` can reuse local browser sessions for login-gated sites (X, Facebook, Instagram), use a secondary/throwaway account rather than a primary personal account.
- **"Free" directories need per-API checks (as of 2026-12-06)**: `public-apis/public-apis` (~502k stars, MIT as of 2026-11-27) and `bytewax/awesome-public-real-time-datasets` (~3k stars, CC0-1.0 as of 2026-11-27) include APIs that may require free API keys, enforce strict rate limits, or change terms over time.
- **Not published / withheld in source reels**: the `public-apis` reel withheld the repo URL behind a comment trigger (`public-apis/public-apis` was identified by matching categories and description) and also withheld a "100 tip AI tools" list; the `awesome-public-real-time-datasets` reel mentioned a second public-data link that was not published; the `Agent-Reach` reel's creator DM setup guide was not published.

## Credits

- Agent Reach CLI and skill: video by `@itstundeanthony` (https://www.instagram.com/reel/Dd6izTYiln1/); docs: [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach), [`docs/install.md`](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md)
- Real-time public datasets directory: video by `@softwarewithnick` (https://www.instagram.com/reel/DQajjyHDM51/); docs: [bytewax/awesome-public-real-time-datasets](https://github.com/bytewax/awesome-public-real-time-datasets)
- Free public APIs directory: video by `@ninjaaitools` (https://www.instagram.com/reel/DSQQCvPjhli/); docs: [public-apis/public-apis](https://github.com/public-apis/public-apis)
