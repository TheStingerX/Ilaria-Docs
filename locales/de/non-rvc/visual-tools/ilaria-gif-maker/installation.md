---
label: "Installation und erster Start"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-gif-maker/installation/
---

# Ilaria GIF Maker · Installation und erster Start

[Konvertieren, komprimieren und bearbeiten](usage.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Gif-Maker/resolve/main/Ilaria-Gif-Maker%20v1.zip?download=true)

Ilaria GIF Maker ist eine Windows-Anwendung zum Konvertieren von Videos in GIFs, zum Komprimieren von GIFs und zum Bearbeiten von Animationen.

## Portable Version starten

1. Lade `Ilaria-Gif-Maker v1.zip` von Hugging Face herunter.
2. Entpacke das gesamte Archiv in einen beschreibbaren Ordner.
3. Starte `Ilaria Gif Maker.exe`. Das Paket enthält eine isolierte Python-3.11-Umgebung, PySide6, Pillow, FFmpeg, FFprobe und Gifsicle.

## Aus dem Quellcode starten

1. Installiere Python 3.11, 3.12 oder 3.13 (64 Bit) und lade den Quellcode von GitHub herunter.
2. Führe `App\Setup.cmd` aus. Das Skript erstellt `App\.venv`, installiert PySide6 Essentials und Pillow und kompiliert das Startprogramm, sofern der Windows-C#-Compiler verfügbar ist.
3. Öffne `Ilaria Gif Maker.exe` im Hauptordner des Repositorys oder führe `App\Start Ilaria Gif Maker.cmd` aus.
4. Lade oder aktualisiere FFmpeg, FFprobe und Gifsicle bei Bedarf unter **Advanced Settings** → **Presets & System**. FFprobe liest Medieneigenschaften, FFmpeg konvertiert Dateien und Gifsicle optimiert GIFs.

## Den ersten Start prüfen

Ziehe eine kurze MP4-Datei in die Warteschlange und klicke auf **Convert Now**. Prüfe Bildausschnitt und Bewegung in der GIF-Vorschau, bevor du mehrere Dateien konvertierst. Fehlt das Startprogramm nach der Einrichtung aus dem Quellcode, verwende das Skript aus Schritt 3.
