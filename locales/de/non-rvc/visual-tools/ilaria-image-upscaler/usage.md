---
label: "Ilaria Image Studio verwenden"
icon: ":mag:"
order: 97
permalink: /non-rvc/ilaria-image-upscaler/usage/
---

# Ilaria Image Studio verwenden

## Ein Bild öffnen und verbessern

1. Klicke auf **Open image…** oder ziehe ein Bild in das Fenster. Unterstützt werden PNG, JPEG, WebP, BMP und TIFF.
2. Wähle **Model profile**, **Scale** und **Output format**. Falls **Download checkpoint** angezeigt wird, lade die Gewichte herunter und klicke anschließend auf **Enhance image**.
3. Ziehe die Trennlinie in **Preview**, um das Original mit dem Ergebnis zu vergleichen. Prüfe Texturen, Konturen und Gesichter.
4. Klicke auf **Save…**, wähle den Speicherort und speichere als PNG, JPEG oder WebP. Die Vorschau ist temporär. Wenn du Einstellungen oder das Ausgabeformat änderst, klicke erneut auf **Enhance image**.

## Modell und Vergrößerungsfaktor wählen

| Bild oder Ziel | Profil und Einstellungen |
| --- | --- |
| Fotos | Beginne mit **Photos**. Passe **Denoise** an und vergleiche die Wirkung auf Bildkörnung und feine Details. |
| Anime, Cartoons und Strichzeichnungen | Probiere **Anime / Cartoons** oder **RealESRGAN_x4plus_anime_6B**. Achte auf feine Linien und gleichmäßige Farbflächen. |
| Fester Faktor auf der CPU | **FSRCNN**, **FSRCNN-small** und **ESPCN** bieten getrennte Profile für 2×, 3× und 4×. **LapSRN** bietet 2×, 4× und 8×. |
| Gesichter | Aktiviere **Restore faces (GFPGAN 1.3)**. Lade bei Bedarf weitere Gewichte herunter und prüfe die Gesichtsdetails in der Vorschau. |

Die Real-ESRGAN- und RealESRNet-Profile bieten Faktoren von 1× bis 6×. Bei 1× bleiben die Pixelmaße gleich. Modelle mit festem Faktor laufen auf der CPU und deaktivieren die Geräteauswahl. Wenn CUDA einen Fehler meldet oder der Speicher nicht ausreicht, versuche es mit **CPU**, einem kleineren Bild oder einem niedrigeren Faktor.

## Modelle vergleichen und Bilder restaurieren

Öffne **Compare models**, um Modelle zur Vergrößerung und Kolorierung zu vergleichen. Fehlende Modellgewichte kannst du direkt in diesem Fenster herunterladen. Für die Gesichtsrestaurierung stehen GFPGAN und CodeFormer zur Verfügung. Wähle für Schwarzweißbilder ein Kolorierungsmodell wie DeOldify Stable oder DDColor.

[Installation und Gewichte](installation.md) · [Quellcode der Oberfläche](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio.py) · [Modellprofile](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio_engine.py)
