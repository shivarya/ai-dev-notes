---
title: Five security documents to write before vibe coding (or commissioning) an app
summary: A checklist of five documents to have before an AI-built or contractor-built app handles real users - input and secrets rules, login rules, data rules, a threat map with a pen test, and a launch checklist.
tags: [security, vibe-coding, app-security, threat-modeling, authentication, privacy, launch-checklist]
source_url: https://www.instagram.com/reel/DgLVi-ktoRQ/
author: "@michaelpkocher"
posted: 2026-11-25
use_when: building an app with Claude Code or another AI that will hold real user or client data; hiring someone to build an app; before launching an app with logins; writing a security section in a spec or CLAUDE.md
accuracy: verified
reviewed: 2026-11-29
---

## TL;DR
Michael Kocher says not to vibe code an app, or let someone build one for your business, without five documents: security rules, login rules, data rules, a threat map that has been penetration tested, and a launch checklist proving the protections exist. The questions to ask a builder for each are gated behind "comment SECURITY"; the five headings are the usable part.

## Key points
1. **Security rules:** how the app handles what people type in (input handling) and how passwords and keys stay out of the code.
2. **Login rules:** who can sign in, how long sessions last, and what each person can see once in (roles and permissions).
3. **Data rules:** what client information is kept, how it is processed and when it is deleted. Requirements vary by country.
4. **Threat map:** where someone could break in, planned before real clients use the app, and penetration tested.
5. **Launch checklist:** proof that each protection was actually built before launch.

## Details
**How to apply**
- Write each as a short markdown file in the repo (for example `docs/security/`), and point Claude Code at them in CLAUDE.md so generated code follows them.
- Before launch, ask Claude to go through the code against each document and list gaps, then fix them one by one.

## Filled in from research
- The comments contained nothing useful (two one-word replies); the question list is DM-only and was not pursued.
- Public frameworks that cover the same five areas:
  - **OWASP ASVS** (Application Security Verification Standard), a checklist of security requirements for input handling, authentication, sessions, access control and data protection: [owasp.org/www-project-application-security-verification-standard](https://owasp.org/www-project-application-security-verification-standard/)
  - **OWASP Threat Modeling Cheat Sheet** for the threat map: [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- Related: [Twenty things to have Claude check before a site goes live](2026-11-26-twenty-item-website-launch-checklist-with-claude-code-prompt.md) covers the non-security launch items.
