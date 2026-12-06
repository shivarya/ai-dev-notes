# ai-dev-notes

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE) ![Notes](https://img.shields.io/badge/notes-146-blue) ![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange) ![Updated](https://img.shields.io/badge/reviewed-2026--12--06-green)

Reviewed notes on AI and developer tools: Claude Code skills and plugins, agent workflows, AI-built web design, local LLMs, RAG, and developer learning material. They are packaged as a **Claude Code skill**, so Claude can look things up while you work.

Each note summarises a short public video from a creator and links back to it. Every note was then checked against primary sources such as the official repo, docs or maker's page. Only notes that held up and are worth using are here.

**146 notes** (88 ai, 47 learning, 11 tips) and **6 topic hubs**. Last reviewed 2026-12-06.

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
