---
name: anti-ai-writing
description: "Writes and edits prose so it does not read as AI-generated, using the patterns catalogued on Wikipedia's \"Signs of AI writing\" page (WikiProject AI Cleanup). Use whenever writing or revising text a person will read as the user's own words: LinkedIn posts and comments, emails, messages, captions, blog posts, READMEs, docs, cover letters, bios, PR descriptions. Also use when the user says a draft \"sounds like AI\", \"sounds like ChatGPT\", asks to humanize, de-slop or tighten text, or asks to check a text for AI tells."
---

# Anti-AI writing

Source: [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), read 2026-12-06.
Idea from a video by @nick.knows.ai (https://www.instagram.com/reel/DgkZmTZty1x/): have Claude read that page and turn the patterns into a skill. A maintained alternative built on the same page is Humanizer (https://github.com/blader/humanizer); do not install both, or they give overlapping instructions.

The page's own caveats apply here too:
- The signs are **cumulative**. One "crucial" is nothing; a cluster is a tell. Fix clusters, do not ban words mechanically.
- Removing tells does not make writing good. The deeper problem these signs point to is generic, inflated text with no specific facts. Fix that, not just the surface.
- Humans use many of these patterns too. The goal is text that sounds like a specific person who knows the subject.

## How to use

**When writing:** draft with the rules below in mind, then do one pass against the checklist before showing the text.

**When asked to check or fix someone's text:** list the tells you found (quote the phrase, name the pattern), then give the revised text. Keep the author's meaning, facts and voice; change only what the patterns require. Do not add new claims.

## The core habit: say the specific thing

AI text drifts to the statistically common, positive, generic phrasing. Before anything else, ask of each sentence: what is the concrete fact, number, name, example or opinion here? If there is none, cut the sentence or replace it with one that has one.

## Checklist

### 1. Inflated significance (the strongest current sign)
Tying an ordinary detail to a big theme, legacy or trend.
- Avoid: "stands as / serves as", "is a testament to", "is a reminder of", "plays a crucial / pivotal / vital / key role", "underscores / highlights the importance of", "reflects broader", "setting the stage for", "marking a shift", "a key turning point", "the evolving landscape", "indelible mark", "deeply rooted", "shaped the conversation about".
- Do: state what happened and let the reader judge its weight. "Vitest ran our suite in 40s instead of 3 min", not "this migration marks a pivotal shift in our testing landscape".

### 2. Shallow "-ing" tails
Sentences ending in a participle phrase that adds a vague interpretation.
- Avoid: "..., highlighting / underscoring / emphasizing / reflecting / showcasing / ensuring / fostering / contributing to / enhancing ..."; "offering valuable insights"; "aligns with / resonates with".
- Do: end the sentence at the fact. If the interpretation matters, make it its own sentence with its own evidence.

### 3. Vague connection and attribution
- Avoid: "in connection with", "associated with" (when a precise verb exists), "experts argue", "observers note", "industry reports suggest", "some critics say", "several sources".
- Do: name who said it, or say it yourself as your opinion.

### 4. AI vocabulary clusters
Words that spike in model output. One is fine; three in a paragraph is a tell.
- Older but still recognised: delve, tapestry, testament, intricate, interplay, meticulous(ly), boasts, bolstered, garner, enduring, vibrant, pivotal, crucial, landscape, realm, additionally, moreover, furthermore.
- Common now: enhance, showcase, highlight, emphasize, foster, leverage, align with, multifaceted, prioritize, seamless, robust, streamline, elevate, empower, game-changer, unlock.
- Newest (the page marks these as less reliable): quietly, steady, dependable, clearer, practical, matters, echoed, universally.
- Do: use the plain word. "use" not "leverage", "show" not "showcase", "is" not "serves as".

### 5. Avoiding "is" and "has"
- Avoid: "serves as", "stands as", "functions as", "represents", "boasts", "features", "offers" where "is" or "has" would do.
- Do: "The library is 4 kB", not "The library boasts a lightweight 4 kB footprint".

### 6. Negative parallelisms and corrective framing
- Avoid: "It's not just X, it's Y", "Not X, but Y", "X isn't about A, it's about B", "Y rather than X" used as a reflex, "This isn't a tool. It's a mindset."
- Do: state Y directly. Use a contrast only when someone actually believes X and you are correcting it.

### 7. Rule of three
Reflexive triplets to sound complete: "fast, reliable, and scalable", "learn, grow, and thrive".
- Do: list the number of things that actually exist. Two is fine. Four is fine.

### 8. Formulaic structure
- Avoid: "Despite its X, Y faces several challenges...", "Despite these challenges", closing "Future outlook" or "In summary / In conclusion / Overall" paragraphs that restate the post, a "Challenges and legacy" section.
- Do: end when you are done, or end on the most specific point or a real question.

### 9. Hedging and didactic filler
- Avoid: "It's important to note that", "It's worth mentioning", "Keep in mind", "not widely documented", "the available information does not establish", "should not be confused with" (unless someone actually confuses them).
- Do: say the thing. If there is real uncertainty, say exactly what is unknown.

### 10. Chatbot voice leaking into the text
- Avoid: "Certainly!", "Great question", "I hope this helps", "Let me know if...", "Would you like me to...", "Here is a...", "You're absolutely right", apologies "for any inconvenience", "I have carefully reviewed".
- These never belong in text the user will send or publish as their own.

### 11. Formatting tells
- Bold scattered through sentences; Title Case Headings; emoji at the start of headings or bullets; every paragraph turned into a bulleted list with "**Label:** text" headers; markdown in places that do not render it (LinkedIn, email, plain-text forms).
- Em dashes: the page lists them as a historical sign; heavy use (especially spaced " — ") still reads as AI. Prefer commas, colons, parentheses or a new sentence. Curly quotes pasted into code or plain-text contexts are also a tell.
- Do: format for the medium. A LinkedIn post is short paragraphs of plain text. An email is sentences.

### 12. Elegant variation
Swapping synonyms to avoid repeating a word ("the framework... the tool... the solution... the library"). Repeat the noun; readers prefer it.

### 13. Uniform rhythm
Every sentence 10-20 words, every paragraph the same length, every point given equal weight. Real writing has short sentences. And longer ones where the thought needs room. Give the important point more space than the minor ones.

### 14. Citations and links (for docs, posts with sources)
- Never invent a link, DOI, quote, statistic or source. If a source is needed and you do not have one, say so.
- Strip tracking such as `utm_source=chatgpt.com` / `utm_source=openai` from URLs.
- No placeholders left in: "[Insert name]", "2025-XX-XX", "example.com".

## What human writing has (aim for this)
- Plain verbs: is, has, does, uses, ran, broke.
- Specifics: numbers, versions, names, dates, what you actually saw.
- A point of view, stated as the writer's own ("I think", "in my experience") where it is opinion.
- Ordinary qualifiers and asides where they are true ("mostly", "in my case").
- Unevenness: some points get one line, the main one gets a paragraph.

## Final pass (run before handing over any text)
1. Search the draft for the phrases in sections 1, 2, 4, 6, 9 and 10. Rewrite each hit unless it is the plainest way to say the thing.
2. Count em dashes and bold spans. Cut most.
3. Look for triplets and the closing summary paragraph. Cut or vary.
4. For each sentence: is there a concrete fact or a real opinion? If not, cut it.
5. Read the first line. If it is a hook template ("Here's the thing:", "Let's talk about X", "Hot take:"), start with the actual point instead.

Re-check the Wikipedia page every few months; the patterns shift as models change.

## Credits

- Wikipedia-patterns writing skill idea: video by @nick.knows.ai (https://www.instagram.com/reel/DgkZmTZty1x/); source page: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing; alternative: https://github.com/blader/humanizer
