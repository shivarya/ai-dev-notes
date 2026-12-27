# ai-dev-notes

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE) ![Notes](https://img.shields.io/badge/notes-168-blue) ![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange) ![Updated](https://img.shields.io/badge/reviewed-2026--12--27-green)

Reviewed notes on AI and developer tools: Claude Code skills and plugins, agent workflows, AI-built web design, local LLMs, RAG, and developer learning material. They are packaged as a **Claude Code skill**, so Claude can look things up while you work.

Each note summarises a short public video from a creator and links back to it. Every note was then checked against primary sources such as the official repo, docs or maker's page. Only notes that held up and are worth using are here.

**168 notes** (106 ai, 49 learning, 13 tips) and **6 topic hubs**. Last reviewed 2026-12-27.

## Install

As a Claude Code plugin:

```
/plugin marketplace add shivarya/ai-dev-notes
/plugin install ai-dev-notes@ai-dev-notes
```

Or copy the skill folder by hand:

```
git clone https://github.com/shivarya/ai-dev-notes
cp -r ai-dev-notes/skills/ai-dev-notes ~/.claude/skills/
```

After that, ask Claude Code things like "what should I use to make an AI-built site look less generic?" or "which local model fits an 8 GB GPU?". The skill reads the matching hub and notes, and cites the original video.

You can also just read it on GitHub. Start at [the index](skills/ai-dev-notes/references/INDEX.md) or one of the hubs.

## Skills

Hand-written Claude Code skills, grouped into plugins by area. Add the marketplace once, then install the plugins you want:

```
/plugin marketplace add shivarya/ai-dev-notes
/plugin install coding-agent-workflow@ai-dev-notes
/plugin install ai-design@ai-dev-notes
/plugin install dev-tools@ai-dev-notes
/plugin install writing-and-decisions@ai-dev-notes
```

- **coding-agent-workflow**: Skills for working well with Claude Code: setup and core plugins, CLAUDE.md rules, session handoffs, token and usage budgets, finding and vetting third-party skills, writing your own skills, parallel agents in worktrees, spec-build-review loops, PR review and comment cleanup, and porting hot code to Rust.
- **ai-design**: Skills for AI-built visuals: making AI-generated UI look designed, DESIGN.md and Figma to code, diagrams, interactive HTML output, image and SVG editing, and video editing with Claude.
- **dev-tools**: Skills for building and shipping software: frontend architecture and performance, website launch and security, browser and mobile QA, local LLMs, RAG document pipelines, open-source stack choices, public APIs and datasets, onboarding to unfamiliar repos, study and coding practice, learning roadmaps for system design, LLMs, RAG, agents, ML and cloud security, Windows dev setup, home Wi-Fi diagnosis, and Android TV debloating.
- **writing-and-decisions**: Skills for text and judgement: writing that does not read as AI-generated, and pressure-testing decisions and product ideas with structured advisors and product frameworks.

| Skill | Plugin | What it does |
|---|---|---|
| [coding-agent-bootstrap](skills/coding-agent-bootstrap/SKILL.md) | coding-agent-workflow | Bootstraps a new Claude Code environment with starter plugins from Anthropic's official marketplace, agent skill packs, MCP servers, developer CLIs and .claude folder kits. |
| [agent-instructions-authoring](skills/agent-instructions-authoring/SKILL.md) | coding-agent-workflow | Writes, structures and trims CLAUDE.md and AGENTS.md files and harness verification rules for Claude Code and other coding agents. |
| [session-handoff](skills/session-handoff/SKILL.md) | coding-agent-workflow | Resets degraded Claude Code sessions cleanly with a six-part HANDOFF.md file plus /clear instead of a lossy /compact, and reduces context-switching attention residue while Claude works. |
| [token-budget](skills/token-budget/SKILL.md) | coding-agent-workflow | Measures, monitors, and reduces Claude Code token burn and usage-limit consumption using built-in commands (/usage, /context, /clear), model splitting (/advisor, CLAUDE_CODE_SUBAGENT_MODEL), Code Mode, status bars, and token-saving add-ons (RTK, Graphify, SpannerCG, Ponytail, Headroom, OmniRoute). |
| [skill-discovery-vetting](skills/skill-discovery-vetting/SKILL.md) | coding-agent-workflow | Finds, security-vets, and safely installs third-party Claude Code skills and plugins using built-in templates, skills.sh, find-skills, skills.sh/audits, and manual SKILL.md review. |
| [skill-authoring-audit](skills/skill-authoring-audit/SKILL.md) | coding-agent-workflow | Authors, evaluates, and audits Agent Skills (SKILL.md and references) against Anthropic's authoring best practices, turns role research into skills with skill-creator, and measures skill lift on smaller models with Hugging Face upskill. |
| [multi-agent-worktrees](skills/multi-agent-worktrees/SKILL.md) | coding-agent-workflow | Orchestrates parallel coding agents with Git worktree isolation, shared task boards, single-agent playbooks, and multi-agent harnesses. |
| [spec-build-review-loop](skills/spec-build-review-loop/SKILL.md) | coding-agent-workflow | Sets up a self-fixing spec, build and review loop (three project skills) and script-checkable parity verification for coding agents. |
| [pr-review-and-comments](skills/pr-review-and-comments/SKILL.md) | coding-agent-workflow | Reviews large or AI-generated pull requests with an interactive visual recap (/visual-recap) and cleans up code comments with a four-pile audit (Tautology, Stale, Excuse, Decision Record) that moves rationale into ADRs while keeping one-line workaround pointers. |
| [rust-hot-path-port](skills/rust-hot-path-port/SKILL.md) | coding-agent-workflow | Speeds up slow Python, Node, Go, PHP, Ruby or Java applications by profiling them with fast-anything, porting only the CPU-hot deterministic functions to Rust with a coding agent, verifying parity against recorded calls, and enabling each port only if benchmarks improve. |
| [ai-ui-design-polish](skills/ai-ui-design-polish/SKILL.md) | ai-design | Makes AI-generated web and mobile UIs look designed rather than generic, using anti-slop design skills (Impeccable, Taste Skill, Unslop, Emil Kowalski's motion skills, designlang/design-extract), prompt-to-prototype tools (Claude Design, Google Stitch, Replit Design with Mobbin, AppAlchemy), visual fundamentals (grayscale-first, 60-30-10 colour, one brand colour, spacing and type scales, named UI styles) and curated inspiration sites, then checks the result in a real browser with Playwright. |
| [design-system-figma](skills/design-system-figma/SKILL.md) | ai-design | Grounds AI-built frontends in an explicit design spec, either a DESIGN.md file (VoltAgent/awesome-design-md, getdesign.md, aura.build) or a Figma file read through Figma's official MCP server and its figma-design-to-code skill. |
| [visual-diagrams](skills/visual-diagrams/SKILL.md) | ai-design | Produces static visuals from text: tech-stack architecture diagrams with real vendor logos (stack-diagram skill), infographics from Gemini Deep Research reports (Gemini Canvas), and editable diagrams from pasted notes or prose (Napkin AI). |
| [interactive-html-output](skills/interactive-html-output/SKILL.md) | ai-design | Picks the clearest output format for a human reader (loose ASD-STE100 prose, a diagram, a single-file HTML page, or an interactive playground from Anthropic's playground plugin) and builds verify-first three.js walkthroughs from floor plans. |
| [image-svg-editing](skills/image-svg-editing/SKILL.md) | ai-design | Generates studio-quality portrait edits in Gemini (Nano Banana 2 and Pro) or ChatGPT and vectorizes raster PNG, JPG, and WebP graphics into clean SVGs via Recraft's web studio or REST API. |
| [ai-video-editing](skills/ai-video-editing/SKILL.md) | ai-design | Edits talking-head videos and short-form Reels with Claude Code using a storyboard-first workflow, Whisper word timestamps, Remotion (with built-in background matting), HyperFrames, FFmpeg and the /effects overlay skill. |
| [frontend-architecture](skills/frontend-architecture/SKILL.md) | dev-tools | Independent-expert guidance for frontend architecture decisions - performance budgets and test devices, rendering strategy (static, SSR, streaming, hydration, CSR), server vs client state, micro-frontends vs modular monolith, design-system tokens, platform features before packages, and how to measure (CrUX vs RUM, INP). |
| [website-launch-security](skills/website-launch-security/SKILL.md) | dev-tools | Prepares a domain (app subdomain, separate transactional and marketing email subdomains with SPF, DKIM and DMARC via Resend, sitemap in Google Search Console), five pre-build security documents referenced from CLAUDE.md, and a 20-item pre-launch audit prompt for Claude Code. |
| [browser-mobile-qa](skills/browser-mobile-qa/SKILL.md) | dev-tools | Connects coding agents to the user's existing logged-in Chrome or Edge with human captcha handoff (Tencent BrowserSkill, bsk CLI), and runs parallel exploratory QA of mobile apps and mobile websites with Claude Code persona testers on GitHub Actions emulators (mobile-agent-testers). |
| [run-local-llm](skills/run-local-llm/SKILL.md) | dev-tools | Sizes hardware, selects open-weight models, and runs local LLMs using llmfit, Ollama, Open WebUI, vLLM, SGLang and Colibri. |
| [rag-document-pipeline](skills/rag-document-pipeline/SKILL.md) | dev-tools | Parses PDFs into AI-ready Markdown and JSON with OpenDataLoader PDF (CPU, OCR hybrid mode, page and bounding-box citations), weighs table-of-contents retrieval (IBM STAIR research) against chunk-and-embed vector RAG, and points to runnable RAG starter templates in awesome-llm-apps. |
| [oss-stack-selector](skills/oss-stack-selector/SKILL.md) | dev-tools | Selects one tool per job for a new app or startup, choosing between a low-cost managed free-tier stack (Vercel, Supabase, Clerk, PostHog, Sentry, Resend, Stripe) and self-hosted open-source tools (Coolify, PocketBase, Better Auth, Umami, GlitchTip, Penpot, Documenso), plus open-source replacements for paid apps (Notion, Asana, Calendly, Intercom, Loom, ElevenLabs, Wispr Flow, Semrush). |
| [public-api-finder](skills/public-api-finder/SKILL.md) | dev-tools | Finds free public REST APIs (public-apis list), live real-time and streaming data feeds (bytewax awesome-public-real-time-datasets), and sets up Agent-Reach so an agent can search or read Reddit, X/Twitter, YouTube, Bilibili and GitHub without paid platform API keys, with checks for auth, HTTPS, CORS, rate limits and install safety. |
| [repo-onboarding](skills/repo-onboarding/SKILL.md) | dev-tools | Maps an unfamiliar public GitHub repository before cloning it, using Google Code Wiki's generated architecture overview, class and sequence diagrams, and grounded Gemini chat. |
| [study-workflows](skills/study-workflows/SKILL.md) | dev-tools | Builds AI-assisted study and practice routines with Gemini Notebook (formerly NotebookLM) study guides, flashcards and audio or video overviews, a Perplexity 20-link crash course, the ChatGPT Projects "echo technique", and coding practice with Exercism, the staying.fun code visualiser and Elevator Saga. |
| [learning-roadmaps](skills/learning-roadmaps/SKILL.md) | dev-tools | Builds an ordered, mostly free learning path for a software or AI topic from vetted courses, playlists, papers and articles - system design and backend fundamentals (Designed to Scale, Backend from First Principles), LLM foundations (six landmark papers), RAG and agentic AI (Maven lessons on RAG, enterprise agents and evals), agent harness and context engineering (Anthropic engineering articles), machine learning basics (Zero to Mastery ML), cloud security (Clouds Against Humanity wiki), typed functional thinking (Functional Programming in Scala), and Anthropic's Claude Certified Architect path. |
| [windows-dev-setup](skills/windows-dev-setup/SKILL.md) | dev-tools | Cleans, inspects and customizes a Windows 10 or 11 developer workstation with Win11Debloat (bloatware, telemetry, Copilot/Recall; restore point first), System Informer, Process Explorer or Argus (30-day usage history), Kudu (junk files, drivers), rustyfiles (File Explorer replacement), Seelen UI and the VS Code Vibrancy Continued extension. |
| [home-wifi-diagnosis](skills/home-wifi-diagnosis/SKILL.md) | dev-tools | Diagnoses a slow or unstable home Wi-Fi network with a terminal coding agent (Claude Code, Codex) using a read-only four-stage audit (radio link, routing hops and double NAT, DNS latency, throughput and bufferbloat), then guides one-at-a-time router changes with a before/after table. |
| [android-tv-setup](skills/android-tv-setup/SKILL.md) | dev-tools | Debloats an Android TV or Google TV reversibly over Wi-Fi ADB with CleanYourTV and a coding agent, replaces the stock launcher with the open-source Couch TV home screen and phone remote, and plays public live TV channels in VLC via the iptv-org playlist. |
| [anti-ai-writing](skills/anti-ai-writing/SKILL.md) | writing-and-decisions | Writes and edits prose so it does not read as AI-generated, using the patterns catalogued on Wikipedia's \"Signs of AI writing\" page (WikiProject AI Cleanup). |
| [decision-council](skills/decision-council/SKILL.md) | writing-and-decisions | Pressure-tests product, architecture, pricing, hiring, or career decisions using a five-advisor LLM Council with anonymized peer review and a chairman verdict, and pairs with product/startup book skills from wondelai/skills (Mom Test, Lean Startup, Jobs to Be Done, Sprint, Hooked, Lean Analytics). |

## Hubs

- [agents, multi-agent setups and harness engineering](skills/ai-dev-notes/references/hubs/agents-and-harness-engineering.md)
- [AI-built web design (skills, references, components)](skills/ai-dev-notes/references/hubs/ai-built-web-design.md)
- [Claude Code setup, skills and plugins](skills/ai-dev-notes/references/hubs/claude-code-setup-skills-and-plugins.md)
- [Claude Code tokens, cost and usage limits](skills/ai-dev-notes/references/hubs/claude-code-tokens-and-limits.md)
- [learning AI (courses, lectures, papers) and RAG](skills/ai-dev-notes/references/hubs/learning-ai-and-rag.md)
- [running LLMs locally](skills/ai-dev-notes/references/hubs/local-llms.md)

## Layout

```
skills/ai-dev-notes/SKILL.md                      the skill: when Claude should use it and how
skills/ai-dev-notes/references/INDEX.md           one line per note
skills/ai-dev-notes/references/hubs/              one page per topic, comparing the notes, with a "Start here" pick
skills/ai-dev-notes/references/notes/<category>/  the notes
```

Each note has frontmatter: `title`, `summary`, `tags`, `source_url` (the original video), `author` (its creator), `posted`, `use_when`, `accuracy` and `reviewed`.

## How notes are reviewed

- `accuracy: verified`: the key claims were checked against a primary source on the review date.
- `accuracy: mostly-right`: small errors were found and corrected. The corrections are listed under a `## Review <date>` heading in the note, with sources, kept apart from what the video said.
- Notes found outdated, wrong, unverifiable, low on substance or too thin are left out.
- Material found through research is kept in its own `## Filled in from research` section with links.

AI tools change quickly. Check the `reviewed` date before relying on a version number, price or install command.

## Corrections

Found something wrong or outdated? Open an issue with the "Correction" template. See [CONTRIBUTING.md](CONTRIBUTING.md). The notes are generated from a private source, so pull requests can't be merged directly. Fixes made there show up here in the next weekly update. See [CHANGELOG.md](CHANGELOG.md).

## Credits and licence

The original videos belong to their creators, who are credited by handle in each note's `author` field and linked through `source_url`. These notes are summaries in my own words. Short quotes, such as a prompt or a command, are kept only where the exact wording matters. This project is not affiliated with or endorsed by any creator or company it mentions.

The notes and hubs in this repo are licensed under [CC BY 4.0](LICENSE). That licence covers only the text written here, not the creators' original videos or any linked material.
