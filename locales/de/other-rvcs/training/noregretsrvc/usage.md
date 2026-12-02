---
label: "Nutzung"
icon: ":control_knobs:"
order: 98
permalink: /ilaria-rvc/noregretsrvc/usage/
---

# NoRegretsRVC · Nutzung

NoRegretsRVC Beta 0.1.0 bereitet Applio-Workflows in einer Weboberfläche vor und erzeugt Notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Nutzung

Lege ein Projekt an. Wähle Abtastrate, Vocoder, Pitch-Extraktor, Encoder, Batchgröße und Epochen. Gleiche die Einstellungen mit den Basisgewichten ab. Der VRAM-Wert ist eine Schätzung.

Bereite die Einstellungen in der Oberfläche vor. Führe Training und Konvertierung in einer kompatiblen Applio-Umgebung aus.

## Trainingsablauf und Werkzeuge

Training umfasst Konfiguration, Datenvorbereitung, Merkmalsextraktion und Training. Kaggle bietet den Export von `.pth` und `.index`. Samples unterstützt Warteschlangen, Einstellungen pro Clip, Transposition, Audiobereinigung im Browser und sechs 32-kHz-Beispiele. Models verwaltet Pretrains, Voice Blender mischt Modelle und TTS nutzt Edge. Empfehlungen aus Diagnostics solltest du anhand von Hörproben prüfen.

## Training und Diagnose in 0.1.0

Die Normalisierung zielt standardmäßig auf −20 LUFS. Die Standardabtastrate bleibt 32 kHz. Neu sind EMA, Mel-Verlust mit 512/1024/2048, Gradient Clipping und FAISS-`nprobe`-Anpassung. Prüfe Checkpoints per Hörtest.

Der Neustart heißt **Restart NoRegretsRVC**. Zahlenfelder aktualisieren die Regler und frühere Namen werden nicht mehr vorgeschlagen.

## Training einrichten und ausführen

Wähle unter **Model Settings** Name, 32, 40 oder 48 kHz, Vocoder und GPU. Wähle unter **Prepare Dataset** den Audioordner und starte die Vorverarbeitung. Lege unter **Extract Features** Pitch-Extraktor und Embedder fest. Prüfe unter **Train Model** Batch, Epochen, Speicherintervall und Indexalgorithmus. **Export Model** lädt in Kaggle `.pth` und optional `.index` herunter. Setze nur kompatible Läufe fort. Lokale Einstellungen sind an Browser und Adresse gebunden. Prüfe Tunnel und Backups beim Export.

## Hörproben und Modelle testen

**Samples** akzeptiert WAV, MP3, FLAC, OGG und M4A mit gemeinsamen oder individuellen Einstellungen. Beginne bei 0 im Bereich von −32 bis +32 Halbtönen. Teste die sechs unbehandelten Sprachbeispiele bei 32 kHz. Die Audiobereinigung bietet einen 65–95-Hz-Hochpass und sanfte Rauschexpansion von 1–30 dB mit PCM-16-WAV-Export. Vergleiche die Dateien und prüfe den Befehl für `core.py` in der Vorschau.

**Models** bereitet Pretrains per Boot Manifest über Hugging Face oder Pixeldrain vor. Prüfe das Paar vor **Custom Pretrains**. Legacy Core 1.5 V2 gibt es mit 32 kHz. Voice Blender führt durch Auswahl, Mischung und Export. TTS wendet RVC auf Microsoft-Edge-Onlinestimmen an und bietet Regler für Tonhöhe, Tempo, Index und Konsonantenschutz.

## Diagnose lesen

**Diagnostics** liest Kaggle-Messwerte live oder importiert `.ipynb`, `.log` und `.txt`. Prüfe Mel-Loss, KL-Divergenz, Feature-Matching, Diskriminatorbalance und Gradientenstabilität. Vergleiche Checkpoints mit demselben Audio. Settings nutzt standardmäßig FP32 und bietet RMVPE `true_pitch` und `fold` mit einer F0-Obergrenze von 1000–2000 Hz. Die Oberfläche unterstützt zehn Sprachen, darunter Arabisch von rechts nach links.

[Installation](installation.md) · [Cloud](cloud.md)
