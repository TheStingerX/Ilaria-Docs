---
label: "Installation"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installation

Ilaria Image Studio v1 ist der Nachfolger von Ilaria Image Upscaler.

## Portable Installation unter Windows (64 Bit)

1. Lade das [offizielle ZIP-Archiv für v1](https://huggingface.co/TheStinger/Ilaria-Image-Studio/resolve/main/Ilaria%20Image%20Studio%20v1.zip?download=true) herunter und entpacke das gesamte Archiv in einen lokalen Ordner mit Schreibzugriff.
2. Starte `Ilaria Image Studio.exe`. Lass die Datei neben dem Ordner `App` liegen.

Die portable Version enthält Python und PyTorch für CPU und NVIDIA CUDA. Du musst beides nicht separat installieren. Die App verwendet CUDA, wenn es verfügbar ist, sonst die CPU.

## Modellgewichte herunterladen

Wähle ein Modellprofil und klicke bei Bedarf auf **Download checkpoint**. Das ZIP enthält keine Modellgewichte. Die App lädt sie in `App/checkpoints` herunter. Danach kannst du mit den heruntergeladenen Modellen offline arbeiten.

[Anleitung zur Bedienung](usage.md) · [Versionshinweise](https://github.com/TheStingerX/Ilaria-Image-Studio/releases/tag/v1) · [GitHub](https://github.com/TheStingerX/Ilaria-Image-Studio)
