---
label: "Installation"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installation

Ilaria Image Studio v1 is the successor to Ilaria Image Upscaler.

## Portable setup on Windows x64

1. Download the [official v1 ZIP](https://huggingface.co/TheStinger/Ilaria-Image-Studio/resolve/main/Ilaria%20Image%20Studio%20v1.zip?download=true) and extract the entire archive to a local folder you can write to.
2. Run `Ilaria Image Studio.exe` and keep it next to the `App` folder.

The portable build includes Python and PyTorch for CPU and NVIDIA CUDA. Do not install them separately. The app uses CUDA when available and otherwise falls back to CPU.

## Download model weights

Select a model profile and click **Download checkpoint** if prompted. The ZIP does not include model weights: the app downloads them to `App/checkpoints`. Once you have the weights you need, you can work offline.

[Usage guide](usage.md) · [Release notes](https://github.com/TheStingerX/Ilaria-Image-Studio/releases/tag/v1) · [GitHub](https://github.com/TheStingerX/Ilaria-Image-Studio)
