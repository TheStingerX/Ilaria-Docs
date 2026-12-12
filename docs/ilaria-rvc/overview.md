---
label: "Ilaria RVC overview"
icon: ":sparkling_heart:"
order: 100
permalink: /ilaria-rvc/overview/
description: "You can also run Ilaria RVC on Kaggle using its remote GPU. This option works even if your computer has no NVIDIA GPU. Ilaria RVC on Kaggle"
---
# Ilaria RVC overview

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · In the desktop app, embedder and pretrained downloads are now under **Advanced Stuff → Training Downloads**. Search the catalog or filter by sample rate. The four training stages have separate logs and clearer progress, error and save states. Navigation, model drag and drop, the dashboard and the compact TTS layout have been improved.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · In the desktop app, **Use microphone** is available in Single and Batch Inference. Select an input, record, and stop to load the clip. Batch adds each clip to the input list. **Refresh devices** updates the list and keeps the selected input while available. The startup badge shows the installed version. On NVIDIA, open **System → Updates & App → Check for Updates**, install **3.0.0.1** with **Download & Restart**, then check again for **3.0.1**. For a manual update on NVIDIA or AMD Preview, close the app and extract the update ZIP into the existing 3.0.0 folder containing `Ilaria RVC.exe`. Accept file replacement and reopen the app. The ZIP contains only updated files. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · The native Windows app has dedicated Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard and System pages. Press F11 for full screen. Select the index explicitly. The System console shows startup and training preparation logs.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Extract the 5.14 GB ZIP into a new folder and run `Ilaria RVC.exe`. For the classic Web UI, run `app/ILARIA_RVC.bat` or `app/ILARIA_RVC_LOGS.bat`. Copy existing voice folders into `models/`. The package includes Python 3.10, PyTorch 2.10, CUDA 12.8 and base training assets.

> [Ilaria RVC 3.0.0 AMD Preview](install/amd-preview.md) · [Download AMD Preview 3.0.0 (ZIP · 5.95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

[Download Ilaria RVC 3.0.0 for Windows (NVIDIA ZIP)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

You can also run Ilaria RVC on Kaggle using its remote GPU. This option works even if your computer has no NVIDIA GPU. [Ilaria RVC on Kaggle](cloud/kaggle.md)

Ilaria RVC 2.4.2 is a Windows application based on RVC WebUI (Mainline - Original RVC). Its interface opens in a browser, while its bundled engine runs on the PC. The current Windows package targets NVIDIA. The release includes inference, TTS, model training, a model library and audio analysis.

| Where | What you can do |
| --- | --- |
| Training | Import and check datasets, preprocess, extract features, run or queue experiments, preview checkpoints and build retrieval indexes. |
| Inference | Convert one clip or a folder, generate speech, select encoders and pitch extractors, and apply optional processing. |
| Other | Import, download, inspect, merge and export models. Install optional embedders and pretrains, analyze audio, scan hardware and update the application. |
| Training Dashboard | Follow active runs, inspect existing logs, open TensorBoard and generate a diagnostic report. |
| Glossary | Review settings and workflows inside the app. |

Start with [installation](install/installation.md), then follow [single and batch inference](convert/inference.md), [a training experiment](train/training-workflow.md), or [model management](manage/model-library.md). For common terminology, open the [glossary](../reference/glossary.md).

## What runs locally

The launcher starts a local service at port 6969 by default. File conversion and training use local model files. Downloading models, updating the app and using Edge TTS require connectivity. For offline speech generation, choose an installed Windows voice. The browser is also tied to the service lifecycle in this release. Finish or safely save active work before closing the last tab.

[Training controls](train/training-buttons.md) · [Inference controls](convert/inference-buttons.md) · [Other panels](manage/other-buttons.md)
