---
title: A shared cloud file system so people and AI agents work on the same live files (Compound's design on Cloudflare)
summary: Explains why Git clones leave agents unable to see each other's work, and how one startup mounts a single cloud folder on every laptop and sandbox, built on a Cloudflare Durable Object plus R2.
tags: [agents, file-system, cloudflare, durable-objects, r2, sandboxes, collaboration, infrastructure]
source_url: https://www.instagram.com/reel/DeOcMJfmRfd/
author: "@isaacdyor"
posted: 2026-10-08
use_when: designing infrastructure for cloud coding agents or sandboxes; several agents or teammates need to see the same files live; working with large media files that do not fit in Git; deciding whether sandboxes need to be persistent
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
Isaac Dyor argues that each AI agent works on its own copy of the files (your laptop, a teammate's laptop, a cloud sandbox), so agents cannot see each other's work. Git is the usual fix, but nothing is live until someone pushes and someone else pulls, and Git struggles with large files like video. His company, Compound, built a cloud file system that every machine mounts as a local folder.

## Key points
- **The problem:** every agent has its own file system, so work is invisible to the others until it goes through a pull request.
- **Why Git is not enough:** changes are only seen after push and pull, and large files (video) break it.
- **The design:** one folder lives in the cloud and is mounted on each machine as if it were local. The bytes do not live on any of the machines.
  - Opening a file streams only the parts you need, so you can work on hundreds of gigabytes of video without filling the disk.
  - Any change goes straight back to the cloud and every other machine sees it at once.
- **How they built it (on Cloudflare):** one Durable Object per workspace (shown on screen as "tiny server + SQLite") tracks every file and change; R2 stores the file contents.
- **What it unlocks:** with all state in the shared file system, sandboxes can be throwaway workers instead of persistent machines.

## Details
**How to apply**
- When designing an agent setup, keep state outside the sandbox (a shared store) so sandboxes can be killed and recreated freely.
- For code, Git worktrees still work for local parallel agents; this design targets teams, cloud sandboxes and large binary files.

## Filled in from research
- No public page for Compound or its file system was found, so this note records the design only.
- Cloudflare publishes building blocks for the same idea: **Artifacts**, Git-compatible versioned storage for agents built on Durable Objects with snapshots in R2 ([Cloudflare blog](https://blog.cloudflare.com/artifacts-git-for-agents-beta/)), and **@cloudflare/computer**, a workspace file system backed by SQLite in a Durable Object with large files in R2 ([Cloudflare blog](https://blog.cloudflare.com/cloudflare-computer/)).
- Related: [The lead-agent harness pattern - one lead, helpers in git worktrees, one shared task file](2026-11-19-lead-agent-and-helpers-in-worktrees-harness-pattern.md) covers the local, Git-based way to run parallel agents.

## Review 2026-12-06
- Creator confirmed as a Compound co-founder. Public building blocks for the same idea: Cloudflare's `@cloudflare/computer` and Artifacts (git for agents, beta). Compound's own file system has no public repo or product page. Sources: https://blog.cloudflare.com/cloudflare-computer/, https://blog.cloudflare.com/artifacts-git-for-agents-beta/
