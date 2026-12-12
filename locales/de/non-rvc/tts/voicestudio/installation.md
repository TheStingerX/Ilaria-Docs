---
label: "Installation"
icon: ":cd:"
order: 99
permalink: /non-rvc/tts/voicestudio/installation/
---

# VoiceStudio · Installation

VoiceStudio 0.6.0 bezieht Updates wieder aus dem Originalrepository. Stories weist Figuren Stimmen zu. Dubbing zeigt die Genauigkeit der Übersetzer.

[VoiceStudio v0.6.0](https://github.com/debpalash/VoiceStudio/releases/tag/v0.6.0) · [GitHub](https://github.com/debpalash/VoiceStudio)

## Vorbereitung

Wähle das Paket der Version 0.6.0 für dein System. Unter Windows x64 nutze die x64-EXE, auf Apple Silicon das arm64-DMG und auf Linux x64 DEB oder AppImage. Windows ARM kann das x64-Backend emulieren. Auf Intel-Macs prüfe die Option für ein entferntes Backend.

## Erster Test

Warte beim ersten Start auf das Backend. Lade im Modellmanager nur die benötigte Engine herunter und prüfe den Speicherplatz. Erzeuge danach einen kurzen Testsatz.

## Schrittweise Prüfung

1. Installiere das Paket für deine Architektur.
2. Starte die App, prüfe das Backend und installiere nur eine Engine.
3. Erzeuge einen Testsatz.
4. Bei einem GPU-Fehler teste erneut auf der CPU.

## Installation je nach Betriebssystem prüfen

Unter Windows 10 oder 11 steht der Systemtyp unter **Einstellungen → System → Info**. ARM64 ist experimentell und kann das x64-Backend per CPU-Emulation ausführen. Vergleiche bei Bedarf die Prüfsumme mit `SHA256SUMS.txt`. Programm und Modellcache können auf verschiedenen Laufwerken liegen.

Öffne auf Apple Silicon das arm64-DMG und ziehe VoiceStudio in **Programme**. Prüfe bei einer Warnung von macOS die Herkunft und Signatur des Pakets. Installiere unter Linux das DEB aus seinem Verzeichnis mit `sudo apt install ./package-name.deb` und dem heruntergeladenen Dateinamen oder mache das AppImage ausführbar und starte es.

Prüfe bei Startproblemen zuerst das Fenster, dann das Backend und zuletzt das Modell. Schlägt die Beschleunigung fehl, teste eine CPU-kompatible Engine und notiere den ersten Fehler. Wiederhole eine erfolgreiche Synthese nach einem Neustart.

[Erste Synthese](first-run.md) · [Modelle und Beschleunigung](engines.md)
