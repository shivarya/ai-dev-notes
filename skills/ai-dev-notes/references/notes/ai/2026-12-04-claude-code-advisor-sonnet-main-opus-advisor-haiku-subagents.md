---
title: Claude Code model split - Sonnet as main model, Opus as advisor, Haiku for subagents
summary: Set Sonnet as the main model, turn on the experimental advisor tool with /advisor opus so Opus is consulted only on hard moments, and send subagents to Haiku with CLAUDE_CODE_SUBAGENT_MODEL, to stretch plan limits.
tags: [claude-code, advisor, models, opus, sonnet, haiku, subagents, tokens, usage-limits, settings]
source_url: https://www.instagram.com/reel/Dgis35ShrZf/
author: "@studyingwithjake"
posted: 2026-12-04
use_when: hitting Claude Code usage limits; choosing which model to run in Claude Code; configuring subagent models or the advisor tool; running long sessions on Opus
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
The reel says running Opus for everything burns tokens, and that Anthropic's "advisor" setup cuts usage by 50%. Setup: Sonnet writes and runs the code, Opus is only consulted on hard parts (plans, recurring errors, final checks), and subagents doing searches and web reads run on Haiku. The official docs confirm the commands but not the 50% figure.

## Key points
1. Main model: `/model sonnet`. Sonnet now writes and runs the code.
2. Advisor: `/advisor opus`. Opus stops touching the code and only steps in on the plan, an error that keeps coming back, or checking the finished work.
3. Subagents: set the Claude Code subagent model to Haiku in settings, so file searches and web reads run on the cheapest model.
4. Claimed result: Opus only runs where it matters, and limits last "way longer"; the full guide is gated behind "comment TOKENS".

## Details
**Commands and settings**
- `/model sonnet`
- `/advisor opus` (or `/advisor` for a picker, `/advisor off` to stop); saved as `"advisorModel": "opus"` in user settings; one-off: `claude --advisor opus`
- Subagent model: environment variable `CLAUDE_CODE_SUBAGENT_MODEL=haiku`, for example in the `env` block of `settings.json`

**Caveats**
- The advisor tool is experimental and needs the Anthropic API or a Claude plan; it is not available on Bedrock, Google Cloud Agent Platform or Microsoft Foundry.
- Commenters dispute the savings: Sonnet may produce more tokens per task, and turning on the advisor shows a footnote that it "may use more tokens".

## Filled in from research
From the official docs ([Advisor](https://code.claude.com/docs/en/advisor), [Model configuration](https://code.claude.com/docs/en/model-config)):
- **When Opus is consulted:** Claude decides, not you. The main model tends to call the advisor before committing to an approach, when an error keeps recurring, and before declaring a task done. You can prompt it ("consult the advisor before you continue"), but there is no setting to force or cap calls. An "Advising" line appears in the transcript.
- **Cost:** each advisor call uses tokens at the advisor model's rates on top of the main model's. The docs say pairing a faster main model with a stronger advisor "typically costs less" than running the stronger model throughout, but give no percentage. The "50%" in the reel is not from Anthropic.
- **Pairing rule:** the advisor must rank at or above the main model (Opus 5.5 is a valid advisor for Sonnet 5.5; a weaker advisor is not attached). Subagents inherit the advisor and apply the same check.
- **Subagents:** `CLAUDE_CODE_SUBAGENT_MODEL` sets the default model for subagents that are not given one another way. A subagent definition's own `model:` field (including `inherit`) wins unless you also set `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`.
- **Alternative:** the `opusplan` model alias uses Opus in plan mode and switches to Sonnet for execution. The docs point to the advisor instead when you want Claude to decide mid-task.
- **Background:** the advisor tool first appeared on the developer platform in November 2026; see [Ten Claude upgrades, November 2026](2026-11-27-ten-claude-upgrades-november-2026-roundup.md).

## Review 2026-12-06
- "Cuts usage by 50%" is not an Anthropic figure; the docs only say a faster main model plus a stronger advisor "typically costs less" than the stronger model throughout, and each advisor call is billed at the advisor's rates on top. Source: [Claude Code docs - Advisor](https://code.claude.com/docs/en/advisor).
- Opus does not "only jump in" on a fixed set of moments: the main model decides when to consult it. Same source.
