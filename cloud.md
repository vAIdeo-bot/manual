## Simple

### The Cloud Tab {.featured}

vAIdeo.bot is built to run entirely on your own machine — you never need the cloud, an account, or a subscription to make anything. The Cloud tab (shown as **Import** in the toolbar) is there for the times you *want* to reach out to an online AI service anyway: to use a model that is too big for your GPU, to offload a slow render, or to try a look only a particular provider offers.

It works just like the local tabs. Pick a provider, choose a model and a mode (image, video, or audio), type a prompt, and click Generate. The result downloads to your usual Images, Videos, or Music folder and shows up in your library next to everything you made locally. Press Ctrl+Enter to generate without reaching for the mouse.

### When to Use Cloud vs Local

Reach for **local** (the other tabs) most of the time — it is free, private, works offline, and nothing ever leaves your computer.

Reach for **cloud** when:

- You want a model that needs more VRAM than your card has.
- You want a render finished faster than your GPU can manage.
- A specific provider has a style or capability you want to try.

Everything else — privacy, cost, and working on a plane — favors staying local.

## Advanced

### Providers and API Keys

The Cloud tab is multi-provider. Switch providers from the dropdown and the model list, available modes, and aspect ratios update to match what that service supports.

Each provider needs its own API key, which you paste into the API Key box once. Keys are stored in your operating system's secure keyring — the same vault your browser and email client use — not in a plain settings file. A saved key is remembered per provider, so you only enter it the first time. You can update it any time from the same box.

### Safety and Provenance Still Apply

A cloud result is not treated as trusted just because it came from a big-name service. Every image or video you download is re-screened by vAIdeo.bot's own on-device content filter before it is kept — if the filter blocks it, or is unavailable, the file is withheld and deleted (a deliberate fail-closed safety hold).

Cloud output is also signed and marked exactly like local output: a C2PA content credential recording the provider and model, plus the invisible watermark. From the result you can send the file straight on to the Editor, the Timeline, the Mixer, or into Video as a starting frame — the same one-click hand-offs your local renders use.
