---
label: "Changelog"
icon: ":memo:"
order: 94
permalink: /non-rvc/causal-voice-changer/changelog/
description: "Complete Causal Voice Changer (CVC) release history and changelog from v0.1.0 through v0.5.0, covering older NVIDIA GPU support, 100 Hz v4 base, and realtime fixes."
---
# Causal Voice Changer Changelog

[GitHub Releases](https://github.com/mojowozo/Causal-Voice-Changer/releases)

## v0.5.0 (2026-12-11)

Training now defaults to base v4.5. Realtime automatically downloads a pitch tracker and content encoder that are more robust to input noise, handles rough passages and octave errors better, adds a formant slider, disables the treble softener by default, and corrects misaligned voice index frames. The Training window adds a menu to resume earlier runs or remove unwanted training data.

[GitHub: v0.5.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.5.0)

---

## v0.4.7 (2026-12-04)

Realtime adds a look-back control defaulting to 0.5 seconds, moves global Input gain to Audio > Input and global Vowel smoothing to Sound cleanup, and adds a Hushwire model picker with c20 selected by default. High-end reshaping defaults to off for v4.5 voices, block sizes are shown in milliseconds, and Windows sliders track dragging correctly. Training saves its queue on close and reports steps per second averaged over the last 20 steps.

[GitHub: v0.4.7](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.7)

---

## v0.4.6 (2026-12-03)

A tighter upsampling filter reduces mirrored harmonics on voices built with base v4.5. Training is faster, high-end reshaping is adjusted, and a rare Windows crash when switching voices is fixed.

[GitHub: v0.4.6](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.6)

---

## v0.4.5 (2026-12-02)

Adds an optional v4.5 training base with reduced high-frequency harmonic aliasing and changes aimed at improving breaths. The Library shows which voices can be updated or retrained. Realtime adds a monitoring hotkey and Windows audio device filtering, handles overly bright microphones better, and fixes intermittent silence in recordings, an extra 10 ms of latency, and block-size persistence. The Library adds a folder icon.

[GitHub: v0.4.5](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.5)

---

## v0.4.4.1 (2026-11-30)

Makes Windows startup and setup more robust by using local Python, adds a Realtime smoothing toggle, and fixes text overflow when no models are available. Improved training frame loudness can reduce volume fluctuations with quiet inputs after retraining.

[GitHub: v0.4.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4.1)

---

## v0.4.4 (2026-11-29)

Fixes a memory leak when switching voices live, crossfades buffer underruns, and reduces v4 harmonic aliasing. The Library can delete whole voices, Hushwire adds about 31 ms of latency, and the default block size is 20 ms.

[GitHub: v0.4.4](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4)

---

## v0.4.3.1 (2026-11-29)

Fixes a `ResBlock.soft` error on Windows and release builds and adds support for four-part versions in the updater.

[GitHub: v0.4.3.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3.1)

---

## v0.4.3 (2026-11-29)

Adds a low-pass filter enabled by default to reduce v4 aliasing and a pitch curve with presets and a custom graph.

[GitHub: v0.4.3](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3)

---

## v0.4.2.1 (2026-11-24)

Fixes brief audio degradation after switching voices live.

[GitHub: v0.4.2.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2.1)

---

## v0.4.2 (2026-11-24)

Prepares the new voice in the background and switches at the next block. The shared noise gate now runs after Hushwire or RNNoise. Input filtering and peak limiting were also revised.

[GitHub: v0.4.2](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2)

---

## v0.4.1 (2026-11-22)

Moves the noise gate to **Audio**, enables mono ASIO output, and fixes Markdown in the updater.

[GitHub: v0.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.1)

---

## v0.4.0 (2026-11-22)

Adds 10 ms blocks, an optional pitch floor, smoother noise gating, and a corrected latency readout. No retraining is needed.

[GitHub: v0.4.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.0)

---

## v0.3.3.1 (2026-11-21)

- **Older NVIDIA GPU support:** Added support for older NVIDIA cards dropped by CUDA 13 (GeForce GTX 900/10 series, TITAN X/Xp/V, Quadro M/P) using the CUDA 12.6 PyTorch build (`cuda-pascal` / `run-realtime-gtx10.bat` / `run-training-gtx10.bat`).

---

## v0.3.3 (2026-11-21)

- **Realtime stability:** Improved realtime performance so a glottal period cannot exceed the `10 ms` causal period and cause audio degradation (requires no model rebuilds).
- **Windows & updater fixes:** Fixed window transparency on Windows and fixed a bug where the app could try to use the old engine after an update.

---

## v0.3.2 (2026-11-20)

- Minor release improving overall sound quality in both training and real-time inference.

---

## v0.3.1 (2026-11-20)

### New
- Added a **built-in updater** directly in the app. Automatic update checks run by default and can be toggled off in the **About** page.

### Fixes & Improvements
- Fixed a Windows bug where GPUs could fail to be detected.
- Improved real-time handling for lower-pitched voices to improve output quality.

---

## v0.3.0 (2026-11-19)

Upgrades the default 100 Hz base model to **v4 (`causalvc-base-v4-100hz`)** while keeping the same 50 ms model latency and full CUDA Graph support.

- **Improved laughter, sighs & whispers:** Replaced binary voiced/unvoiced switching with continuous periodicity confidence (`0..1`), smoothly blending harmonic pulse and breath turbulence.
- **CUDA-Graph spectral tone conditioning & L2-SP anchoring:** Voices trained on calm speech datasets retain natural laughter and whisper behavior.
- **Wider pitch range (`32 Hz - 1400 Hz`):** Expanded pitch tracking and continuous log-F0 register conditioning from deep vocal fry up to soprano notes so large upward shifts lighten naturally.
- **Dead-air silence & click rejection:** Added a dedicated silence floor loss cutting unvoiced mic-click and snap bleed by ~33-40 dB even when *Ignore background sounds* is off.
- **Seamless compatibility:** Existing installs automatically upgrade `weights/causalvc-base/` on next launch/build, and earlier 50 Hz and 100 Hz `.cvc` voices continue to run unchanged.

---

## v0.2.0 (2026-11-19)

Switches the default base model and streaming front-end from **50 Hz (20 ms frames)** to **100 Hz (10 ms frames)**.

- **Lower latency (`50 ms`):** Built on `causalvc-base-v3-100hz`, reducing algorithmic model delay from `60 ms` to `50 ms` while doubling temporal resolution on fast consonants and breaths.
- **Eliminated harmonic aliasing & frame-rate buzz:** Smooth raised-cosine Nyquist roll-off (`exc="bandlimit"`) and continuous fractional pitch interpolation (`smooth_in="p"`) reduce aliasing spurs and smooth glissandos/vibrato.
- **High-note pitch tracking (`350-1000+ Hz`):** Re-distilled pitch tracker (`-3` to `+14` semitones) and extended encoder distillation (EARS + VCTK + LibriTTS-R) prevent dropouts and octave flips on high notes.
- **Training & `.cvc` fixes:** Fixed single-file `--perturb` + self-index bug, added automatic bandwidth detection (`detect_fmax`) for 16/24 kHz source datasets, added a **Random microphone colour** toggle, and auto-bundled custom encoders/pitch trackers in `.cvc` exports (~46 MB standard).
- **CUDA Graph streaming:** Full CUDA Graph support for 100 Hz streaming down to `10 ms` / `20 ms` blocks.

---

## v0.1.1 (2026-11-17)

- **Pre-built app windows in releases:** Windows (`.zip`) and Linux (`.tar.gz`) archives now include built app windows so `.NET 10 SDK` or `Rust` are no longer required on first launch.
- **AMD Radeon RX 6000 fix on Windows:** Fixed library load order before PyTorch so AMD ROCm builds start properly (eliminating `"The engine is not available"` / Windows error `1114`).
- **Launcher & environment fixes:** Ensures the voice changer uses the launcher-installed Python environment, prints Python/PyTorch details on startup errors, and honors `CAUSALVC_GPU`.

---

## v0.1.0 (2026-11-17)

Initial public release of **Causal Voice Changer**:
- 48 kHz streaming voice changer with 60 ms look-ahead (lower latency than chunk-stitching RVC).
- **Training app** (`run-training.bat` / `run-training.sh`) with `bfloat16` training, queued builds, and no manual slicing needed.
- **Realtime app** (`run-realtime.bat` / `run-realtime.sh` - WinUI 3 on Windows, COSMIC on Linux) with per-voice pitch/Index controls, Hushwire/RNNoise denoising, **Soften sudden treble**, CUDA Graphs, recording, file input, and ASIO on Windows.
- Single-file `.cvc` voice format and NVIDIA CUDA + AMD ROCm GPU support.
- **Licence note:** Base model trained on EARS, VCTK, and LibriTTS-R (non-commercial due to EARS).
