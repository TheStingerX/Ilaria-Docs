---
label: "Training and checkpoints"
icon: ":test_tube:"
order: 94
permalink: /ilaria-rvc/training-workflow/
description: "Select a dataset and choose compatible RVC architecture, sample rate, pitch guidance, embedder and generator/discriminator pretrains."
---
# Training and checkpoints

> **[Ilaria RVC 2.5.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v2.5.0)** · RefineGAN training and inference support 32, 40 and 44.1 kHz with RVC v2 and Pitch Guidance. The app automatically generates the 44.1 kHz mute waveform. Choose **None** to train from scratch if a pretrained pair uses a different architecture, including the tested KLM 5 (40 kHz) and VCTK (44.1 kHz) pairs.

[Download Ilaria RVC 3.0.0 for Windows (NVIDIA ZIP)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

## Prepare an experiment

Select a dataset and choose compatible RVC architecture, sample rate, pitch guidance, embedder and generator/discriminator pretrains. Use a unique experiment name and a batch size that fits VRAM. Run **Process Data**, then extract pitch and content features before training.

## Compare previews and exports

Hold out a short test clip before training. Enable **Training previews** if your release offers it, and use the same clip across checkpoints. Compare diction, pitch and unwanted artifacts. Use the dashboard for timing and counts, and use listening tests to select an export.

## Resume and export

Use **Stop and save**, wait for confirmation, then keep the experiment folder and the matching G/D checkpoints together. For inference, export the compact voice checkpoint and keep its matching index. See [Train an RVC voice model](../../model-training/training.md) for tuning and recovery.
