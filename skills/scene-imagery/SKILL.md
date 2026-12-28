---
name: scene-imagery
description: >
  Generate the on-screen imagery for every beat of a reel: Claude picks the cheapest asset that does
  the job (code-rendered graphic, your footage, stock, an AI still, or an AI motion clip), writes the
  prompt, generates it, looks at the result, and drops it on the timeline synced to the voiceover.
  Use when the user says "generate the visuals", "make the scenes", "add b-roll", "add imagery to this
  reel", "generate images for each beat", or hands over a reel-builder table and wants it visualized.
user-invokable: true
argument-hint: "[a reel-builder beat table, or a script + voiceover]"
license: MIT
metadata:
  author: Ootto
  version: "1.0.0"
  category: content
---

# Scene Imagery: Claude makes the visual for every beat

[reel-builder](../reel-builder/SKILL.md) says *what* each beat should show. This skill **makes it**:
one asset per beat, checked by Claude, cut on the spoken word. Cheap by default, about $1 per 30s reel.

## When to use
You have a beat table (or a script plus voiceover) and you want the visuals produced, not described.

## What you'll need
- The **beat table**: spoken line, on-screen text, visual, seconds (from reel-builder).
- The **voiceover** audio, or your talking-head footage.
- An **image/video model**. Any of: Gemini through Composio (`GEMINI_GENERATE_IMAGE`,
  `GEMINI_GENERATE_VIDEOS` + `GEMINI_WAIT_FOR_VIDEO`), a Gemini API key, or another image API you hold.
  Your own key is needed for native 9:16; some shared/instant accounts only make square images.
- Optional: **Pexels** (free stock), **Groq** or another Whisper endpoint for word timestamps,
  `ffmpeg`, and Remotion for code-rendered graphics.

## Step 1: Pick the tier for each beat (cheapest that works)

| Tier | Asset | Cost | Use when the beat shows |
|---|---|---|---|
| 0 | **Code-rendered** (Remotion / HTML) | $0 | Text, numbers, charts, counters, app or phone mockups, CTA card |
| 1 | **Your footage** | $0 | You, your work, your results, anything that must be real |
| 2 | **Stock** (Pexels) | $0 | Generic real world: city, hands typing, coffee, a street |
| 3 | **AI still + slow zoom** | ~$0.03 to $0.11 | A concept, metaphor, or stylized scene stock can't find |
| 4 | **AI motion clip** (3 to 15s, 9:16) | ~$0.07 to $0.10 per second | The hook, or one hero moment. Max 1 to 2 per reel |

Default mix for a 30s, 8-beat reel: 3 code, 1 to 2 footage, 2 stock, 2 stills, 1 motion clip.
Write the plan as a table before generating anything:

```
| # | Spoken line | Tier | Asset prompt / search / component | Secs | Est. $ |
```

## Step 2: Write the prompts

One **style block** for the whole reel, pasted into every prompt so the scenes match:

```
STYLE: [cinematic editorial photo | flat vector | 3D clay | anime] · palette [2 to 3 colors] ·
lighting [golden hour | soft studio | neon night] · lens [35mm shallow depth | wide] · film grain [y/n]
```

Then per beat:

```
Vertical 9:16. [Subject] [doing one clear action] in [setting]. Camera: [close-up | medium | wide],
[static | slow push-in]. [STYLE block]. No text, no letters, no logos, no watermarks.
Leave clean space in the [top | bottom] third for a caption.
```

Rules that keep it from looking like AI slop:
- **One subject, one action** per image. Busy prompts make busy frames.
- **Never ask the model for text.** Put all words on in code (Tier 0) so they stay sharp and spelled right.
- **Describe the shot like a director** (subject, action, camera, light), not a list of adjectives.
- **Motion clips:** describe a single forward action start to finish (no loops, no back-and-forth).

## Step 3: Generate

- **Stills:** `GEMINI_GENERATE_IMAGE` with `aspect_ratio: "9:16"`, `image_size: "1K"` for drafts,
  `"2K"` for finals. One image per call. Save the result at once: hosted links expire.
- **Motion:** `GEMINI_GENERATE_VIDEOS` with `aspect_ratio: "9:16"`, `resolution: "720p"` (or `"1080p"`
  for finals), `duration_seconds` = the beat length. Then poll `GEMINI_WAIT_FOR_VIDEO` with the **same**
  `operation_name` until done. Never resubmit to "check": that bills again.
- **Stock:** search portrait orientation, pick the clip whose action matches the spoken line.
- Name files by beat: `beat03_t3.png`, `beat01_t4.mp4`.

## Step 4: Look at every asset (this is what makes it autonomous)

Open each image, and pull ~4 frames from each clip (`ffmpeg -i clip.mp4 -vf fps=1 f_%02d.png`). Pass if:
1. It shows **what the spoken line says**, readable at phone size in under a second.
2. No warped hands or faces, no garbled text, no extra limbs, no melted objects.
3. It **matches the style block** of the other beats.
4. The caption area is clean.

Fail = regenerate **once** with a tighter prompt (name the flaw: "hands out of frame"). Fails twice =
drop a tier (motion → still → stock → code). Don't burn money chasing one shot.

## Step 5: Assemble

**Still → motion** (slow push-in, 5s at 30fps; change `d` and `-frames:v` to the beat length × 30):

```bash
ffmpeg -y -loop 1 -i beat03_t3.png -vf "scale=2160:3840:force_original_aspect_ratio=increase,\
crop=2160:3840,zoompan=z='min(zoom+0.0008,1.12)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':\
d=150:s=1080x1920:fps=30,format=yuv420p" -frames:v 150 -c:v libx264 beat03.mp4
```

**Fit any clip to 9:16:**
`-vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30"`

**Cut on the word:** transcribe the voiceover with word timestamps (Whisper, `verbose_json`,
`timestamp_granularities[]=word`). Each beat starts ~0.3s (about 10 frames) **before** its first word.
Then concat the beats, lay the voiceover over them, and render the Tier 0 text and CTA on top in Remotion
(or `ffmpeg drawtext` for simple captions).

**Final check:** watch frames at ~2 fps across the whole reel: no frozen beats while the voice talks,
no visual that contradicts the line, the hook moves on frame 0.

## Output
1. The tier plan table with actual cost per asset and the total.
2. The asset files, named by beat.
3. The rendered 9:16 MP4.
4. A one-line flag if any Tier 3 or 4 asset is photorealistic (turn on Instagram's AI label when posting).

## Hard lines (short list)
- **Budget cap:** default $2 per reel. Stop and ask before going over.
- **Never generate "proof":** no fake results, screenshots, testimonials, or a real property, product,
  or before-and-after shown as real. Real claims get real footage.
- **No real people's likeness:** no generated version of you, a client, or anyone identifiable.

**Pairs with:** [reel-builder](../reel-builder/SKILL.md) (the beat table) → this (the visuals) →
[on-screen-text-writer](../on-screen-text-writer/SKILL.md) (the words on top) →
[caption-and-hashtags](../caption-and-hashtags/SKILL.md) (the post).

---

Built by **[Ootto](https://www.ootto.ai)**: the AI autopilot that connects your tools once and runs
the busywork for you, automatically. [Book a demo →](https://www.ootto.ai)
