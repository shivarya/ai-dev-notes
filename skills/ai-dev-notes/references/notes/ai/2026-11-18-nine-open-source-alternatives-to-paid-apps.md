---
title: Nine paid apps and their free open-source alternatives on GitHub
summary: A list pairing nine subscription apps (Higgsfield, ElevenLabs, Semrush, Notion, Wispr Flow, Asana, Calendly, Intercom, Loom) with open-source replacements, with the catch that two still need paid API keys.
tags: [open-source, self-hosting, alternatives, chatterbox, appflowy, handy, plane, cal-com, chatwoot, cap, openseo]
source_url: https://www.instagram.com/reel/Df5EOoEsgzf/
author: "@louis_rlee"
posted: 2026-11-18
use_when: about to pay for a SaaS tool (voice cloning, dictation, notes, project management, scheduling, support chat, screen recording, SEO); looking for something to self-host; wanting offline dictation or local voice cloning
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
Louis Raillé lists nine apps people pay for monthly and a free, open-source version of each on GitHub. The catch he gives: OpenSEO needs a paid data API and Open Higgsfield needs your own paid model key.

## Key points
| Paid app | Open-source alternative | Note from the reel |
|---|---|---|
| Higgsfield (images/video) | Open Higgsfield | needs your own paid key |
| ElevenLabs (voice) | Chatterbox | clones a voice from a few seconds; in its creator's blind test more than 6 in 10 listeners preferred it |
| Semrush (SEO) | OpenSEO | needs a paid data API |
| Notion | AppFlowy | 79,000 stars |
| Wispr Flow (dictation) | Handy | works offline |
| Asana | Plane | |
| Calendly | Cal.com | |
| Intercom | Chatwoot | |
| Loom | Cap | |

## Details
The 9 links are DM-only ("comment GITHUB"); the comments file had no comments. Repos below were looked up.

## Filled in from research
- **Open Higgsfield:** main project appears to be Anil-matcha/Open-Higgsfield-AI, a self-hosted image/video studio front end (MIT) that generates through paid API keys ([docs](https://www.mintlify.com/Anil-matcha/Open-Higgsfield-AI/introduction)). Many forks share the name; Higgsfield's own help centre says Higgsfield itself is not open source ([Higgsfield help](https://higgsfield.ai/creator-hub/help-center/getting-started/official-higgsfield-platforms)).
- **OpenSEO:** [every-app/open-seo](https://github.com/every-app/open-seo), MIT; keyword research, rank tracking, backlinks, site audits, plus an MCP server. Uses DataForSEO's API with your own key, pay per use; self-host with Docker.
- **Handy:** [cjpais/Handy](https://github.com/cjpais/Handy), MIT; press a shortcut, speak, text is pasted into the focused field; runs locally with Whisper or Parakeet V3; Tauri app ([Better Stack guide](https://betterstack.com/community/guides/ai/handy-offline/)).
- **Cap:** [CapSoftware/Cap](https://github.com/CapSoftware/Cap), "open source Loom alternative"; README says public beta for macOS and web, Windows/Linux in development (other listings say Windows exists); self-hostable with Docker.
- Note: the other four are long-established projects whose official repos are, from general knowledge (not re-checked this run): Chatterbox by Resemble AI (`resemble-ai/chatterbox`), AppFlowy (`AppFlowy-IO/AppFlowy`), Plane (`makeplane/plane`), Cal.com (`calcom/cal.com`) and Chatwoot (`chatwoot/chatwoot`).

## Review 2026-11-27
- **Open Higgsfield:** `Anil-matcha/Open-Higgsfield-AI` has been renamed to [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI); it generates through MuAPI, a paid API.
- **Cal.com:** the open-source repo is now [calcom/cal.diy](https://github.com/calcom/cal.diy), a community edition that the README recommends only for personal, non-production self-hosting; Cal.com itself is the commercial product.
- **Cap:** the README now lists native desktop apps for macOS, Windows and Linux. Source: [CapSoftware/Cap](https://github.com/CapSoftware/Cap).
- The Chatterbox, AppFlowy, Plane and Chatwoot repos were checked and are active.
