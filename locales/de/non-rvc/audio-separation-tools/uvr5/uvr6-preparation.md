---
label: "UVR6 (Installation und Nutzung)"
icon: ":sparkles:"
order: 90
permalink: /non-rvc/uvr5/uvr6-preparation/
description: "Installiere Ultimate Vocal Remover 6 unter Windows, wähle das passende GPU-Paket und trenne deinen ersten Track."
---
# Ultimate Vocal Remover 6 (UVR6) | Installation und Nutzung

**Ultimate Vocal Remover 6 (UVR6) v6.0.0** ist am 11. Dezember 2026 für **Windows 10 und 11 (64 Bit)** erschienen. Das Projekt plant zunächst eine macOS-Version und danach eine Linux-Version. Für diese Systeme siehe die [UVR5-Anleitung](overview.md).

## Windows-Paket auswählen und installieren

Lade die Dateien für deine GPU auf der [offiziellen UVR6-Releaseseite](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0) herunter.

| Hardware | Installationsprogramm | Dateien |
| --- | --- | --- |
| NVIDIA GeForce GTX 900 – RTX 40 (oder nur CPU) | UVR6 | `UVR_v6.0.0_setup.exe` |
| NVIDIA GeForce RTX 50 | UVR6 for RTX 50 Series | `UVR_v6.0.0_RTX50_setup.exe`<br>`UVR_v6.0.0_RTX50_setup-1.bin` |
| AMD Radeon RX 7000 / RX 9000 | UVR6 for AMD Radeon (ROCm) | `UVR_v6.0.0_AMD_setup.exe`<br>`UVR_v6.0.0_AMD_setup-1.bin`<br>`UVR_v6.0.0_AMD_setup-2.bin` |
| AMD Radeon RX 400 – RX 6000 / Intel Arc | UVR6 DirectML | `UVR_v6.0.0_DirectML_setup.exe` |

1. Prüfe die Downloads. Da die Installationsprogramme unsigniert sind, kann Windows eine SmartScreen-Warnung anzeigen. Vergleiche vor dem Ausführen den SHA-256-Hash jeder Datei mit den Werten in den [offiziellen Versionshinweisen](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0#checksums-sha-256).
2. Starte das Installationsprogramm. Enthält das Paket `.bin`-Dateien, speichere alle Dateien im gleichen Ordner und führe die `.exe`-Datei aus.

UVR5 und UVR6 lassen sich parallel installieren. Erkennt UVR6 eine UVR5-Installation, bietet es beim ersten Start an, Modelle und Einstellungen zu übernehmen. Das geht auch später über **Bring Over from UVR5** unter **Settings Guide > General**.

## Den ersten Track trennen

1. Öffne **Separation**. Wähle mit **Select Input** das Audiomaterial und mit **Select Output** den Zielordner.
2. Wähle unter **Choose Model** das mitgelieferte Modell **UVR-MDX-NET Inst HQ 5**, um Gesang und Instrumentalspur zu trennen. Mit **Download More Models** öffnest du das **Download Center**.
3. Klicke auf **Start Processing**. Öffne danach mit der danebenliegenden Schaltfläche **Play** die Ansicht **Finished Results**. Dort kannst du die Spuren anhören, stummschalten oder solo abspielen, ihre Lautstärke regeln und einen Mix exportieren.

Prüfe für einen RVC-Datensatz beim Anhören, ob die isolierte Gesangsspur noch Instrumente, Begleitgesang oder Artefakte enthält. Prüfe bei einer Instrumentalspur für ein Cover, ob noch Gesang zu hören ist.

## Modelle und weitere Funktionen

- In **Separation** bestimmt das Modell die Architektur. Zu den unterstützten Modellfamilien gehören BS-Roformer, Mel-Band Roformer, SCNet, Bandit, MDX-Net, VR und Demucs.
- **Ensemble** kombiniert die Ergebnisse mehrerer Modelle. Bei Algorithmen zur Mittelwertbildung kannst du per Rechtsklick auf die Modellliste die **Model Weights** einstellen.
- **Audio Tools** bietet unter anderem Spurausrichtung, Zeitdehnung, Tonhöhenänderung und Audiorestaurierung. Für Trennung und Ensembles per Skript siehe die [offizielle CLI-Anleitung](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/COMMAND_LINE.md).

Drücke in UVR6 **F1**, um die integrierte Hilfe zu öffnen. Weitere Informationen findest du in der [offiziellen Installationsanleitung](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/INSTALLATION.md) und bei GPU-Problemen oder Fragen zu Protokollen in der [Anleitung zur Fehlerbehebung](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/TROUBLESHOOTING.md).
