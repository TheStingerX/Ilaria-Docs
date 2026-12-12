---
label: "UVR6 (Installation & Usage)"
icon: ":sparkles:"
order: 90
permalink: /non-rvc/uvr5/uvr6-preparation/
description: "Install Ultimate Vocal Remover 6 on Windows, choose the right GPU package, and separate your first track."
---
# Ultimate Vocal Remover 6 (UVR6) | Installation and usage

**Ultimate Vocal Remover 6 (UVR6) v6.0.0** was released on December 11, 2026 for **64-bit Windows 10 and 11**. The project lists macOS and Linux as upcoming, in that order. On those systems, see the [UVR5 guide](overview.md).

## Choose and install the Windows package

Download the files for your GPU from the [official UVR6 release](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0).

| Hardware | Installer | Files |
| --- | --- | --- |
| NVIDIA GeForce GTX 900 – RTX 40 (or CPU only) | UVR6 | `UVR_v6.0.0_setup.exe` |
| NVIDIA GeForce RTX 50 | UVR6 for RTX 50 Series | `UVR_v6.0.0_RTX50_setup.exe`<br>`UVR_v6.0.0_RTX50_setup-1.bin` |
| AMD Radeon RX 7000 / RX 9000 | UVR6 for AMD Radeon (ROCm) | `UVR_v6.0.0_AMD_setup.exe`<br>`UVR_v6.0.0_AMD_setup-1.bin`<br>`UVR_v6.0.0_AMD_setup-2.bin` |
| AMD Radeon RX 400 – RX 6000 / Intel Arc | UVR6 DirectML | `UVR_v6.0.0_DirectML_setup.exe` |

1. Check the download. Windows may show a SmartScreen warning because the installers are unsigned. Compare the SHA-256 of each downloaded file with the values in the [official release notes](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0#checksums-sha-256) before running it.
2. Run the installer. If the package includes `.bin` files, keep every file in the same folder and run the `.exe`.

UVR5 and UVR6 can be installed side by side. If UVR6 detects UVR5, it offers to import models and settings on first launch. You can also use **Bring Over from UVR5** under **Settings Guide > General**.

## Separate your first track

1. Open **Separation**. Use **Select Input** to choose your audio and **Select Output** to set the destination folder.
2. In **Choose Model**, keep the included **UVR-MDX-NET Inst HQ 5** for a vocal and instrumental split, or choose **Download More Models** to browse the **Download Center**.
3. Click **Start Processing**. When processing finishes, use the adjacent **Play** button to open **Finished Results**, where you can listen to the stems, mute or solo them, adjust levels, and export a mix.

For RVC datasets, listen to the isolated vocal for instrumental bleed, backing vocals and artifacts before using it. For a cover backing track, check the instrumental stem for remaining vocals.

## Models and other workflows

- **Separation** selects the processing architecture from the model. Supported families include BS-Roformer, Mel-Band Roformer, SCNet, Bandit, MDX-Net, VR and Demucs.
- **Ensemble** merges outputs from multiple models. Right-click the model list to set **Model Weights** when using an averaging algorithm.
- **Audio Tools** includes alignment, time stretching, pitch changes and restoration. For scripted separation and ensembles, see the [official CLI guide](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/COMMAND_LINE.md).

Press **F1** in UVR6 for the built-in guide. See the [official installation guide](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/INSTALLATION.md) for setup details and the [troubleshooting guide](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/TROUBLESHOOTING.md) for GPU issues and logs.
