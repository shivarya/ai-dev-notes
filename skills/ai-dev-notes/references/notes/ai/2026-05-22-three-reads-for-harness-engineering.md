---
title: Three things to read to get good at harness engineering
summary: Two Anthropic engineering articles (long-running agent harnesses, context engineering) plus a research paper on agent memory degrading over repeated passes; links are only on the creator's broadcast channel, so they were found by search.
tags: [harness-engineering, agents, context-engineering, anthropic, memory, reading-list]
source_url: https://www.instagram.com/reel/DYqFMT5zJrb/
author: "@techie007.dev"
posted: 2026-05-22
language: hi
use_when: building long-running coding agents; designing agent memory; improving a Claude Code or agent setup; learning context engineering
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
A weekend reading list for harness engineering: how Anthropic designed harnesses for long-running agents, a paper showing agent memory can hurt performance by around the eighth or ninth pass, and Anthropic's context-engineering article. Spoken in Hindi and English; the frames are only the creator talking.

## Key points
1. **Anthropic article on harnesses for long-running agents:** why ordinary agents write about 200 lines of code fine but forget what they were doing by around 2000 lines.
2. **Research paper on memory:** adding memory to an agent starts to hurt performance by about the 8th or 9th pass; covers how and why.
3. **Anthropic article on context engineering for AI agents.**
- Links are shared on the creator's Instagram broadcast channel.

## Details
**Tools & links mentioned:** see below.

## Filled in from research
- [Effective harnesses for long-running agents](https://anthropic.com/engineering/effective-harnesses-for-long-running-agents), Anthropic Engineering (late Nov 2025, per secondary sources): agents across many sessions start each one without memory, so the harness uses incremental commits and a progress file and avoids one-shot over-ambition.
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), Anthropic Engineering, 29 Sep 2025: choosing what the model sees at each step; clear system prompts, efficient tools, just-in-time retrieval, compaction, structured note-taking and sub-agents.
- Likely paper (a guess, not confirmed): [How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior](https://arxiv.org/pdf/2505.16067). It finds that adding memories indiscriminately lets agents copy bad past behaviour and degrade, while selective addition improves long-term performance.
