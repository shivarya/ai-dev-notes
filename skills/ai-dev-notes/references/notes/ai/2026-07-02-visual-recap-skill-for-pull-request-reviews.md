---
title: Visual recap for PR reviews (the /visual-recap skill)
summary: Steve Sewell shows an open-source skill and GitHub Action that turns a pull request into an interactive visual recap you can annotate and send comments from to a human or a coding agent.
tags: [code-review, pull-requests, claude-code, skills, github-actions, agents, builder-io]
source_url: https://www.instagram.com/reel/DaTDKOGhCTc/
author: "@steve8708"
posted: 2026-07-02
use_when: reviewing pull requests or AI-generated code changes; setting up PR automation with GitHub Actions; wanting to understand architecture or data flow of a diff without reading every line
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Instead of reading raw diffs, the creator reviews a generated visual page for the PR: a schema table, an API endpoint shown like a developer would use it, and key code with annotations. You can click anything to comment and route that comment to a human reviewer or to a coding agent. It is automatic via a GitHub Action, open source and free, built with a "visual recap" skill he made.

## Key points
- The example PR adds a webhook-logs UI, a table schema and a new API endpoint; the recap shows the data model fields (marked added) and the internal read API with request/response formats and error codes.
- Important code is called out with annotations.
- **Commenting:** click an item or select text, choose "Agent" or "Human", type the comment. Agent comments get inline replies and can continue in a side chat; changes (e.g. "make this an int, not a string") can be sent to the coding agent or posted as PR comments for a human.
- **Positioning:** not a replacement for code-level review, but makes architecture and data flows much easier to understand than parsing code mentally.
- **Automation:** install the GitHub Action; it uses your choice of model and harness and posts a recap to every PR with an overview snapshot and a click-through to the full version.
- Open source and free; the creator asks for feedback and says he is improving it quickly.

## Details
**Tools & links mentioned**
- `/visual-recap` skill (the slash command in the title)
- A GitHub Action that posts recaps on PRs
- Coding agents / harnesses of your choice

**How to apply**
- Install the skill (see research below), run it on a PR or diff, or add the GitHub Action to get recaps on every PR.

## Filled in from research
- A "visual-recap" skill from Builder.io describes a change that has already been made, at a higher level than line-by-line review, using blocks such as data-model, api-endpoint, file-tree and diagram. Install command listed on skills.sh: `npx skills add https://github.com/builderio/skills --skill visual-recap`. Source: https://www.skills.sh/builderio/skills/visual-recap
- A search result for the same skill says a GitHub Action can generate the recap from a PR diff automatically, and that the skill lives in the BuilderIO agent-native repo: https://tessl.io/registry/skills/github/BuilderIO/agent-native/visual-recap
- Note: the creator's name did not appear on those pages, so I cannot confirm they are the same project he built. Many unrelated skills share the name "visual-recap". Check the repo before installing. Action setup instructions were not found.

## Review 2026-11-27
- Gap filled: the skill is in Builder.io's own repo, [BuilderIO/skills](https://github.com/BuilderIO/skills/tree/main/skills/visual-recap) (MIT).
- The recap is an MDX document, viewed in the free, open-source Agent-Native plans app (plan.agent-native.com, source [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native)). A local-files mode keeps everything on your machine, with no sharing.
- To install the skill with the GitHub Action: `npx @agent-native/skills@latest add --skill visual-recap --with-github-action`. For the skill alone, the plain `npx skills add` copy also works. Source: [BuilderIO/skills README](https://github.com/BuilderIO/skills)
