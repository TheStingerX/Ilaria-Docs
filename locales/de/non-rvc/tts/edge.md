---
label: "Microsoft Edge TTS"
icon: ":speaker:"
order: 99
permalink: /non-rvc/tts/edge/
---

# Microsoft Edge TTS

## Eine Seite vorlesen lassen

Öffne eine Seite in Microsoft Edge und wähle im Menü **Laut vorlesen**, sofern verfügbar. Über **Sprachoptionen** stellst du Sprache, Stimme und Lesegeschwindigkeit ein. Der Plastische Reader erleichtert das Lesen und Anhören unterstützter Webseiten im Browser.

## Eigenen Text als Audio speichern

Das von der Community gepflegte Werkzeug `edge-tts` nutzt den Onlinesprachdienst von Microsoft Edge. Es funktioniert unabhängig von den Browserfunktionen und Azure Speech. Da das Werkzeug deinen Text an den Onlinedienst sendet, verwende Text, den du teilen darfst.

Installiere das Werkzeug mit Python und liste die verfügbaren Stimmen auf. Prüfe die Stimm-ID aus dem Beispiel in der Liste, bevor du Audio erzeugst.

~~~bash
python -m pip install edge-tts
edge-tts --list-voices
edge-tts --voice it-IT-ElsaNeural --text "Ciao, questa è una prova." --write-media prova.mp3
~~~

## Längere Texte vertonen

Speichere das Skript als UTF-8 und verwende `--file script.txt` anstelle von `--text`. Wähle eine passende Sprachvariante. Steuere Pausen über Satzzeichen und schreibe mehrdeutige Abkürzungen aus. Teste zunächst einen Absatz. Verwende bei zu schneller Wiedergabe `--rate=-10%`. Mit `--write-subtitles` und einem Dateinamen kannst du Untertitel speichern.

## Fehlerbehebung

Wenn die Shell `edge-tts` nicht findet, prüfe die aktive Python-Umgebung. Fehlt eine Stimme, liste die Stimmen erneut auf und kopiere ihre genaue ID. Wenn Anfragen fehlschlagen, prüfe die Internetverbindung und teste einen kurzen Satz. Für lokale Synthese siehe [Kokoro TTS](kokoro.md).

[Dokumentation zu Microsoft Edge](https://support.microsoft.com/en-us/topic/use-immersive-reader-in-microsoft-edge-78a7a17d-52e1-47ee-b0ac-eff8539015e1) · [edge-tts-Repository](https://github.com/rany2/edge-tts)
