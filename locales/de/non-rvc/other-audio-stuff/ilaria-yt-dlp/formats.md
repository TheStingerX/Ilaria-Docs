---
label: "Formate und Audio"
icon: ":mag:"
order: 98
permalink: /non-rvc/ilaria-yt-dlp/formats/
---

# Ilaria YT-DLP · Formate und Audio

v3 ergänzt Twitch-Profile für VODs und Livestreams, optionalen Chat-Export und getrennte Analyse für Clips und Archive. Lade nur freigegebene Inhalte herunter.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Übersicht](overview.md) · [Formate und Audio](formats.md) · [Playlists und Fehlersuche](playlists.md)

## Streamdetails lesen

Warte auf die vollständige Analyse. `Max:` zeigt die größte erkannte Quellauflösung. Unter **Formats / subs / chapters…** wählst du Streams, Sprachen und Kapitel. FFmpeg kann Video und Audio zusammenführen.

## Codecs und Audio

Probiere **Compatible MP4 1080p** für H.264/AAC. Beim Remux bleiben die Streams erhalten. Eine Neukodierung ändert den Codec. Unter **Audio Only** passt VBR die Bitrate an, während CBR einen festen Zielwert nutzt.

## Streams vergleichen und Ausgabe prüfen

Die Auflösung des gewählten Streams kann wegen Codec-, Format- oder Auflösungsvorgaben unter `Max:` liegen. Prüfe nach der vollständigen Analyse Auflösung, FPS, Codec und Sprache. Wähle einen kombinierten Stream oder getrennte Video- und Audiostreams, die FFmpeg zusammenführt. Neukodieren dauert länger als Remuxen. Teste eine Datei auf dem Zielgerät.
