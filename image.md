## Simple

### What is the Image Tab?

This is where you make still images from a text description. Type what you want to see in plain English, pick a model, and click Generate. Everything runs locally on your GPU through ComfyUI — nothing is uploaded. Your image is saved to your Images folder and appears in the Assets panel on the left when it is done.

### Writing a Good Image Prompt

Describe the subject first, then the details: what it is, what it is doing, where it is, the lighting, and the mood. Concrete nouns and specific adjectives beat vague vibe words.

Working example: `a red fox curled asleep on a mossy log, soft morning light, shallow depth of field, forest background`.

The Style buttons (Photorealistic, Anime, Oil Painting, 3D Render, and more) append a tested suffix to your prompt so you do not have to remember the magic words. Pick one to steer the whole look in a single click.

Stuck for words? Type a rough idea and tap the **✨ Enhance** button under the prompt box. vAIdeo.bot's built-in on-device assistant rewrites it into a fuller, more descriptive prompt tuned to the image model you have selected — no cloud call, nothing uploaded. In Edit mode the same button reads "Sharpen edit" and tightens your change instruction instead.

### The Negative Prompt

The Negative Prompt field lists things you do NOT want (extra fingers, watermark, blurry). It works on most models — but not all. The fast "Turbo" and "schnell" models run with guidance turned off, which means they ignore the negative prompt entirely. vAIdeo.bot clears the field automatically for the models where it does nothing, so if the negative box empties itself when you pick a model, that is expected. See the Advanced section for the full explanation.

### Picking a Model

Different models trade speed, quality, and VRAM. You install them from Settings → AI Models; only the ones your GPU can run are selectable. In rough order of what to reach for:

- **Mage-Flow Turbo** — fast (4 steps), excellent quality, runs on a 16 GB card. A great everyday default. Its **Base** sibling is slower (30 steps) but takes a negative prompt and higher guidance for more literal control.
- **Z-Image Turbo** — very fast (8 steps), light on VRAM (12 GB).
- **Flux schnell** — fast, clean, reliable (Apache-2.0).
- **Qwen-Image** — best when you need readable text inside the image (signs, posters). Heavier. A **Layered** variant produces transparent-layer output, and an **Edit** variant powers instruction editing (see Create vs Edit).
- **HiDream-O1** — optional high-fidelity family for maximum detail. Install it from AI Models if your card has room.
- **AuraFlow** — supported as a bring-your-own checkpoint.

You can also bring your own **SDXL**, **SD 1.5**, or Pony checkpoints — drop them in, or browse and download community models straight from the built-in **CivitAI** browser (safetensors only; the loader refuses pickle formats).

When you pick a model, vAIdeo.bot automatically sets the right steps, guidance (CFG), and sampler for it. You can adjust afterward, but the defaults are chosen to produce a good image on the first try.

### Create vs Edit

The Image tab has two modes:

- **Create** — text-to-image. Describe a scene from scratch.
- **Edit** — instruction editing. Drop in an existing image and tell it what to change ("add a hot air balloon", "make it night"). This uses Qwen-Image-Edit and needs that model installed.

### Generating and Batch

Click Generate. The first render of a session is slow because the model loads into GPU memory; after that it is much faster. Turn up Batch to make several variations from one prompt with consecutive seeds, then keep the one you like. Image models are seed-sensitive, so batching is the fastest way to explore.

### One Setting to Know: the Model Snaps Its Own Recipe {.featured}

Every image model has its own "correct" number of steps and guidance value. Get them wrong and the image comes out washed-out, over-cooked, or pure noise. So when you pick a model from the dropdown, vAIdeo.bot snaps Steps, CFG, Sampler, and Scheduler to that model's tested recipe for you.

You do not have to memorize any of it. If you are curious what the numbers mean, or you want to hand-tune, the Advanced section lists the exact recipe for every model. The short version: leave the settings alone unless you have a specific reason, and change one thing at a time.

## Advanced

### Text to Image

Your prompt (plus any Style suffix) and the negative prompt are encoded and sent to the selected diffusion model on your GPU. The core controls:

- **Steps** — how many denoising iterations. More steps = more detail and more time, up to a point. Each model family has a sweet spot; going far above it wastes time or destabilizes the image.
- **CFG (Classifier-Free Guidance)** — how hard the model is pushed to follow your prompt. Higher = more literal, but too high looks fried and over-saturated. Distilled "Turbo/schnell" models are trained to run at CFG 1.0 (guidance effectively off).
- **Sampler** — the sampling algorithm. Options: euler, euler_ancestral, dpmpp_2m, dpmpp_2m_sde, dpmpp_sde, ddim, uni_pc.
- **Scheduler** — the noise schedule. Options: normal, karras, exponential, sgm_uniform, simple.
- **Denoise** — how much of the starting noise to replace. For text-to-image this is 1.0 (full denoise from pure noise). You only lower it for img2img-style partial regeneration.
- **Seed** — the random starting point. -1 picks a random seed each run; fix it to a positive number to reproduce or to compare two settings fairly.
- **Batch** — number of variations generated with consecutive seeds.

### Per-Model Recipes

When you select a checkpoint, vAIdeo.bot applies its recipe automatically. These are the exact values, so you know what changed:

- **Mage-Flow Turbo** — 4 steps, CFG 1.0, euler, simple, denoise 1.0. Microsoft Mage-Flow (MIT), 4-step distilled. Fast and high quality; runs on a 16 GB card in the int8 build.
- **Mage-Flow Base** — 30 steps, CFG 5.0, euler, simple, denoise 1.0. The non-distilled sibling: slower, but it honors the negative prompt and higher guidance for more literal control.
- **Flux schnell** — 4 steps, CFG 1.0, simple. Apache-2.0. The negative prompt is cleared automatically (it has no effect at CFG 1.0). Only the schnell variant is offered; Flux-dev is filtered out on license grounds.
- **Qwen-Image 2512** — 50 steps, CFG 4.0, simple. Best for legible in-image text. If you separately install the lightx2v Lightning LoRA, drop to 8 steps / CFG 1.0 by hand (the panel does not auto-detect the LoRA).
- **Z-Image Turbo** — 8 steps, CFG 1.0, simple, on a 12 GB card. Apache-2.0. The real trained recipe (res_multistep sampler, ModelSamplingAuraFlow shift) is baked into the workflow template and is non-tunable; the panel values just reflect what runs. The negative branch is zeroed out in the template, so the negative prompt is cleared automatically.
- **HiDream-O1** — optional high-fidelity family (MIT). Runs comfortably from ~12 GB. Its full trained recipe ships in the workflow template; pick it and generate — no manual tuning needed.
- **Qwen-Image Layered** — a Qwen-Image variant that emits transparent-layer output, on the 16 GB tier. Uses the Qwen-Image recipe.
- **Bring-your-own (SDXL, SD 1.5, AuraFlow, Pony)** — recognized when you supply the checkpoint. These honor the standard steps/CFG/sampler controls; SDXL and SD 1.5 use the classic 20–30 step, CFG 6–8 range. Download them through the CivitAI browser or drop your own files in.

Base default before any model is picked: 20 steps, CFG 7.0, euler, normal, denoise 1.0.

### The CFG 1.0 Gotcha: Negative Prompts Go Inert

This trips people up, so it is worth stating plainly. Classifier-Free Guidance works by comparing a "with your prompt" pass against a "with your negative prompt" pass and pushing away from the negative. At **CFG 1.0 there is effectively only one pass** — guidance is off — so the **negative prompt does nothing at all**.

Every fast distilled model here runs at CFG 1.0: Mage-Flow Turbo, Flux schnell, Z-Image Turbo. On those, typing "no extra fingers, no watermark" in the negative box changes nothing.

- For **Flux** and **Z-Image**, vAIdeo.bot clears the negative field when you select the model, so the empty box is honest about what will happen.
- For **Mage-Flow Turbo**, the field is left as-is — so you may see the default negative text sitting there looking active when it is actually inert. That is a known quirk; the text is ignored.

If you need negative prompts to actually work, use a model that runs guidance above 1.0: **Mage-Flow Base** (CFG 5.0) or **Qwen-Image** (CFG 4.0). There, the negative prompt steers the result.

### Denoise: Keep It at 1.0 for Text-to-Image

Denoise controls how much of the initial latent is noise the sampler is free to replace. Pure text-to-image starts from 100% noise, so denoise is **1.0**. Lowering it only makes sense for img2img, where you want to keep some of a starting image.

Note that **Edit mode also runs at denoise 1.0**. Qwen-Image-Edit does not work like img2img — it VAE-encodes your source image into the positive conditioning and samples full-denoise from an empty latent, so a reduced denoise would actually hurt it. If you inherited a 0.7 denoise from an older build in Edit mode, reset it to 1.0.

### Edit Mode (Qwen-Image-Edit)

Switch the mode toggle to Edit to do instruction-based image editing. Drop a source image into the drop zone and write the change as a directive ("add a hot air balloon in the sky", "turn the jacket red"), not a full scene description — the prompt label changes to "Edit Instruction" to remind you. Recipe: 40 steps, CFG 4.0, euler, simple, denoise 1.0, matching ComfyUI's official Qwen-Image-Edit-2511 demo. Requires the Qwen-Image-Edit model installed.

### LoRAs

The Image tab has two LoRA slots with independent strength sliders. Drop in compatible LoRA files (safetensors only — the loader default-denies pickle formats) to bias style or subject. LoRA compatibility is model-family specific: a Flux LoRA will not load on a Qwen-Image checkpoint.

### VRAM Tiers and Model Gating

Each model has a VRAM floor recorded in the manifest, and the picker greys out anything your card cannot run. Rough tiers: Z-Image Turbo ~12 GB, Mage-Flow int8 and Qwen-Image-Layered ~16 GB, Mage-Flow bf16 ~24 GB, Qwen-Image 2512 ~24 GB. The 32 GB (5090) tier unlocks the bf16 Mage-Flow build for maximum quality. You can disable auto-gating in Settings if you want to attempt a model above your tier, but expect out-of-memory errors.

### Backend and Licensing

Image generation runs on ComfyUI locally. The curated models are chosen to be clean for commercial use: Flux schnell (Apache-2.0), Z-Image Turbo (Apache-2.0), Mage-Flow (MIT, with an Apache-2.0 Qwen3-VL text encoder), Qwen-Image (including the Edit and Layered variants), and HiDream-O1 (MIT, optional). Every output receives a metadata sidecar and a C2PA content credential recording the model, parameters, and your creator identity. SDXL, Pony, SD 1.5, and AuraFlow are supported as bring-your-own families — supply your own checkpoint or download one from the built-in CivitAI browser — and are kept out of the curated default list.
