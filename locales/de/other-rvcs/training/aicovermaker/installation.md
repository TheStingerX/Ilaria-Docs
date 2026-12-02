---
label: "AICoverMaker · Installation"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/aicovermaker/installation/
---

# AICoverMaker · Installation

AICoverMaker ist Eddycrack864s Applio-Fork für Coverversionen mit Stimmumwandlung. Diese Anleitung bezieht sich auf Version v1.0.5. Verwende eine Aufnahme und ein Stimmmodell, die du nutzen darfst.

## Installation auswählen

1. Öffne **Assets** auf der Release-Seite. Verwende unter Windows das vorkompilierte Paket, falls aufgeführt. **Source code (zip)** enthält den Quellcode. Das Startskript richtet dessen Abhängigkeiten ein.
2. Entpacke das gesamte Archiv in einen beschreibbaren Ordner und behalte die Ordnerstruktur bei. Falls die Versionsnummer im Namen des Quellcodeordners zu Fehlern bei den Abhängigkeiten führt, benenne ihn in `rvc-ai-cover-maker-ui` um.
3. Starte unter Windows `run.bat`. Verwende unter Linux das Quellcodepaket und führe im Projektordner `bash run.sh` aus. Warte, bis die Einrichtung abgeschlossen ist, bevor du eine weitere Instanz startest.
4. Öffne die lokale Adresse aus der Konsole. Lass die Konsole während der Arbeit geöffnet und beende die Anwendung danach.

## Ersten Start prüfen

Warte vor dem Import großer Dateien, bis die Oberfläche geladen ist. Falls sie sich nicht öffnet, lies die erste Fehlermeldung. Prüfe, ob das Archiv vollständig entpackt wurde, der Ordner beschreibbar ist und die Downloads abgeschlossen werden können. Bei Verbindungsfehlern prüfe, ob der Server läuft und Adresse und Port zum aktuellen Start gehören.

## Einen kurzen Test vorbereiten

Wähle einen kurzen WAV-Ausschnitt, einen einsatzbereiten RVC-Checkpoint und den passenden Index, falls du ihn hast. Sobald der erste Test gelingt, ändere jeweils nur eine Einstellung.

[Offizielles Release](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI/releases/tag/v1.0.5) · [Erstes Cover erstellen](usage.md)
