## Simple

### Turn a Script into Narration {.featured}

Script mode (in the Voice tab) turns a written script into fully voiced, multi-speaker narration. Paste your script, click Parse, and vAIdeo.bot splits it into lines and works out who is speaking.

Write lines as `Name: dialogue` and each name becomes a speaker you can cast:

```
Narrator: Once upon a time...
Barnaby: I am not afraid!
Narrator: But the woods were dark.
```

A line with no name in front keeps whoever spoke last, so a long speech does not need the name repeated. When you Generate, every line is voiced and the whole set is assembled into one continuous narration — watermarked and signed once — and saved to your library.

### Casting, Emotion, and Re-rendering

Once a script is parsed you get a Cast list and a line-by-line editor:

- **Cast** — assign a built-in voice to each speaker. Changing the cast changes every line that speaker has, unless you have overridden a line individually.
- **Per line** — set a different voice, an emotion, and an intensity for any single line.
- **Listen** — play any rendered line on its own.
- **Re-render** — redo just one line, or tick several and re-render them as a batch, without regenerating the whole script.

You can save the script as a reusable asset and reload it later with its cast and settings intact. "Send to Mixer" lays the conversation out with one channel per speaker, in order, so you can hear it play back as a scene.

## Advanced

### Screenplay to Shot List

Beyond narration, vAIdeo.bot can read a full screenplay and plan the picture as well as the sound. It understands **Fountain**, the plain-text screenplay format: `INT.` / `EXT.` scene headings become scenes, and character names in ALL CAPS are detected automatically.

From there a coverage engine breaks each scene into a standard shot list — the way a real crew would cover it:

- an **establishing** shot to set the location,
- a **master** of the whole scene,
- **coverage** on each character,
- **reaction** shots, **inserts**, and dialogue close-ups.

Each shot arrives with its own generation prompt already filled in, so you have a storyboard's worth of starting points instead of a blank page.

### Planning and Driving Generation

The shot list is the plan the app generates from. Batch generation walks the shots for you, and each finished clip lands in place and assembles into the Timeline, ready to trim and arrange. Re-decompose a scene to rebuild its shots from the script if you change the writing (it will confirm first if you have hand-edited that scene's shots).

Throughout, the built-in on-device prompt assist — the same local model behind the ✨ enhance button elsewhere — sharpens each shot's wording toward the model you are generating with, so the phrasing fits the medium without you hand-tuning every prompt.
