## Simple

### What is the Titles tab? {.featured}

The Titles tab is a freeform title designer — think of it as a little Photoshop for text on screen. Stack text, images, and shapes on a canvas, style and animate them, then drop the finished title straight onto your Timeline. Unlike captions, titles **are** rendered into the final video.

### Building a Title

- Add layers with **+ Text**, **+ Image**, and **+ Shape**.
- **Drag** a layer on the canvas to move it, drag its **corners** to resize, and drag the **top handle** to rotate.
- Reorder, hide, lock, duplicate, or delete any layer from the layer list on the left.
- Pick a **Preset** to start from a look, set the **Aspect** ratio and a **Duration** in seconds, or hit **New** for a blank canvas.

### Styling Layers

Select a layer and use the inspector on the right:

- **Text** — type your words and set font, weight, size, alignment, color, italics, line spacing, and letter spacing.
- **Image** — choose a picture and how it fills its box (Contain, Cover, or Stretch).
- **Shape** — a rectangle, ellipse, or line with a fill color and rounded corners.

Add finishing touches like a **Stroke** (outline), **Shadow**, **Glow**, **Gradient** fill, or **Blur**.

### Fonts

vAIdeo.bot ships with eight open display fonts — **Inter, Playfair Display, Oswald, Bebas Neue, Anton, Caveat, Pacifico, and JetBrains Mono** — plus your common system fonts. The bundled fonts look identical in the preview and in the exported video, so what you design is what you get.

### Animating and Adding to the Timeline

Give a layer an entrance and exit — **fade, slide, pop, reveal, or wipe** — with a direction, duration, and delay, then press play to preview the motion.

When it looks right, click **Add to Timeline →**. Your title becomes a clip on a dedicated title track and vAIdeo.bot switches to the Timeline, where it plays over whatever sits beneath it. Titles are burned into the video on export.

## Advanced

### Layers and Transforms

The composer is a multi-layer scene. Every layer carries a transform — **X, Y, Width, Height, Rotate°, Opacity** — and a type: **Text**, **Image** (PNG/JPG/WebP/BMP/GIF), or **Shape** (Rectangle/Ellipse/Line). Layers can be shown/hidden, locked, reordered (bring forward / send back), duplicated, and deleted.

Text layers expose font, weight (Regular/Bold/Light/Black), size, alignment (left/center/right), line-height, letter-spacing, color, and italic. Presets and aspect ratios come from a built-in set; the default scene is a lower-third, and duration ranges 0.5–30 seconds.

### Effects

Per-layer effects: **Stroke** (width + color), **Shadow** (blur + color), **Glow** (blur + color), **Gradient** fill (from/to color + angle, for non-image layers), and **Blur**.

### Motion and Keyframes

Each layer has an **In** animation (none, fade, slide, pop, reveal, or wipe — with direction, duration, and delay) and an **Out** animation (none or fade). For finer control, drop **keyframes** at the playhead on X, Y, scale, rotation, and opacity, and the composer animates between poses.

### Rendering and Export

**Add to Timeline** finds or creates a title/overlay track and appends a title clip carrying the full scene. Preview, timeline, and export all use the same renderer, so the title looks the same everywhere. On export, the title is rendered to a frame sequence and overlaid onto the video — titles are **burned into the final MP4**, unlike captions, which stay as a separate subtitle file.
