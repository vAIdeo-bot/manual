# EU AI Act Transparency Statement

**Last updated: July 28, 2026**
**Regulation (EU) 2024/1689 — Artificial Intelligence Act, as amended by the AI Omnibus (Council ST-9247-2026-INIT, 13 May 2026)**

Creative Mayhem UG ("the developer") publishes this transparency statement in accordance with the EU AI Act to provide clear, accessible information about the AI systems incorporated in vAIdeo.bot ("the Software").

---

## 1. AI Systems Overview and Classification

vAIdeo.bot incorporates the following AI systems. All systems run entirely on the user's local hardware. No AI processing occurs on remote servers.

| AI System | Function | Architecture | License | Classification |
|-----------|----------|--------------|---------|----------------|
| Mage-Flow (Turbo / Base) | Image generation from text | Diffusion transformer (4B params) | MIT | Potentially GPAI |
| FLUX.1 [schnell] | Image generation from text | Rectified-flow transformer (12B params) | Apache 2.0 | Potentially GPAI |
| Qwen-Image | Image generation with in-image text | Diffusion transformer | Apache 2.0 | Potentially GPAI |
| Z-Image Turbo | Fast image generation from text | Diffusion transformer | Apache 2.0 | Potentially GPAI |
| Wan 2.1 / 2.2 | Video generation (text-to-video, image-to-video) | Diffusion transformer (1.3B–14B) | Apache 2.0 | Potentially GPAI |
| Mochi 1 | Video generation from text | Diffusion transformer (10B) | Apache 2.0 | Potentially GPAI |
| Wan InfiniteTalk | Audio-driven talking-head lipsync | Diffusion transformer + audio encoder | Apache 2.0 | Narrow-task |
| ACE-Step 1.5 / XL / v1 3.5B | Music generation from text | Diffusion transformer (3.5B / 5B) | Apache 2.0 | Potentially GPAI |
| Qwen3-TTS | Text-to-speech synthesis | Autoregressive transformer (0.6B / 1.7B) | Apache 2.0 | Narrow-task |
| Seed-VC | Voice conversion | DiT + wavenet vocoder | MIT | Narrow-task |
| RVC | Retrieval-based voice conversion | HuBERT + pitch extraction | MIT | Narrow-task |
| Meta Demucs | Audio source separation (stems) | Hybrid transformer/waveform U-Net | MIT | Narrow-task |
| OpenAI Whisper | Speech-to-text transcription | Encoder-decoder transformer | MIT | Narrow-task |
| Spotify basic-pitch | Audio-to-MIDI transcription | Neural network (ONNX) | Apache 2.0 | Narrow-task |
| CLIP (content-safety filter) | On-device unsafe-content screening | Vision-language encoder (ONNX) | MIT | Narrow-task (safety component) |
| YuNet | Face detection (age-gate pipeline) | CNN (ONNX) | MIT | Narrow-task (safety component) |
| FairFace | Age estimation (age-gate pipeline) | CNN (ONNX) | CC-BY-4.0 | Narrow-task (safety component) |
| SilentCipher | Neural audio watermarking (AI-provenance mark) | Encoder + message-decoder DNN | MIT | Narrow-task |
| Invisible-watermark (dwtDctSvd) | Image/video AI-provenance mark | DWT-DCT-SVD signal watermark | MIT | Component (not standalone) |
| Prompt Enhancer (Copilot) | On-device prompt rewriting | Autoregressive transformer (1.5B) | Apache 2.0 | Potentially GPAI |

Bundled text encoders (Qwen3-VL, umt5, T5-XXL, Qwen2.5-VL) and neural vocoders (BigVGAN v2) are components that operate only inside the pipelines above and are not standalone AI systems.

**Classification notes:**

- *The image, video, and music generators* (Mage-Flow, FLUX.1 [schnell], Qwen-Image, Z-Image, Wan, Mochi, ACE-Step) may meet the variety-of-tasks test for general-purpose AI (GPAI) under Article 3(63) of Regulation (EU) 2024/1689 because they can generate a wide range of content from free-form natural-language prompts. We do not independently verify whether the upstream training compute reached the 10²⁵ FLOP presumption threshold under Article 51(2); that determination rests with the upstream model providers.
- *Prompt Enhancer (Qwen2.5-1.5B-Instruct)* is a general instruction-tuned language model and may meet the variety-of-tasks test for GPAI. vAIdeo.bot constrains it to a single function — rewriting the user's rough prompt into a stronger generation prompt — via a fixed system prompt, and it runs entirely on-device under a bundled local inference server (no prompt or output leaves the machine). Any GPAI obligations rest with the upstream model provider, not Creative Mayhem UG (see §1.1).
- *The content-safety models* (CLIP, YuNet, FairFace) perform a single, narrowly defined screening task and are integral safety components, not user-facing generators (see §1.3).
- All other bundled models perform a single, narrowly defined task (transcription, separation, pitch extraction, voice conversion, lipsync, etc.) and do not meet the variety-of-tasks test for GPAI.

### 1.1. System provider vs model provider

vAIdeo.bot is an **AI system provider**, not a GPAI **model provider**. We integrate pre-trained third-party models (listed above) into a system; we do not train GPAI models, fine-tune them at scale, or place GPAI models on the Union market.

The GPAI obligations in Articles 53–55 of Regulation (EU) 2024/1689 apply to model providers. They are therefore not directly applicable to Creative Mayhem UG. Any potential GPAI status of the bundled generators would place their upstream providers under those obligations, not us.

### 1.2. Not a high-risk AI system

vAIdeo.bot is not a high-risk AI system. It does not implement any of the use cases enumerated in Annex III of Regulation (EU) 2024/1689: no biometric identification or categorisation, no education access or grading, no employment screening, no creditworthiness or essential-services scoring, no law-enforcement or border-control use, no administration-of-justice or democratic-process use. It is also not covered by Annex I (it is not a safety component of any regulated product).

The on-device face-detection and age-estimation models (YuNet, FairFace) are used **solely** as an internal safeguard to refuse the generation of sexual content involving apparent minors (see §1.3 and §6). They do not perform biometric identification of specific individuals, do not categorise persons for any decision affecting them, and produce no output the user can access. Their use is a child-safety measure, not a high-risk application, and does not fall within Annex III.

Accordingly, the obligations of Chapter III of Regulation (EU) 2024/1689 do not apply.

### 1.3. Article 5 prohibited practices

The Software does not implement any of the practices prohibited under Article 5, including biometric categorisation for sensitive inferences, real-time remote biometric identification, social scoring, or emotion recognition in the workplace or educational settings.

The AI Omnibus introduces two additional prohibitions, applicable from 2 December 2026:

- **Article 5(1a)** — AI systems that generate or manipulate non-consensual intimate material.
- **Article 5(1b)** — AI systems that generate or manipulate child sexual abuse material.

vAIdeo.bot is not intended for either purpose. For systems where such generation is not intended, recital (6b) of the Omnibus requires "reasonable and adequate technical safety measures and other safeguards" against reasonably foreseeable misuse. Because vAIdeo.bot generates images and video as well as audio, its safeguards operate across all modalities:

- **Usage restrictions.** EULA §6.1 and the Content Policy prohibit generating sexual content involving minors, non-consensual intimate content, deepfakes intended to deceive or harm, and voice cloning without documented consent from the voice owner.
- **Always-on visual content-safety layer.** An on-device screening layer (CLIP semantic screening + a YuNet→FairFace age-estimation pipeline) inspects generation requests, source media, generated image/video output, and outbound publishing, and refuses to process content that pairs apparent minors with sexual context, or that constitutes non-consensual intimate imagery. This layer is a non-removable part of the Software; no setting, license tier, or support channel provides a version without it. It runs entirely on-device: it transmits nothing, reports nothing, and stores no screened content. It exists to refuse, not to surveil.
- **Prompt-level content gate (always-on).** Text prompts are screened by a compiled-in gate that refuses prompts pairing minor-referencing terms with sexual terms before the prompt reaches any model. The refusal cannot be disabled.
- **Output marking.** Every image, video, and audio output is marked as AI-generated with C2PA Content Credentials and an in-signal watermark (see §3). Marking is mandatory and cannot be disabled.
- **Voice consent verification.** A cryptographic voice-consent verifier checks loaded voice models against an embedded signature and the consent attestation recorded at creation time; unsigned or tampered models are flagged.
- **Notice and action.** An abuse-report pathway is provided at **info@vaideo.bot**.

---

## 2. Training Data Provenance

The developer selects bundled models with documented, legally defensible training-data provenance. If a user's AI-generated content is ever challenged, the model's training-data provenance is part of their defence.

### Image and Video Generation
Mage-Flow (Microsoft), FLUX.1 [schnell] (Black Forest Labs), Qwen-Image and Z-Image (Alibaba), Wan (Alibaba), and Mochi 1 (Genmo) are released under permissive licenses (MIT / Apache 2.0). Training-data documentation is maintained by each upstream model developer.

### Music Generation (ACE-Step)
ACE-Step is trained exclusively on licensed and public-domain audio; the model developer has documented a transparent training methodology that does not include copyrighted commercial recordings obtained without license.

### Voice, Speech, and Utilities
Qwen3-TTS (Alibaba, Apache 2.0), Seed-VC and RVC (voice conversion on user-provided input), Whisper (OpenAI), Demucs (Meta), and basic-pitch (Spotify) each maintain training documentation with their upstream developers.

---

## 3. AI-Generated Content Marking (Article 50(2))

### Mandatory C2PA signing
Every image, video, and audio file created by vAIdeo.bot carries a C2PA (Coalition for Content Provenance and Authenticity) content credential — a cryptographically signed, tamper-evident record documenting that the content was created with vAIdeo.bot, which AI model produced it, when it was created, the creator's identity (as provided by the user), and the full chain of tools applied.

C2PA is the open standard backed by Adobe, Microsoft, the BBC, and major camera manufacturers, and is identified by the European Commission's Draft Code of Practice on AI transparency as a satisfactory mechanism for Article 50(2). **Signing is mandatory and cannot be disabled.**

### In-signal watermarking (multi-layer marking)
In addition to the C2PA metadata layer, every AI-generated output carries an inaudible/invisible in-signal watermark embedded directly in the audio samples or image/video pixels (SilentCipher for audio; a DWT-DCT-SVD invisible watermark for images and video). Where C2PA metadata can be stripped on re-encode, the in-signal watermark survives common transformations (format conversion, compression, resampling). Together the two layers implement the multi-layer marking that the Commission's Draft Code of Practice describes as best practice for Article 50(2).

The watermark is applied only to AI-generated output; media the user imports is not watermarked, so the mark is never falsely asserted on a user's own material. A neural/in-signal watermark is a high-confidence indicator of AI origin, not cryptographic proof; it complements, and does not replace, the C2PA credential.

### Compliance deadline
The Article 50(2) machine-readable-marking obligation applies from **2 August 2026** under amended Article 111(4). vAIdeo.bot implements it by default from first market placement.

### User identity in credentials
Users control identity information via Settings → Provenance and may use pseudonyms or leave optional fields blank.

---

## 4. No Data Collection

vAIdeo.bot collects no personal data. All generation, processing, and file management occur locally on the user's machine; no audio, video, images, prompts, or generated content is transmitted to any server operated by the developer. See the Privacy Policy for the narrow cases where third-party infrastructure (software downloads, license activation, purchases) is involved. This satisfies the data-minimisation principle under GDPR Article 5(1)(c).

---

## 5. User Rights and Controls

### Transparency
Per-feature documentation is available in-app (press **F1**) and in the public User Manual; every output carries a per-file C2PA disclosure of how it was made.

### Human Oversight
Every generation is initiated and reviewed by the user. Nothing is generated, published, or transmitted automatically; the user chooses what to keep, edit, and share.

### Opt-Out and Control
AI features are opt-in per action. The user-configurable adult-content filter and all optional models are user-controlled — **except** the child-safety layer (§1.3), which is always active and cannot be disabled.

---

## 6. Synthetic Media Safeguards

### Consent (voice and likeness)
Voice cloning/conversion requires the user to record the voice owner's name and intended use; this attestation is embedded in the C2PA provenance of every generated file as a verifiable audit trail.

### Content Policy
The [Content Policy](CONTENT_POLICY.md) prohibits, across audio, image, and video: sexual content involving minors (absolute); non-consensual intimate content; deepfakes intended to deceive, defraud, defame, or harass; and impersonation of real persons in a manner likely to deceive or harm.

### Disclosure Support
The dual C2PA + in-signal marking lets downstream platforms and audiences detect AI origin.

---

## 7. Open-Source Transparency
The bundled models are released under permissive (MIT / Apache 2.0 / CC-BY-4.0) or documented open licenses; their weights and documentation are publicly available from their upstream providers. A complete component-and-license inventory is published as a machine-readable SBOM (CycloneDX) and in the Third-Party Notices.

## 8. Environmental Impact
All inference runs locally on the user's own GPU; there is no server-side compute. Typical generation draws on a consumer NVIDIA GPU for seconds to a few minutes per output.

## 9. Applicable Dates
- **2 August 2026** — GPAI transparency obligations and Article 50 transparency obligations in force. vAIdeo.bot's mandatory marking is implemented by default.
- **2 December 2026** — Article 5(1a)/(1b) prohibitions (AI Omnibus) in force. vAIdeo.bot's always-on multi-modal safety layer addresses reasonably foreseeable misuse.

## 10. Contact
For questions about AI systems, training data, or EU AI Act compliance:

**info@vaideo.bot**

---

## Sources
- Regulation (EU) 2024/1689 (Artificial Intelligence Act)
- Council document ST-9247-2026-INIT (AI Omnibus), 13 May 2026
- European Commission Draft Code of Practice on AI transparency

---

*Creative Mayhem UG — Germany*
