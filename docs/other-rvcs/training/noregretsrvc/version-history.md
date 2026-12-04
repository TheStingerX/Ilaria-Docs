---
label: "Version history"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Version history

> **Latest release** · [Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.3.0

**Training.** FP16 is the default. The release removes gradient-clipping references from the interface and diagnostics. Normalization uses two-stage gated LUFS measurement at −23 LUFS with a −1.0 dBTP ceiling. Preprocessing, feature extraction and pretrained downloads show progress.

**Recovery.** The rescue exporter checks the extraction function and preserves the required model configuration. Zero-epoch crashes and non-zero exits show failure. The WebUI reconnects to active jobs after refresh and blocks restart or update while training.

**Kaggle and interface.** Localtunnel waits for Streamlit and retries missing assets. The workspace is centered at 1060 px, Step 3 has four groups and 12 quick picks are in a drawer.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

**Training.** ETA excludes GPU warmup and includes checkpoint saves. Progress hides at completion. The release documents multiscale Mel (512/1024/2048), EMA 0.999, gradient norm limit 50 and −23 LUFS. Diagnostics cover saturation, Mel/KL/feature matching losses, G/D balance, clipping and EMA. Audio cleanup aims to preserve breaths and improve FAISS retrieval.

**Kaggle and samples.** Notebook files load from GitHub with Localtunnel, Horizon, Ngrok or Kaggle Inline. Epoch counts are synchronized. RMVPE and ContentVec are checked and repaired. Live Monitor can copy errors. The model inspector reports dataset, batch, epochs, steps and pretrain with individual confidence. Proposed Apply uses measured F0 to suggest a shift toward 155 Hz. Six UK WAVs and five UK Edge voices join the samples. Matching indexes are selected automatically and outputs use ModelName-SampleName with duplicate numbering.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Adds generator EMA, multi-scale Mel loss (512, 1024 and 2048), gradient clipping and FAISS `nprobe` tuning. Dataset normalization defaults to −20 LUFS. The default sample rate remains 32 kHz.

Removes the single-GPU Applio parity toggle. With Dual T4, per-GPU batches of 2 and 4 give effective batches of 4 and 8. ETA filtering, epoch totals and duplicate save markers are fixed. The dataset path stays blank when no dataset is detected.

[Release history · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Initial public beta. The release notes identify it as the base release.

[Release history · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
