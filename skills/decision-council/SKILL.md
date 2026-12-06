---
name: decision-council
description: Pressure-tests product, architecture, pricing, hiring, or career decisions using a five-advisor LLM Council with anonymized peer review and a chairman verdict, and pairs with product/startup book skills from wondelai/skills (Mom Test, Lean Startup, Jobs to Be Done, Sprint, Hooked, Lean Analytics). Use when asking "is this a good idea?", wanting Claude to stop being a yes-man and argue against a plan ("council this", "war room this", "pressure-test this"), or validating a product idea, customer interviews, onboarding, or retention metrics.
---

# Decision Council and Product Validation Frameworks

Single-turn AI advice suffers from sycophancy—ask whether an idea is good and you get support; ask whether it is bad and you get objections. Counter this by running a five-perspective **Decision Council** with blind peer review and a single decisive synthesis, and pair it with proven product-discovery and retention frameworks (`wondelai/skills`) when evaluating app or startup ideas.

## When to use / when not to

**Use when:**
- Making a high-stakes product, architecture, pricing, hiring, or career decision where you need honest pushback.
- Trigger phrases fit: *"council this"*, *"pressure-test this"*, *"stress-test this"*, *"war room this"*, or *"is this a good idea?"*.
- Validating an app or startup idea, planning customer discovery interviews, fixing retention/onboarding, or choosing a North Star metric before writing code.

**Do not use when:**
- Implementing and verifying code against an already-agreed spec—see `spec-build-review-loop`.
- Auditing a pull request diff or cleaning up comments—see `pr-review-and-comments`.
- Evaluating third-party skills for security before installation—see `skill-discovery-vetting`.

## Steps and decision rules

### 1. Choose the right tool for the question

| Question type | Run first | Then optionally apply |
|---|---|---|
| Strategy, architecture, pricing, hiring, career choice | Step 2: 5-Advisor Decision Council | — |
| "Should we build this?" / customer discovery | `mom-test`, `jobs-to-be-done`, `inspired-product` | Decision Council on the riskiest bet |
| Validating MVP assumptions fast | `lean-startup`, `design-sprint` | `lean-analytics` for the One Metric That Matters |
| Retention, onboarding, habit loops | `hooked-ux`, `improve-retention`, `continuous-discovery` | Decision Council on trade-offs |

### 2. Run the Five-Advisor Decision Council

Based on the *LLM Council* skill credited to Ole Lehmann, which adapts Andrej Karpathy's LLM Council method (several answers, anonymous peer review, a chairman synthesis) using five advisor personas instead of different models. The advisor names below come from the source video.

**Option A — Run the council directly (no install needed):**

Give Claude your decision context (goal, constraints, stakes, and what you are leaning toward) using this three-stage protocol:

```text
Run a 5-Advisor Decision Council on the decision below. Do not flatter or hedge.

Stage 1 — Independent Perspectives (treat each persona separately, ideally via subagents):
1. Contrarian: Hunt for fatal flaws, hidden failure modes, and reasons this fails.
2. First Principles: Strip assumptions; ask whether this solves the real underlying problem.
3. Expansionist: Spot asymmetric upside, leverage, or bigger options being overlooked.
4. Outsider: Act with zero insider context to catch curse-of-knowledge blind spots.
5. Executor: Ignore theory; focus strictly on operational feasibility, bottlenecks, and next steps.

Stage 2 — Anonymized Peer Review:
Label the five drafts Response A–E in shuffled order and critique where each reasoning chain
is strongest, weakest, or contradicted by facts.

Stage 3 — Chairman Verdict:
Synthesize: (a) where advisors agree, (b) the sharpest unresolved clashes, (c) top blind spots caught,
(d) ONE clear verdict, and (e) ONE concrete next step to take first.
```

**Option B — Install a community `llm-council` skill:**

Before installing, check the official repo or docs and get the user's OK.

The repo is a single `SKILL.md`. Its README's install route is to ask Claude to install `SKILL.md` from `https://github.com/aiwithremy/claude-skills-llm-council` (or download the file and ask Claude to set it up). Read the file first. Trigger phrases it lists: `"council this"`, `"run the council on [question]"`, `"pressure-test this"`, `"stress-test this"`, `"war room this"`.

### 3. Install targeted product-validation skills (`wondelai/skills`)

`wondelai/skills` (MIT, ~3k stars as of 2026-12-06) packages ~66 product, UX, and startup books as `agentskills.io`-compatible skills. **Install only the plugins or individual skills you need** rather than all 66 at once so session context stays lean.

Before installing, check the official repo or docs and get the user's OK.

**Install by domain plugin in Claude Code:**
```text
/plugin marketplace add wondelai/skills
/plugin install product-strategy@wondelai-skills
/plugin install product-innovation@wondelai-skills
/plugin install ux-design@wondelai-skills
```

**Or install one book skill at a time via `skills.sh`:**
```bash
npx skills add wondelai/skills/mom-test --global
```

**Book-to-skill reference:**

| Book | Skill folder (`wondelai/skills/<folder>`) | Plugin bundle | Best used for |
|---|---|---|---|
| *The Mom Test* | `mom-test` | `product-strategy` | Designing customer interviews without leading questions |
| *Competing Against Luck* | `jobs-to-be-done` | `product-strategy` | Understanding why users actually adopt or switch |
| *Inspired* | `inspired-product` | `product-innovation` | Product discovery before committing engineering time |
| *The Lean Startup* | `lean-startup` | `product-innovation` | Testing core assumptions before full builds |
| *Sprint* | `design-sprint` | `product-innovation` | Prototyping and testing with real users in 5 days |
| *Continuous Discovery Habits* | `continuous-discovery` | `product-innovation` | Turning weekly customer touchpoints into decisions |
| *Lean Analytics* | `lean-analytics` | `product-strategy` | Picking the One Metric That Matters |
| *Hooked* | `hooked-ux` | `ux-design` | Designing ethical trigger-action-reward habit loops |
| *Tiny Habits* (no skill of its own) | `improve-retention` | `ux-design` | Activation, onboarding and retention fixes |

## Options compared

| Option | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| Built-in 5-Advisor prompt | Zero-install adversarial decision review | Quick high-signal pushback without adding external skills | — |
| Community `llm-council` skill | Reusable slash/trigger workflow with subagent personas | Repeatedly running `"council this"` across sessions | [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) |
| `wondelai/skills` bundles | Structured frameworks distilled from product/UX books | Pre-build product validation, interviews, metrics, retention | [wondelai/skills](https://github.com/wondelai/skills) |

## Caveats

- **Which copy is the original (as of 2026-12-06):** the video's DM link was not available. The `aiwithremy/claude-skills-llm-council` README credits Ole Lehmann as the builder, but it is not confirmed that this account is his; other copies exist (for example `tenfoldmarc/llm-council-skill`). Always read `SKILL.md` before installing, because a skill becomes instructions your agent follows.
- **Token cost of parallel advisors:** Spawning five subagent advisors plus peer review uses significantly more tokens than a single critical prompt; save the full council for high-stakes choices and use simpler adversarial prompting for minor decisions.
- **Context bloat from bulk installs (as of 2026-12-06):** Avoid `npx skills add wondelai/skills --all --global` unless needed; loading ~66 skill descriptions crowds every session's context window.

## Credits

- The Council / LLM Council skill: video by @tafdydy.pro.ai (https://www.instagram.com/reel/DYpiAIFoF7z/); community repo: [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) (crediting Ole Lehmann and Andrej Karpathy).
- Product and startup book skills: video by @joanna.stoffregen (https://www.instagram.com/reel/DghmI2utNeX/); repo: [wondelai/skills](https://github.com/wondelai/skills).
