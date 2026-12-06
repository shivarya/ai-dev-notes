---
name: study-and-codewiki
description: Helps explore unfamiliar public GitHub repositories and learn a topic or programming skill using Google Code Wiki, Gemini Notebook (formerly NotebookLM), Perplexity and ChatGPT study workflows (20-link crash course, echo technique, SEC-filing research), Exercism, staying.fun and Elevator Saga. Use when the user asks to "understand this repo" before cloning it, wants to turn PDFs, articles or YouTube links into study guides, flashcards, podcasts or a video overview, wants a specialist ChatGPT project instead of "act as an expert", wants to see recursion or data structures step by step, or asks for free coding practice and mentoring. For RAG or PDF-parsing pipelines, see rag-document-pipeline.
---

# Study Workflows and Code Wiki

Understand unfamiliar repositories without reading every file, convert scattered links and documents into structured study material, and practise algorithms or new languages interactively. Pair Google Code Wiki for codebase orientation with Gemini Notebook, Perplexity, ChatGPT Projects, Exercism, `staying.fun`, and Elevator Saga depending on whether you are reading code, synthesizing a topic, or drilling coding skills.

## When to use / when not to

**Use when:**
- Onboarding to an unfamiliar public GitHub repo or evaluating an open-source dependency before adopting it.
- Turning PDFs, articles, or YouTube videos into grounded Q&A, study guides, flashcards, mind maps, podcasts, or video overviews.
- Building a specialist assistant using Deep Research + ChatGPT Projects ("echo technique"), or running SEC-filing research in Perplexity + Gemini Canvas.
- Visualising recursion, call stacks, and data structures step by step, or practising a programming language with automated tests and human mentors.

**Do not use when:**
- You already have the codebase checked out locally inside Claude Code and want direct file-level edits or debugging.
- You are designing a programmatic document-parsing or chunking pipeline (`rag-document-pipeline`).

## Steps and decision rules

### 1. Map an unfamiliar GitHub repository with Google Code Wiki

1. Open [codewiki.google](https://codewiki.google) and search for a repo, or navigate directly to a public GitHub project:

```text
https://codewiki.google/github.com/<owner>/<repo>
```

2. Start with the generated architectural overview and architecture, class, and sequence diagrams; sections link directly to source files and definitions and update automatically after commits.
3. Ask targeted questions in the built-in Gemini chat agent (grounded in the repo wiki), such as `"What does <function> do?"` or `"How do requests flow from entrypoint to storage?"`.
4. For private repositories, check `codewiki.google` for access status on the **Code Wiki Gemini CLI extension** (announced behind an early-access waitlist).

### 2. Turn sources into study packs with Gemini Notebook (formerly NotebookLM)

1. Open [notebook.google.com](https://notebook.google.com) (legacy `notebooklm.google.com` URLs redirect; notebooks also sync with the Gemini app).
2. Create a notebook and upload sources (PDFs, Google Docs, web URLs, YouTube links).
3. Use source-grounded chat (with inline citations) or generate **Study Guides**, **Mind Maps**, **Flashcards**, **FAQs**, or an **Audio Overview** podcast.
   - To ask follow-up questions during playback, click **Join** in **Interactive mode** while a newly generated Audio Overview is playing (English-only as reported).
4. **20-link crash-course workflow (Perplexity + Gemini Notebook):**
   1. Ask Perplexity for the top 20 high-signal sources on the topic you want to learn.
   2. Add all 20 links as sources inside a new Gemini Notebook.
   3. Generate a **Video Overview** and specify your exact learning goals so it turns the sources into a structured slide-and-narration overview.

### 3. Build a specialist assistant with the "Echo Technique" (ChatGPT Projects)

Instead of prompting `"Act like an expert"`, extract real practitioner workflows first:

1. Run **Deep Research** in ChatGPT on how top practitioners in that field think, diagnose problems, and structure deliverables (e.g., `"How do top branding consultants audit and run a rebrand?"`).
2. Save the resulting research report as a file.
3. Create a new **ChatGPT Project** and attach that report as a **Project knowledge file**.
4. Run brainstorming, critiques, or consulting prompts inside that project so every answer draws on the documented methodology.

### 4. Draft a stock-research brief and infographic (Perplexity + Gemini Canvas)

1. In Perplexity, select **Research** mode (formerly Deep Research) and enable the **Finance** toggle in the source bar so it pulls SEC filing data (10-K, 10-Q).
2. Write a prompt specifying your company/ticker, investment thesis, time horizon, and required sections (revenue drivers, balance sheet, risk factors, bull/bear cases, and explicit SEC filing citations). *Note: the exact prompt shown briefly in the source video was not published.*
3. Read and verify the cited figures, then optionally paste the verified summary into **Gemini** with **Canvas** enabled to generate a visual infographic.

### 5. Practise algorithms, language fluency, and event-driven JS

- **Step-by-step code & data-structure visualiser (`staying.fun`)**: open [staying.fun/en](https://staying.fun/en), paste Python, JavaScript or C/C++ code (or pick an example such as recursion, 2D arrays, linked lists or queues), and step through it while watching the active line, variables, data structures and the call stack.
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

| Tool / Workflow | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| Google Code Wiki | Auto-generated repo wikis, diagrams, and grounded Gemini chat | Onboarding to an unfamiliar public GitHub repo | [codewiki.google](https://codewiki.google) |
| Gemini Notebook | Source-grounded study guides, flashcards, Audio/Video Overviews | Studying PDFs, articles, or YouTube links without hallucinations | [notebook.google.com](https://notebook.google.com) |
| Echo Technique (ChatGPT Projects) | Deep Research practitioner playbook stored as project knowledge | Specialist brainstorming or consulting-style reviews | [ChatGPT Projects](https://chatgpt.com) |
| Perplexity Research + Finance | SEC-filing-grounded research + optional Gemini Canvas infographic | Starting equity/company research with filing citations | [Perplexity Finance](https://www.perplexity.ai/hub/blog/answers-for-every-investor) |
| Exercism | 85 language tracks, browser editor or CLI, free human mentoring | Building fluency in a new programming language | [exercism.org](https://exercism.org) |
| `staying.fun` | Line-by-line visualiser for Python, JS and C/C++ | Tracing recursion, pointers, or data-structure mutations | [staying.fun/en](https://staying.fun/en) |
| Elevator Saga | Free browser puzzle game programmed in JavaScript | Practising event handlers and scheduling algorithms for fun | [play.elevatorsaga.com](https://play.elevatorsaga.com) |

## Caveats

- **Product renames (as of 2026-12-06)**: Google renamed NotebookLM to **Gemini Notebook** on 16 July 2026 (`notebook.google.com`, old links redirect); Perplexity renamed "Deep Research" to **Research** with SEC filings under the **Finance** source toggle.
- **Gemini Notebook limits (Google Help, as of 2026-11-27)**: No AI plan: 100 notebooks / 50 sources per notebook; Plus: 200 / 100; Pro: 500 / 300; Ultra: 500 / 500–600 (daily quotas reset after 24 hours and are subject to change).
- **Code Wiki preview & unconfirmed claims (as of 2026-12-06)**: `codewiki.google` is a public preview for public repos; private-repo support via the Gemini CLI extension launched behind a waitlist. Treat generated docs as an entry map rather than an authoritative spec. The source video's claims of "1.4 million lines" and "short videos explaining code ideas" are unconfirmed by Google's announcement.
- **`staying.fun` free tier (as of 2026-12-06)**: offers a free tier and a paid Pro tier metered by code runs; exact free run quotas are not published on the pricing overview.
- **Financial research risk**: AI stock and SEC summaries can misread restated periods or miss footnotes; treat outputs as a starting point, not financial advice, and verify figures directly against primary SEC filings.
- **Not published**: `@digitalsamaritan`'s exact Perplexity stock-research prompt was shown only briefly on screen and is not published.

## Credits

- Elevator Saga JS game: video by `@softwarewithnick` (https://www.instagram.com/reel/DHv22A6AIgv/); docs: [play.elevatorsaga.com](https://play.elevatorsaga.com), [magwo/elevatorsaga](https://github.com/magwo/elevatorsaga)
- Data structure & algorithm visualiser: video by `@setupsai` (https://www.instagram.com/reel/DKj6XcQzvxl/); docs: [staying.fun](https://staying.fun/en)
- Exercism tracks & mentoring: video by `@setupsai` (https://www.instagram.com/reel/DK19srozOIg/); docs: [exercism.org](https://exercism.org), [Working Locally](https://exercism.org/docs/using/solving-exercises/working-locally)
- Gemini Notebook (NotebookLM): video by `@rpn` (https://www.instagram.com/reel/DPABm16Cf3Z/); docs: [notebook.google.com](https://notebook.google.com), [Google Help: Upgrade & limits](https://support.google.com/notebooklm/answer/16213268?hl=en)
- AI study, echo technique, and SEC research workflows: video by `@digitalsamaritan` (https://www.instagram.com/reel/DPK5NvQEebI/); docs: [Perplexity Finance](https://www.perplexity.ai/hub/blog/answers-for-every-investor)
- Google Code Wiki: video by `@nick_saraev` (https://www.instagram.com/reel/DRrzloXD26X/); docs: [codewiki.google](https://codewiki.google), [Google Developers Blog](https://developers.googleblog.com/introducing-code-wiki-accelerating-your-code-understanding/)
