## Simple

### The Timeline {.featured}

The Timeline is vAIdeo.bot's non-linear editor — the place you assemble clips into a finished piece. It has video tracks and audio tracks stacked over a shared playhead, and you build your edit by dragging pieces into place.

- **Drag** a clip along a track to move it in time, or onto another track.
- **Trim** either edge to shorten or extend what plays.
- **Snapping** helps things line up — clips catch on each other's edges, the playhead, and the start of the timeline.

If a clip sits in a slot longer than the source footage, choose how it fills the gap: **loop** (repeat), **stretch** (slow it to fit), or **hold** (freeze the last frame). What you see in the preview matches what the export will do.

### Transitions and the A/B Preview

To put a transition between two video clips, simply **overlap** them — slide the second clip so it starts before the first one ends. vAIdeo.bot treats that overlap as a transition and blends the clips across it.

- **Crossfade** (the default) dissolves one clip into the next.
- **Dip** fades through black.
- **Slide** pushes the new clip in.

Right-click a clip to change its transition type. The preview uses two video decks — an A deck for the outgoing clip and a B deck for the incoming one — so you actually see the dissolve happen while you scrub, not just a hard cut.

## Advanced

### Multi-Track Audio and Crossfades

Every audio track has a **gain** fader plus **solo** and **mute** — solo any track to hear it alone; mute drops it from the mix. Each clip also has its own volume and fade-in/fade-out handles.

When two audio clips overlap, the app adds an automatic **crossfade** across the overlap so the sound never jumps — and it lines the audio crossfade up with the video dissolve above it. Playback is mixed live through the browser's Web Audio engine across all your tracks at once, synced to the playhead. (The preview video decks are muted on purpose; the multi-track mix is what you hear.)

### Generate Into the Timeline

You do not have to make clips elsewhere and import them — you can generate straight onto the timeline.

- **Prompt lanes** hold sections you *describe* instead of media: type what a stretch of video, speech, or music should be.
- A **guide lane** holds still images that condition image-to-video, so a generated shot starts from a look you chose.
- Set an **In/Out range** and hit **Generate range** (the ⚡ button): every prompt section inside the range renders and each finished clip drops into its place. Shots can continue from the last frame of the clip before them, so a sequence flows.
- **Soundtrack** generates one song that the whole edit shares, laid on a single Soundtrack lane spanning the full length — not a different track per clip.

### Captions and Subtitle Export

Add captions to a clip and they travel with your edit. On export, vAIdeo.bot collects every clip's cues, rebases them to the finished timeline's running time, and writes a soft **`.srt`** subtitle file next to your MP4. Players like VLC and sites like YouTube pick it up automatically, and viewers can turn it on or off. It is a checkbox in the export dialog, so you can leave subtitles out when you do not want them.
