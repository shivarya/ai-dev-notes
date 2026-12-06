---
name: browser-mobile-qa
description: Connects coding agents to the user's existing logged-in Chrome or Edge with human captcha handoff (Tencent BrowserSkill, bsk CLI), and runs parallel exploratory QA of mobile apps and mobile websites with Claude Code persona testers on GitHub Actions emulators (mobile-agent-testers). Use when an agent hits a login wall or captcha in Playwright, the user says "use my logged-in browser", or asks to test a Flutter, React Native, Expo, Kotlin or Swift app or a website on many phones, screen sizes, languages or large text sizes without writing E2E scripts. For pre-launch site checklists, DNS and security docs, see website-launch-security.
---

# Browser Automation on Logged-In Sessions and Parallel Mobile QA

Choose the right browser or device harness for the job: drive an already authenticated desktop browser with human-in-the-loop captcha handoff using **Tencent BrowserSkill**, or dispatch up to 20 parallel Claude Code testers across simulated phones and mobile browsers on GitHub Actions using **`mobile-agent-testers`**.

## When to use / when not to

**Use when:**
- Automating a web workflow that sits behind login walls, MFA, or captchas where a clean Playwright instance gets blocked.
- Exploratory-testing a mobile app (Flutter, React Native, Expo, Kotlin, Swift, Kotlin Multiplatform, Capacitor, .NET MAUI) or mobile website across multiple languages, screen sizes, and font-scale accessibility settings.

**Do not use when:**
- Running deterministic, unauthenticated local browser checks for UI polish—standard Playwright is safer and isolates cookies.
- Checking pre-launch SEO, DNS, or static site checklists—see `website-launch-security`.

## Decision rules

- Need clean, repeatable, unauthenticated UI checks → use standard **Playwright** (fresh isolated Chromium context; zero cookie exposure).
- Need an active signed-in session with human captcha/confirmation handoff → use **Tencent BrowserSkill (`bsk`)** (Option A).
- Need unscripted exploratory QA across mobile devices, locales, or accessibility text sizes → use **`mobile-agent-testers`** (Option B).

## Steps

Before installing, check the official repo or docs and get the user's OK.

### Option A: Drive a logged-in desktop browser with Tencent BrowserSkill

Because `bsk` acts with your real browser cookies, **isolate risk first**: create a dedicated browser profile holding only the accounts needed for the task, keep banking/email/admin panels signed out, and keep extension confirmation prompts enabled. Review the install script before running it.

1. **Install the `bsk` CLI** from [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill):
   ```bash
   # macOS / Linux (adds binary to ~/.local/bin)
   curl -fsSL https://raw.githubusercontent.com/Tencent/BrowserSkill/main/install.sh | sh
   ```
   ```powershell
   # Windows PowerShell
   irm https://raw.githubusercontent.com/Tencent/BrowserSkill/main/install.ps1 | iex
   ```
2. **Install the companion browser extension:** use the Chrome Web Store or Edge Add-ons links in the repo README (Chromium 125 or later) and enable the connection. Optional local pairing: run `bsk daemon pair` and paste the link into the extension's connection settings. Loading an unpacked build from source is a developer path; prefer the store build.
3. **Wire the skill into your coding agent and verify:**
   ```bash
   bsk install-skill --list   # inspect supported targets
   bsk install-skill          # interactive picker (Claude Code, Cursor, Codex, etc.)
   bsk doctor                 # confirm CLI, local daemon, and extension pairing
   ```
   Then confirm the extension shows **Connected** and start a new agent session to check it can see the `browser-skill` skill; a passing `bsk doctor` alone does not prove the skill is discovered.
4. **Watch the Agent Window** during execution and handle any captchas or confirmation prompts it hands back to you.

### Option B: Run parallel mobile or mobile-web QA with `mobile-agent-testers`

1. **Install via Claude Code plugin** (or clone the GitHub template directly):
   ```text
   /plugin marketplace add pierridotite/mobile-agent-testers
   /plugin install mobile-agent-testers@mobile-agent-testers
   ```
   Manual template setup (runs `setup.sh` on macOS/Linux or `.\setup.ps1` on Windows to configure keys and Claude tokens):
   ```bash
   gh repo create my-testers --public --template pierridotite/mobile-agent-testers --clone
   cd my-testers && ./setup.sh
   ```
2. **Run a mobile app test matrix** (defaults to 2 Android + 2 iOS demo testers if no flags are passed):
   ```bash
   gh workflow run agent-testers.yml \
     -f source_repo=you/app \
     -f app_id=com.you.app \
     -f android_personas=anna,malik \
     -f ios_personas=clara,jonas
   ```
   Persona inputs accept `all` or `none`; use `app_dir` for monorepos. On Android, add `-f replay_path=true` to replay a tester's path on the same phone without a model (paths compile to Maestro flows; early draft). All inputs: `docs/configuration.md` in the repo.
3. **Test a website on mobile browsers (no native build needed):** pass `-f web_url=https://... -f web_personas=tom,amelie` (web personas such as `tom` = iPhone SE Safari/WebKit, `amelie` = Pixel 7 Chrome/Chromium; see `personas.json`). Web runs use free Linux runners.
4. **Collect and decrypt results locally:**
   ```bash
   bash scripts/collect.sh <run_id>
   ```
   Review the grouped bug report and numbered screenshots written to `runs/<id>/SUMMARY.md`.

## Options compared

| Tool | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| **Playwright** | Deterministic browser tests in a fresh Chromium/WebKit context | Unauthenticated flows, CI regression checks, local UI verification | [playwright.dev](https://playwright.dev/) |
| **Tencent BrowserSkill (`bsk`)** | Connects coding agents to your existing logged-in Chrome/Edge via an Agent Window | Authenticated sites needing existing cookies and human captcha/confirm handoff | [github.com/Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) |
| **`mobile-agent-testers`** | Parallel Claude Code persona testers on GitHub Actions emulators and Playwright mobile web | Exploratory QA across iOS, Android, and mobile web devices, languages, and text sizes | [github.com/pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) |

## Caveats

- **Prompt-injection exposure (BrowserSkill):** Indirect prompt injection hidden in web pages can steer an agent operating inside an authenticated browser session. Never attach `bsk` to a primary profile logged into banking, personal email, or production admin consoles.
- **BrowserSkill maturity:** still pre-1.0 and fast-moving (latest CLI release `cli-v0.6.0` as of 2026-12-06); its Chrome Web Store listing was shown as unavailable in Sept 2026. Keep CLI, daemon and extension on matching releases and check the repo before use.
- **Agent Window is not a sandbox:** per the README it shares the chosen profile's logins, so the agent acts with every permission those sites grant. Keep the "confirm before borrowing tabs" setting on.
- **`mobile-agent-testers` runner and model costs:** As of 2026-11-29, GitHub Actions runners are free on public repos, while private repos bill macOS (iOS Simulator) runners at **10×** Actions minutes. Model usage runs roughly **$0.15–$0.55 per phone** via a Claude subscription or Anthropic-compatible API.

## Credits

- Tencent BrowserSkill workflow and security caveats: video by `@remoteree` (https://www.instagram.com/reel/DdmEc41hn_T/); repo: [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill)
- Parallel mobile QA agents on GitHub Actions: video by `@aiwithbibek` (https://www.instagram.com/reel/DgH_qkHBwh3/); repo: [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
