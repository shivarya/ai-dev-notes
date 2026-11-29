---
title: mobile-agent-testers - 20 Claude Code agents test your mobile app on 20 simulated phones on GitHub Actions
summary: An open-source GitHub template where each Claude Code agent drives its own iOS Simulator or Android emulator as a persona (language, text size, device) and files a bug report with screenshots; free runners on public repos, about $0.15-0.55 of model use per phone.
tags: [claude-code, mobile-testing, qa, github-actions, ios, android, flutter, react-native, plugin, github-repo]
source_url: https://www.instagram.com/reel/DgH_qkHBwh3/
author: "@aiwithbibek"
posted: 2026-11-24
use_when: testing a mobile app (Flutter, React Native, Expo, Kotlin, Swift) before release; checking an app on small screens, large text sizes or other languages; reproducing a bug across many devices; testing a website on phones
accuracy: verified
reviewed: 2026-11-29
---

## TL;DR
mobile-agent-testers runs up to 20 Claude Code agents in parallel, each with its own iOS Simulator or Android emulator on GitHub's runners. Each plays a persona (for example an iPhone SE in Swedish at the largest text size), uses your app like a new user, and writes a bug report with numbered screenshots. No test scripts to write; you pay only for the model.

## Key points
- **Personas:** device, language and accessibility settings, such as iPhone SE in Swedish at the largest text size, Pixel 7 at 200%, iPad in German.
- **Other uses:** point every agent at one feature, reproduce a bug on every phone, or compare two versions.
- **Frameworks:** Flutter, React Native, Expo, native Kotlin and Swift, and more.
- **Result claimed:** on LocalSend (about 100k stars), a 20-phone run found 46 distinct bugs in 69 minutes.
- **Cost:** about $0.15-0.55 per phone in model use, via a Claude subscription or API key. GitHub's runners are free only on public repos.

## Details
**Tools & links mentioned**
- Repo: https://github.com/pierridotite/mobile-agent-testers

## Filled in from research
From the [README](https://github.com/pierridotite/mobile-agent-testers) (2.7k stars, MIT, pushed 28 Nov 2026):
- **Quick start:**
  ```bash
  gh repo create my-testers --public --template pierridotite/mobile-agent-testers --clone
  cd my-testers && ./setup.sh           # Windows: .\setup.ps1
  gh workflow run agent-testers.yml     # demo: 2 Android + 2 iOS testers, ~20 min
  bash scripts/collect.sh <run id>      # writes runs/<id>/SUMMARY.md
  ```
- **On your own app:** `gh workflow run agent-testers.yml -f source_repo=you/app -f app_id=com.you.app -f android_personas=anna,malik -f ios_personas=clara,jonas`
- **As a Claude Code plugin:** `/plugin marketplace add pierridotite/mobile-agent-testers`, then `/plugin install mobile-agent-testers@mobile-agent-testers`.
- **Six uses:** explore like new users (default), run one feature end to end, reproduce a bug report, improvement report, compare two versions, test a website on phones (free Linux runners).
- **LocalSend run confirmed:** 20 phones (10 Android, 10 iOS, 14 languages), 46 bugs, 69 minutes, $4.62 of model use; one blocker (cannot send a text message on an iPhone SE in Swedish at the largest text size). Frameworks also include Kotlin Multiplatform, Capacitor and .NET MAUI.
- Other models work through any Anthropic-compatible API (Haiku, OpenRouter, DeepSeek and others). Android bug paths can be replayed without a model as Maestro flows.
- Caveat from the README: on a private repo, GitHub counts each macOS minute ten times, so iOS runs cost Actions minutes there.
