---
label: "Ilaria RVC-Übersicht"
icon: ":sparkling_heart:"
order: 100
permalink: /ilaria-rvc/overview/
description: "Du kannst Ilaria RVC auch auf Kaggle mit einer entfernten GPU nutzen, selbst wenn dein Computer keine NVIDIA-GPU hat. Ilaria RVC on Kaggle"
---
# Ilaria RVC-Übersicht

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · Unter **Advanced Stuff → Training Downloads** lassen sich Embedder und Pretrains suchen und nach Abtastrate filtern. Die vier Trainingsphasen haben getrennte Protokolle. Navigation, Dashboard, Modell-Drag-and-drop und TTS auf kleinen Bildschirmen wurden verbessert.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · Mit **Use microphone** kannst du in Single und Batch Inference aufnehmen. Wähle den Eingang und stoppe die Aufnahme, um den Clip zu laden. Batch fügt jeden Clip der Liste hinzu. **Refresh devices** behält den Eingang bei, solange er verfügbar ist. Beim Start steht die installierte Version im Statusfeld. Öffne unter NVIDIA **System → Updates & App → Check for Updates**. Installiere **3.0.0.1** mit **Download & Restart** und suche danach **3.0.1**. Schließe für das manuelle Update unter NVIDIA oder AMD Preview die App und entpacke das Update-ZIP in den 3.0.0-Ordner mit `Ilaria RVC.exe`. Ersetze die Dateien und starte die App neu. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Die native App enthält Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard und System. F11 schaltet Vollbild um. Wähle den Index ausdrücklich aus.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Entpacke das 5,14-GB-ZIP in einen neuen Ordner und starte `Ilaria RVC.exe`. Für die klassische WebUI nutze `app/ILARIA_RVC.bat` oder `app/ILARIA_RVC_LOGS.bat`. Kopiere Stimmenordner nach `models/`. Enthalten sind Python 3.10, PyTorch 2.10, CUDA 12.8 und Trainingsressourcen.

> [Ilaria RVC 3.0.0 AMD Preview](install/amd-preview.md) · [AMD Preview 3.0.0 herunterladen (ZIP · 5,95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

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
