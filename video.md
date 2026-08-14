## Simple

### What is the Video Tab?

This is where you make short video clips. Describe the motion you want, pick a model for your GPU, and click Generate. Everything runs locally through ComfyUI. Clips are a few seconds long, saved to your Videos folder, and appear in the Assets panel when finished. Video is the most demanding thing vAIdeo.bot does — expect it to take longer than image or music, especially the first render of a session.

### Four Ways to Make Video

Use the mode toggle at the top:

- **Text to Video (T2V)** — describe a scene and get a clip from scratch.
- **Image to Video (I2V)** — start from a still image and bring it to life with motion.
- **Video to Video (V2V)** — restyle or transform an existing clip.
- **Lipsync** — drive a talking-head video from an audio track so the mouth matches the words.

### Writing a Motion Prompt

Video prompts need one thing image prompts do not: **what moves**. Describe the subject, then the action and the camera. "A paper boat drifting down a rain-filled gutter, camera slowly tracking alongside" gives the model something to animate. A static description ("a paper boat") tends to produce a near-still clip.

The Negative Prompt defaults to `ugly, blurry, static, watermark, low quality` — note "static" is in there on purpose, to discourage frozen frames. There is also a Camera control for adding standard moves (pan, zoom, orbit) without wording them yourself.

### Picking a Model

Video models are tiered hard by VRAM, and the picker greys out anything your card cannot run. From lightest to heaviest:

- **Wan 2.2 (5B)** — unified model, runs from about 8 GB. The dependable fallback.
- **Wan 2.1 (1.3B)** — smallest and slowest quality-wise; last resort on tiny cards.
- **Wan 2.1 14B (fast)** — the 14B model with a 4-step speed LoRA. Big quality jump, still quick.
- **Wan 2.2 (14B)** — two-stage (high + low noise experts), the quality default at 24 GB and up.
- **Mochi** — an alternate text-to-video model.

vAIdeo.bot auto-picks the best model your card can handle on first launch and remembers your choice after that.

### Generating

Set the duration (a few seconds is normal), confirm the model, and click Generate. Because video is slow, start short and cheap to dial in the prompt, then raise the duration or step up to a bigger model once you like what you see. Every clip is finalized into a standard MP4 that plays in VLC, browsers, and Windows players.

### Lipsync {.featured}

Lipsync animates a face to match spoken or sung audio. Provide a portrait or a short clip plus an audio file, and the model syncs the mouth to the words. vAIdeo.bot offers two lipsync engines: **Wan 2.1 InfiniteTalk** (installed with the base video models) and **EchoMimic V3** (a faster, optional engine you install from the AI Models tab in Settings). Both run on current (Blackwell) GPUs. Lipsync is heavy: give it a clean, front-facing source and clear audio for the best result.

## Advanced

### Modes and Models

The four modes each expose their own model list, gated by what is installed and what your VRAM can run:

- **T2V**: Wan 2.2 (14B) two-stage, Wan 2.1 14B (fast) single-stage with lightx2v 4-step LoRA, Wan 2.2 (5B) unified, Wan 2.1 (1.3B) base, and Mochi.
- **I2V**: Wan 2.2 (14B) two-stage, Wan 2.1 (14B 480p fp8) fallback, Wan 2.2 (5B) unified.
- **V2V**: Wan 2.1 (a fast denoise path needing no extra model) and Wan 2.1 VACE (a purpose-built video-to-video module, higher quality, requires its own download).
- **Lipsync**: Wan 2.1 InfiniteTalk (installed with the base video models) and EchoMimic V3 (a faster engine you install from the AI Models tab in Settings).

Auto-selection picks the best tier for your card; your manual override is saved per mode and wins on later launches.

### Steps and CFG: Base vs Distilled

Video has the same guidance mechanics as image, and the same two regimes:

- **Base Wan models** — 20 steps, CFG 5.0, uni_pc. This is the canonical Wan recommendation and gives the model room to build coherent motion.
- **4-step distilled path** — 4 steps, CFG 1.0. This ONLY works with the lightx2v 4-step distill LoRA, which the "Wan 2.1 14B (fast)" and "Wan 2.2 (14B)" presets apply for you. Running 4 steps / CFG 1.0 on a base model without that LoRA produces mush.

As with image models, CFG 1.0 means guidance is effectively off, so on the distilled 4-step path the negative prompt has little to no effect. On the 20-step / CFG 5.0 base path, the negative prompt (including the default "static" term) works normally.

### Resolution, FPS, and Duration

Defaults are tuned for the Wan family: 832×480 at 16 fps. Higher resolution and longer duration both cost VRAM and time quadratically-ish — if you hit out-of-memory, drop resolution or duration first, then step down a model tier. Keep clips short while iterating on the prompt; only commit to a long, high-res render once the motion is right.

### Camera Control

The Camera field injects standard camera-motion phrasing into the prompt (for example a slow push-in, a pan, or an orbit) so you get consistent, recognizable moves without hand-wording them. It composes with your written motion description — use the field for the camera and the prompt for what the subject does.

### Image to Video

I2V takes a still as the first frame and generates motion forward from it. It is the most reliable way to get a specific composition moving, because the model does not have to invent the scene — only animate it. Feed it a clean, well-composed image (something the Image tab produced, for instance) and describe the motion you want added.

### Video to Video

V2V transforms an existing clip. The plain "Wan 2.1" V2V option is a fast denoise pass that needs no additional model. "Wan 2.1 VACE" is a dedicated video editing/transformation module that produces higher-quality results but must be downloaded separately from Settings → AI Models.

### Remix

Right-click any video you generated and choose Remix to reload the exact settings it was made with — prompt, negative, mode, dimensions, steps, CFG, seed, and camera — into the Video tab. Tweak one thing and regenerate. This is the video equivalent of copying a seed: it lets you iterate deliberately instead of starting over. The settings come from the clip's metadata sidecar.

### Finalization and Provenance

Rendered frames are muxed into a faststart MP4 so the clip plays everywhere (VLC, browsers, Windows Media Player) rather than only in ffmpeg-aware players. An invisible watermark and a C2PA content credential are applied off the ComfyUI render queue during finalization, recording the model, parameters, and your creator identity without slowing the generation itself.

### Backend and Licensing

Video runs on ComfyUI locally via the Wan (2.1 / 2.2), Mochi, and InfiniteTalk model families plus the VACE module. As with every other tab, only license-clean models are offered by default, and each output carries a signed provenance record. Video is gated more aggressively on VRAM than any other feature — the 5090's 32 GB tier is the ceiling the app targets, and the two-stage 14B models are where it is aimed.
