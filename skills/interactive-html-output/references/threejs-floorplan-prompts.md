# Floor Plan to three.js Walkthrough: Prompt Chain

Six prompts that turn a floor-plan image into one HTML file with a `three.js` model: verified room sizes, furniture, lighting, walk and tour modes, and switchable styles. The structure follows a creator's carousel (see Credits in SKILL.md); the wording below is a condensed rewrite. Run prompt 1, fix any misread sizes in chat, then run prompts 2-6 as follow-ups in the same conversation so the model keeps editing one file.

## 1. Read and verify (no code yet)

Upload a clear photo or screenshot of the plan first.

```text
Read this floor plan. List every room with its size in square feet and metres, every door and window, and which rooms connect. Give the total area, the ceiling height if shown, and anything unclear. Then draw a simple top-down text map so I can check it. Do not build anything until I say OK.
```

If the brochure gives only a total or carpet area, check the estimated room widths in metres against it before you approve.

## 2. Build the shell

```text
Build the apartment as a 3D model in a single HTML file. Load three.js from a CDN and draw everything in code, no image files. Use the confirmed room sizes, 9 ft walls, and openings for every door and window. Show it from above like a dollhouse with the roof removed, with mouse rotate and zoom.
```

## 3. Furnish with clearance rules

```text
Furnish each room in one style (for example Scandinavian) using simple coded shapes at real sizes. Leave at least 3 ft of walking space between pieces and never block a door or window.
```

## 4. Materials, light and performance

```text
Add realistic materials (floor, walls, cabinets, curtains), daylight through the windows with soft shadows, and warm lamps for evening. Add a few small props. Start with the top view, then a view from inside the living room. Keep it at 60 fps on an ordinary laptop.
```

## 5. Walk and Tour modes

```text
Add a Walk button: eye-level camera, arrow keys to move, mouse to look, and walls you cannot pass through. Add a Tour button that flies through every room in about 30 seconds from the front door, showing each room's name at the bottom.
```

## 6. Style presets

```text
Add three style buttons that change colours, materials, furniture shapes and lighting for the whole home with a smooth fade, without changing room sizes. Show the style name large for 2 seconds after switching.
```
