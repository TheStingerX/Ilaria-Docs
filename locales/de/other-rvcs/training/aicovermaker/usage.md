---
label: "AICoverMaker · Erstes Cover"
icon: ":musical_note:"
order: 98
permalink: /ilaria-rvc/aicovermaker/usage/
---

# AICoverMaker · Erstes Cover

## Aufnahme und Stimme vorbereiten

Ein Trennmodell isoliert die Gesangsspur aus einer Aufnahme. RVC wandelt die Stimme um und das Ergebnis wird mit der Begleitspur gemischt. Verwende ein Lied, das du bearbeiten darfst, und beginne mit einem Ausschnitt mit klarer Hauptstimme.

Lade die Datei hoch oder verwende **Download Music** mit einer unterstützten URL, die du nutzen darfst. Ziehe ein Inferenzmodell in den Uploadbereich oder verwende **Download Model**. Wähle den `.pth`-Checkpoint und, falls vorhanden, die zugehörige `.index`-Datei. Lass die Indexsuche für den ersten Test deaktiviert.

## Trennen, umwandeln und anhören

1. Wähle Audio und Zielstimme. Lass die Tonhöhenverschiebung beim ersten Test auf **0** und passe sie bei Bedarf in Halbtonschritten an den Stimmumfang an.
2. Nutze bei Instrumentalbegleitung ein Modell zur Gesangstrennung. Höre die isolierte Hauptstimme an. Falls Chorstimmen hörbar bleiben, bearbeite die Spur separat, bevor du die RVC-Einstellungen änderst.
3. Wandle die Stimme um und höre sie zunächst allein an. Prüfe die lauteste Note und die leisen Phrasenenden, dann den vollständigen Mix.
4. Speichere das Ergebnis und notiere Modell, Trennmodell, Tonhöhenverschiebung und Indexeinstellungen. Ändere pro Durchlauf jeweils einen Wert.

## Häufige Probleme beheben

Fehlt das Modell, prüfe den Import und aktualisiere nach Möglichkeit die Liste. Sind weitere Stimmen oder Instrumente hörbar, prüfe die isolierte Spur. Springen die Noten bei einer sauberen Spur, vergleiche die Verfahren zur Tonhöhenerkennung. Die optionale Trenneinstellung **TTA** kann länger dauern. Vergleiche die Ergebnisse mit demselben kurzen Ausschnitt, bevor du das ganze Lied verarbeitest.

[Installation](installation.md) · [Projekt-Repository](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI)
