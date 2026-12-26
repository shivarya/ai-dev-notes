---
title: Hub - Claude Code setup, skills and plugins
summary: Compares the Claude Code skills, plugins and setup kits saved across many list reels, with one recommended starting set.
tags: [hub, claude-code, skills, plugins, setup]
use_when: setting up Claude Code in a new project; choosing which skills or plugins to install; asked which Claude Code add-ons are worth it
updated: 2026-12-26
---
## Start here

Start with the low-risk official pieces: **find-skills** to locate skills plus the audit page before installing anything third-party ([Use find-skills to pick Claude skills, and audit them before installing](../notes/ai/2026-06-01-find-skills-and-audit-before-installing-claude-skills.md)), then the **official Anthropic plugins** ([Five official Anthropic Claude Code plugins worth installing](../notes/ai/2026-06-03-five-official-anthropic-claude-code-plugins.md)) and **Context7 + Playwright** ([Five Claude Code plugins - Superpowers, Frontend Design, Playwright, Ralph Loop, Context7](../notes/ai/2026-07-31-five-claude-code-plugins-superpowers-playwright-context7.md)). Playwright is the single most-recommended tool across saves (10 notes). Add the **Karpathy principles** to CLAUDE.md ([Andrej Karpathy's four coding principles as a Claude Code skill](../notes/ai/2026-06-06-andrej-karpathy-skills-claude-md-four-principles.md)), and trim CLAUDE.md with the context-engineering rules ([Six new rules of context engineering for Claude (judgment over rules, progressive disclosure)](../notes/ai/2026-08-06-new-rules-of-context-engineering-claude-5.md)). Everything else is situational; see the tables. Design skills have their own hub: [AI-built web design](ai-built-web-design.md). Token savers: [Claude Code tokens and limits](claude-code-tokens-and-limits.md).

## Compared

The accuracy column comes from each note's review.

**Discovery and setup**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| find-skills + skills audit | find the right skill; check safety before installing | mostly-right | [note](../notes/ai/2026-06-01-find-skills-and-audit-before-installing-claude-skills.md) |
| skills.sh directory | browse ready-made skills (writing, SEO, marketing) | verified | [note](../notes/learning/2026-04-07-claude-skills-two-levels-and-skills-sh.md) |
| dotclaude | one-command .claude folder kit: safety hooks, review agents | verified | [note](../notes/ai/2026-05-12-dotclaude-claude-folder-setup-kit.md) |
| Official Anthropic plugins | commits/PRs, code review, frontend design, feature dev | verified | [note](../notes/ai/2026-06-03-five-official-anthropic-claude-code-plugins.md) |
| Karpathy principles skill | four coding principles for CLAUDE.md | mostly-right | [note](../notes/ai/2026-06-06-andrej-karpathy-skills-claude-md-four-principles.md) |
| Context-engineering rules | how to write CLAUDE.md / skills for Claude 5-era models | verified | [note](../notes/ai/2026-08-06-new-rules-of-context-engineering-claude-5.md) |
| Skill audit vs Anthropic guidance | clean up and fix your own skills | verified | [note](../notes/ai/2026-10-09-auditing-claude-skills-against-anthropic-authoring-guide.md) |
| ccstatusline | status bar with model, context left, cost | verified | [note](../notes/learning/2026-03-30-claude-code-status-bar-ccstatusline.md) |
| November 2026 features | install as app, MCP skills and tasks, Code Mode, /ship, Meetings | mostly-right | [note](../notes/ai/2026-11-27-ten-claude-upgrades-november-2026-roundup.md) |
| Five-tip minimal setup | Opus orchestrates, HTML explanations, verifiers gate "done", two subscriptions, cross-agent review | mostly-right | [note](../notes/ai/2026-11-30-five-tip-claude-setup-model-split-html-explanations-verifiers-two-agents.md) |
| /doctor prompt-audit, /claude-api prompt-audit | find CLAUDE.md, rules and skills the newer models have outgrown; harness-audit for your own agent code | mostly-right | [note](../notes/ai/2026-12-11-prompt-audit-ten-habits-that-make-claude-code-worse.md) |
| /claude-api line for Opus 5.6 | check an API app's prompts against Anthropic's guide | verified | [note](../notes/ai/2026-12-25-update-prompts-for-claude-opus-5-6-with-claude-api-skill.md) |
| /code-review --stack + deny rules (2.1.352) | review stacked branches in one run; move must-never-break rules from CLAUDE.md into deny rules and hooks | verified | [note](../notes/ai/2026-12-18-claude-code-2-1-352-code-review-stack-and-rules-into-settings.md) |

**Plugin and skill lists (overlapping)**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| Superpowers, Frontend Design, Playwright, Ralph Loop, Context7 | general-purpose plugin starter set | mostly-right | [note](../notes/ai/2026-07-31-five-claude-code-plugins-superpowers-playwright-context7.md) |
| Sequential Thinking, Superpowers, Context7, Simplifier | make Claude Code 'less dumb' | verified | [note](../notes/ai/2026-04-09-four-claude-code-plugins-sequential-thinking-superpowers-context7-simplifier.md) |
| Supabase, Vercel, GitHub, Playwright CLIs, GSD, Firecrawl, Excalidraw | CLIs and skills for a full project | mostly-right | [note](../notes/ai/2026-03-11-ten-claude-code-plugins-and-clis-to-try.md) |
| awesome-claude-skills, Superpowers | beginner starter skills | mostly-right | [note](../notes/ai/2026-03-28-five-claude-skills-every-beginner-should-install.md) |
| Five day-one skills | beginner starter skills | mostly-right | [note](../notes/ai/2026-04-06-five-claude-skills-to-install-on-day-one.md) |
| Chief of Staff, Anatomy, Teach, Marketing Psychology, Last 30 Days | less common skills; Teach is good for learning | mostly-right | [note](../notes/ai/2026-10-15-five-lesser-known-claude-skills.md) |
| REA, Ponytail, Humanizer, Onyx, Scrapling, Diagram Design and more | ten repos, one purpose each | mostly-right | [note](../notes/ai/2026-11-03-ten-github-repos-to-power-up-claude.md) |
| wondelai/skills | product and startup books as skills (Mom Test, Lean Startup, Hooked, Lean Analytics) | verified | [note](../notes/ai/2026-12-04-wondelai-skills-product-and-startup-books-as-claude-skills.md) |
| Perplexity, Firecrawl, PostHog, Playwright, Composio | five MCP connectors: live research, scraping, analytics, browser control, many apps at once | verified | [note](../notes/ai/2026-12-18-five-mcp-connectors-perplexity-firecrawl-posthog-playwright-composio.md) |
| Colab MCP | run heavy GPU work in Google Colab from Claude Code | mostly-right | [note](../notes/ai/2026-12-24-google-colab-96gb-gpu-with-gemini-plan-and-colab-mcp.md) |
| Obscura | lightweight headless browser for agents, over MCP | verified | [note](../notes/ai/2026-12-24-obscura-headless-browser-for-ai-agents.md) |

**Workflow skills**

| Item | What it's for | Accuracy | Note |
|---|---|---|---|
| /spec, /build, /review | self-correcting build loop | verified | [note](../notes/ai/2026-06-12-build-self-fixing-loops-spec-build-review-skills.md) |
| /visual-recap | visual PR review you can annotate | mostly-right | [note](../notes/ai/2026-07-02-visual-recap-skill-for-pull-request-reviews.md) |
| The Council | five advisors argue against your decision | verified | [note](../notes/ai/2026-05-22-the-council-claude-skill-five-advisors-against-yes-man-answers.md) |
| HTML for review output | ask for plans as HTML, not long markdown | verified | [note](../notes/ai/2026-05-17-html-instead-of-markdown-for-reviewing-ai-output.md) |
| Stack Diagram | architecture diagram from one sentence | verified | [note](../notes/ai/2026-11-06-stack-diagram-claude-code-skill.md) |
| Modern Web Guidance | stops outdated web code (also Codex, Antigravity) | mostly-right | [note](../notes/ai/2026-11-14-modern-web-guidance-skill-for-ai-coding.md) |
| mobile-agent-testers | plugin: agents test a mobile app on 20 simulated phones | verified | [note](../notes/ai/2026-11-24-mobile-agent-testers-claude-code-agents-test-app-on-20-phones.md) |
| Agent Reach | lets Claude read Reddit, X, YouTube links | verified | [note](../notes/tips/2026-09-30-agent-reach-lets-claude-read-reddit-and-x.md) |
| Remotion + FFmpeg + Whisper | edit a whole video with Claude Code | verified | [note](../notes/ai/2026-10-26-editing-video-with-claude-code-remotion-ffmpeg.md) |
| HyperFrames reel editor | reusable reel editor in Claude desktop | verified | [note](../notes/ai/2026-11-19-ai-reel-editor-in-claude-desktop-hyperframes-ffmpeg-whisper.md) |
| OpenChatCut, OpenFilm, HyperFrames Studio | video editors with a timeline both you and Claude can edit | verified | [note](../notes/ai/2026-12-24-three-free-video-editors-for-claude-openchatcut-openfilm-hyperframes-studio.md) |
| /effects | talking-head overlays | mostly-right | [note](../notes/ai/2026-11-07-claude-code-effects-skill-for-talking-head-video-overlays.md) |
| Signs-of-AI-writing skill | build your own anti-AI-writing skill from Wikipedia (or install Humanizer) | verified | [note](../notes/ai/2026-12-05-anti-ai-writing-skill-from-wikipedia-signs-of-ai-writing.md) |
| Role-research skill | Research mode on your job, saved as a skill and refreshed on a schedule | verified | [note](../notes/ai/2026-11-03-research-your-own-role-then-turn-it-into-a-claude-skill.md) |
| /delete-comment (Matt Pocock) | sort and remove code comments; decisions to ADRs | mostly-right | [note](../notes/ai/2026-12-01-matt-pocock-delete-code-comments-prompt-and-the-catch.md) |
| fast-anything | profile an app; agent ports only the slow functions to Rust, verified by replay | mostly-right | [note](../notes/ai/2026-12-02-fast-anything-port-slow-functions-to-rust-with-a-coding-agent.md) |
| Day Trader skill | 11 trading skills with approval gates and a Time Machine replay (US stocks only, paper by default) | verified | [note](../notes/ai/2026-11-16-day-trader-skill-eleven-claude-skills-time-machine.md) |

## Overlaps and conflicts

- Superpowers and Context7 each appear in 2-3 different lists; Playwright in 11 notes. Repeated recommendation by different creators is a reasonable signal.
- dotclaude and the official plugins both add review agents and safety hooks; pick one approach per project to avoid duplicate hooks.
- "Five skills for beginners" lists are mostly the same pitch; the find-skills route makes them less necessary.
- Humanizer (in the ten-repos note) and the build-your-own Signs-of-AI-writing skill do the same job; install one, not both.
- Third-party skills run with your permissions: audit before installing (see find-skills note; Tencent BrowserSkill and Claude-Flow notes for concrete risks).

## Open gaps

- Many creators withhold their "full setup guide" behind comment-to-DM; those remain gaps in the individual notes.
- Exact install names for some plugins conflict between sources; confirm with `/plugin` before installing.
