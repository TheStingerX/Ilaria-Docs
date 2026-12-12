---
label: "Version history"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Version history

> **Latest release** · [Beta 0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.1

**Lightning AI.** Import the Lightning notebook into a Studio. Run initial setup on CPU if needed, switch to a GPU before launching, then open the forwarded port 6969. Files persist across restarts. Idle shutdown defaults to 15 minutes after a job or one hour without a job, configurable in Settings. BF16 falls back to FP16 on unsupported GPUs such as T4.

[0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.0

**Train** prepares data, extracts features and runs training. **Convert** includes samples, TTS and file conversion. Select the `.pth` and optional `.index`; automatic index selection is optional. **Models** includes Voice Blender and exports. **Diagnostics** uses measured training data and listening ratings. Peak normalization is off by default and targets 0.9 when enabled. Index building can run independently after feature extraction.

[0.6.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.0)

## Beta 0.5.0 / 0.4.0

v0.5.0 rebuilt the WebUI into five tabs, removed the Studio notebook generator and Kaggle Inline, pinned Applio 3.7.2 and Gradio 6.33.0, and removed the ineffective multi-scale Mel and EMA patches. v0.4.0 migrated from Streamlit to Gradio and rebuilt checkpoint recommendations from measured metrics and listening feedback.

[0.5.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.5.0) · [0.4.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.4.0)

## Beta 0.3.0

### Training, recovery and export

- FP16 is the default. References to gradient clipping were removed from the interface, diagnostics and generated Streamlit WebUI.
- Loudness normalization uses two-stage, K-weighted gated measurement (ITU-R BS.1770), a target of −23 LUFS and a smooth −1.0 dBTP true-peak ceiling.
- Progress bars appear below **Preprocess Dataset**, **Extract Features** and **Download Pretrained**.
- Rescue export inspects the `extract_model` signature, maps checkpoint iterations and loads checkpoints with `weights_only=False`. The fallback that could save a model without its required `config` was removed.
- Non-zero exit codes, returned failure strings (including ✖ or “failed”) and crashes before the first completed epoch now preserve the failed status.
- Training logs go directly to files and training starts in a separate process session using `start_new_session=True`. This avoids pipe failures on WebUI restart. Refresh reconnects to an active job. Restart and update buttons are blocked during training.

### Kaggle and Streamlit

- Localtunnel waits for both Streamlit's `/_stcore/health` endpoint and the root page. Static chunks are preloaded and missing assets retried. The changes address incomplete inputs and related login and script-loading errors.
- CSS, headers, login cards and toasts render through `st.html()`, fixing cases where style and div markup appeared as text. The Localtunnel install uses `--silent --no-fund --no-audit` to reduce npm log noise.
- Localtunnel's free service may ask for IP confirmation. Horizon and Ngrok do not show that screen.

### Interface

- Studio and Streamlit center the workspace at 1060 px, keeping the wider header and tabs. Cards and toasts have softer borders.
- The update removes rerun opacity flicker and adds smooth scrolling and lightweight fade-ins for tabs, cards, accordions, progress and controls.
- Samples uses a compact readiness strip and a drawer for the 12 quick picks. Training Step 3 has four groups. Free Samples, Diagnostics, Models and Settings use rebalanced grids in the preview and generated WebUI.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

### Training and diagnostics

- For long runs, **Estimated Finish Time** excludes GPU warmup and includes checkpoint saves. The progress meter and ETA disappear at the final epoch or final checkpoint. Kaggle now displays the actual number of completed epochs.
- Multi-scale Mel uses 512, 1024 and 2048. Generator EMA uses decay 0.999. The gradient norm limit is 50 and loudness defaults to −23 LUFS in this beta.
- Sample cleanup aims to preserve natural breaths and expression while reducing rumble and grunts in pauses. FAISS index retrieval was improved.
- Diagnostics track saturation, Mel and KL losses, feature matching, generator/discriminator balance, clipping and EMA. The release describes a 24% cap on the reported overtraining risk when the audio is clean, except in cases of serious numerical instability. This is a diagnostic heuristic. Evaluate checkpoints by listening.

### Kaggle and model inspection

- The notebook replaces embedded encoded code and Cloudflare binaries with readable GitHub files. UI access options are Localtunnel, Horizon, Ngrok and Kaggle Inline (No Tunnel).
- Fixes a sample-generation crash and automatically verifies or repairs essential RMVPE and ContentVec files. **Copy Errors** is available in Kaggle Live Monitor.
- In **Samples → Step 1**, the model inspector reads Dataset, Batch Size, Epochs, Steps and Pretrain Used from the checkpoint and reports confidence separately for each field.

### Samples and controls

- Sample cards and Master Pitch show detected F0 and a semitone proposal toward 155 Hz. **Proposed Apply** applies it. Pitch controls support 0.1-semitone steps.
- Adds three British male and three British female WAVs to Free Samples and Quick Test, for 12 entries across the two views. The UK Edge-TTS voices are Ryan, Thomas, Sonia, Libby and Maisie.
- Exports use `ModelName-SampleName` with numbering for duplicates. Selecting a `.pth` automatically selects its matching `.index` when found.
- Removes MRF HiFi-GAN and **Local UI URL**, keeps **NoRegretsRVC URL** and shows **Training Resumed** in yellow.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Adds generator EMA, multi-scale Mel loss (512, 1024 and 2048), gradient clipping and FAISS `nprobe` tuning. Dataset normalization defaults to −20 LUFS. The default sample rate remains 32 kHz.

Removes the single-GPU Applio parity toggle. With Dual T4, per-GPU batches of 2 and 4 give effective batches of 4 and 8. ETA filtering, epoch totals and duplicate save markers are fixed. The dataset path stays blank when no dataset is detected.

[Release history · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Initial public beta. The release notes identify it as the base release.

[Release history · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
