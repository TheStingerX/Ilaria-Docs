---
label: "Installation"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installation

Ilaria Image Upscaler v1 is a Windows x64 desktop app for enlarging photos, anime and illustrations locally.

## Set up the official Windows package

1. Download the [official v1 ZIP from Hugging Face](https://huggingface.co/TheStinger/Ilaria-Image-Upscaler/resolve/main/Ilaria%20Image%20Upscaler%20v1.zip?download=true) and extract it to a writable local folder. Keep `Ilaria Image Upscaler.exe` next to the `App` folder. GitHub hosts the source and the [v1 release notes](https://github.com/TheStingerX/Ilaria-Image-Upscaler/releases/tag/v1).
2. Install **64-bit Python 3.10 or 3.11** and make `python` available on PATH. The v1 ZIP does not include Python.
3. Double-click `Ilaria Image Upscaler.exe`. When there is no portable runtime or application environment, the launcher calls `App/Setup.cmd` to create `App/.venv` and install the dependencies. Keep your Internet connection active during setup.
4. If the window does not open, run `App/Setup.cmd` directly to see any setup errors. Check that `python --version` reports the intended installation, complete setup, then launch the EXE again.

## Choose a device and download models

Start with **Auto** or **CPU**. Supported Real-ESRGAN and RealESRNet profiles can use **GPU (CUDA)** with a compatible NVIDIA GPU, driver and CUDA-enabled PyTorch build. The standard setup installs the dependencies in `App/.venv`. For CUDA with that environment, install an appropriate PyTorch build there. If you already have the separate portable runtime described in the [project README](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/README.md), the launcher detects it at `App/runtime/pythonw.exe`. That runtime uses Python 3.10 and PyTorch with CUDA 12.8.

Select a profile and use **Download checkpoint**. The app stores weights in `App/checkpoints`. A different profile, a change to **Denoise** in **Photos**, or enabling face restoration can require more files. Once the weights for your settings are present, you can process images offline.

[Open the usage guide](usage.md) · [GitHub project](https://github.com/TheStingerX/Ilaria-Image-Upscaler) · [Setup script](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/App/Setup.cmd)
