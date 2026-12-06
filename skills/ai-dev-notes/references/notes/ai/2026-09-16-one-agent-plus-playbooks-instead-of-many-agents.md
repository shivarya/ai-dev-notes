---
title: One agent plus playbooks (the "AI delegation loop") instead of many agents
summary: A creator argues you should stop building separate agents and instead use one agent driven by playbooks, a toolbox and a definition of done, so that you fix the playbook rather than the chat when something goes wrong.
tags: [agents, playbooks, claude, skills, prompts, workflow]
source_url: https://www.instagram.com/reel/DdVargvpEQ8/
author: "@cooper.simson"
posted: 2026-09-16
use_when: designing AI automations or agents; setting up Claude skills or SKILL.md files; an AI workflow keeps producing wrong output; writing a definition of done for a recurring task
accuracy: mostly-right
reviewed: 2026-12-06
---

## TL;DR
Instead of a separate agent for every job wired together, use one agent and a playbook per job. The loop has four parts: interview, playbook, toolbox, proof. When output is wrong you edit the playbook, not the chat. The creator claims Anthropic engineers do this; that is his claim, not something the reel shows.

## Key points
- **Problem:** 15 half-finished agents that break every couple of weeks, because each job got its own agent.
- **The loop ("AI delegation loop"):**
  1. **Interview:** have Claude or ChatGPT interview you about your job until it could run the job without you.
  2. **Playbook:** use a prompt to turn the interview into a playbook (prompt not readable in the reel).
  3. **Toolbox:** a place where every file, approved script, template or document the agent makes is saved and linked back to the playbook as a rule, so it never builds the same thing twice (prompt not shown).
  4. **Proof:** a list of what "finished" looks like, wired into the playbook so the agent must check its own work before returning anything.
- **Fixing errors:** correct the playbook the task runs on, not the chat or some giant memory.
- Commenters push back: "isn't that what an agent is? model + harness + context", "skills, evals, loops", and one says it is token heavy.

## Details
**The proof prompt, as shown on screen (abridged but quoted)**
"Add a Definition of done section to SKILL.md for [job-name]." Then: write five to ten checks specific to the job, each verifiable with evidence outside your own opinion (a number traced to its source file, a link that loads, a screenshot of the rendered result, a test that runs, a claim matched to a quote, a count, or a value checked against a reference file), with no vague quality words like clear, professional or high quality.

From then on, whenever the job finishes and before showing anything: 1. run every check; 2. fix what fails; 3. run them again; 4. give a one-line pass or fail per check with the evidence; 5. list anything that could not be verified and why, instead of assuming it passed. If more than two checks fail on the first pass, stop and say which part of the process caused it rather than patching output. If the agent cannot write files, it must print the full file contents, the exact file name and where it goes, and remind you to replace the old uploaded copy instead of adding a second.

**How to apply**
Per recurring job: run the interview, save the result as a playbook (a SKILL.md fits), keep reusable scripts and templates in a toolbox folder referenced from it, and add the definition-of-done section above.

Note: the creator's full guide and the other prompts are sent by DM to people who comment "PLAYBOOK"; none of the comments contain them.

## Review 2026-12-06
- The AI Delegation Loop (process as SKILL.md, toolbox, proof) and its four-prompt setup are published in the creator's free guides library at https://theactionableai.com. The claim that Anthropic engineers work this way has no source.
