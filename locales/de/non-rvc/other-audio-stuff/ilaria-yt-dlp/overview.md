---
label: "Übersicht"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-yt-dlp/
---

# Ilaria YT-DLP · Übersicht

v3 ergänzt Twitch-Profile für VODs und Livestreams, optionalen Chat-Export und getrennte Analyse für Clips und Archive. Lade nur freigegebene Inhalte herunter.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Übersicht](overview.md) · [Formate und Audio](formats.md) · [Playlists und Fehlersuche](playlists.md)

## Unter Windows installieren

Lade das ZIP-Archiv herunter und entpacke es vollständig in einen Ordner mit Schreibrechten. Lass `App` neben `Ilaria YT-DLP.exe` liegen. Starte die EXE unter Windows 10 oder 11 (64 Bit). Falls sie sich nicht öffnet, zeigt `App\Start Ilaria YT-DLP.cmd` die Fehlermeldung an. Das Paket enthält Python, yt-dlp, FFmpeg, FFprobe und Deno.

## Ein Video herunterladen

Füge in **General & Formats** den Link zu einem Video ein, das du herunterladen darfst. Wähle den Zielordner und **Video + Audio (Best)**. Für breite Kompatibilität kannst du das H.264/AAC-Profil mit 1080p wählen. Mit **Simulate** überprüfst du die Auswahl vor dem Download.

## Nur Audio speichern

Wähle **Audio Only** und stelle das Format unter **Audio & PP** ein. MP3 ist weit verbreitet, Opus spart Speicherplatz und WAV eignet sich zur Bearbeitung. Eine Umwandlung in WAV stellt keine Details wieder her, die bei der ursprünglichen Kompression verloren gingen.

## Untertitel, Kapitel und Schnitte

Wähle unter **Subtitles, Thumbnails & Files** die Sprachen und speichere Untertitel separat oder bette sie ein. Unter **Playlist, Filters & Cuts** kannst du Kapitel oder einen Zeitbereich wählen. Teste Schnitte zuerst mit einem kurzen Ausschnitt. **SponsorBlock** kann Abschnitte als Kapitel markieren oder aus der Datei entfernen.

## Warteschlange, Profile und Fehlersuche

Füge eine URL pro Zeile ein oder importiere eine `.txt`-Liste. Teste zuerst einen Link und starte dann die Warteschlange. Einstellungen lassen sich als JSON-Profil exportieren. Prüfe bei Fehlern **Log & History**. Ist FFmpeg nicht verfügbar, überprüfe `App\bin` oder lege den Pfad unter **Advanced & CLI** fest. Überprüfe bei Speicherfehlern die Schreibrechte und den freien Platz.

## Einrichtung aus dem Quellcode

Installiere Python ab 3.10 und FFmpeg. Installiere bei Bedarf Deno als JavaScript-Laufzeit. Führe `App\Setup.cmd` aus, um `App\.venv` und das Startprogramm zu erstellen. Öffne das Terminal neu und prüfe PATH, wenn ein installiertes Werkzeug fehlt. Das portable ZIP enthält auch Qt.

## Ersten Download prüfen

Warte trotz sichtbarer Vorschau auf die vollständige Analyse. Wähle unter **General & Formats** den **Output Folder** und teste **Compatible MP4 1080p**, um H.264/AAC zu bevorzugen. Deaktiviere **Simulate** vor **Start Download**. Öffne nach der Nachbearbeitung die Ausgabe über **Log & History** oder verwende **Show in Explorer**.

Teste unter **Audio Only** MP3 mit VBR oder CBR. Verwende WAV oder FLAC für die Bearbeitung ohne weiteren verlustbehafteten Schritt. Prüfe Metadaten und Cover im Player. Wähle manuelle oder automatische Untertitel. Prüfe nach einem Schnitt beide Grenzen und die Synchronität.

Scheitert die Extraktion, aktualisiere yt-dlp über **Advanced & CLI → Update yt-dlp** und starte die Analyse erneut. Brich eine versehentlich gestartete Liste mit **Cancel** ab und begrenze die Auswahl. Prüfe bei einem geladenen Profil Ziel, Format und Untertitel. Entferne private Links, Zugangsdaten und lokale Pfade vor der Weitergabe. Vergleiche einzelne Einstellungen in der Befehlsvorschau.
