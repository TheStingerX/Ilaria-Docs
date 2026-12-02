---
label: "GPT-SoVITS"
icon: ":studio_microphone:"
order: 97
permalink: /non-rvc/tts/gpt-sovits/
---

# GPT-SoVITS

## 1. Arbeitsablauf wählen

GPT-SoVITS erzeugt Sprache aus Text und einer Stimmreferenz. Beginne mit **Zero-Shot-Inferenz** aus einer Aufnahme, ihrem Transkript und einem neuen Text. Wenn die Stimme über verschiedene Texte hinweg gleichmäßiger klingen soll, probiere **Fine-Tuning** mit mehreren beschrifteten Clips. Verwende Aufnahmen und Stimmen, für die du eine Erlaubnis hast.

GPT sagt eine Sprachrepräsentation voraus, SoVITS erzeugt daraus die Wellenform. Verwende Basisgewichte derselben Modellfamilie, etwa v2, v3, v4 oder v2Pro, je nach WebUI-Version.

## 2. WebUI installieren und starten

### Windows-Komplettpaket

1. Wähle im Abschnitt **Installation** des [offiziellen Repositorys](https://github.com/RVC-Boss/GPT-SoVITS) das Komplettpaket für dein System und die gewünschte Modellfamilie.
2. Entpacke das gesamte Archiv in einen beschreibbaren Ordner, beispielsweise `C:\AI\GPT-SoVITS`. Behalte die Verzeichnisstruktur der Modelle und der Laufzeitumgebung bei.
3. Starte `go-webui.bat`, falls vorhanden. Wenn das Paket ein anderes Startskript enthält, verwende gemäß seiner README das mitgelieferte Skript.
4. Öffne die lokale Adresse aus dem Terminal und lass es geöffnet. Falls die Seite nicht erreichbar ist, prüfe, ob der Prozess läuft und die Adresse zum aktuellen Start gehört.

### Installation aus dem Quellcode

Verwende eine isolierte Conda-Umgebung mit Python 3.10. Das PowerShell-Skript unter Windows dokumentiert CUDA und CPU. Linux dokumentiert zusätzlich ROCm, macOS bietet MPS und CPU. Wähle eine Option passend zu System, Treiber und Build. Teste bei CPU-Inferenz zuerst einen kurzen Satz.

Befolge die Hinweise des Releases zu FFmpeg und den Modelldateien. Lege Basisgewichte bei manueller Installation mit ihren Unterordnern unter `GPT_SoVITS/pretrained_models` ab. Ergänze Dateien zur Transkription, Audiotrennung oder Verarbeitung chinesischer Texte, wenn du sie brauchst. Starte nach der Einrichtung `python webui.py` im Projektordner.

#### Beispiel für Linux mit CUDA 12.8

Führe die Befehle im Verzeichnis des gewählten Quellcode-Releases aus. Das Beispiel setzt einen kompatiblen NVIDIA-Treiber und ein Installationsskript mit `CU128` voraus. Für AMD oder CPU verwende die dokumentierte Option deiner Version.

~~~bash
conda create -n GPTSoVits python=3.10
conda activate GPTSoVits
bash install.sh --device CU128 --source HF
python webui.py
~~~

## 3. Ersten Satz erzeugen

1. Öffne **1C-inference** und starte die TTS-Oberfläche. Aktualisiere vor dem Start die Modellliste, wenn du eigene Gewichte trainiert hast.
2. Verwende GPT- und SoVITS-Basisgewichte derselben Familie. Bleib beim ersten Test bei einer Version und einer Stimme.
3. Nimm eine saubere Aufnahme mit einer Stimme, einer vollständigen Phrase und ohne Musik. Die ältere Anleitung von AI Hub nennt **3–10 Sekunden**. Maßgeblich ist die Angabe deiner Oberfläche.
4. Gib das genaue Transkript und seine Sprache an. Trage Zieltext und Zielsprache in die getrennten Felder ein.
5. Erzeuge einen kurzen Satz mit den Standardeinstellungen und prüfe, ob das Modell seine Sprache unterstützt. Die README nennt unter anderem Chinesisch, Kantonesisch, Englisch, Japanisch und Koreanisch.
6. Höre das Ergebnis an und speichere es. Prüfe erste und letzte Wörter, Pausen und Aussprache. Kontrolliere das Transkript und beide Sprachen vor Änderungen an erweiterten Einstellungen.

### Auslassungen und Wiederholungen in langen Texten vermeiden

Teile das Skript an Satz- oder Absatzgrenzen. Teste zuerst einen Absatz und behalte Referenz, Checkpoint-Paar und Einstellungen bei. Wenn die Stimme monoton oder gehetzt klingt, vergleiche denselben Satz mit einer Referenz im gewünschten Stil. Ändere Geschwindigkeit und Sampling jeweils einzeln.

## 4. Datensatz für das Fine-Tuning vorbereiten

### Aufnahmen auswählen und schneiden

Nutze saubere Aufnahmen einer Person. Entferne lange Pausen, übersteuerte Stellen, Musik, überlappende Stimmen und unbrauchbare Aufnahmen. Lege Testsätze zurück. Speichere Originale, geschnittene Clips und Transkripte getrennt. Wähle in **Audio Slicer** einen eigenen Ausgabeordner und kontrolliere bei einigen Clips, ob Wörter abgeschnitten werden. Behalte eindeutig transkribierbare Phrasen.

### Transkribieren und korrigieren

Wähle für die stapelweise automatische Transkription (ASR) den Clipordner und ein Verfahren für die Sprache. Das Repository dokumentiert Faster-Whisper für Englisch oder Japanisch und ein eigenes Verfahren für Chinesisch. Öffne die erzeugte `.list` im Annotationseditor und prüfe Pfade, Wörter, Sprache und Satzzeichen. Speichere die Änderungen und öffne eine Stichprobe erneut. Verwende beim manuellen Erstellen der Liste pro Clip vier durch senkrechte Striche getrennte Felder und Dateipfade, die die WebUI öffnen kann.

~~~text
audio/clip01.wav|speaker01|en|This is the first recording.
~~~

## 5. Formatieren und trainieren

### Datensatz formatieren

Wähle unter **1A-Dataset formatting** einen eindeutigen Experimentnamen, die Modellfamilie und die geprüfte `.list`. Gib den Clipordner an, falls erforderlich. Starte die Phasen einzeln oder über die Sammelaktion. Prüfe vor dem Training das Protokoll und die erzeugten Dateien.

### Erst SoVITS, dann GPT trainieren

Kontrolliere unter **1B-Fine-tuned training** Experiment, Familie und Basisgewichte. Starte SoVITS mit den Standardwerten. Warte bei einer GPU auf den gespeicherten SoVITS-Checkpoint und trainiere dann GPT mit demselben Experiment. Sichere Zwischenstände, falls verfügbar. Die Batchgröße bestimmt, wie viele Beispiele gleichzeitig verarbeitet werden und wie viel Speicher nötig ist. Die Epochenzahl bestimmt die Anzahl der Durchläufe. Bei Speichermangel reduziere zuerst die Batchgröße. Lass DPO beim ersten Versuch aus. Vergleiche Checkpoints mit denselben Testsätzen und derselben Referenz und achte auf fehlende Wörter, Wiederholungen, Stimmkonsistenz und natürliche Pausen.

### Stimme laden und sichern

Aktualisiere die Modellpfade und wähle den GPT-Checkpoint (meist `.ckpt`) mit den zugehörigen SoVITS-Gewichten (meist `.pth`). Sichere beide Dateien mit Version, Einstellungen, korrigierter `.list` und einer kurzen Referenz. Passe nach einem Umzug die Pfade in der Liste vor dem nächsten Formatieren an.

## 6. Fehlerbehebung

| Symptom | Erste Prüfung | Lösung |
| --- | --- | --- |
| Browser verbindet sich nicht | Prozess und Konsolenadresse | Starte das mitgelieferte Skript neu und öffne die aktuelle Adresse. |
| FFmpeg oder Basisdateien fehlen | Erster Fehler und Modellfamilie | Installiere die dokumentierte Abhängigkeit und erhalte die Ordnerstruktur. |
| ASR-Ausgabe ist leer | Geschnittene Clips und ASR-Sprache | Teste einen abspielbaren Clip und prüfe den Eingabeordner. |
| Formatierung überspringt Dateien | Pfade und vier Felder der `.list` | Korrigiere Pfade und Annotationen und formatiere erneut. |
| Trainierte Gewichte fehlen | Checkpoints und Modellauswahl | Prüfe beide Dateien und aktualisiere die Modellpfade. |
| Wörter fehlen oder wiederholen sich | Transkript und Textaufteilung | Teste einen kurzen Satz, prüfe beide Sprachen und teile lange Texte. |
| VRAM reicht nicht | Fehlgeschlagene Phase und Batchgröße | Beende andere GPU-Aufgaben, senke die Batchgröße und starte die Phasen nacheinander. |


[GitHub · RVC-Boss](https://github.com/RVC-Boss/GPT-SoVITS)
