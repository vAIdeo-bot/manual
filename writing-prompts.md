# Writing Prompts for vAIdeo.bot

A practical guide to getting the image, video, and music you hear and see in your head out of vAIdeo.bot. Three domains, one idea in common: **be specific, and let the model's recipe do its job.**

---

## Writing Image Prompts

### The mental model
An image model starts from pure noise and, step by step, removes it until a picture matching your words is left. Two settings decide how it steers: **how many steps** it takes and **how hard it's pushed to obey you** (CFG). Every model has a tested recipe for those two numbers — and vAIdeo.bot snaps them in for you when you pick a model, so you rarely need to touch them.

### Writing the prompt
Subject first, then the details: what it is, what it's doing, where it is, the light, the mood. Concrete nouns and specific adjectives beat vibe words.

> `a red fox curled asleep on a mossy log, soft morning light, shallow depth of field, forest background`

The **Style** buttons (Photorealistic, Anime, Oil Painting, 3D Render, Pixel Art…) append a tested suffix so you don't have to remember the magic words.

### ⚠ The CFG 1.0 trap: your negative prompt goes dead
This trips everyone. The Negative Prompt lists what you *don't* want. It works by having the model compare a "toward your prompt" pass against a "toward your negative" pass and push away from the negative. **At CFG 1.0 there is effectively only one pass — guidance is off — so the negative prompt does nothing at all.**

Every *fast* model runs at CFG 1.0: **Mage-Flow Turbo, Flux schnell, Z-Image Turbo.** On those, typing into the negative box changes nothing. For Flux and Z-Image the app clears the field for you (honest); for Mage-Flow Turbo it's left populated but inert. If you need negative prompts to work, use a model that runs guidance above 1.0: **Mage-Flow Base** (CFG 5.0) or **Qwen-Image** (CFG 4.0).

### Per-model recipes (applied automatically)
| Model | Steps | CFG | Sampler / Sched | Notes |
|---|---|---|---|---|
| Mage-Flow Turbo | 4 | 1.0 | euler / simple | fast, great default; runs on 16 GB |
| Mage-Flow Base | 30 | 5.0 | euler / simple | honors the negative prompt |
| Flux schnell | 4 | 1.0 | — / simple | negative auto-cleared |
| Qwen-Image | 50 | 4.0 | — / simple | best for legible in-image text |
| Z-Image Turbo | 8 | 1.0 | — / simple | very fast, light (12 GB) |
| Qwen-Image-Edit | 40 | 4.0 | euler / simple | instruction editing |

### Denoise: leave it at 1.0
Denoise is how much of the starting noise the model may replace. Pure text-to-image starts from 100% noise, so denoise is **1.0**. You only lower it for img2img. Note **Edit mode also runs at 1.0** — Qwen-Image-Edit bakes your source image into the conditioning and samples full-denoise from an empty latent, so a reduced denoise there actually hurts.

### Iterating
Image models are seed-sensitive: the same prompt gives a different picture on a different seed. **Batch** is your friend — make several at once and keep the best. Fix the seed to compare two *settings* fairly. Change one thing at a time.

---

## Writing Video Prompts

### The mental model
Video is the most demanding thing the app does. A video model animates a scene across a few seconds, so it needs to know **what moves**. "A paper boat drifting down a rain-filled gutter, camera tracking alongside" gives it something to animate; "a paper boat" gives you a near-frozen clip. Iterate cheap: keep clips short and low-res while dialing in the prompt, then raise duration or step up a model once the motion is right.

### Four modes
- **Text to Video (T2V)** — a clip from a written scene.
- **Image to Video (I2V)** — start from a still and add motion. The most reliable way to get a specific composition moving. Feed it something the Image tab made.
- **Video to Video (V2V)** — restyle or transform an existing clip.
- **Lipsync** — drive a talking head from an audio track.

### Motion & camera
Write the subject, then the action, then the camera. Use the **Camera** control for standard moves (pan, zoom, orbit) so you don't have to word them.

### Steps & CFG: base vs distilled
| Path | Steps | CFG | Sampler |
|---|---|---|---|
| Base Wan | 20 | 5.0 | uni_pc |
| 4-step distill (lightx2v) | 4 | 1.0 | uni_pc |

**20 steps / CFG 5.0** is the canonical Wan recipe. The **4-step / CFG 1.0** path only works with the lightx2v distill LoRA (applied by the "fast"/14B presets) — run 4 steps on a base model without it and you get mush. As with images, CFG 1.0 means guidance is off, so the negative prompt has little effect on the distilled path.

### Picking a model (VRAM decides)
Wan 2.2 (5B) from ~8 GB is the dependable fallback; Wan 2.1 14B (fast) is a big quality jump; Wan 2.2 (14B) two-stage is the quality default at 24 GB+. For lipsync use **Wan 2.1 InfiniteTalk**. Right-click a clip you made and choose **Remix** to reload its exact settings and iterate.

---

## Writing Music Prompts

vAIdeo.bot's music engine (ACE-Step) is powerful but literal. Think of it as commissioning a session band: you're not performing, you're telling the band what to play. The clearer the instructions, the closer the take.

### The three fields
- **Tags** — global controls, comma-separated: genre, instruments, mood, tempo. Sweet spot **3–7 tags**, genre first. Named instruments and numbers carry weight; vibes don't (`slap bass` beats `funky groove`; `174 BPM` beats `fast`).
- **Caption** — one paragraph (under ~40 words) describing the vision.
- **Lyrics** — what gets sung, with section markers like `[verse]` `[chorus]`.

### ⚠ The lyrics trap
**Anything in the lyrics field that is not a recognized bracketed tag gets sung.** Write `(fade out)` there and the vocalist sings "fade out." Production moves (fades, drops) go in the **Caption**, never in lyrics. For an instrumental, put `[instrumental]` as the only lyrics *and* add "instrumental" to your tags.

### The canonical recipe
```
Sampler:    er_sde
Scheduler:  linear_quadratic
Steps:      65
CFG:        4.0
Seed:       -1 (fix it when tuning)
Batch:      8 or 16
```
Start here; change one parameter at a time. ACE-Step is seed-sensitive — batch your generations and cherry-pick.

---

*Write for the model, iterate in small steps, batch your generations. That's the whole game.*
