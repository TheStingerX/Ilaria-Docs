---
label: "Fehlerbehebung"
icon: ":wrench:"
order: 92
permalink: /non-rvc/tts/voicestudio/troubleshooting/
---

# VoiceStudio · Fehlerbehebung

[VoiceStudio v0.5.8 · Fehlerbehebung](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/install/troubleshooting.md)

## Vorbereitung

Prüfe bei Startfehlern Installationspaket, Architektur und erste Fehlermeldung. Prüfe Speicher und Download, wenn Modelle fehlen. Teste auf der CPU, falls die Beschleunigung scheitert.

## Erster Test

Notiere Version, Betriebssystem, GPU, Engine und genaue Schritte. Entferne private Daten aus Logs und sichere Projekte vor einer Neuinstallation.

## Schrittweise Prüfung

1. Prüfe Fenster, Backend, Download, Generierung und Export der Reihe nach.
2. Teste CPU und einen kurzen Ausschnitt.
3. Notiere Version, Engine und erste Fehlermeldung.

## Fehler eingrenzen und Beispiel vorbereiten

Öffnet sich das Fenster ohne funktionierendes Backend, prüfe dessen Status und teste eine CPU-kompatible Engine. Scheitert die Synthese, verwende einen kurzen Satz oder eine abspielbare WAV-Datei in einer unterstützten Sprache. Prüfe bei Exportfehlern, ob die Datei Daten enthält, öffne sie in einem separaten Player und exportiere testweise einen Abschnitt.

Notiere Paket, erwartetes Ergebnis und ob CPU, ein anderes Modell oder ein kürzerer Clip das Verhalten ändern. Verwende freigegebenes Testmaterial und sichere den ersten Fehler. Entferne Token, persönliche Pfade und private Aufnahmen vor dem Teilen.

[Installation](installation.md) · [Modelle und Beschleunigung](engines.md)
