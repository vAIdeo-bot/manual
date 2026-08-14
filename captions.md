## Simple

### What is the Captions tab? {.featured}

The Captions tab turns speech into on-screen subtitles. Drop in an audio or video clip, let vAIdeo.bot transcribe it, tidy up the lines, style how they look, and export a subtitle file that travels with your video. You work across four steps along the top: **Transcribe**, **Cues**, **Style**, and **Preview**.

### Step 1 — Transcribe

On the Transcribe tab, click **Pick audio/video** (or drag a clip from the Assets panel onto the drop box). It accepts common audio and video — MP3, WAV, M4A, FLAC, OGG, MP4, MKV, WebM, MOV, and more.

Choose a **Model** (higher quality is slower) and a **Language**, then click **Transcribe**. vAIdeo.bot runs Whisper, an open speech-recognition model, right on your machine — expect a minute or two depending on the clip length and model.

If your clip has music or background noise, tick **Extract vocals first** for much cleaner results. Already have a transcript? Use **Load existing transcript** to bring in a `.json`, `.srt`, or `.vtt` file instead.

### Step 2 — Cues

Your transcript appears as blocks on a timeline, one per caption line. Select a line and:

- **Split** it into two at a chosen word.
- **Merge** it with the next line.
- **Delete** it.

The full text sits underneath with a **Copy** button. A **profile** — Subtle, Dynamic, or Intense — sets how lively the captions read and how many words show at once.

### Step 3 — Style

Make the captions match your look:

- **Font** and **Size**.
- **Position** — top, center, or bottom of the frame.
- **Text** color and a **Glow / Accent** color.
- **Highlights** — type keywords (comma-separated) and they pop in your accent color.

These settings shape the on-screen preview.

### Step 4 — Preview

A 16:9 canvas shows how a caption line looks with your styling. Drag the playhead to scrub through it.

### Exporting Captions

On the Cues tab, export your captions as a file:

- **Export .srt** — the standard subtitle format players and YouTube understand.
- **Export .vtt** — the web subtitle format.
- **Export .txt** — the plain transcript, no timing.

When you export a video from the **Timeline**, vAIdeo.bot can also drop a matching `.srt` next to your MP4 automatically — there is an **Include subtitle sidecar** checkbox in the export dialog. Viewers then turn subtitles on or off in their own player.

## Advanced

### The Transcription Engine

Transcription runs **Whisper** locally through the ComfyUI backend: your audio is resampled to 16 kHz mono and returned as timed segments with word-level timings. Model options, fastest to most accurate: `tiny`, `base` (default), `small`, `medium`, `large-v3`. Language can be auto-detected or pinned to English, Spanish, French, German, Japanese, or Chinese.

Note: this transcribes in the spoken language only — there is no translate-to-English option.

**Extract vocals first** routes the audio through stem separation before transcription, which sharply improves accuracy on songs and noisy recordings.

### Editing Cues

Each cue is a block sized to its duration. Select a cue, then click a word to set a split point; the toolbar offers **Split at word**, **Merge with next**, and **Delete cue**. Word timings come from Whisper, so splits land on real word boundaries.

The profile (Subtle / Dynamic / Intense) controls both the animation feel and how words are grouped into cues — Intense packs fewer words per line for a punchier read. Changing it re-groups the cues.

### Styling — and What It Actually Affects

Font (free text, default Inter), Size (12–200, default 48), Position (top/center/bottom), a Text color, and a Glow/Accent color drive the preview; Highlight keywords render in the accent color.

**Important:** caption styling — fonts, colors, glow, highlights, and the animation profiles — applies to the **on-screen preview only**. It is **not burned into the exported video**. On timeline export, captions are written as a soft `.srt` subtitle sidecar next to the MP4 — plain timed text that the viewer's player styles — not painted into the pixels. If you need styled, always-on text baked into the frame, use the **Titles** tab.

### Subtitle Sidecars

Export writes `.srt` (SubRip), `.vtt` (WebVTT), or `.txt` (plain prose, no timestamps). Whenever your cues change, vAIdeo.bot also auto-saves an `.srt` next to the source file, so the Timeline can rediscover a clip's subtitles and rebase their timing to the finished edit's running length on export.
