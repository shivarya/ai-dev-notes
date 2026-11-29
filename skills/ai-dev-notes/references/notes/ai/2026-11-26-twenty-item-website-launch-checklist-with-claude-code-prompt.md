---
title: Twenty things to have Claude check before a website goes live, with a ready prompt
summary: A 20-item pre-launch checklist (legal pages, secrets, HTTPS, SEO tags, images, accessibility, 404, forms, analytics) and a Claude Code prompt that marks each pass or fail and fixes the fails one at a time.
tags: [claude-code, website-launch, checklist, seo, accessibility, prompts, web-development]
source_url: https://www.instagram.com/reel/DgNjBzrBaBo/
author: "@caleb_henry01"
posted: 2026-11-26
use_when: about to launch or relaunch a website or landing page; finishing a site built with Claude Code; asked what a site needs before going live
accuracy: verified
reviewed: 2026-11-29
---

## TL;DR
Caleb Henry lists 20 things a site should have before launch and gives one Claude Code prompt that audits the project against the list, shows where each item passes or fails in the code, and fixes the failures one at a time, asking before visual changes.

## Key points
The 20 items:
1. Privacy policy page
2. Terms page
3. API keys off the front end
4. Force HTTPS
5. Cookie banner (if you need one)
6. Meta title and description on every page
7. Social preview image
8. Favicon
9. Sitemap and robots.txt
10. Alt text on every image
11. Compress images
12. Check load speed
13. Fix colour contrast
14. Test on mobile
15. Custom 404 page
16. Fix broken links
17. Form validation
18. Spam protection on forms
19. Analytics
20. One clear call to action per page

## Details
**Prompt (from the caption, run from the project folder):**
> "Go through my site against this launch checklist: [paste the 20]. For each one, tell me pass or fail and show me where in the code. Then fix the fails one at a time and ask me before anything that changes how the site looks."

**How to apply**
- Paste the list into the placeholder. Items 12-14 (speed, contrast, mobile) are easier to verify if Claude can run a browser check (for example Playwright or Lighthouse) rather than reading code alone.

Note: item 5 depends on where your users are and what you track; the list does not explain when a banner is needed.

Related: [Three things to set up after buying a domain (app subdomain, email subdomains, sitemap)](2026-10-22-three-things-to-set-up-after-buying-a-domain.md) and [Five security documents to write before vibe coding an app](2026-11-25-five-security-documents-before-vibe-coding-an-app.md).
