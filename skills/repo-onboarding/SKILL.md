---
name: repo-onboarding
description: Maps an unfamiliar public GitHub repository before cloning it, using Google Code Wiki's generated architecture overview, class and sequence diagrams, and grounded Gemini chat. Use when the user asks to "understand this repo", "explain how this codebase works", wants an overview of an open-source project's architecture or request flow, is evaluating a dependency before adopting it, or is onboarding to a new codebase. For studying a topic or learning a programming language, see study-workflows; for parsing documents into a RAG pipeline, see rag-document-pipeline.
---

# Repo Onboarding with Google Code Wiki

Reading every file of an unfamiliar repository is slow. Google Code Wiki generates a browsable wiki for public GitHub repos, with architecture and sequence diagrams that link to source and a chat agent grounded in that wiki. The outcome is a map of the codebase (entry points, main components, request flow) before you clone it or decide to depend on it.

## When to use / when not to

**Use when:**
- Onboarding to an unfamiliar public GitHub repo.
- Evaluating an open-source dependency before adopting it.
- You want a high-level map to guide a later, local deep dive.

**Do not use when:**
- The code is already checked out locally and you want file-level edits or debugging: work in the repo with your coding agent directly.
- The repo is private and you have no access to the Code Wiki Gemini CLI extension (see Caveats).

## Steps

1. Open [codewiki.google](https://codewiki.google) and search for the repo, or go straight to it:
   ```text
   https://codewiki.google/github.com/<owner>/<repo>
   ```
2. Read the generated overview first, then the architecture, class and sequence diagrams. Sections link to the source files and definitions and are regenerated after new commits.
3. Ask targeted questions in the built-in Gemini chat, which is grounded in the repo wiki, for example:
   ```text
   What does <function> do, and who calls it?
   How does a request flow from the entrypoint to storage?
   Which modules would I touch to add <feature>?
   ```
4. Note the entry points and key files it names, then clone the repo and confirm them in the real code before relying on them.
5. For private repositories, check `codewiki.google` for the access status of the **Code Wiki Gemini CLI extension** (announced behind an early-access waitlist).

## Caveats

- **Preview (as of 2026-12-06):** `codewiki.google` is a public preview for public repos; private-repo support via the Gemini CLI extension launched behind a waitlist.
- Treat generated docs as an entry map, not an authoritative spec; confirm in the source.
- The source video's claims of "1.4 million lines" and "short videos explaining code ideas" are not confirmed by Google's announcement.

## Credits

- Google Code Wiki: video by `@nick_saraev` (https://www.instagram.com/reel/DRrzloXD26X/); docs: [codewiki.google](https://codewiki.google), [Google Developers Blog](https://developers.googleblog.com/introducing-code-wiki-accelerating-your-code-understanding/)
