---
label: "Performance, Cleanup & Tools"
icon: ":wrench:"
order: 95
permalink: /non-rvc/causal-voice-changer/performance-and-tools/
description: "You can record your sessions directly inside CausalVC Realtime (start conversion first):"
---
# Performance, Sound Cleanup & Extra Tools

## 1. Performance & Latency (`Performance` page)

### Buffering

- **Block size** (down to `10 ms` / `20 ms`): how much audio is converted at a time. Total delay is CVC's fixed **50 ms** lookahead on the 100 Hz v4 base (`60 ms` on legacy 50 Hz voices) + **1 chunk** + your sound card/virtual cable buffers. The default is `20 ms`.
  - Lower chunks = lower latency, but require a faster GPU.
  - If audio crackles or stutters (or if you are running on CPU on an older AMD card), raise **Block size** to `40 ms` or `60 ms+`.
- **Extra inference buffer**: how much recent speech the model looks back at for each chunk. More context gives steadier tone and pitch at a small GPU cost, **with zero added delay**.

### Inference & GPU

- **Pitch detector**:
  - **RMVPE (recommended)**: most accurate.
  - **FCPE**: lighter on the GPU.
  - **PM (fastest)**: fastest, but roughest.
- **Pitch smoothing** *(RMVPE only)*: tracks pitch as one continuous line so held notes don't wobble or flip octaves (no added delay).
- **Volume envelope**: `0` matches your microphone's loudness moment-to-moment; `1` keeps the model's own loudness.
- **Fast GPU replay** *(on by default)*: records the GPU's work once and replays it for every chunk - roughly **2× faster** and much steadier (for example, an RTX 5050 converts a `20 ms` chunk in `4.4 ms` instead of `9.7 ms`). Turn it **off** only if your GPU converts wrongly or fails to start with it.
- **Audio seam & quality helpers**:
  - **Match level across seams**: keeps high-frequency levels steady between chunks (no added delay).
  - **Hold context during silence**: remembers your last words during pauses so the first word after silence isn't slurred.
  - **Silence detection**: **Loudness** (`-50 dBFS`) is best for quiet rooms; **Voice detection (experimental)** uses RNNoise so fans/hum don't count as speech.

## 2. Sound Cleanup (`Sound cleanup`)

- **Input noise reduction**: removes keyboard, fan, or room noise before conversion:
  - **Hushwire (Amazon Voice Focus)** *(default)*: strongest cleanup and most natural voice; adds about **31 ms** delay. Its model is downloaded once from Amazon's servers only after you accept the prompt. Use the Hushwire model picker to choose the cleanup strength. `c20` is the default. `c10` uses the least CPU and removes the least noise. Higher settings remove more noise and use more CPU.
  - **RNNoise**: lighter cleanup with lower delay (**20 ms**).
- **Output noise reduction**: cleans hiss from the converted voice using spectral gating. Leave **off** unless you hear hiss, as it can make the voice slightly duller.
- **Vowel smoothing** is a global control in **Sound cleanup**.
- **Content look-back**: how much recent audio the model uses for each chunk. The default is `500 ms`, which helps keep sustained notes stable without adding delay.
- **Soften sudden treble** (off by default): smooths brief clicks when treble switches on mid-word (adds `5 ms` delay).

## 3. Recording (`Recording` page)

You can record your sessions directly inside CausalVC Realtime (start conversion first):
- **Separate files**: saves raw input and converted output as two separate files.
- **Mix**: saves input + output mixed together.
- **Split L/R**: raw input on the Left channel, converted output on the Right channel.

## 4. Library, Offline File Conversion & Logs

- **Library page**: search and sort your voices, **Rename**, **Move to Trash**, **Open folder**, **Add/Replace `.index`**, or **Export** any voice as a `.cvc` file with its settings.
- **Offline whole-file conversion**: to convert full audio files from the command line without using the live window, use the `causalvc.infer` module:
  ```bash
  uv run python -m causalvc.infer --help
  ```
- **Log page**: if something goes wrong, open the **Log** page and click **Save log** to export diagnostic logs for troubleshooting.
