vAIdeo.bot — Third-Party Notices
=================================

Version: 20260724
Components: 1079 (full list in Settings > Licenses within the app)

This product includes third-party software components listed below.
Each component is subject to its own license terms. The complete
machine-readable Software Bill of Materials (SBOM) is embedded in
the application at src-tauri/assets/sbom_licenses.json and viewable
from Settings > Licenses.

===============================================================================
vAIdeo.bot ORIGINAL CODE
===============================================================================

vAIdeo.bot application (Rust/Tauri/Svelte)
  Copyright (c) 2025-2026 Creative Mayhem UG
  Proprietary. All rights reserved.

vAIdeo_nodes (SaveAudioWAV)
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: Apache License 2.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

ComfyUI-ChordMidi (ChordDetect, MidiTranscribe)
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: Apache License 2.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

00_vAIdeo_rvc_patch
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

00_vAIdeo_torchaudio_patch
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

vAIdeo_whisper_patch
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

vAIdeo_xl_patch (RaidioXLLoader)
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

vAIdeo_aimdo_reset
  Copyright (c) 2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

00_vAIdeo_safe_load_patch
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

zz_vAIdeo_rvc_bool_fix
  Copyright (c) 2025-2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

zz_vAIdeo_rvc_loadaudio_alias
  Copyright (c) 2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

zz_vAIdeo_rvc_infer_audio_fix
  Copyright (c) 2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

zz_vAIdeo_rvc_train_dir_fix
  Copyright (c) 2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

zz_vAIdeo_rvc_train_quote_fix
  Copyright (c) 2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

_python_embeded_overrides/sitecustomize.py
  Embedded Python interpreter customisation (single-rank dist no-op,
  DDP passthrough, matplotlib tostring_rgb shim).
  Copyright (c) 2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

_python_embeded_overrides/fairseq
  Embedded Python fairseq replacement (transformers.HubertModel-backed
  shim for RVC training feature extraction; the embedded Python
  distribution can't pip install real fairseq).
  Copyright (c) 2026 Creative Mayhem UG
  License: GNU General Public License v3.0
  Source: https://github.com/vAIdeo-bot/vAIdeo-nodes

===============================================================================
GNU GENERAL PUBLIC LICENSE VERSION 3 (GPL-3.0)
===============================================================================

The following components are licensed under GPL-3.0. They run as
separate processes and communicate with the vAIdeo.bot application
via localhost HTTP/WebSocket API. The proprietary Rust binary does
not link to, embed, or compile any GPL-3.0 code. Users may freely
modify all GPL-3.0 components. Source code is available at the URLs
below.

ComfyUI
  AI inference backend.
  Copyright (c) Comfy Org
  Source: https://github.com/comfyanonymous/ComfyUI
  License: GNU General Public License v3.0
  https://www.gnu.org/licenses/gpl-3.0.html

comfy-aimdo
  AI Model Dynamic Offloader for ComfyUI — VRAM allocator that
  on-demand offloads model weights when the primary PyTorch
  allocator comes under pressure. Native lib (aimdo.dll / aimdo.so)
  shipped via the comfy-aimdo pip package in python_embeded.
  Copyright (c) rattus / Comfy Org
  Source: https://github.com/Comfy-Org/comfy-aimdo
  License: GNU General Public License v3.0
  https://www.gnu.org/licenses/gpl-3.0.html

ComfyUI-QwenTTS
  Qwen3-TTS ComfyUI integration node.
  Source: https://github.com/AIFSH/ComfyUI-QwenTTS
  License: GNU General Public License v3.0

SeedVC-ComfyUI
  Seed-VC voice conversion ComfyUI node.
  Source: https://github.com/AIFSH/SeedVC-ComfyUI
  Underlying model: https://github.com/Plachtaa/seed-vc (GPL-3.0)
  License: GNU General Public License v3.0
  Note: AIFSH upstream has no LICENSE file. The node imports
  seed-vc directly; under GPL inheritance the redistributed
  binary is GPL-3.0. Memescreamer's mirror added an MIT LICENSE
  (Copyright 2024 memescreamer); that is not legally valid
  relicensing of upstream code, and is incompatible with the
  underlying seed-vc GPL-3.0 in any case. License audit
  2026-04-26 corrected this.

Seed-VC (model weights)
  Zero-shot voice conversion.
  Source: https://github.com/Plachtaa/seed-vc
  License: GNU General Public License v3.0
  Note: Plachtaa's repo is archived (Nov 2025). LICENSE file +
  GitHub sidebar both confirm GPL-3.0. Was incorrectly recorded
  as MIT prior to the 2026-04-26 audit.

===============================================================================
APACHE LICENSE 2.0
===============================================================================

ComfyUI_ACE-Step
  ACE-Step ComfyUI integration.
  Source: https://github.com/ace-step/ComfyUI_ACE-Step
  License: Apache License 2.0
  https://www.apache.org/licenses/LICENSE-2.0

ACE-Step 1.5 model weights (Standard + XL)
  Generative music model.
  License: Apache License 2.0

Qwen3-TTS model weights (all variants: 0.6B, 1.7B, tokenizer)
  Text-to-speech model by Alibaba Cloud.
  Source: https://github.com/QwenLM/Qwen3-TTS (LICENSE = Apache-2.0)
  License: Apache License 2.0

Spotify basic-pitch
  Audio-to-MIDI transcription model (ONNX).
  Source: https://github.com/spotify/basic-pitch
  License: Apache License 2.0

FairFace (age classification model weights)
  Facial age classifier used by the minors-safety age gate (child-safety).
  Kärkkäinen & Joo, "FairFace: Face Attribute Dataset for Balanced Race,
  Gender, and Age for Bias Measurement and Mitigation."
  Source: https://github.com/joojs/fairface
  ONNX export: https://github.com/yakhyo/fairface-onnx (code: MIT)
  License: Creative Commons Attribution 4.0 International (CC BY 4.0)
  https://creativecommons.org/licenses/by/4.0/

YuNet (face detection model weights)
  Lightweight face detector used by the minors-safety age gate (child-safety).
  Wu, Peng & Yu, "YuNet: A Tiny Millisecond-level Face Detector."
  Source: https://github.com/opencv/opencv_zoo (models/face_detection_yunet)
  License: MIT License

RMVPE
  Pitch extraction model.
  Source: https://github.com/Dream-High/RMVPE (LICENSE = Apache-2.0)
  License: Apache License 2.0
  Note: yxlllc/RMVPE is a fork inheriting the same Apache-2.0
  LICENSE file; either possible upstream is Apache-2.0. Was
  incorrectly recorded as MIT prior to the 2026-04-26 audit.
  The rmvpe.pt weight file ships bundled inside our
  memescreamer/Seed-VC HF repo; the source URL above points at
  the canonical code/weights upstream for attribution.

opencv-python-headless (Apache-2.0 portion — OpenCV C++ runtime)
  Source: https://github.com/opencv/opencv (since 4.5+)
  License: Apache License 2.0
  See also the MIT entry below for the python wrapper layer of the
  same wheel; the wheel is a dual-licence bundle.

===============================================================================
MIT LICENSE
===============================================================================

ComfyUI-RVC
  RVC (Retrieval-based Voice Conversion) ComfyUI node.
  Source: https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI
  License: MIT

ComfyUI-Demucs-AudioSeparator
  Demucs stem separation ComfyUI node — thin glue code over Meta Demucs.
  Source: https://github.com/Meisoftcoltd/ComfyUI-Demucs-AudioSeparator
  Underlying library: https://github.com/facebookresearch/demucs (MIT
    since 2020-04-13, commit 25dada5)
  License: MIT (treated as MIT through the underlying Demucs library)
  Note: the wrapper code at Meisoftcoltd has no LICENSE file in its
  repository (verified 2026-04-26: GitHub API license=null, no
  file named license, no license text in README, no header
  comment in demucs_nodes.py). The underlying Meta Demucs library
  the wrapper imports is unambiguously MIT. We treat the bundle
  as MIT pending upstream clarification from Meisoftcoltd. If a
  LICENSE file is added or revised at the source repo, this entry
  should be re-verified. License audit 2026-04-26.

Meta Demucs
  Source separation model.
  Source: https://github.com/facebookresearch/demucs
  Copyright (c) Meta Platforms, Inc.
  License: MIT

OpenAI Whisper
  Speech recognition model.
  Source: https://github.com/openai/whisper
  License: MIT

faster-whisper
  CTranslate2-based Whisper inference.
  Source: https://github.com/SYSTRAN/faster-whisper
  License: MIT

BigVGAN v2 (22kHz + 44kHz)
  Neural vocoder by NVIDIA.
  Source: https://github.com/NVIDIA/BigVGAN
  License: MIT

CAMPPlus
  Speaker embedding model.
  Source: https://github.com/modelscope/FunASR
  License: MIT

RVC pretrained models (HuBERT, discriminators)
  Source: https://huggingface.co/lj1995/VoiceConversionWebUI
  License: MIT

rubato
  High-quality audio resampling (sinc interpolation).
  Source: https://github.com/HEnquist/rubato
  License: MIT

realfft
  Real-to-complex FFT wrapper.
  Source: https://github.com/HEnquist/realfft
  License: MIT

opencv-python-headless (MIT portion — python wrapper)
  Source: https://github.com/opencv/opencv-python (LICENSE.txt = MIT)
  License: MIT
  Note: the wheel is a dual-licence bundle — see the Apache-2.0
  entry above for the OpenCV C++ runtime it embeds. The wheel
  ALSO bundles its own ffmpeg internally for cv2.VideoCapture
  support; that bundled ffmpeg is internal to the OpenCV wheel and
  separate from our own minimal audio-only ffmpeg (LGPL-2.1-or-later),
  listed in the OTHER LICENSES section below, which we ship as our
  top-level audio tool.

picklescan
  Pickle-file static analyzer (loaded by 00_vAIdeo_safe_load_patch).
  Source: https://github.com/mmaitre314/picklescan
  License: MIT

===============================================================================
BSD-3-CLAUSE LICENSE
===============================================================================

WaveSurfer.js
  Waveform visualization.
  Source: https://github.com/katspaugh/wavesurfer.js
  License: BSD-3-Clause

soundfile (Python wrapper)
  Audio file I/O — Python bindings (ships libsndfile binary inside
  the wheel; see LGPL-2.1 entry below).
  Source: https://github.com/memescreamer/python-soundfile/tree/0.13.1
  Upstream: https://github.com/bastibe/python-soundfile
  License: BSD-3-Clause

===============================================================================
OTHER LICENSES
===============================================================================

Stable Diffusion 1.5 (vAIdeo-only image model)
  Source: https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5
  License: OpenRAIL-M (CreativeML)
  The model weights are licensed under the CreativeML Open RAIL-M license,
  which permits commercial use but propagates USE RESTRICTIONS to you: the
  model must not be used to produce unlawful, harmful, or deceptive content
  (see the full restriction list in the license and in the EULA's AI
  components section). The full license text ships with the model files and
  is available at the source URL above. This is a content-tier component
  (separate download, never linked into the application binary).

Python (CPython, embedded)
  Source: https://www.python.org
  License: PSF License

PyTorch / torchaudio
  Source: https://pytorch.org
  License: BSD-3-Clause

Svelte
  Frontend framework.
  Source: https://svelte.dev
  License: MIT

Tauri
  Application framework.
  Source: https://tauri.app
  License: Apache-2.0 / MIT

Symphonia
  Rust audio decoding.
  Source: https://github.com/pdeljanov/Symphonia
  License: MPL-2.0

cpal
  Cross-platform audio output.
  Source: https://github.com/RustAudio/cpal
  License: Apache-2.0

libsndfile (C library, bundled inside the soundfile wheel)
  Audio file I/O — C library; ships as
  _soundfile_data/libsndfile_x64.dll inside the python-soundfile
  wheel. Version 1.2.2 (per DLL VersionInfo + COPYING in wheel).
  Source: https://github.com/memescreamer/libsndfile/tree/1.2.2
  Upstream: https://github.com/libsndfile/libsndfile
  License: LGPL-2.1
  LGPL §6 relinking: the shared library ships as a single
  pre-compiled DLL at the path above (resolved at runtime via the
  Python soundfile package's dynamic-load layer). To exercise the
  LGPL §6 right to use a modified version, replace
  Backend/comfyui_portable/python_embeded/Lib/site-packages/_soundfile_data/libsndfile_x64.dll
  inside your vAIdeo.bot installation with a self-built or
  third-party libsndfile of the same major version. The Python
  soundfile wrapper loads any libsndfile that matches the public
  C ABI of the version it was built against (1.2.x). Source code
  for libsndfile 1.2.2 is available from the upstream repo above
  and from the memescreamer mirror; for build instructions and
  questions, contact info@vAIdeo.bot.

ffmpeg (our own minimal, audio-only build — version 7.1.1-vaideo-audio)
  Multimedia framework, invoked as a separate OS process via
  std::process::Command for audio decode/encode, stem muxing, and
  timeline export. No ffmpeg library (libavcodec, libavformat,
  libavutil, etc.) is linked, embedded, or compiled into the
  vAIdeo.bot binary — they are separate works distributed together.
  Upstream source: https://ffmpeg.org
                   https://git.ffmpeg.org/ffmpeg.git
  License: LGPL-2.1-or-later. We build the binary ourselves
  (tools/ffmpeg-minimal/Dockerfile) WITHOUT --enable-gpl and WITHOUT
  --enable-version3, so no GPL-only component (libpostproc, the
  x264/x265 wrappers) and no patent-encumbered video encoder is
  compiled or linked; the shipped binary is the ffmpeg core's own
  LGPL-2.1-or-later. Verify via `ffmpeg.exe -version`: the
  configuration line contains neither flag. Full provenance audit in
  docs/foss-compliance/ffmpeg.md.
  Statically linked third-party libraries (each a separate SBOM
  component with embedded_in_component == ffmpeg):
    - LAME / libmp3lame 3.100 — LGPL-2.0-or-later — https://lame.sourceforge.io
    - libvorbis 1.3.7 — BSD-3-Clause — https://xiph.org/vorbis
    - libogg 1.3.5 — BSD-3-Clause — https://xiph.org/ogg
    - opus 1.5.2 — BSD-3-Clause — https://opus-codec.org
    - zlib 1.3.1 — Zlib — https://zlib.net
  LGPL §6 relinking (ffmpeg core + LAME are statically linked): the
  complete, reproducible means to rebuild a drop-in ffmpeg.exe are
  published — tools/ffmpeg-minimal/Dockerfile + build.ps1 pin the exact
  toolchain, source versions, and configure line, which the binary's
  own -version output reproduces. Each library's canonical release
  tarball is linked in the SBOM and mirrored to memescreamer/foss-sources.

7-Zip
  Archive extraction (used during setup).
  Source: https://www.7-zip.org
  License: LGPL-2.1 / BSD-3-Clause

Additional permissive-license families
  Present across the dependency tree; each component is subject to its own
  license terms, with the complete per-component list + verbatim license texts
  in the SBOM (src-tauri/assets/sbom_licenses.json / Settings > Licenses):
    - Unicode-3.0 — ICU4X internationalization crates (icu_*).
      Source: https://github.com/unicode-org/icu4x
    - PSF-2.0, Python-2.0, CNRI-Python — Python Software Foundation license
      family (matplotlib, typing_extensions, greenlet, regex, and others).
      Source: https://docs.python.org/3/license.html
    - BSD-2-Clause — two-clause BSD components (Pygments, and others).
    - HPND — Historical Permission Notice and Disclaimer (Pillow).
    - CDLA-Permissive-2.0 — Community Data License Agreement, Permissive 2.0
      (webpki-roots, the Mozilla CA certificate set).
    - bzip2-1.0.6 — the bzip2 / libbzip2 license (libbz2-rs-sys).
    - Unlicense, CC0-1.0 — public-domain-equivalent dedications (filelock,
      ppmd-rust, and others).

===============================================================================
FULL COMPONENT LIST
===============================================================================

The complete list of 1079 components with versions, licenses, and
homepage URLs is available:

  - In-app: Settings > Licenses
  - On disk: src-tauri/assets/sbom_licenses.json

===============================================================================
END OF THIRD-PARTY NOTICES
===============================================================================
