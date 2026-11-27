---
title: IBM STAIR: retrieval by table of contents instead of chunks and embeddings
summary: IBM's STAIR paper fine-tunes a model to read a document's table of contents and point at the answering section, skipping chunking, embeddings and vector databases, at the cost of needing a clean table of contents.
tags: [rag, retrieval, ibm, stair, table-of-contents, hallucination, research]
source_url: https://www.instagram.com/reel/DdbbzP3xuer/
author: "@parthknowsai"
posted: 2026-09-18
use_when: building RAG over long structured documents (manuals, textbooks, policies); chunking is giving poor answers; evaluating alternatives to vector databases
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
Traditional RAG chunks, embeds and similarity-searches, which loses document structure on long documents. STAIR (from IBM) gives a fine-tuned model the whole table of contents and has it output the deepest matching section (a "leaf node"), whose text then becomes the context for the answer. The creator says it reaches higher retrieval accuracy but only works for documents with a clean table of contents.

## Key points
- Classic RAG: chunk -> embed -> vector database -> similarity search -> top chunks to the LLM. Arbitrary chunk boundaries lose structure and contribute to hallucinations.
- STAIR: no chunking, embeddings or vector database. The model sees the full table of contents and is fine-tuned to point at the leaf section answering the query (example: "required steps to report a data breach" -> "section 6.3 Data breach reporting").
- Reported result: tested on 18 textbooks across 6 domains; retrieval quality 82.6% vs 76.9% for the closest baseline, DSI.
- Limitation (acknowledged by authors): needs a clean table of contents. Future goals: generate artificial tables of contents and scale to enterprise-sized document sets.
- The "almost eliminates hallucinations" line is the creator's framing.

## Details
**Tools & links mentioned**
- STAIR (IBM), DSI baseline.

**How to apply**
- Consider it for well-structured long documents; for messy or unstructured sources, standard RAG still applies.

## Filled in from research
- Paper: "STAIR (STructure Aware Information Retriever): A novel dataset and LLM based retriever for document structure augmentation" (IBM; arXiv ID given as 2609.03874). Search summaries say it reports Recall@1 of 82.6% on its SearchTome benchmark (18 books, 6 domains) vs DSI 76.9%, BM25 59.5%, DPR 68.7%, and under 0.05% hallucination; code on GitHub and the dataset on Hugging Face. Sources: https://arxiv.org/pdf/2609.03874 , https://huggingface.co/papers/2609.03874 , https://alphasignal.ai/news/stair-beats-every-rag-baseline-by-reading-documents-like-a-table-of-contents
- Caveat: these are the authors' own numbers on their own benchmark; I did not read the full paper. A similar non-IBM idea is PageIndex.

## Review 2026-11-27
- The arXiv abstract confirms the title and the numbers (Recall@1 82.6% on SearchTome, 18 books in 6 domains; DSI 76.9%, BM25 59.5%, DPR 68.7%; under 0.05% hallucination). v1 is dated 3 Sep 2026, revised 13 Oct 2026. The arXiv page links **no** code or dataset, so the "code on GitHub, dataset on Hugging Face" claim from search summaries is unconfirmed. You would also have to fine-tune your own retriever. Source: [arXiv 2609.03874](https://arxiv.org/abs/2609.03874)
