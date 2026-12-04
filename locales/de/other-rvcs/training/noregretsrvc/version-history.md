---
label: "Versionsverlauf"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Versionsverlauf

> **Neueste Version** · [Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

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
