---
label: "Versionsverlauf"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Versionsverlauf

> **Neueste Version** · [Beta 0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.1

**Lightning AI.** Importiere das Notebook, installiere bei Bedarf auf CPU und wechsle vor dem Öffnen von Port 6969 zur GPU. Dateien bleiben erhalten. Automatisches Abschalten ist konfigurierbar. Ohne natives BF16 wird FP16 genutzt.

[0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.0

**Train** bereitet Daten vor und trainiert. **Convert** bündelt Samples, TTS und Konvertierung mit `.pth` und optionalem Index. **Models** enthält Voice Blender. **Diagnostics** nutzt Messungen und Hörtests. Peak-Normalisierung auf 0,9 ist standardmäßig aus. Der Index lässt sich separat erstellen.

[0.6.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.0)

## Beta 0.5.0 / 0.4.0

v0.5.0 führte fünf WebUI-Tabs ein, entfernte Generator und Kaggle Inline und legte Applio 3.7.2 und Gradio 6.33.0 fest. v0.4.0 wechselte zu Gradio und überarbeitete die Diagnose.

[0.5.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.5.0) · [0.4.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.4.0)

## Beta 0.3.0

FP16 ist Standard. Hinweise zum Gradient Clipping werden aus der Oberfläche entfernt. Die zweistufige Normalisierung nutzt −23 LUFS und eine True-Peak-Grenze von −1,0 dBTP. Vorverarbeitung, Merkmalsextraktion und Downloads zeigen den Fortschritt.

Der Notexport behält die Konfiguration der `.pth` bei. Fehler bei null Epochen werden erkannt. Die Oberfläche verbindet sich nach dem Neuladen erneut und blockiert Neustarts und Updates während des Trainings.

Localtunnel wartet auf Streamlit und fehlende Ressourcen werden erneut geladen. Der Arbeitsbereich ist 1060 px breit, Step 3 hat vier Gruppen und zwölf Teststimmen sind einklappbar.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

Die Zeitprognose überspringt das GPU-Aufwärmen und berücksichtigt Speichervorgänge. Dokumentiert sind Mel-Skalen 512/1024/2048, EMA 0,999, maximale Gradientennorm 50 und −23 LUFS. Diagnose, Atemerhalt und FAISS-Suche wurden verbessert.

Kaggle lädt lesbare GitHub-Dateien, synchronisiert Epochen und prüft RMVPE und ContentVec. Der Inspektor liest den Checkpoint und zeigt Konfidenzwerte. Proposed Apply schlägt eine Anpassung in Richtung 155 Hz vor. Neu sind britische WAVs und Edge-Stimmen, automatische Indexwahl und nummerierte Duplikate.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Ergänzt Generator-EMA, mehrskaligen Mel-Verlust (512, 1024 und 2048), Gradient Clipping und FAISS-`nprobe`-Anpassung. Normalisierung auf −20 LUFS, Standardabtastrate 32 kHz.

Entfernt den Applio-Paritätsschalter. Auf zwei T4 entsprechen Batchgrößen von 2 und 4 pro GPU effektiv 4 und 8. Korrigiert ETA, Epochenzahl und doppelte Speichermarker. Ohne Datensatz bleibt der Pfad leer.

[Versionshinweise · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Erste öffentliche Beta und Basisversion.

[Versionshinweise · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
