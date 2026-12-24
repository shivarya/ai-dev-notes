---
name: ai-video-editing
description: Edits talking-head videos and short-form Reels with Claude Code using a storyboard-first workflow, Whisper word timestamps, Remotion (with built-in background matting), HyperFrames, FFmpeg and the /effects overlay skill. Use when the user wants to "edit this video with Claude", add captions or motion graphics in code, put text behind the speaker, set up an AI reel-editing folder in Claude Desktop or the CLI, or choose between Remotion, HyperFrames and /effects.
---

# Edit Talking-Head Videos and Reels with Claude Code

Turn raw talking-head footage into edited short-form videos or Reels without a traditional timeline editor by pairing Claude Code with a storyboard-first workflow, word-level transcripts, HTML/React motion-graphics engines, and FFmpeg. Agreeing on a shot-by-shot storyboard before generating code keeps edits predictable and avoids expensive re-renders.

## When to use / when not to

**Use when:**
- Editing a talking-head video or vertical Reel with captions, motion graphics, or text behind the speaker.
- Setting up a reusable video workspace in the Claude Desktop **Code** tab or Claude Code CLI.
- Choosing between Remotion, HyperFrames, and the `/effects` overlay skill.

**Do not use when:**
- Designing static UI components or marketing pages—see `ai-ui-design-polish`.
- Auditing unfamiliar third-party skills before installation—see `skill-discovery-vetting`.

## Steps

Before installing, check the official repo or docs and get the user's OK.

### 1. Set up the project folder and pick an engine

Create a dedicated project directory (for example, opened via the Claude Desktop **Code** tab under **Local** or in the CLI) with separate folders for inputs, style examples, and outputs:

```text
video-project/
  raw-footage/
  references/
  exports/
```

Pick one motion-graphics path based on your footage and goal (see **Options compared**):

- **HyperFrames** (HeyGen, Apache 2.0; needs Node.js 22.19+ and FFmpeg):
  ```bash
  npx skills add heygen-com/hyperframes      # choose "Core Skills" in the picker
  npx hyperframes init my-video
  cd my-video
  npx hyperframes preview                    # live browser preview
  npx hyperframes render                     # render to MP4
  ```
  Plugin route instead: `claude plugin marketplace add heygen-com/hyperframes`, then `claude plugin install hyperframes@hyperframes`. Use `/hyperframes` to author HTML/CSS/GSAP compositions and `/hyperframes-cli` for `init`, `lint`, `preview`, and `render`.
- **Remotion** (React compositions + WebGPU video matting on Remotion 4.0.523+):
  ```bash
  npx create-video@latest --yes --blank my-video
  cd my-video
  npx remotion skills add
  npm run dev
  ```
  Then run `claude` in a second terminal in the same folder, leaving Studio running. Optional plugin: `claude plugin marketplace add remotion-dev/claude-code-plugin`, then `claude plugin install remotion@remotion`, restart Claude Code, and prompt with `/remotion:remotion-create <what you want>`.
- **`/effects` overlay skill** (`claude-video-effects`, 51 preset talking-head effects; needs Python and FFmpeg, which its setup installs if missing):
  ```bash
  # macOS / Linux
  git clone https://github.com/Vibha-Ramprakash/claude-video-effects ~/.claude/skills/effects
  ```
  ```powershell
  # Windows PowerShell
  git clone https://github.com/Vibha-Ramprakash/claude-video-effects $HOME\.claude\skills\effects
  ```
  Restart Claude Code after cloning, then drop a vertical talking-head video into chat and run commands such as `/effects orbit from 3 to 6 seconds`, `/effects glass-widgets`, `/effects spotlight`, `/effects todo`, `/effects timeline`, `/effects match-cut`, or `/effects apple-toggles`.

### 2. Optional: derive a style sheet from reference reels

If you want repeatable pacing, fonts, and caption placement, place 3–5 reference clips in `references/` (if using `yt-dlp`, download only clips you have rights to reuse) and ask Claude to analyze cuts, typography, caption timing, and music cues into a markdown style sheet for your approval before editing. Save the approved sheet where the agent always loads it (a project `CLAUDE.md` section, or a rule in Google Antigravity) so every new reel follows it without re-prompting.

**No footage yet?** The same folder can make a reel from a topic: generate a voiceover with the free, unofficial `edge-tts` package (it uses Microsoft Edge's online voices, so it can break if Microsoft changes the service), then build visuals to match.

```bash
pip install edge-tts
edge-tts --list-voices
edge-tts --voice en-US-AriaNeural --text "Your script here" --write-media raw-footage/voiceover.mp3 --write-subtitles raw-footage/voiceover.srt
```

### 3. Extract word-level timestamps with Whisper

Generate word-accurate timing from the raw audio before placing captions or timed graphics:

```bash
whisper raw-footage/take1.mp4 --model medium --word_timestamps True --output_format json
```

For clean short-form captions, favour plain text with a subtle shadow over heavy coloured highlight boxes.

### 4. Lock a storyboard table before editing

Ask Claude Code to produce a storyboard table covering the entire clip **before** writing composition code or running FFmpeg:

| Spoken line / timecode | On-screen visual or overlay | Tool / layer |
|---|---|---|
| `00:00–00:03` Hook line | Tight crop + text behind subject | Remotion + `@remotion/video-matting` |

Review and adjust every row first, then have Claude build from the approved table.

### 5. Build overlays, cutouts, and colour grade

- **Text behind subject:** In Remotion 4.0.523+, use **Remove background** in Remotion Studio or `@remotion/video-matting` (`canUseVideoMatting()` + `separateVideoLayers()`) to stack three layers: base `original.mp4`, middle text layer, and muted transparent `foreground.webm` on top. Avoid heavy background blur on the base layer, which can leave a halo around hair/shoulders.
- **Colour and transitions (FFmpeg):** For a moody grade, pull highlights down and lift blacks with curves, cut saturation by about 15%, and add a soft vignette. The source creator preferred a whip pan to a recursive zoom, and a real timeline screenshot to an AI-generated mockup when showing editing UIs.
- **Self-check:** Render selected preview frames or use `npx hyperframes preview` / Remotion Studio before exporting the final MP4 to `exports/`.

## Options compared

| Tool | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| **Remotion + `@remotion/video-matting`** | React video compositions, timed captions, built-in WebGPU background separation | Full programmatic control, custom cards, and text-behind-subject layering | [remotion.dev/docs/ai](https://www.remotion.dev/docs/ai), [video-matting-guide](https://www.remotion.dev/docs/video-matting-guide) |
| **HyperFrames (`heygen-com/hyperframes`)** | Agent-native HTML/CSS/GSAP-to-video framework with live browser preview | Fast HTML/CSS motion graphics and Reel templates driven by Claude | [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| **`claude-video-effects` (`/effects`)** | 51 preset talking-head overlays triggered by hyphenated slash commands | Quick drop-in vertical Reel overlays without writing custom TSX/HTML | [github.com/Vibha-Ramprakash/claude-video-effects](https://github.com/Vibha-Ramprakash/claude-video-effects) |
| **Full end-to-end toolkits** (not tested) | Multi-skill repos (`claude-youtube-editor`; `agent-video-toolkit`, formerly `claude-code-video-toolkit`) | Long-form YouTube pipelines or generative voice/clip workflows | [hassancs91/claude-youtube-editor](https://github.com/hassancs91/claude-youtube-editor), [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) |
| **SAM3 + MatAnyone + Remotion** | Cloud GPU segmentation/tracking pipeline for complex cutouts | High-accuracy matting on Modal when browser WebGPU is insufficient | [adithyan.io write-up](https://www.adithyan.io/blog/codex-text-effects-toolchain) |

## Caveats

- **DM-gated prompts not published:** The exact prompt packs and caption styling sheets from the `@chandlerintelligence` and `@devatalks_ai` reels were gated behind comment/DM flows and are not published; use the storyboard table and commands above as the reproducible baseline.
- **Attribution check on `/effects`:** As of 2026-12-06, `@david_knowsai`'s own `/effects` setup guide was not published; `Vibha-Ramprakash/claude-video-effects` matches the demonstrated command names and timing syntax, though it is unconfirmed whether the reel used that exact repository. Its 51 MIT-licensed effects are starter versions alongside a commercial studio advertised in the README.
- **Hardware & environment limits (as of 2026-12-06):** `@remotion/video-matting` needs Remotion 4.0.523+, WebGPU and a GPU; call `canUseVideoMatting()` to check the machine first. The SAM3 + MatAnyone chain in the write-up ran on a cloud GPU (Modal) because a laptop could not handle it.
- **Copyright:** Use `yt-dlp` only on videos you own or have permission to reuse.

## Credits

- Storyboard-first Remotion, Whisper, and FFmpeg workflow: video by `@chandlerintelligence` (https://www.instagram.com/reel/De8SPjEAuV0/); docs: [Remotion AI & video matting](https://www.remotion.dev/docs/video-matting-guide), [Adithyan toolchain](https://www.adithyan.io/blog/codex-text-effects-toolchain)
- `/effects` talking-head overlay skill: video by `@david_knowsai` (https://www.instagram.com/reel/DfdHrHOKwO9/); repo: [Vibha-Ramprakash/claude-video-effects](https://github.com/Vibha-Ramprakash/claude-video-effects)
- Claude Desktop Code tab + HyperFrames Reel editor: video by `@devatalks_ai` (https://www.instagram.com/reel/Df6VWK9hPZJ/); repo: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- Topic-to-reel variant with an Edge TTS voiceover and a saved style rule: video by `@life.with.akshat_` (https://www.instagram.com/reel/Dg3OPT3BhbL/); package: [rany2/edge-tts](https://github.com/rany2/edge-tts)
