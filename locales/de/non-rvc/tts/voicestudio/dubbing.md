---
label: "Videos synchronisieren"
icon: ":movie_camera:"
order: 95
permalink: /non-rvc/tts/voicestudio/dubbing/
---

# VoiceStudio · Videos synchronisieren

VoiceStudio 0.6.0 bezieht Updates wieder aus dem Originalrepository. Stories weist Figuren Stimmen zu. Dubbing zeigt die Genauigkeit der Übersetzer.

[VoiceStudio v0.6.0 · Videos synchronisieren](https://github.com/debpalash/VoiceStudio/blob/v0.6.0/docs/dubbing/multi-speaker-guide.md)

## Vorbereitung

Importiere einen kurzen Ausschnitt und wähle die Sprachen. Korrigiere Transkript und Übersetzung. Prüfe die Sprecherzuordnung und wähle pro Person eine Stimme.

## Erster Test

Erzeuge einige Zeilen und prüfe das Timing. Kürze zu lange Zeilen. Ein importiertes SRT kann vorhandenen Text und Zeiten ersetzen. Prüfe Pegel und Untertitel vor dem Export.

## Schrittweise Prüfung

1. Teste eine Szene mit zwei Zeilen.
2. Korrigiere Transkript und Übersetzung und prüfe die Sprecher.
3. Kürze lange Zeilen und prüfe Überlappungen und Untertitel.
4. Kontrolliere den Export in einem anderen Player.

## Zeitleiste prüfen und exportieren

Behalte eine Kopie des Originalvideos. Lege Ausgangs- und Zielsprache vor der Synthese fest. Korrigiere falsch zugeordnete Zeilen und prüfe die Sprecherstimme sowie abweichende Einstellungen einzelner Zeilen. Höre zuerst einen Ausschnitt mit zwei Zeilen. Prüfe Pausen, Überschneidungen und Hintergrundlautstärke.

Kürze eine zu lange Übersetzung ohne Bedeutungsverlust. Erzeuge die Zeile neu und höre sie zusammen mit den Nachbarzeilen. Importierst du nach der Quellvorbereitung eine `.srt`-Datei, ersetzt sie den bisherigen Text und die Zeitmarken. Prüfe eingebrannte Untertitel vor dem Export. Prüfe in einem separaten Player Anfang, Ende und einen Sprecherwechsel.

[Erste Synthese](first-run.md) · [Fehlerbehebung](troubleshooting.md)
