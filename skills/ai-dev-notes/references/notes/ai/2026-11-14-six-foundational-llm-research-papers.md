---
title: Six research papers behind modern LLMs
summary: A reading list of the six papers the creator says every current AI model builds on, from Word2vec (2013) to chain-of-thought prompting, with one line on what each contributed.
tags: [research-papers, llm, transformers, word2vec, gpt, bert, instructgpt, chain-of-thought, reading-list]
source_url: https://www.instagram.com/reel/Dft186bMsHP/
author: "@techie007.dev"
posted: 2026-11-14
language: hi
use_when: wanting to understand how LLMs work; picking AI papers to read; preparing to explain transformers or GPT history
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Many models have shipped since ChatGPT arrived in 2022, but the creator argues their foundation is six research papers worth reading over a weekend. Each one added a specific idea: words as vectors, the Transformer, pre-training, scale, instruction-following through human feedback, and step-by-step reasoning.

## Key points
| # | Paper | Year | Idea it introduced |
|---|---|---|---|
| 1 | Word2vec | 2013 | Words can be represented as numeric vectors, and relationships between words can be expressed with maths on those vectors |
| 2 | Attention Is All You Need (Vaswani et al., Google) | 2017 | The Transformer: reads the whole sentence at once instead of one word at a time (on-screen example: RNN "one word at a time" vs Transformer "all at once") |
| 3 | GPT-1 and BERT | not specified | Pre-training on large amounts of text lets a model learn grammar and facts by itself |
| 4 | GPT-3 | not specified | Roughly 10x more compute and data, and the model starts to pick up reasoning and facts on its own |
| 5 | InstructGPT | not specified | Models were still bad at following instructions despite all that data; training responses with human feedback fixed this |
| 6 | Chain of thought | not specified | Letting the model's response work like step-by-step thinking enables complex reasoning and maths |

## Details
**How to apply**
- Read in this order; each paper answers a limitation left by the one before it.
- The creator counts GPT-1 and BERT together as the third entry, so it is seven papers in practice.

Note: the reel is in Hindi; this note is based on a machine translation plus the on-screen slides. Paper titles as commonly known (my addition, not from the reel): "Efficient Estimation of Word Representations in Vector Space" (Word2vec), "Improving Language Understanding by Generative Pre-Training" (GPT-1), "BERT: Pre-training of Deep Bidirectional Transformers", "Language Models are Few-Shot Learners" (GPT-3), "Training language models to follow instructions with human feedback" (InstructGPT), "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models".
