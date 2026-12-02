---
label: "Konvertieren, komprimieren und bearbeiten"
icon: ":film_projector:"
order: 98
permalink: /non-rvc/ilaria-gif-maker/usage/
---

# Ilaria GIF Maker · Konvertieren, komprimieren und bearbeiten

[Installation und erster Start](installation.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1)

## Einen Clip konvertieren

1. Ziehe ein Video (MP4, MKV, WebM, MOV, AVI, FLV oder TS), eine Animation (GIF, WebP oder APNG) oder eine Bildsequenz (PNG, JPG oder ZIP) in die Warteschlange.
2. Lege Anfang und Ende mit den beiden Griffen der Zeitleiste fest. Prüfe die Schnittposition beim Durchblättern der Einzelbilder und passe den Ausschnitt an oder wähle **Auto-Crop Black Bars**.
3. Klicke auf **Convert Now**. **Original Quality (Keep Resolution · Source FPS)** behält Auflösung und Bildrate bei und verwendet eine Bayer-Palette in zwei Durchläufen. Geeignete Videos werden segmentweise auf mehreren CPU-Kernen mit gemeinsamer Palette kodiert.
4. Prüfe die Vorschau Bild für Bild oder kopiere das fertige GIF in die Windows-Zwischenablage. Aktiviere **Instant Convert on Drop**, um die Konvertierung beim Ablegen zu starten.

## Ein vorhandenes GIF komprimieren

Öffne **Compress GIF** und vergleiche die Voreinstellungen. **Lossless (Zero Loss)** optimiert mit Gifsicle und bewahrt Auflösung, Bildrate und Pixel. **Visually Lossless HD** komprimiert mit leichten Verlusten und begrenzt das Ergebnis auf 720p und 30 fps. Bereits niedrigere Werte bleiben erhalten.

Für eine Zielgröße probiere **Compact Web (< 2 MB)** oder gib unter **Advanced Options** einen MB-Wert vor. Die Optimierung kann Farben, Bildrate und Abmessungen in mehreren Durchläufen reduzieren. Dort kannst du auch das Dithering einstellen, Bilder auslassen oder Duplikate entfernen. Prüfe Dateigröße und Vorschau vor dem Teilen.

## Bearbeiten und exportieren

- Ändere das Tempo, kehre die Wiedergabe um, erstelle einen Bumerang oder glätte den Schleifenübergang mit **Seamless Crossfade Loop**.
- Füge ein Wasserzeichen, zeitgesteuerten Text oder fest eingebrannte SRT-, ASS- oder VTT-Untertitel hinzu. Verwende den Zensurbereich, um einen Ausschnitt weichzuzeichnen, zu verpixeln oder zu verdecken.
- In **Frame Studio** kannst du Einzelbilder umsortieren, duplizieren, deaktivieren und ihre Dauer festlegen. Mit **Combiner** hängst du Clips aneinander oder ordnest sie horizontal, vertikal oder im 2×2-Raster an.
- Exportiere GIF, animiertes WebP, APNG, animiertes AVIF, MP4 (H.264 oder H.265), WebM (VP9), ein PNG-Sprite-Sheet mit JSON-Metadaten oder eine PNG-, JPG- oder WebP-Bildsequenz.
