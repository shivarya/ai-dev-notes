---
name: rust-hot-path-port
description: Speeds up slow Python, Node, Go, PHP, Ruby or Java applications by profiling them with fast-anything, porting only the CPU-hot deterministic functions to Rust with a coding agent, verifying parity against recorded calls, and enabling each port only if benchmarks improve. Use when the user says a script or backend is slow or CPU-bound, asks to "rewrite this in Rust" or wants Rust speed without a full rewrite, wants to find and optimise hot functions, or asks about fast-anything. For reviewing PRs or cleaning up comments, see pr-review-and-comments; for verifying a full legacy migration, see spec-build-review-loop.
---

# Port Only the Hot Code to Rust with fast-anything

Rewriting a whole app for speed takes months. `fast-anything` profiles the running application, finds top-level deterministic functions over plain data (numbers, strings, lists, maps), hands each hot function and up to 500 recorded calls to a coding agent to port into a standalone Rust crate, verifies parity, and enables a port only when benchmarks show it is faster. The outcome is a faster app with every port individually reversible.

## When to use / when not to

**Use when:**
- A script or backend service is CPU-bound and you want a targeted speedup with parity tests.
- You want Rust performance for a few functions without rewriting the app.

**Do not use when:**
- The slow part is I/O, network latency or complex shared objects rather than top-level deterministic functions over plain data (`fast-anything` cannot port those).
- You are migrating a whole legacy codebase (see `spec-build-review-loop` for parity verification of full migrations).

## Steps

Before installing, check the official repo or docs and get the user's OK.

1. **Install and check the toolchain.** Scanning needs only your app's runtime (Python 3.10+, Node 22+/Bun/Deno, Go 1.22+, PHP 8.1+, Ruby 3.3+, Java 22+, etc.); porting needs Rust (`rustup`).
   ```bash
   npm install -g @el4cteo/fast-anything
   # or: cargo install fast-anything

   fast-anything doctor
   ```
   Optional Claude Code integrations:
   ```bash
   # As a Claude Code plugin
   /plugin marketplace add EL4CTEO/fast-anything
   /plugin install fast-anything@fast-anything

   # Or as an MCP server
   claude mcp add fast-anything -- fast-anything mcp
   ```
2. **Scan first** to see candidate functions before any code changes:
   ```bash
   fast-anything scan -- python app.py
   ```
3. **Run the automated port-and-verify loop** (swap in your normal run command):
   ```bash
   fast-anything go --agent claude -- python app.py
   ```
   Or run the stages by hand: `port [id]` -> `verify` (replays up to 500 recorded calls, with every fifth held back from the agent, plus `NaN`, `±Infinity`, `-0.0`, empty, non-ASCII and larger inputs) -> `bench` -> `enable` / `disable` -> `report`.
4. **Roll back if needed.** Ports that fail parity or run slower per call stay disabled automatically; bypass all enabled ports at runtime with:
   ```bash
   FAST_ANYTHING_DISABLE=1 python app.py
   ```

## Options compared

| Approach | What it is for | When to pick it | Official source |
|---|---|---|---|
| `fast-anything` CLI (`go`) | Scripted profile, port, verify, bench | Batch runs and CI-style workflows | [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) |
| `fast-anything` plugin / MCP | Same stages from inside an agent session | Interactive work in Claude Code | [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) |

## Caveats

- As of 2026-12-06, `fast-anything` does not optimise functions in their original language: it ports them to Rust and calls them through FFI/bindings.
- Multi-threaded `100x`+ gains (e.g., 116x on a Python fuzzy dedupe) are best-case CPU workloads; the author's benchmarks on an i5-10500 go down to ~2.7x (C++) and ~3x (Java overall, due to JVM startup).

## Credits

- Targeted Rust porting (`fast-anything`): video by @rahuliyer.ai (https://www.instagram.com/reel/DgbwTrQhjeZ/); primary repo: [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything).
