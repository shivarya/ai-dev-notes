---
title: Why coding agents like Claude Code dropped RAG for agentic search (glob, grep, read)
summary: A walk-through of why a vector index fails for code (stale index, split functions, similarity instead of exact references, security review) and why grep-read-follow loops won, plus the new costs - context bloat handled by subagents, more tokens, slower first answers.
tags: [rag, agentic-search, claude-code, retrieval, embeddings, subagents, context, explainer]
source_url: https://www.instagram.com/reel/DgiDCLOhXUa/
author: "@corespear"
posted: 2026-12-04
use_when: deciding whether to build RAG or a vector index for a codebase or coding assistant; explaining how Claude Code finds code; designing retrieval for an internal agent
accuracy: verified
reviewed: 2026-12-06
---

## TL;DR
The reel builds a coding agent step by step. Each fix for code retrieval creates a new problem, until vector RAG is thrown out for three tools: glob, grep and read. That beats RAG for code because there is no index to go stale. The price is context bloat, which subagents solve, plus more tokens and a slower first answer.

## Key points
1. **No retrieval:** the model answers confidently with a file that does not exist.
2. **Add RAG** (chunk the repo, embed it, store it in a local vector DB). Then:
   - **Stale index:** you renamed `refreshToken` to `rotateSession` an hour ago, and it still retrieves the old function.
   - **Re-indexing on every save** burns CPU, and the chunker splits functions in half, so retrieval returns half a function and none of its callers.
   - **Wrong kind of match:** you asked for an exact symbol, but embeddings return code that *feels* related, not code that is actually referenced.
   - **Security:** embedding means sending code somewhere, so the pipeline needs a security review.
3. **Agentic search:** delete it all and give the model glob, grep and read. It greps, reads the file, follows the import, and greps again. Nothing goes stale. The reel says Anthropic found this beat RAG by a wide margin, which surprised them.
4. **New problem, context bloat:** after ten searches the window fills with irrelevant matches. Fix: subagents explore in fresh contexts and return short summaries.
5. **New problem, speed of action:** the agent fixes things fast, including a stale config in production. Fix: permission prompts so edits wait for approval.
6. **Final tally:** more tokens per task and a slower first answer, but every answer comes from the code as it is right now.

## Details
- For documents (PDFs, policies, wikis) rather than code, RAG still has a place; see the RAG notes in the [learning AI and RAG hub](../../hubs/learning-ai-and-rag.md).

## Filled in from research
- Boris Cherny (Claude Code's creator) wrote on X on 1 Feb 2026 that early versions of Claude Code used "RAG + a local vector db", but the team "found pretty quickly that agentic search generally works better", citing security, privacy, freshness and reliability. He had described the switch earlier on the Latent Space podcast (May 2025). The exact words "by a lot" were not found. Source: [summary with quote](https://smartscope.blog/en/ai-development/practices/rag-debate-agentic-search-code-exploration/).
- Counterpoint: talks at AI Engineer Europe 2026 pushed back. One argued Cherny's account is historical and does not prove semantic retrieval is useless for every coding agent. A benchmark of semantic code retrieval with Claude found it made context discovery more selective, with recall depending on the task. Sources: [RAG is dead, right?](https://ai.engineer/talks/UM6sFg_jdlE-rag-is-dead-right-kuba-rogut), [Benchmarking semantic code retrieval on Claude](https://ai.engineer/talks/zKk7sDMGDEQ-benchmarking-semantic-code-retrieval-on-claude).
