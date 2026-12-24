---
title: Hub - learning AI (courses, lectures, papers) and RAG
summary: One place for the saved AI learning material (free courses, Maven lectures, reading lists, papers) and the RAG-specific notes, with a suggested order.
tags: [hub, learning, courses, research-papers, rag, maven, machine-learning]
use_when: planning what AI or ML material to study next; starting a RAG project; asked for AI courses, papers or lectures
updated: 2026-12-24
---
## Start here

Suggested order: the **six foundational papers** for how LLMs work ([Six research papers behind modern LLMs](../notes/ai/2026-11-14-six-foundational-llm-research-papers.md)), then the **Maven agentic-AI lessons** ([Three free Maven lessons to learn agentic AI (intro, enterprise design, agent evals)](../notes/ai/2026-01-24-three-free-maven-lessons-on-agentic-ai.md)), then **Maven RAG lectures** before any RAG build ([Three free Maven lectures to learn RAG](../notes/ai/2026-05-27-three-maven-lectures-to-learn-rag.md)). For hands-on ML basics, Zero to Mastery ML. For a RAG build: parse PDFs with **OpenDataLoader**, and consider **IBM STAIR** (table-of-contents retrieval) when documents are well structured.

## Compared

The accuracy column comes from each note's review.

**Courses, lectures, reading lists**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| Six foundational LLM papers | Word2vec to chain-of-thought | verified | [note](../notes/ai/2026-11-14-six-foundational-llm-research-papers.md) |
| Maven agentic-AI lessons | agents intro, enterprise design, evals | verified | [note](../notes/ai/2026-01-24-three-free-maven-lessons-on-agentic-ai.md) |
| Maven RAG lectures | RAG vs fine-tuning, enterprise RAG, retrieval evals | verified | [note](../notes/ai/2026-05-27-three-maven-lectures-to-learn-rag.md) |
| Zero to Mastery ML | NumPy, pandas, scikit-learn with projects | mostly-right | [note](../notes/ai/2026-06-15-zero-to-mastery-machine-learning-github-course.md) |
| Designed to Scale | interactive system design course | verified | [note](../notes/ai/2026-11-18-designed-to-scale-interactive-system-design-course.md) |
| Ilya 30u30 | long reading list for modern AI | verified | [note](../notes/tips/2025-11-25-ilya-30u30-reading-list.md) |
| CS229, CS231n, CUDA path | senior ML engineer prep | mostly-right | [note](../notes/learning/2025-09-19-machine-learning-engineer-prep-cs229-cs231n-cuda.md) |
| Karpathy's four output formats | learn with ASD-STE100 text, diagrams, HTML, video | mostly-right | [note](../notes/ai/2026-11-22-karpathy-four-ways-to-get-clearer-llm-output-ste100-diagrams-html-video.md) |
| Awesome LLM Apps | runnable agent and RAG examples | verified | [note](../notes/learning/2025-11-23-awesome-llm-apps-github-repo.md) |
| Productive-struggle techniques | retrieval, spacing, generation and reflection; make the AI quiz you instead of explaining | verified | [note](../notes/ai/2026-12-08-four-learning-techniques-productive-struggle-vs-llm-fluency.md) |

**RAG and retrieval**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| OpenDataLoader PDF | fast PDF to Markdown/JSON with OCR | verified | [note](../notes/ai/2026-04-15-opendataloader-pdf-parser-for-rag.md) |
| IBM STAIR | retrieval by table of contents, no chunking | verified | [note](../notes/ai/2026-09-18-ibm-stair-rag-with-table-of-contents-no-chunking.md) |
| Recursive Language Models | long-context decay and a workaround | verified | [note](../notes/learning/2026-02-09-recursive-language-models-mit-rlm-paper.md) |
| Agentic search vs RAG for code | why Claude Code dropped its vector index for grep/read | verified | [note](../notes/ai/2026-12-04-why-coding-agents-use-agentic-search-instead-of-rag.md) |
| Eight layers around an LLM | where RAG sits in a production assistant | mostly-right | [note](../notes/ai/2026-10-28-eight-layers-around-an-llm-for-company-ai.md) |

## Overlaps and conflicts

- The Maven agentic-AI lessons were saved twice (two creators); merged.
- Ilya 30u30 and the six-papers list overlap on the transformer-era papers; the six-paper list is the short version.
- RAG vs agentic search: for code, Anthropic found grep/read loops beat a vector index (no stale index, exact references); the RAG notes here remain the right tools for documents.

## Open gaps

- Whether the Maven recordings are still free to watch should be checked on Maven.
