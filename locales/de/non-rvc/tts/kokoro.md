---
label: "Kokoro TTS"
icon: ":musical_note:"
order: 98
permalink: /non-rvc/tts/kokoro/
---

# Kokoro TTS

## Das Befehlszeilenwerkzeug installieren

Das eigenständige Werkzeug von nazdridoy erzeugt Sprache mit vorgegebenen Stimmen. Installiere es in einer isolierten Python-Umgebung oder verwende `uv tool install kokoro-tts`.

~~~bash
python -m pip install kokoro-tts
kokoro-tts --help
~~~

Lade [kokoro-v1.0.onnx](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/kokoro-v1.0.onnx) und [voices-v1.0.bin](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/voices-v1.0.bin) herunter. Lege beide Dateien zusammen mit einer UTF-8-Datei `input.txt` in einen Arbeitsordner und öffne dort das Terminal. Nach der Einrichtung läuft das Modell lokal. Fehlt eine Standarddatei, prüfe das Arbeitsverzeichnis und die Dateinamen.

## Eine erste WAV-Datei erzeugen

~~~bash
kokoro-tts --help-languages
kokoro-tts --help-voices
kokoro-tts input.txt output.wav --lang en-us --voice af_sarah --speed 1.0
~~~

Wähle eine von deiner Version angebotene Sprachvariante, die zum Text passt, und die passende Stimme. Achte auf die Aussprache von Namen und Abkürzungen. Korrigiere den Text, bevor du die Geschwindigkeit änderst.

## Lange Dokumente vorlesen und Stimmen mischen

Beginne für ein Hörbuch mit einem kurzen Kapitel. Das Werkzeug liest EPUB und PDF. Beim Extrahieren aus PDFs können Überschriften und Spalten durcheinandergeraten oder gescannte Seiten keinen Text liefern. Prüfe den extrahierten Text oder bereite eine saubere TXT-Datei vor. `--split-output ./chunks/` erzeugt einzelne Dateien. Mit `--voice "af_sarah:60,am_adam:40"` mischst du zwei Stimmen. Vergleiche die Mischung und die einzelnen Stimmen anhand desselben Satzes.

## Fehler eingrenzen

Fehlt der Befehl, prüfe die Installation und die aktive Umgebung. Fehlen Stimmen- oder Modelldateien, kontrolliere Arbeitsordner und Dateinamen. Bei Ausspracheproblemen prüfe zuerst Sprache und Zeichensetzung. Schlägt die Audiowiedergabe fehl, erzeuge eine WAV-Datei und öffne sie in einem Audioplayer. So kannst du einen Fehler am Audiogerät von einem Fehler bei der Sprachsynthese unterscheiden.

[Repository des Werkzeugs](https://github.com/nazdridoy/kokoro-tts)
