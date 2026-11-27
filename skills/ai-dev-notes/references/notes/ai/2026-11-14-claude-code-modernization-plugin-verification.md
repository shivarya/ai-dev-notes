---
title: Claude's code modernization plugin and how it proves the rewrite
summary: An official Claude plugin for migrating legacy code that verifies the result with script-checkable evidence, including a deliberate "canary" break to prove the tests can fail.
tags: [claude-code, plugins, legacy-code, code-migration, testing, verification]
source_url: https://www.instagram.com/reel/Dfu0Zi7JVAS/
author: "@therobertta"
posted: 2026-11-14
use_when: migrating or rewriting legacy code; needing proof that a rewrite behaves like the original; designing verification for AI-written code
accuracy: verified
reviewed: 2026-11-27
---

## TL;DR
The `claude-plugins-official` repo has a `code-modernization` plugin: point Claude at a legacy codebase and it produces an understanding of the code, a plan you approve, the modernized code, and proof that the new code behaves like the old. The creator's point is that the proof step is the valuable part, because it relies on evidence a script can check rather than the model's own judgement.

## Key points
- **Why it matters:** modernization "fails quietly" — the new code passes the tests someone wrote and differs on inputs nobody thought of.
- **Four outputs:** (1) what the legacy code is and does, (2) a plan you approve, (3) the modernized code, (4) proof of equivalent behaviour.
- **Old vs new on the same inputs:** where the legacy code can still run, both versions run on identical inputs and a script compares the output byte for byte. Per the README shown on screen, only fields that must vary (timestamps, generated ids) are masked, floats can be compared within a declared tolerance, and every masked field is listed.
- **Invented edge cases:** it generates at least 10 new inputs — boundaries, empty, huge, unusual order, malformed records — and compares again, so a suite that only passes on cases the model chose gets caught. You can ask for exact behaviour, quirks included.
- **Tests that can fail (the canary):** it deliberately breaks one line and checks the tests turn red. The comparison itself is also checked by changing one byte of an output.
- **Clean re-run:** per the README on screen, a `modernize-verify` step runs after the build, ideally in a fresh session; build output is deleted, the full suite re-runs, and counts come from the test runner's own result files. A run that executed or skipped no tests counts as a failure.
- Every critical rule is backed by a test that actually ran.

## Details
**Tools & links mentioned**
- Repo path shown on screen: `claude-plugins-official / plugins / code-modernization` (README.md)
- Step named on screen: `modernize-verify`

**How to apply**
- Worth trying before a legacy rewrite or migration, especially where the old system can still be executed so outputs can be diffed.
- The verification ideas work without the plugin too: byte-compare old and new on shared inputs, add generated edge-case inputs, and break one line on purpose to confirm the suite goes red.

Note: the reel is a walkthrough of the README, not a demo of a real migration, so there is no evidence here of how well it performs on a large codebase.
