---
title: Turning a floor plan into a furnished 3D walkthrough with Claude (7 prompts, three.js)
summary: Seven chained prompts that have Claude read a floor-plan photo, rebuild it as a single-file three.js 3D model, furnish and light it, add a first-person walk and guided tour, switch between three interior styles, and draft a sales pitch to realtors.
tags: [claude, prompts, three-js, 3d, floor-plan, html, real-estate, side-hustle]
source_url: https://www.instagram.com/p/DgLjYhsnGMT/
author: "@godofprompt"
posted: 2026-11-25
use_when: visualising a flat or house from its floor plan (buying, renting, renovating); building a 3D scene or walkthrough in a single HTML file with three.js; looking for a multi-step prompt chain where Claude checks its reading before building
accuracy: mostly-right
reviewed: 2026-11-30
---

## TL;DR
A 9-slide carousel. Claude gets a photo of a sales-brochure floor plan and, over seven prompts, produces one HTML file with a three.js model of the apartment: rooms at real sizes, furniture, daylight, a walk mode and three switchable styles. The last prompt writes a DM pitching this to realtors at $2,000 per plan. All seven prompts are shown in full on the slides.

## Key points
The prompts, quoted from the slides:

1. **Read the plan** (upload a photo or screenshot of the plan first): "Here is a floor plan of an apartment. Read it carefully and list every room with its size in square feet and meters, where each door and window is, and which rooms connect. Note the total area, the ceiling height if shown and anything unclear. Then draw a simple top-down map of the plan in text so I can check it. Wait for my OK before you build anything."
2. **Build it in 3D**: "Now build this apartment as a 3D model in one HTML file. Use three.js loaded from a CDN link and draw everything with code, no image files. Use the exact room sizes from the plan, walls 9 feet high, gaps for every door and window. Show it like a dollhouse from above with the roof cut away. Let me rotate and zoom with the mouse."
3. **Furnish it**: "Furnish every room in a warm Scandinavian style: a sofa and coffee table in the living room, a dining table for 6, a full kitchen along the wall, beds and wardrobes in each bedroom, plants and lamps. Build all furniture from simple shapes in code with real sizes. Keep at least 3 feet of walking space between pieces and never block a door or window."
4. **Make it look real**: "Make it look real: light oak floors, soft white walls, light green kitchen cabinets, linen curtains. Add warm daylight coming through every window with soft shadows, plus warm lamps in the evening. Add small details like books, a vase, a rug and a bowl of fruit on the table. Show it from above first, then from inside the living room. Keep it smooth at 60 fps on a normal laptop."
5. **Walk through**: "Add a Walk button that drops the camera inside at eye level. Let me move with the arrow keys and look around with the mouse, with walls I can't walk through. Add a Tour button that flies the camera slowly through every room in 30 seconds, from the front door to the living room, kitchen and bedrooms, with the room name shown at the bottom."
6. **Three styles**: "Add 3 style buttons at the top: Scandinavian, Modern Luxury and Family Friendly. Each one changes the colors, materials, furniture shapes and light of the whole home at once with a smooth fade. Modern Luxury uses dark wood, marble and brass. Family Friendly adds a play corner, rounded furniture and brighter colors. Keep the room sizes the same and show the style name in big letters for 2 seconds."
7. **The money**: "I can now turn any floor plan into a furnished 3D home with a walk-through and 3 style options. Write a short DM to [realtor or home builder] offering this for $2,000 per floor plan, delivered in 3 days. Explain why buyers who can walk through a home online book more visits. Add 3 simple package options and end with an easy yes or no question."

## Details
**Tools & links mentioned**
- Claude (any surface that can output an HTML file: claude.ai artifacts, Claude Code)
- three.js, loaded from a CDN

**How to apply**
- The useful part is the structure: make Claude read and restate the plan as numbers plus a text map, and stop for your OK, before any code. Errors in room sizes are far cheaper to fix there.
- Run prompts 2-6 as follow-ups in the same conversation so it edits one file.
- Indian brochures usually give carpet or super built-up area rather than per-room dimensions; ask for metres and check against the stated areas.

**Caveats**
- The cover video and the last slide show near-photoreal interiors. Furniture "built from simple shapes in code" in three.js will look far plainer than that; treat the visuals as marketing.
- The "$2,000 per plan" and "interior designers charge $2,000" figures are the creator's sales claims, not verified.
- The commenters' "Claude can't generate images" point is beside the point: this is code generation, not image generation.
- The caption's "Claude Mastery Guide" is DM-gated; the seven prompts themselves are fully on the slides, so nothing needed is missing.

Note: the pipeline kept only slides 1-5 (frame cap); slides 6-9 were fetched separately on 2026-11-30 and stored as frames 05_00-08_00.
