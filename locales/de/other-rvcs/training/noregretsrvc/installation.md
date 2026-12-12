---
label: "Installation"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Installation

NoRegretsRVC Beta 0.6.1 · Applio 3.7.2 · Gradio 6.33.0

**Kaggle.** Importiere das offizielle Notebook, aktiviere Internet und GPU und starte Setup und Launch. Gradio Share ist Standard. Halte den Link privat.

**Lightning AI.** Importiere das Notebook, installiere bei Bedarf auf CPU und wechsle vor dem Öffnen von Port 6969 zur GPU. Dateien bleiben erhalten. Automatisches Abschalten ist konfigurierbar. Ohne natives BF16 wird FP16 genutzt.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Installation

Installiere Node.js 22 oder neuer mit npm. Führe die Befehle im Projektordner aus. Öffne die URL aus dem Terminal und lasse den Prozess laufen.

~~~bash
git clone https://github.com/HunterThatsMe/NoRegretsRVC.git
cd NoRegretsRVC
node --version
npm install
npm run dev
~~~


## Lokale Umgebung prüfen

Das Studio öffnet sich im Browser unter Windows, macOS oder Linux. Training und Konvertierung laufen in einer kompatiblen Applio-Umgebung. Prüfe Typen mit `npm run lint` und erstelle den Produktionsbuild mit `npm run build`. Prüfe bei Startproblemen die Node-Version und den ersten Terminalfehler. Für das mitgelieferte Notebook folge der Cloud-Anleitung.

[Nutzung](usage.md) · [Cloud](cloud.md)
