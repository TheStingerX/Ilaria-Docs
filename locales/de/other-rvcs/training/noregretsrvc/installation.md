---
label: "Installation"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Installation

NoRegretsRVC Beta 0.1.0 bereitet Applio-Workflows in einer Weboberfläche vor und erzeugt Notebooks.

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

Das Repository enthält ein importierbares Kaggle-Notebook und einen Streamlit-Workflow.

## Lokale Umgebung prüfen

Das Studio öffnet sich im Browser unter Windows, macOS oder Linux. Training und Konvertierung laufen in einer kompatiblen Applio-Umgebung. Prüfe Typen mit `npm run lint` und erstelle den Produktionsbuild mit `npm run build`. Prüfe bei Startproblemen die Node-Version und den ersten Terminalfehler. Für das mitgelieferte Notebook folge der Cloud-Anleitung.

[Nutzung](usage.md) · [Cloud](cloud.md)
