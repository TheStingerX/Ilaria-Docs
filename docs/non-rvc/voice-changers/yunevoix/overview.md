---
label: "Overview & Requirements"
icon: ":book:"
order: 99
permalink: /non-rvc/yunevoix/overview/
description: "YuneVoix is a real-time AI voice conversion application for Windows, powered by the YUNE engine."
---
# YuneVoix (YUNE)

**YUNE 2** is the default content engine for YUNE Base in LIVE, Song Cover and Karaoke. It filters input noise, clarifies words, preserves gentle whispers and breathing, renders laughter in the target voice and moves the timbre slightly closer to the target. The reported GPU block time drops from about 56 to 50 ms and memory use from about 5.3 to 4.3 GB. Select Whisper or WavLM+ in **Engine & timbre → Content engine** to compare. FlowEdit falls back to **Learned 4** with YUNE 2, as shown in the LIVE status line. To use FlowEdit, select Whisper or WavLM+.

**YUNE Light** now embeds the YUNE 2 encoder. Words are clearer in every preset and keyboard and mouse noise in pauses is 6–11 dB quieter. Timbre improves slightly while singing, laughs and whispers are preserved. CPU encoding drops from about 70 to 21 ms per block (roughly 3× faster). Waiting threads use less CPU. Streaming no longer recalculates pitch already emitted at block edges. Automatic pitch starts after voiced audio and glides. **Silence stays silent** fades in and out, and blocks use a 40 ms equal-power crossfade.

[Hugging Face (Download)](https://huggingface.co/JohnBlvck/YUNE/tree/main) · [Ko-fi (Support & Premium)](https://ko-fi.com/yunevoix)

YuneVoix is a real-time AI voice conversion application for Windows, powered by the **YUNE** engine. Just like RVC, it transforms your voice into someone else's - for both speech and singing, live or offline - but **without training an individual voice model**. Everything runs locally on your own graphics card: no cloud, no account, and your audio never leaves your PC.

> **Guide map:** [1. Overview & Requirements](overview.md) · [2. Install & Update](installation.md) · [3. Voice Bank & Live Usage](usage.md) · [4. Settings & Audio Quality](settings.md) · [5. Song Cover & Karaoke](song-cover-karaoke.md) · [6. Premium, Licensing & Help](premium-and-troubleshooting.md) · [7. Changelog](changelog.md)

## How it works

Instead of spending hours training a model on a dataset, YUNE creates a **Voice Bank** profile from a short reference recording of the target voice (**10–25 seconds**). *(Separate from that, the **FlowEdit 3+1** LIVE method also uses a **5–20 second** sample of your own plain voice as its starting point - for example, 15 seconds of your target voice in Voice Bank vs. 10 seconds of your own natural speech in `Settings → Voice & Timbre → Sample of your voice…`.)*

According to the developer documentation, the YUNE pipeline splits your voice into *what you say* and *how you say it*:

1. **Voice Bank & Speaker identity:** Stores a vocal profile (`.yvoice`) from a 10–25 second target recording without training a separate neural network from scratch.
2. **Content engine (`Whisper` or `WavLM+`):** Captures your words, timing, and articulation.
3. **Pitch tracking:** Follows your melody and intonation.
4. **Diffusion-based conversion:** Rebuilds the audio in the target speaker's timbre using the Voice Bank reference.
5. **Neural vocoder (`PC-NSF`):** Outputs full-band **44.1 kHz** audio.
6. **Audio processing:** Applies input cleaning, pitch/autotune tools, EQ/filters, and effects.

In **LIVE** mode, audio is processed in small blocks of about **160 ms**, with roughly **0.7 seconds** of total end-to-end delay at default settings (as reported by the developer).

## BASIC vs. PREMIUM

| Feature | BASIC (Free) | PREMIUM |
| --- | --- | --- |
| **LIVE voice changer** (speech & singing) | Included | Included |
| **Voice Bank** (create & share `.yvoice` voices) | Included | Included |
| **Pitch tools** (shift, autotune, stabilizer, harmony) | Included | Included |
| **Voice character & vocal effects** | Included | Included |
| **Input cleaning** (noise/click removal, speech gate) | Included | Included |
| **Song Cover** (separate vocals, convert, remix) | - | Included |
| **Karaoke** (sing along with on-screen lyrics) | - | Included |
| **Offline licence** | Not required | Per-PC `license.yvl` |

> **YuneVoix PREMIUM** is available to supporters on [Ko-fi](https://ko-fi.com/yunevoix). Access is handled privately via Ko-fi or DMs, and the licence works completely offline. See [Song Cover & Karaoke](song-cover-karaoke.md) and [Premium, Licensing & Help](premium-and-troubleshooting.md) for details.

## Key features

- **LIVE voice changer**: microphone in, converted voice out to any audio device (Discord, OBS, games, VRChat). Works for speaking and singing.
- **Voice Bank**: create a new `.yvoice` profile from **10–25 seconds** of clear recordings. YuneVoix can automatically separate the voice from music/noise and remove reverb.
- **Three model methods** (per developer documentation):
  - **Classic:** Earlier-version behavior with configurable `Model steps`, `Solver`, and guidance controls.
  - **Learned 4 steps:** Designed to achieve results similar to Classic 10 steps while using about **40%** of the model's GPU time and less GPU memory.
  - **FlowEdit 3+1:** Starts from your own source voice (5–20 second own-voice sample in LIVE; the song's vocal in Song Cover) instead of noise and aims to preserve breaths, whispers, laughter, and articulation better (reported at about **60%** of the model's GPU time).
- YUNE 2 is the default in LIVE, Song Cover and Karaoke. Choose Whisper or WavLM+ to use FlowEdit. The LIVE status line reports the Learned 4 fallback with YUNE 2.
- **Pitch tools**: manual or automatic pitch shift, autotune with key detection, gentle pitch stabilizer, vibrato depth, and live harmony (thirds, fifths).
- **Voice character, EQ & effects**: timbre strength, formant, warmth, softness, presence, de-esser, dynamic EQ, compressor, saturation, bitcrush, reverb, and peak limiter. See [Settings & Audio Quality](settings.md).
- **Song Cover & Karaoke (PREMIUM)**: re-sing full songs with automatic vocal separation or sing along to on-screen lyrics.
- **UI language selector**: English, German, Italian, Spanish, Polish, and Portuguese.

## System requirements

YuneVoix requires a **dedicated GPU** and cannot run on CPU only. Intel integrated/Arc graphics, macOS, and Linux are not supported.

| Component | NVIDIA (Recommended) | AMD |
| --- | --- | --- |
| **OS** | Windows 10 / 11 64-bit | Windows 10 / 11 64-bit |
| **GPU** | 8 GB+ VRAM (**12 GB recommended**), GeForce RTX recommended | Radeon **RX 7000 series** or newer, 12 GB+ VRAM (**16 GB recommended**) |
| **Driver** | Current NVIDIA driver | Current AMD Software: Adrenalin Edition driver |
| **Audio** | Microphone + **headphones** (required for live use) | Microphone + **headphones** (required for live use) |

**NVIDIA** uses ONNX Runtime 1.26 with CUDA 12 and retains the previous driver requirement. On **AMD**, DirectML remains the default. The experimental **AMD GPU** option in **Settings → Models and GPU** now uses AMD's Windows ML provider (ONNX Runtime 1.30) in place of MIGraphX. DirectML can now start when Radeon is not the first adapter, fixing `No requested allocator available`.

Next step: [Install and update YuneVoix](installation.md).
