---
label: "Playlists und Fehlersuche"
icon: ":headphones:"
order: 97
permalink: /non-rvc/ilaria-yt-dlp/playlists/
---

# Ilaria YT-DLP · Playlists und Fehlersuche

v3 ergänzt Twitch-Profile für VODs und Livestreams, optionalen Chat-Export und getrennte Analyse für Clips und Archive. Lade nur freigegebene Inhalte herunter.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Übersicht](overview.md) · [Formate und Audio](formats.md) · [Playlists und Fehlersuche](playlists.md)

## Smart Auto in V2

Ein Videolink mit Playlist- oder Mix-Parameter wird als Einzelvideo behandelt. Ein direkter Playlistlink kann die ganze Sammlung laden. Prüfe den Bereich und simuliere den Auftrag vor dem Start.

## Fehler finden

Prüfe **Log & History**. Fehlen Streams, warte auf die Analyse oder prüfe yt-dlp und Deno. Fehlt die fertige Datei, prüfe FFmpeg, Zielordner und Speicherplatz. Unter **Advanced & CLI** kannst du yt-dlp aktualisieren.

## Stapel begrenzen und Protokoll lesen

Smart Auto kann bei einem direkten Album-, Set- oder Kanallink die gesamte Sammlung einreihen. Prüfe den Eintragsbereich, teste einen kleinen Stapel und nutze bei Bedarf ein Download-Archiv gegen Wiederholungen. Prüfe die Auswahl mit **Simulate**. Suche bei Fehlern den ersten Eintrag. Fehlen Streams, prüfe die JavaScript-Laufzeit. Fehlt nur die fertige Datei, prüfe die Nachbearbeitung mit FFmpeg.
