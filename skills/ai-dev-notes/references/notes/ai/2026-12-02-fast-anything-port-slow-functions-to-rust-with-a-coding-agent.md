---
title: fast-anything - profile an app and have Claude Code or Codex port only the slow functions to Rust
summary: An open-source tool that finds the few hot functions in a Python, Node, PHP, Go, Ruby or other app, has a coding agent rewrite just those in Rust, replays real recorded calls to prove identical output, and switches each port in reversibly.
tags: [performance, profiling, rust, claude-code, codex, python, typescript, php, open-source, optimisation]
source_url: https://www.instagram.com/reel/DgbwTrQhjeZ/
author: "@rahuliyer.ai"
posted: 2026-12-02
use_when: a script or backend is CPU-slow and you are tempted to rewrite it; profiling a Python, Node or PHP app; looking for a concrete performance task to give Claude Code
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
"Hidden GitHub Gems Part 26": a free, open-source tool that scans an app, finds the functions that make it slow, has Claude Code or Codex rewrite only those, and tests that the new code gives the same results. The reel quotes the developer's benchmarks (Python 4.91 s to 42 ms, PHP 55x, TypeScript 20x) and 12 supported languages. The name was gated behind "comment FAST"; it is **fast-anything** (shown on screen).

## Key points
- Scans the whole application and picks out the specific slow functions.
- Uses Claude Code or Codex to rewrite only those functions.
- Tests that the rewritten code produces the same results.
- Developer's benchmarks: a Python app from 4.91 s to 42 ms; PHP 55x faster; TypeScript 20x faster.
- 12 languages, free and open source; "over 3,000 stars" at the time of the reel.

## Details
**Tools & links**
- [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything), README headline "Don't rewrite it in Rust. Rewrite the 5% that's slow."

## Filled in from research
From the repo README (read 6 Dec 2026; about 6.7k stars, MIT/Apache-2.0):
- **What it really does:** the agent ports the hot functions **to Rust**, then calls them from the original app; it does not optimise the code in its own language.
- **Supported:**
  - Python 3.10+ (PyO3)
  - JS/TS on Node 22+, Bun or Deno
  - Ruby 3.3+, Java 22+, Kotlin/JVM, Go 1.22+
  - PHP 8.1+ (FFI), C/C++, C#/.NET 8+, R 4.0+, PowerShell 7+ and 5.1
  - Only top-level, deterministic functions taking plain data (numbers, strings, lists, maps) can be ported.
- **Install:** `npm i -g @el4cteo/fast-anything` (or `cargo install fast-anything`). Scanning needs only your app's runtime; porting needs Rust (rustup). `fast-anything doctor` checks both.
- **Run:** `fast-anything go --agent claude -- python app.py` (swap in your normal run command). Subcommands include `scan`, `port`, `verify`, `enable`/`disable`, `bench` and `report`.
- **Agents:** Claude Code plugin (`/plugin marketplace add EL4CTEO/fast-anything`, then `/plugin install fast-anything@fast-anything`), Codex plugin, an MCP server (`claude mcp add fast-anything -- fast-anything mcp`), or any command that reads a prompt on stdin.
- **Safety checks:**
  - Each port is replayed against up to 500 recorded real calls plus edge cases (NaN, infinity, -0.0, empty, non-ASCII), with every fifth call held back from the agent.
  - Nothing is enabled until all cases match, and a port that is slower stays off.
  - `FAST_ANYTHING_DISABLE=1` runs the original code.
- **Benchmarks** (author's own, fuzzy-dedupe tasks on an i5-10500):
  - Python 4.91 s → 42 ms (116x)
  - PHP 55x, Go 21x, TypeScript 20x, Ruby 14x
  - Java only 3x overall because of JVM startup
  - The ports are multithreaded, so whole-app gains depend on core count. The "100 times faster" in the reel is the best case, not typical.

## Review 2026-12-06
- The agent does not optimise functions in their own language: it ports the hot functions to Rust and the app calls the Rust version. Source: [fast-anything README](https://github.com/EL4CTEO/fast-anything).
- "100 times faster" is the best case (Python fuzzy dedupe, 116x); other languages in the author's table range from 2.7x (C++) to 55x (PHP). Stars were about 6.7k on 6 Dec 2026, not 3,000. Same source.
