---
title: Recursive Language Models (RLM), the MIT paper on long-context decay
summary: A Hindi explainer of the MIT paper that proposes keeping the long prompt as a variable and recursively searching it, instead of stuffing it all into the model's context, to avoid accuracy loss on long inputs.
tags: [llm, research-paper, long-context, rlm, context-rot, mit]
source_url: https://www.instagram.com/reel/DUjV0J8k9S-/
author: "@techie007.dev"
posted: 2026-02-09
language: hi
use_when: dealing with very long documents or codebases in an LLM; designing agents that need big context; hitting accuracy drop with long prompts; reading about context rot or inference-time scaling
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The creator says an MIT paper from December 2025 tackles what he calls the biggest LLM problem: the longer the context, the worse the accuracy. The fix, Recursive Language Models, keeps the text outside the model as a variable and searches it recursively, which he likens to binary search.

## Key points
- **Problem:** as the context grows, accuracy drops and the model gets worse at dropping what is irrelevant. He calls this "LLM poisoning" (the more common term in the literature is "context rot").
- **Idea:** do not keep the text in the prompt; keep a variable, and look for data inside the context recursively.
- **Analogy on screen:** a normal LLM reads a 300-page book linearly (O(N)); an RLM searches it like a binary search (shown as O(log N)).
- The paper link was promised on his broadcast channel, not in the reel.
- Caveat: the "binary search / O(log N)" framing is the creator's simplification; the paper describes the model writing code to inspect and split the prompt and calling itself on pieces.

## Details
**Tools & links mentioned**
- Paper: "Recursive Language Models" (MIT, December 2025)

## Filled in from research
- **Paper:** arXiv 2512.24601, "Recursive Language Models" by Alex L. Zhang, Tim Kraska and Omar Khattab (MIT CSAIL), first version dated 31 Dec 2025. [arxiv.org/html/2512.24601v1](https://arxiv.org/html/2512.24601v1)
- **Mechanism (per the abstract and summaries):** the long prompt is stored as a variable in a Python REPL; the model examines, decomposes and recursively calls itself over snippets. The authors report it handles inputs up to roughly two orders of magnitude beyond the context window at comparable or lower cost per query. I did not verify these figures against the paper itself. Summary: [The Neuron explainer](https://www.theneuron.ai/explainer-articles/recursive-language-models-rlms-the-clever-hack-that-gives-ai-infinite-memory/)
- **Code:** reference implementation reported at github.com/alexzhang13/rlm (from a search result, not opened).
