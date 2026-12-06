---
name: image-svg-editing
description: Generates studio-quality portrait edits in Gemini (Nano Banana 2 and Pro) or ChatGPT and vectorizes raster PNG, JPG, and WebP graphics into clean SVGs via Recraft's web studio or REST API. Use when the user wants a selfie turned into a LinkedIn or CV headshot, a portrait restyled with a prompt ("golden hour", "suit up"), or asks to "convert this PNG/logo to SVG" or "vectorize this image", by hand or through an API. For architecture diagrams or infographics, see visual-diagrams.
---

# Image & SVG Editing

Turn a casual selfie into a studio-grade portrait with structured prompts, or convert raster logos and illustrations into clean, infinitely scalable SVGs using Recraft's web vectorizer or API.

## When to use

- Creating a professional LinkedIn, CV, or profile headshot from a well-lit selfie in Gemini or ChatGPT.
- Restyling a portrait while aiming to preserve facial structure and identity.
- Converting a raster logo, icon, or flat illustration (PNG, JPG, or WebP) into an editable SVG via web UI or automated API call.

## When not to use

- Drawing software architecture diagrams or text-to-infographic slides — see `visual-diagrams`.
- Auto-vectorizing detailed photographs into SVGs (produces bloated path trees; keep portraits raster or edit in Gemini/ChatGPT).

## Decision rules

- **Need exact control over framing, lens, backdrop, and identity?** Use the full studio prompt in Gemini (**Tools** -> **Create images**; on paid plans optionally re-run with Nano Banana Pro).
- **Want a quick mood or wardrobe change?** Use a short plain-English prompt in ChatGPT or Gemini.
- **Need a scalable SVG from a raster asset?** Use `recraft.ai/vectorizer` for one-off files (<= 5 MB), or `POST /v1/images/vectorize` for batch/automated assets (<= 20 MB / 16 MP).

## 1. Studio headshots with Gemini (Nano Banana 2 / Pro)

1. Start with a well-lit, uncropped photo where the face is clearly visible at a natural angle.
2. Open [gemini.google.com](https://gemini.google.com), upload the photo, open the **Tools** menu, and select **Create images**. As of 2026-12-06 this uses **Nano Banana 2** on the free plan and **Nano Banana 2.1** on Google AI Pro, Plus or Ultra; the older step of picking the "Thinking" model is no longer needed.
3. Paste the full studio prompt below (uses `#141414` solid neutral backdrop, 85mm f/1.8 depth of field, and explicit identity preservation):

```text
A professional, high-resolution, profile photo, maintaining the exact facial structure, identity, and key features of the person in the input image. The subject is framed from the chest up, with ample headroom and negative space above their head, ensuring the top of their head is not cropped. The person looks directly at the camera, and the subject's body is also directly facing the camera. They are styled for a professional photo studio shoot, wearing a smart casual blazer. The background is a solid '#141414' neutral studio. Shot from a high angle with bright and airy soft, diffused studio lighting, gently illuminating the face and creating a subtle catchlight in the eyes, conveying a sense of clarity. Captured on an 85mm f/1.8 lens with a shallow depth of field, exquisite focus on the eyes, and beautiful, soft bokeh. Observe crisp detail on the fabric texture of the blazer, individual strands of hair, and natural, realistic skin texture. The atmosphere exudes confidence, professionalism, and approachability. Clean and bright cinematic color grading with subtle warmth and balanced tones, ensuring a polished and contemporary feel.
```

4. *(Google AI Pro, Plus or Ultra)* To re-render with **Nano Banana Pro**, open the three-dot menu on the generated image and choose the redo/regenerate-with-Pro option (the exact label varies by language and version).

### Quick portrait variations in ChatGPT

Upload a selfie in ChatGPT and send a short style instruction. Creators sometimes format these like slash codes, though they are **not built-in commands**—ChatGPT reads them as plain text:

| Phrase | Effect |
|---|---|
| `/linkedin headshot` | Corporate studio headshot |
| `/film camera` | Candid 35 mm film look |
| `/keynote` | Speaking on stage under lights |
| `/suit up` | Tailored suit while keeping the scene |
| `/golden hour` | Outdoor sunset warm lighting |

For tighter control over framing, lens, and wardrobe, adapt the full Gemini prompt above instead of short phrases.

## 2. Raster-to-SVG vectorization with Recraft

### Web UI (no code)
1. Open [recraft.ai/vectorizer](https://www.recraft.ai/vectorizer).
2. Upload a **PNG, JPG, or WebP** file (up to **5 MB**).
3. Click **Vectorize** and wait a few seconds for path tracing.
4. Sign in to Recraft to download the `.svg` file or open it in Recraft Studio to reduce colors and fine-tune paths.

### REST API (`POST /v1/images/vectorize`)
Use the Recraft API to vectorize PNG, JPG or WebP images programmatically (under **20 MB**, up to **16 MP**, each side 256-4096 px). Confirm with the user before sending local assets to an external service, and keep the token in an environment variable.

Upload a local file via `multipart/form-data` (field name `file`):

```bash
curl https://external.api.recraft.ai/v1/images/vectorize \
  -H "Authorization: Bearer $RECRAFT_API_TOKEN" \
  -F "file=@path/to/image.png" \
  -F "version=v1"
```

Or pass an `image_url` (a public URL or data URL) as JSON. Optional fields: `version` (`"v1"` standard, default; `"v1_pro"` Vectorizer Pro), `shape_stacking` (`"hierarchical"` default, or `"cut_out"`), `response_format` (`"url"` default, `"b64_json"`, or `"multipart"`):

```bash
curl https://external.api.recraft.ai/v1/images/vectorize \
  -H "Authorization: Bearer $RECRAFT_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"image_url": "https://example.com/logo.png", "version": "v1_pro"}'
```

## Options compared

| Tool | What it is for | When to pick it | Official link |
|---|---|---|---|
| Gemini (Nano Banana 2 / Pro) | Photo-realistic portrait & image editing | Best lighting/lens control; Nano Banana Pro re-run on paid tiers | [Gemini Image Generation](https://gemini.google/overview/image-generation/) |
| ChatGPT Image Editing | Quick conversational photo restyling | Fast one-line style or wardrobe tweaks | Not specified (standard ChatGPT chat) |
| Recraft Vectorizer (Web) | Free browser PNG/JPG/WebP-to-SVG tracing | One-off logos/icons <= 5 MB; Studio path cleanup | [recraft.ai/vectorizer](https://www.recraft.ai/vectorizer) |
| Recraft Vectorize API | Programmatic raster-to-SVG endpoint | Automated pipelines (under 20 MB, up to 16 MP) | [Recraft API Docs](https://www.recraft.ai/docs/api-reference/tools/vectorize) |

## Caveats

- **Identity drift:** Both Gemini and ChatGPT image editors can subtly alter facial proportions; always compare the output against the original selfie before publishing.
- **ChatGPT "codes" & gated extras (as of 2026-12-06):** The `/...` strings are ordinary prompts, not native ChatGPT slash commands; additional codes promoted in the source reel were DM-gated (not published), and whether free or paid ChatGPT was used was not stated.
- **Gemini tiers & watermarks (as of 2026-12-06):** Re-running with Nano Banana Pro needs a paid Google AI Pro, Plus or Ultra plan, and usage limits apply. Gemini adds an invisible SynthID watermark and a visible watermark to generated images. The headshot post's "$200 savings" claim is unverified marketing.
- **Recraft limits & pricing (as of 2026-12-06):** Web vectorizer caps uploads at 5 MB and requires sign-in to download; free app credit amounts vary across third-party reports (~30–100 credits—check Recraft's pricing page). API vectorization costs **$0.01 per request** (`v1`) or **$0.04 per request** (`v1_pro`). The API also accepts `zdr: true` for zero data retention.

## Credits

- Gemini Nano Banana Pro headshot workflow: post by `@evolving.ai` (https://www.instagram.com/p/DRzU1auCGeK/); docs: https://gemini.google/overview/image-generation/ and https://blog.google/products/gemini/where-to-use-nano-banana-pro/
- ChatGPT short portrait prompt examples: reel by `@david_knowsai` (https://www.instagram.com/reel/DggcDOaq8tB/)
- Recraft image-to-SVG vectorizer: reel by `@setupsai` (https://www.instagram.com/reel/DNIjsVHzZVW/); docs: https://www.recraft.ai/vectorizer and https://www.recraft.ai/docs/api-reference/tools/vectorize
