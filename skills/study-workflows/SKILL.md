---
name: study-workflows
description: Builds AI-assisted study and practice routines with Gemini Notebook (formerly NotebookLM) study guides, flashcards and audio or video overviews, a Perplexity 20-link crash course, the ChatGPT Projects "echo technique", and coding practice with Exercism, the staying.fun code visualiser and Elevator Saga. Use when the user wants to learn a new topic fast, turn PDFs, articles or YouTube links into study guides, flashcards or a podcast, wants a specialist assistant instead of "act as an expert", wants to see recursion or data structures step by step, or asks for free coding practice, exercises or mentoring in a programming language. For which course, playlist or reading list to follow, see learning-roadmaps; for understanding an unfamiliar code repository, see repo-onboarding; for RAG or PDF-parsing pipelines, see rag-document-pipeline.
---

# Study and Practice Workflows

Turn scattered links and documents into grounded study material, build a specialist assistant from real practitioner methods, and practise programming with tests, visualisers and games. Pick the workflow by goal: learn a topic, get expert-style help, or drill coding skills.

## When to use / when not to

**Use when:**
- Turning PDFs, articles or YouTube videos into grounded Q&A, study guides, flashcards, mind maps, podcasts or video overviews.
- Getting up to speed on a new topic quickly from good sources.
- Building a specialist assistant with Deep Research + ChatGPT Projects (the "echo technique").
- Visualising recursion, call stacks and data structures step by step, or practising a programming language with tests and human mentors.

**Do not use when:**
- You want to understand a specific code repository (`repo-onboarding`).
- You are designing a programmatic document-parsing or chunking pipeline (`rag-document-pipeline`).

## Choose a workflow

| Goal | Workflow |
|---|---|
| Learn from documents or videos you already have | Step 1: Gemini Notebook study pack |
| Learn a topic from scratch, fast | Step 2: 20-link crash course |
| Expert-style critique or brainstorming | Step 3: Echo technique |
| Practise coding | Step 4: Exercism, staying.fun, Elevator Saga |

## Steps

### 1. Turn sources into a study pack with Gemini Notebook

1. Open [notebook.google.com](https://notebook.google.com) (legacy `notebooklm.google.com` URLs redirect; notebooks also sync with the Gemini app).
2. Create a notebook and upload sources (PDFs, Google Docs, web URLs, YouTube links).
3. Use source-grounded chat (with inline citations) or generate **Study Guides**, **Mind Maps**, **Flashcards**, **FAQs** or an **Audio Overview** podcast.
   - To ask follow-up questions during playback, click **Join** in **Interactive mode** while a newly generated Audio Overview is playing (English-only as reported).

### 2. 20-link crash course (Perplexity + Gemini Notebook)

1. Ask Perplexity for the top 20 high-signal sources on the topic you want to learn.
2. Add all 20 links as sources in a new Gemini Notebook.
3. Generate a **Video Overview** and state your exact learning goals so it turns the sources into a structured slide-and-narration overview.

### 3. Build a specialist assistant with the "echo technique" (ChatGPT Projects)

Instead of prompting `"Act like an expert"`, extract real practitioner workflows first:

1. Run **Deep Research** in ChatGPT on how top practitioners in the field think, diagnose problems and structure deliverables (e.g., `"How do top branding consultants audit and run a rebrand?"`).
2. Save the research report as a file.
3. Create a new **ChatGPT Project** and attach the report as a **Project knowledge file**.
4. Run brainstorming, critique or consulting prompts inside that project so every answer draws on the documented method.

### 4. Practise algorithms, language fluency and event-driven JS

- **Step-by-step code and data-structure visualiser (`staying.fun`)**: open [staying.fun/en](https://staying.fun/en), paste Python, JavaScript or C/C++ code (or pick an example such as recursion, 2D arrays, linked lists or queues), and step through it while watching the active line, variables, data structures and the call stack.
- **85+ language tracks with free human mentoring (`Exercism`)**: browse ~8,900+ exercises in the browser editor at [exercism.org](https://exercism.org) (account required to track progress or request mentoring). To solve exercises locally with the Exercism CLI:

  Before installing, check the official repo or docs and get the user's OK.

  ```bash
  # macOS via Homebrew; for Windows/Linux follow exercism.org/docs/using/solving-exercises/working-locally
  brew install exercism
  exercism configure --token=<your-api-token>
  exercism download --exercise=<exercise-slug> --track=<track-slug>
  # Edit files and run local tests per HELP.md, then submit:
  exercism submit <implementation_file_paths>
  ```

  Find your CLI token at `https://exercism.org/settings/api_cli`.
- **Event-driven JavaScript game (`Elevator Saga`)**: open [play.elevatorsaga.com](https://play.elevatorsaga.com) (source: [magwo/elevatorsaga](https://github.com/magwo/elevatorsaga)), read the **Documentation** tab for elevator/floor events, and edit the starter script to pass timed transport challenges (e.g., Challenge 1: move 15 people in <= 60 seconds).

## Options compared

| Tool / Workflow | What it is for | When to pick it | Official docs |
|---|---|---|---|
| Gemini Notebook | Source-grounded study guides, flashcards, Audio/Video Overviews | Studying PDFs, articles or YouTube links with citations | [notebook.google.com](https://notebook.google.com) |
| Echo technique (ChatGPT Projects) | Deep Research practitioner playbook stored as project knowledge | Specialist brainstorming or consulting-style reviews | [ChatGPT Projects](https://chatgpt.com) |
| Exercism | 85+ language tracks, browser editor or CLI, free human mentoring | Building fluency in a new programming language | [exercism.org](https://exercism.org) |
| `staying.fun` | Line-by-line visualiser for Python, JS and C/C++ | Tracing recursion, pointers or data-structure changes | [staying.fun/en](https://staying.fun/en) |
| Elevator Saga | Free browser puzzle game programmed in JavaScript | Practising event handlers and scheduling for fun | [play.elevatorsaga.com](https://play.elevatorsaga.com) |

## Caveats

- **Product renames (as of 2026-12-06):** Google renamed NotebookLM to **Gemini Notebook** on 16 July 2026 (`notebook.google.com`, old links redirect); Perplexity renamed "Deep Research" to **Research**.
- **Gemini Notebook limits (Google Help, as of 2026-11-27):** no AI plan: 100 notebooks / 50 sources per notebook; Plus: 200 / 100; Pro: 500 / 300; Ultra: 500 / 500–600 (daily quotas reset after 24 hours and are subject to change).
- **`staying.fun` free tier (as of 2026-12-06):** a free tier and a paid Pro tier metered by code runs; exact free run quotas are not published on the pricing overview.

## Credits

- Elevator Saga JS game: video by `@softwarewithnick` (https://www.instagram.com/reel/DHv22A6AIgv/); docs: [play.elevatorsaga.com](https://play.elevatorsaga.com), [magwo/elevatorsaga](https://github.com/magwo/elevatorsaga)
- Data structure & algorithm visualiser: video by `@setupsai` (https://www.instagram.com/reel/DKj6XcQzvxl/); docs: [staying.fun](https://staying.fun/en)
- Exercism tracks & mentoring: video by `@setupsai` (https://www.instagram.com/reel/DK19srozOIg/); docs: [exercism.org](https://exercism.org), [Working Locally](https://exercism.org/docs/using/solving-exercises/working-locally)
- Gemini Notebook (NotebookLM): video by `@rpn` (https://www.instagram.com/reel/DPABm16Cf3Z/); docs: [notebook.google.com](https://notebook.google.com), [Google Help: Upgrade & limits](https://support.google.com/notebooklm/answer/16213268?hl=en)
- 20-link crash course and echo technique: video by `@digitalsamaritan` (https://www.instagram.com/reel/DPK5NvQEebI/); docs: [Gemini Notebook](https://notebook.google.com), [ChatGPT Projects](https://chatgpt.com)
