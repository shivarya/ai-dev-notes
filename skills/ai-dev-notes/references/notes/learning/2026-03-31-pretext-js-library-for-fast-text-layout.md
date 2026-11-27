---
title: Pretext, a JavaScript library for fast magazine-style text layout
summary: Pretext measures and lays out multiline text with canvas maths instead of asking the browser, so text can flow around images, into columns and into shapes at 120 fps.
tags: [javascript, typescript, text-layout, web-performance, github, pretext]
source_url: https://www.instagram.com/reel/DWjhZLnAWce/
author: "@thevarunmayya"
posted: 2026-03-31
use_when: building a web page with editorial text layout (text wrapping around images, columns, shapes); virtualised lists that need text heights without DOM measuring; canvas or SVG text rendering
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator presents "pretext" as a tiny library that solves a long-standing web problem: laying out text like a magazine (text around images, columns, arbitrary shapes) at 120 frames per second. Instead of asking the browser where text goes, it does the measuring up front with canvas and caches it, so later layout is instant.

## Key points
- Normal flow: a page asks the browser for text positions; the browser recalculates every element, which is slow and can freeze the screen in some layouts.
- Pretext skips the browser query. It measures once using canvas, caches the numbers, then each layout decision is just arithmetic.
- Enables text flowing around images, wrapping into columns and fitting into shapes.
- The creator says the repo had about 25,000 GitHub stars and people were building experimental sites with it.
- His claim that this was "impossible for 30 years" and "might change how websites are designed forever" is promotional; treat it as hype, though the technique itself is real (see below).

## Details
**Tools & links mentioned**
- Pretext (library name only in the reel; no URL given)

**How to apply**
- See the researched section for install and API.

## Filled in from research
The reel gives no link. The repository is by chenglou:
- **Repo:** [github.com/chenglou/pretext](https://github.com/chenglou/pretext). Described as fast, accurate text measurement and layout for DOM, Canvas and SVG, pure JavaScript/TypeScript.
- **Install:** `npm install @chenglou/pretext`
- **Basic use:** call `prepare(text, font)` once to segment and measure, then `layout(prepared, width, lineHeight)` returns `{ height, lineCount }`. On resize only `layout()` needs rerunning. Lower-level APIs exist for getting the actual lines and for varying widths per line (the part needed for wrapping around images or shapes).
- **How it works:** avoids DOM reads such as `getBoundingClientRect` and `offsetHeight` that trigger reflow; uses the browser font engine as the reference for measuring.
- **Demos:** live at chenglou.me/pretext and somnai-dreams.github.io/pretext-demos; locally via `bun install` then `bun start`, open http://localhost:3000/demos.
- Licence was not visible on the fetched page; check the repo's LICENSE file before using in a product.

## Review 2026-11-27
- Licence: MIT (the repo's LICENSE file). The repo now has about 51k stars and is actively maintained. On Windows the demos start with `bun run start:windows`. Source: [github.com/chenglou/pretext](https://github.com/chenglou/pretext)
