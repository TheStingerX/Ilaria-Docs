---
label: "Installation"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installation

Ilaria Image Upscaler v1 vergrößert Fotos, Anime-Bilder und Illustrationen lokal auf einem Windows-PC mit 64 Bit.

## Das offizielle Windows-Paket einrichten

1. Lade das [offizielle v1-ZIP von Hugging Face](https://huggingface.co/TheStinger/Ilaria-Image-Upscaler/resolve/main/Ilaria%20Image%20Upscaler%20v1.zip?download=true) herunter und entpacke es in einen lokalen Ordner mit Schreibzugriff. Lass `Ilaria Image Upscaler.exe` neben dem Ordner `App`. Auf GitHub findest du den Quellcode und die [Versionshinweise zu v1](https://github.com/TheStingerX/Ilaria-Image-Upscaler/releases/tag/v1).
2. Installiere **Python 3.10 oder 3.11 in der 64-Bit-Version** und füge `python` zum PATH hinzu. Das v1-ZIP enthält Python nicht.
3. Starte `Ilaria Image Upscaler.exe`. Wenn weder eine portable Laufzeit noch eine Anwendungsumgebung vorhanden ist, ruft der Launcher `App/Setup.cmd` auf, um `App/.venv` anzulegen und die Abhängigkeiten zu installieren. Für diesen Schritt ist eine Internetverbindung erforderlich.
4. Falls das Fenster nicht aufgeht, führe `App/Setup.cmd` direkt aus, um Fehlermeldungen zu sehen. Prüfe die Version mit `python --version`, schließe die Einrichtung ab und starte die EXE erneut.

## Gerät und Modellgewichte

Beginne mit **Auto** oder **CPU**. Unterstützte Real-ESRGAN- und RealESRNet-Profile können **GPU (CUDA)** mit einer kompatiblen NVIDIA-GPU, einem passenden Treiber und einer CUDA-fähigen PyTorch-Version nutzen. Installiere dafür eine geeignete PyTorch-Version in `App/.venv`. Falls du bereits die separate portable Laufzeit aus dem [Projekt-README](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/README.md) hast, erkennt der Launcher sie unter `App/runtime/pythonw.exe`. Diese Umgebung verwendet Python 3.10 und PyTorch mit CUDA 12.8.

Wähle ein Profil und klicke auf **Download checkpoint**. Die Gewichte liegen in `App/checkpoints`. Bei einem Profilwechsel, einer Änderung an **Denoise** im Profil **Photos** oder beim Aktivieren der Gesichtsrestaurierung können weitere Dateien erforderlich sein. Sobald die Gewichte für deine Einstellungen vorliegen, kannst du Bilder offline verarbeiten.

[Anleitung zur Bedienung](usage.md) · [Projekt auf GitHub](https://github.com/TheStingerX/Ilaria-Image-Upscaler) · [Einrichtungsskript](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/App/Setup.cmd)
