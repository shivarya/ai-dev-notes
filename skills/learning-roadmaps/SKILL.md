---
name: learning-roadmaps
description: Builds an ordered, mostly free learning path for a software or AI topic from vetted courses, playlists, papers and articles - system design and backend fundamentals (Designed to Scale, Backend from First Principles), LLM foundations (six landmark papers), RAG and agentic AI (Maven lessons on RAG, enterprise agents and evals), agent harness and context engineering (Anthropic engineering articles), machine learning basics (Zero to Mastery ML), cloud security (Clouds Against Humanity wiki), typed functional thinking (Functional Programming in Scala), and Anthropic's Claude Certified Architect path. Use when the user asks "how do I learn X", "what course should I take", "give me a roadmap or reading list for X", wants interview prep for system design, or asks whether an AI certification is worth it. For study techniques (flashcards, Gemini Notebook, coding practice sites), see study-workflows; for building a RAG system, see rag-document-pipeline.
---

# Learning roadmaps

Turns "I want to learn X" into a short, ordered path of resources that were checked to exist, with what each step teaches and roughly how long it takes. The aim is one path the user can start today, not a list of twenty links.

## When to use / when not to
- Use: the user wants to learn or brush up on system design, backend fundamentals, how LLMs work, RAG, agents, agent harnesses, ML basics, cloud security or functional programming; wants interview prep; asks if a certification is worth it.
- Use: the user has a project coming (a RAG feature, an agent, a scaling problem) and wants the background first.
- Not for: how to study (flashcards, audio overviews, practice sites): see study-workflows. Not for building the thing itself: see rag-document-pipeline, multi-agent-worktrees or frontend-architecture.

## Steps
1. **Pin down the goal in one line.** Ask only if it is unclear: topic, why (job, interview, project, curiosity), current level, hours per week. Default to "working engineer, a few hours a week".
2. **Pick the matching path below.** Combine at most two paths. Keep the order: each step assumes the one before.
3. **Give the path as a numbered list**: resource, link, what it teaches, time, and the one thing to do after it (a small exercise on the user's own code or project).
4. **Check freshness before recommending.** Course pages and prices change. If the user is about to spend money or register, open the official page first and say what you confirmed and when.
5. **End with a first step for today**, for example "open lesson 1 of Foundations and do the 11-minute scaling lesson".

## Paths

### System design and backend fundamentals
1. Backend from First Principles (YouTube playlist, Sriniously): how a request travels, what HTTP really is, routing, serialization, auth, validation, concurrency. Language-agnostic. Start with "1. Roadmap for backend from first principles". https://www.youtube.com/playlist?list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1
2. Designed to Scale (free interactive site): 40 animated lessons in 9 modules, from Foundations and Scaling to Data & Storage, Reliability, Architecture and Whole Systems. Lessons are about 10-15 minutes, and the diagrams show live users, requests per second, p95 latency, errors and cost. Use the Practice and Design Lab tabs after each module and the Cheatsheets for interview revision. https://designed-to-scale.vercel.app
3. After each module: sketch the same concept for a system you work on (where is the load balancer, the cache, the single point of failure?).

### How LLMs work (papers, in order)
Each paper fixes a limitation of the one before it. Read the abstract, figures and conclusion first; go deeper only where it matters to you.
| # | Paper | Idea |
|---|---|---|
| 1 | Word2vec: "Efficient Estimation of Word Representations in Vector Space" (2013) | words as vectors you can do maths on |
| 2 | "Attention Is All You Need" (2017) | the Transformer: the whole sequence at once instead of word by word |
| 3 | GPT-1 "Improving Language Understanding by Generative Pre-Training" and BERT (2018) | pre-training on large text teaches grammar and facts |
| 4 | GPT-3 "Language Models are Few-Shot Learners" (2020) | scale brings in-context learning |
| 5 | InstructGPT "Training language models to follow instructions with human feedback" (2022) | RLHF makes models follow instructions |
| 6 | "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (2022) | step-by-step reasoning for maths and logic |

All are on arXiv; search the exact title.

### RAG
1. RAG and LLM Fine-Tuning (Maven lightning lesson, Dan Becker and Hamel Husain, 30 min, 2024): what RAG is and when to pick it over fine-tuning. https://maven.com/p/787a2f/rag-and-llm-fine-tuning
2. Building Enterprise RAG Solutions (Hamza Farooq, 30 min, 2024): enterprise vs simple RAG, security and compliance. https://maven.com/p/f4bbc2/building-enterprise-rag-solutions
3. Modern Information Retrieval Evaluation in the RAG Era (Nandan Thakur, Hamel Husain, Shreya Shankar, 2025): why classic IR benchmarks fall short. https://maven.com/p/fae749/modern-information-retrieval-evaluation-in-the-rag-era ; written notes: https://hamel.dev/notes/llm/rag/p2-evals.html
4. Exercise: collect 20-30 real queries with the documents that should answer them, and measure retrieval before tuning prompts.

### Agentic AI
1. Intro to Agentic AI, Build Your First AI Agent (Mahesh Yadav, 45 min): building blocks of an agent. https://maven.com/p/d1cf5d/intro-to-agentic-ai-build-your-first-ai-agent
2. Designing Agentic AI Systems for Enterprise Use-Cases (Aishwarya Reganti, Kiriti Badam, about 2-3 h): long, take it when planning a real system. https://maven.com/p/466e22/1-designing-agentic-ai-systems-for-enterprise-use-cases
3. How to Set Up Evals for Agents (Harrison Chase, Hamel Husain, 30 min). https://maven.com/p/a58f3f/how-to-setup-evals-for-agents
4. Then the harness path below.

### Agent harnesses and context engineering
1. Anthropic, "Effective context engineering for AI agents" (Sep 2025): what the model sees at each step, just-in-time retrieval, compaction, note-taking, sub-agents. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
2. Anthropic, "Effective harnesses for long-running agents" (Nov 2025): progress files, incremental commits, avoiding one-shot over-ambition across many sessions. https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
3. Optional paper on agent memory: "How Memory Management Impacts LLM Agents" (arXiv 2505.16067). Indiscriminately added memories make agents copy bad past behaviour; selective addition helps. (Unverified that this is the paper the source video meant.)

### Machine learning basics
- Zero to Mastery Machine Learning (Daniel Bourke, free GitHub course): NumPy, pandas, Matplotlib, scikit-learn, then end-to-end projects (heart disease classification, bulldozer price regression, dog breed vision). https://github.com/mrdbourke/zero-to-mastery-ml ; online book https://dev.mrdbourke.com/zero-to-mastery-ml/ ; first 10 hours on YouTube https://youtu.be/r67SfaiYaDI
- Last updated Oct 2024; the deep-learning part uses TensorFlow 2. Fine for basics; for current deep learning, pair it with a PyTorch resource.

### Cloud security, zero trust and privacy
- Clouds Against Humanity (ChiefGyk3D, free GitHub wiki): enterprise engineering habits, infrastructure as code with plan and approve pipelines, threat frameworks (STRIDE, ATT&CK, ATLAS), and a privacy track. Start at "Start Here If You Are New", then "Reading Order", which gives paths with time estimates. https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki
- Assumes a basic power user. Reading is free; hands-on labs run on your own cloud account and cost money.

### Thinking in types (one book)
- *Functional Programming in Scala* (Chiusano, Bjarnason; 2nd edition with Pilquist, Scala 3, Manning). Recommended by Claude Code's creator as the one technical book to read even if you never use Scala. https://www.manning.com/books/functional-programming-in-scala
- Do the exercises, then carry the habit to any typed language: write the type signature first and treat it as the design.

### Claude Certified Architect (certification)
- As of Dec 2026, the exam is for people at Claude Partner Network organizations only: you register with a company-domain partner email, it costs $125 before partner discounts, and the old practice exam was retired. Details: https://anthropic-partners.skilljar.com/page/faq-certifications
- If the user is not at a partner company, skip the exam and take the free courses at https://anthropic.com/learn instead, which cover the same ground.
- If they are: Partner Academy, then Architect - Foundations, then Register, then schedule with Pearson.

## Caveats
- Maven lesson pages are archived listings; free access to recordings was not confirmed for every lesson. Check the page before promising it is free.
- Course sites and prices change; links and details were checked on 2026-11-27 to 2026-12-06.
- Video claims such as "more than 99% of people don't know this" are marketing; the resources stand on their own.

## Credits
- Cloud security wiki: video by @chiefgyk3d (https://www.instagram.com/reel/Df-yC6DjbKp/); repo: https://github.com/ChiefGyk3D/Clouds-Against-Humanity
- Designed to Scale: video by @bytess.hq (https://www.instagram.com/reel/Df4xpOQiF4q/); site: https://designed-to-scale.vercel.app
- Six LLM papers: video by @techie007.dev (https://www.instagram.com/reel/Dft186bMsHP/); papers on arXiv
- Zero to Mastery ML: video by @softwarewithnick (https://www.instagram.com/reel/DZlmHq-Cs2G/); repo: https://github.com/mrdbourke/zero-to-mastery-ml
- RAG lectures: video by @mavenhq (https://www.instagram.com/reel/DY01tQztzDb/); pages on maven.com
- Harness engineering reads: video by @techie007.dev (https://www.instagram.com/reel/DYqFMT5zJrb/); articles on anthropic.com/engineering
- Certification: video by @dubibubiii (https://www.instagram.com/reel/DW8h1NxjLdt/); FAQ: https://anthropic-partners.skilljar.com/page/faq-certifications
- Agentic AI lessons: video by @mavenhq (https://www.instagram.com/reel/DT5ytmRD3Ye/); pages on maven.com
- Backend playlist: video by @builders.central (https://www.instagram.com/reel/DSxiQ3gk8Ka/); playlist: https://www.youtube.com/playlist?list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1
- Functional Programming in Scala: video by @ryanlpeterman (https://www.instagram.com/reel/DSZ-w7Skpz1/); book: https://www.manning.com/books/functional-programming-in-scala
