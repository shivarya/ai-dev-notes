---
title: Claude Code simple mode - removing system prompts as an ablation test
summary: Boris Cherny says an undocumented Claude Code simple mode strips all system and tool prompts, and the model is slightly smarter without them, though you still want some prompts when using it as a product.
tags: [claude-code, system-prompt, prompting, ablation, boris-cherny]
source_url: https://www.instagram.com/reel/DcMSk7Rxcdu/
author: "@foundedceo"
posted: 2026-08-18
use_when: writing a custom system prompt or agent instructions; deciding how much prompting an agent needs; experimenting with Claude Code launch flags
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Clip from a YC Startup School 2026 talk by Claude Code's creator, Boris Cherny. You can set your own system prompt with a flag, and an undocumented "simple" mode deletes all system prompts including the tool ones. Anthropic uses it as an ablation to test whether a prompt helps, and finds the model a bit more intelligent without them.

## Key points
- Running Claude Code with `--system-prompt` lets you set whatever system prompt you want.
- Simple mode: described as an environment variable set to 1 ("simple equals one") before running `claude`; it removes all system prompts, including those inside tools.
- The team uses it as an ablation: is a given prompt actually useful?
- Finding: the model is "a little bit more intelligent" without these prompts.
- Caveat from the speaker: as a product you still want some prompts, because they help the product and model behave the way a person using it would expect.
- Caption's takeaway: more instructions do not always mean more intelligence; extra instructions can constrain the model, so give enough context for reliability without burying its capabilities.

## Details
**Tools & links mentioned**: Claude Code, `--system-prompt` flag, the simple-mode env var (name is garbled in the transcript).

**How to apply**: when your own agent or CLAUDE.md feels over-specified, test with a stripped-down prompt and compare. Treat it as an experiment, not a daily setup.

## Filled in from research
- Community write-ups say the variable is `CLAUDE_CODE_SIMPLE=1`, collapsing the prompt to a few lines; a GitHub issue quotes the official docs listing a different `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` (shorter prompt, abbreviated tool descriptions). Names and behaviour may have changed, so check current docs. Sources: [bnext summary of the talk](https://www.bnext.com.tw/article/91670/claude-code-prompt-reduction-agent-verification), [claudeissues.com](https://claudeissues.com/issue/63291-docs-model-configuration-docs-omit-lean-system-prompt-default-scope-and-model-ex), [the-ai-corner](https://the-ai-corner.com/p/claude-code-playbook-boris-cherny).

## Review 2026-11-27
- Both variables are now in the official docs, so this is no longer an undocumented mode. `CLAUDE_CODE_SIMPLE=1` runs Claude Code with a minimal system prompt and only the Bash, file read and file edit tools, and is equivalent to the `--bare` flag. It does **not** read OAuth tokens or keychain credentials, so it needs `ANTHROPIC_API_KEY` (or an `apiKeyHelper`): it will not run on a Pro/Max login alone. `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` is separate. It switches to a shorter system prompt with abbreviated tool descriptions and keeps all tools, hooks, MCP servers and CLAUDE.md. Newer models already use the short prompt by default. Source: [Claude Code environment variables](https://code.claude.com/docs/en/env-vars)
