---
label: "Ilaria RVC-Übersicht"
icon: ":sparkling_heart:"
order: 100
permalink: /ilaria-rvc/overview/
description: "Du kannst Ilaria RVC auch auf Kaggle mit einer entfernten GPU nutzen, selbst wenn dein Computer keine NVIDIA-GPU hat. Ilaria RVC on Kaggle"
---
# Ilaria RVC-Übersicht

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Die native App enthält Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard und System. F11 schaltet Vollbild um. Wähle den Index ausdrücklich aus.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Entpacke das 5,14-GB-ZIP in einen neuen Ordner und starte `Ilaria RVC.exe`. Für die klassische WebUI nutze `app/ILARIA_RVC.bat` oder `app/ILARIA_RVC_LOGS.bat`. Kopiere Stimmenordner nach `models/`. Enthalten sind Python 3.10, PyTorch 2.10, CUDA 12.8 und Trainingsressourcen.

> [Ilaria RVC 2.5.1 AMD Preview](install/amd-preview.md) · Die AMD Preview ist ein separates Paket der Version 2.5.1 für kompatible Radeon-GPUs unter Windows 11 mit WSL2 oder nativem Ubuntu 22.04. Sie verwendet Python 3.10, PyTorch 2.6.0 und ROCm 6.4.2. Paket und Launcher wurden geprüft. Vollständiges Training, Wiederaufnahme und Sprachkonvertierung auf Radeon müssen noch validiert werden.

[Ilaria RVC 3.0.0 für Windows herunterladen (NVIDIA-ZIP)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

Du kannst Ilaria RVC auch auf Kaggle mit einer entfernten GPU nutzen, selbst wenn dein Computer keine NVIDIA-GPU hat. [Ilaria RVC on Kaggle](cloud/kaggle.md)

Ilaria RVC 2.4.2 ist eine Windows-Anwendung, die auf RVC WebUI (Mainline - Original RVC) basiert. Die Benutzeroberfläche wird in einem Browser geöffnet, während die mitgelieferte Engine auf dem PC ausgeführt wird. Das aktuelle Windows-Paket zielt auf NVIDIA ab. Die Veröffentlichung umfasst Inferenz, TTS, Modelltraining, eine Modellbibliothek und Audioanalyse.

 | Wo | Was Sie tun können |
| --- | --- |
 | Schulung | Datensätze importieren und prüfen, vorverarbeiten, Features extrahieren, Experimente ausführen oder in die Warteschlange stellen, Prüfpunkte in der Vorschau anzeigen und Abrufindizes erstellen. |
 | Inferenz | Konvertieren Sie einen Clip oder einen Ordner, generieren Sie Sprache, wählen Sie Encoder und Tonhöhenextraktoren aus und wenden Sie optionale Verarbeitung an. |
 | Andere | Modelle importieren, herunterladen, prüfen, zusammenführen und exportieren. Installieren Sie optionale Embedder und Pretrains, analysieren Sie Audio, scannen Sie Hardware und aktualisieren Sie die Anwendung. |
 | Trainings-Dashboard | Verfolgen Sie aktive Läufe, überprüfen Sie vorhandene Protokolle, öffnen Sie TensorBoard und erstellen Sie einen Diagnosebericht. |
 | Glossar | Überprüfen Sie die Einstellungen und Arbeitsabläufe in der App. |

Beginnen Sie mit [Installation](install/installation.md), dann folgen Sie [Einzel- und Batch-Inferenz](convert/inference.md), [einem Trainingsexperiment](train/training-workflow.md) oder [Modellverwaltung](manage/model-library.md)]. Für allgemeine Terminologie öffnen Sie das [Glossar](../reference/glossary.md).

## Was lokal läuft

Der Launcher startet standardmäßig einen lokalen Dienst am Port 6969. Bei der Dateikonvertierung und dem Training werden lokale Modelldateien verwendet. Das Herunterladen von Modellen, das Aktualisieren der App und die Verwendung von Edge TTS erfordern eine Konnektivität. Wählen Sie für die Offline-Sprachgenerierung eine installierte Windows-Stimme. Der Browser ist in dieser Version auch an den Service-Lebenszyklus gebunden. Beenden Sie die aktive Arbeit oder speichern Sie sie sicher, bevor Sie die letzte Registerkarte schließen.

[Trainingseinstellungen](train/training-buttons.md) · [Inferenzsteuerung](convert/inference-buttons.md) · [Bedienelemente in Other](manage/other-buttons.md)
