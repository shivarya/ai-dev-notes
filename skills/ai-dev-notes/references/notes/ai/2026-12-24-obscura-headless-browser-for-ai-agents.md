---
title: Obscura, a lightweight open-source headless browser for AI agents
summary: Obscura is a free Rust headless browser with a built-in MCP server, so Claude can open, read and click through web pages without running Chrome; it does not replace Chrome for people.
tags: [obscura, headless-browser, browser-automation, mcp, claude-desktop, rust, web-scraping, open-source]
source_url: https://www.instagram.com/reel/DhVbL5gB7e1/
author: "@techwithjulie"
posted: 2026-12-24
use_when: giving an agent a browser for public pages; scraping or comparing many pages; headless Chrome is too slow or heavy
accuracy: verified
reviewed: 2026-12-26
---

## TL;DR
Obscura is a browser with no window, tabs or extensions, built for agents and scraping. It connects to Claude Desktop over MCP. "GitHub just killed Google Chrome" is only a hook: this competes with headless Chrome, not with the browser you use.

## Key points
- Free, open source, written in Rust, around 43,000 GitHub stars.
- In its own tests a simple page loads in 51 ms against about 500 ms for Chrome.
- The creator says it inspired Cloudflare's AI browser.
- Connected to Claude Desktop, it can open sites, read pages, click buttons and compare competitors' prices.

## Details
**Tools & links mentioned:** Obscura (link gated behind a comment; found below).

## Filled in from research
- **Repository:** [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura), Apache 2.0, about 44,800 stars, last push 2026-12-23. It runs JavaScript through V8 and works with Puppeteer and Playwright.
- **Speed:** the 51 ms and ~500 ms figures are in the README. They are the project's own numbers, for a static page.
- **Cloudflare:** confirmed. Its Kitesurf browser began as a port of Obscura to Workers ([Cloudflare blog](https://blog.cloudflare.com/kitesurf/)).
- **Install on Windows:** download `obscura-x86_64-windows.zip` from the [releases page](https://github.com/h4ckf0r0day/obscura/releases), extract it, keep the DLLs beside the executables and add the folder to PATH.
- **Connect to Claude Desktop:**

```json
{
  "mcpServers": {
    "obscura": {
      "command": "obscura",
      "args": ["mcp"]
    }
  }
}
```

- **Limits:** standard builds have no WebGL, and feature support varies by build.
- Note: it also offers a "stealth" anti-detection mode. Sites may forbid scraping, so check their terms.

Related: [Tencent BrowserSkill](2026-09-22-tencent-browserskill-agents-use-your-logged-in-browser.md) is the opposite approach, letting an agent use your own logged-in browser.
