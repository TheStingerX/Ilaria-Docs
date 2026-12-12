---
label: "Installation and updates"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/installation/
description: "Ilaria RVC 3.0.0 · NVIDIA CUDA 12.8 · AMD Preview ROCm 6.4.2"
---
# Installation and updates

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · In **System & Updates → Updates & App**, check for updates. From **3.0.1**, install **3.0.1.1** using **Download & Restart**, then repeat for **3.0.2**. The update ZIPs are for the integrated updater. For a fresh install, start from the full 3.0.0 Windows package.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · On NVIDIA, open **System → Updates & App → Check for Updates**, install **3.0.0.1** with **Download & Restart**, then check again for **3.0.1**. For a manual update on NVIDIA or AMD Preview, close the app and extract the update ZIP into the existing 3.0.0 folder containing `Ilaria RVC.exe`. Accept file replacement and reopen the app. The ZIP contains only updated files. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · The native Windows app has dedicated Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard and System pages. Press F11 for full screen. Select the index explicitly. The System console shows startup and training preparation logs.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Extract the 5.14 GB ZIP into a new folder and run `Ilaria RVC.exe`. For the classic Web UI, run `app/ILARIA_RVC.bat` or `app/ILARIA_RVC_LOGS.bat`. Copy existing voice folders into `models/`. The package includes Python 3.10, PyTorch 2.10, CUDA 12.8 and base training assets.

> [Ilaria RVC 3.0.0 AMD Preview](amd-preview.md) · [Download AMD Preview 3.0.0 (ZIP · 5.95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

For compatible Radeon GPUs, use the separate 3.0.0 AMD Preview. On Windows 11, set up Ubuntu 22.04 in WSL2 with WSLg and ROCm 6.4.2, then extract the AMD ZIP and open `Ilaria RVC.exe`. On native Ubuntu 22.04, use the included shell launcher. See `README-AMD.md` in the archive for the setup and GPU requirements. It includes PyTorch 2.6.0 and ROCm wheels. Radeon hardware testing is still pending.

[GitHub](https://github.com/TheStingerX/Ilaria-RVC) · [Hugging Face](https://huggingface.co/TheStinger/Ilaria_RVC)

[Download Ilaria RVC 3.0.0 for Windows (NVIDIA ZIP)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

## Older 2.x packages

### Install the Windows package

Download the supported NVIDIA build from [Hugging Face](https://huggingface.co/TheStinger/Ilaria_RVC). Extract the whole archive into a writable local folder and run `RUN_ILARIA_RVC.bat` there. The launcher and bundled runtime must stay together. If no browser tab opens, try `http://127.0.0.1:6969` on the same PC.

### Before the first launch

The full Windows ZIP is about 5.00 GB. Allow room for both the archive and the extracted files. Extract it to a new local folder where you can write files. Keep the launcher, runtime and assets together. ContentVec and RMVPE are included. Optional encoders are available under **Other → Download embedders**.

### Which CUDA runtime will Ilaria RVC use?

Open **Task Manager → Performance → GPU** and read the exact model name. Compare it with the [GPU compatibility table](gpu-compatibility.md). The CUDA version below refers to the PyTorch environment the app uses. The NVIDIA driver is a separate system component and must support that environment.

| GPUs present in the PC | Runtime | What to expect |
| --- | --- | --- |
| GeForce GTX 16 or RTX 20, 30, 40 or 50 | PyTorch 2.10.0 with CUDA 12.8 | The full ZIP includes this runtime. Extract it and run the launcher. On RTX 50, PyTorch is already included and ready to use with a compatible NVIDIA driver. |
| Only NVIDIA Maxwell, Pascal or Volta | PyTorch 2.10.0 with CUDA 12.6 | On first launch the launcher downloads and verifies the older runtime. It keeps it in `runtime-cu126` and reuses it on later launches. Leave the launcher open and allow internet access and disk space. |
| No suitable local NVIDIA GPU | Remote NVIDIA GPU | [Ilaria RVC in the cloud](../cloud/cloud.md) · [Kaggle](../cloud/kaggle.md) · [Google Colab](../cloud/colab.md) · [Lightning AI Studio](../cloud/lightning-ai.md) |

If you have more than one GPU, read the launcher log to see which runtime actually started. The CUDA 12.6 path described above applies when all NVIDIA GPUs in the PC are from the older families.

#### Why You Should Not Manually Upgrade PyTorch

Ilaria RVC bundles a tested, pinned combination of **PyTorch (`2.10.0`)**, **CUDA (`12.8` or `12.6`)**, `torchaudio`, `torchvision`, `faiss`, and audio dependencies. Do **not** manually run `pip install --upgrade torch` or replace CUDA wheels inside the portable runtime:

- Upgrading PyTorch alone can break binary compatibility with `torchaudio`, `fairseq`, `onnxruntime`, or compiled C++/CUDA extensions.
- Newer PyTorch/CUDA releases can drop support for older GPU architectures (such as Maxwell, Pascal, or Volta) or introduce `UnpicklingError` / tensor API changes.
- If a newer runtime is needed, wait for an official Ilaria RVC release or updater package instead of modifying the bundled environment manually.

### Check that the app started correctly

1. Run `RUN_ILARIA_RVC.bat` from the extracted folder. Wait for the interface to open. If the legacy runtime is downloading, check `cu126-runtime-install.log` for progress.
2. If the window closes or the interface never opens, run `RUN_ILARIA_RVC_LOGS.bat` and inspect the first error. Check whether it mentions the GPU, driver, access to the download, or free disk space. A blank browser page can be a result of a launcher failure.
3. Once the interface opens, convert one short clean WAV with a known compatible inference model. Check the result before running a large batch or starting training. See [Single and batch inference](../convert/inference.md).

The compute and backpropagation tests and ContentVec loading were verified on an RTX 4070. Compatibility on other cards is expected from their architecture and runtime selection, and has not been guaranteed model by model.

### Upgrade to 2.4.7

Download the full ZIP (`ILARIA_RVC-2.4.7.zip`), extract it into a new folder, and run `RUN_ILARIA_RVC.bat`.

Keep the old installation as a backup. Copy voice models to the new models/ folder, datasets to app/datasets/ and complete training experiments to app/logs/. The 2.3.0 updater uses the old layout, so install from the full archive.

[Compatible GPUs](gpu-compatibility.md)

#### Update from 2.4.2 - 2.4.8

If you already run **2.4.2** through **2.4.8**, open **Other → Update Ilaria RVC → Check for updates** and choose **Download and restart**. From **2.4.0** or **2.4.1**, update to **2.4.2** first or extract the full **2.4.7** ZIP.
