---
label: "Cloud"
icon: ":cloud:"
order: 97
permalink: /ilaria-rvc/noregretsrvc/cloud/
---

# NoRegretsRVC · Cloud

NoRegretsRVC Beta 0.3.0 bereitet Applio-Workflows in einer Weboberfläche vor und erzeugt Notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

Wähle Localtunnel, Horizon, Ngrok oder Kaggle Inline (No Tunnel). In 0.3.0 wartet Localtunnel auf Streamlit. Die IP-Bestätigung gehört zum kostenlosen Dienst. Horizon und Ngrok zeigen sie nicht an.

## Kaggle

Exportiere die `.ipynb`-Datei und importiere sie in ein privates Kaggle-Notebook. Prüfe die Zellen. Aktiviere GPU und bei Downloads Internet. Starte mit der Einrichtung und prüfe den Datenpfad.

Schütze Zugangsdaten und Tunneladresse. Lade das Modell und Checkpoints herunter, bevor du die Sitzung beendest.

[Kaggle](https://www.kaggle.com/code)

## Ressourcen und Wiederherstellung auf Kaggle

Die WebUI erkennt Datensätze in `/kaggle/input`. Turbo ist optional. Die Vorprüfung sucht WAV, `.npy` und `filelist.txt`. Die Zeitprognose nutzt die Browseruhr. Prüfe die exportierte `.pth` und sichere die Checkpoints zur Wiederaufnahme.

## Dual T4 und effektive Batchgröße

Beta 0.1.0 entfernt den Applio-Paritätsschalter für eine GPU. Bei zwei GPUs werden aus 2 oder 4 pro GPU effektiv 4 oder 8.

Ohne erkannten Datensatz bleibt der Pfad leer. Die ETA filtert Aufwärm- und Speicherzeiten. Die Anzeige korrigiert die Epochenzahl und doppelte Speichermarker. Interne `.nr_*`-Dateien liegen außerhalb von `logs/`.

## Ressourcen planen und Ergebnisse sichern

Sind mehrere Datensätze eingebunden, wähle den richtigen und prüfe den Pfad vor der Vorverarbeitung. Der Ressourcenberater vergleicht Schätzungen mit 16 GB VRAM, 20 GB Speicherplatz und 12 Stunden. Prüfe die tatsächlichen Kontingente und die Laufzeit in Kaggle. Prüfe bei einem Zellfehler die erste Fehlermeldung und den Pfad und wiederhole den betroffenen Schritt.

**Lossless Turbo Training** ist standardmäßig aktiv. Das Projekt nennt Änderungen an AdamW-Batching, cuDNN, Datenladen, DDP, Cache, Protokollierung und Speichern. Miss die Ergebnisse des eigenen Laufs. Fehlen die finalen Gewichte, versucht die Laufzeit einen Export über `extract_model`. Öffne die Datei und bewahre Checkpoints zur Wiederaufnahme separat auf.

Die ETA glättet Epochenzeiten und verwendet die Browseruhr. Die angezeigte Genauigkeit ist eine Schätzung. Exportiere Dateien vor Update und Neustart der WebUI. `NR_BUILD_REV` verhindert die versehentliche Rückkehr zu einem älteren Stand.

[Installation](installation.md) · [Nutzung](usage.md)
