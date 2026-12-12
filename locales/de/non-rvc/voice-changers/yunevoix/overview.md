---
label: "Übersicht & Anforderungen"
icon: ":book:"
order: 99
permalink: /non-rvc/yunevoix/overview/
description: "YuneVoix ist eine Echtzeit-KI-Stimmenkonvertierungs-App für Windows, angetrieben von der YUNE-Engine."
---
# YuneVoix (YUNE)

**YUNE 2** ist die Standard-Content-Engine von YUNE Base in LIVE, Song Cover und Karaoke. Sie filtert Störgeräusche, verbessert die Wortverständlichkeit, erhält leises Flüstern und Atmen, gibt Lachen mit der Zielstimme wieder und nähert die Klangfarbe etwas an. Die GPU-Zeit sinkt von etwa 56 auf 50 ms pro Block und der Speicherbedarf von etwa 5,3 auf 4,3 GB. Whisper und WavLM+ sind unter **Engine & timbre → Content engine** verfügbar. Mit YUNE 2 fällt FlowEdit auf **Learned 4** zurück. Die LIVE-Statuszeile meldet den Wechsel. Für FlowEdit wähle Whisper oder WavLM+.

**YUNE Light** enthält den YUNE-2-Encoder. Wörter sind in allen Presets klarer und Tastatur- und Mausgeräusche in Pausen um 6–11 dB leiser. Das Timbre verbessert sich leicht. Gesang, Lachen und Flüstern bleiben erhalten. Auf der CPU sinkt die Encoderzeit von etwa 70 auf 21 ms pro Block (rund 3× schneller). Wartende Threads beanspruchen die CPU weniger. Bereits ausgegebene Tonhöhe wird an Blockgrenzen nicht neu berechnet. Die automatische Korrektur startet nach den ersten stimmhaften Lauten und gleitet. **Silence stays silent** blendet ein und aus. Blöcke werden mit einer 40-ms-Überblendung bei konstanter Leistung verbunden.

[Hugging Face (Download)](https://huggingface.co/JohnBlvck/YUNE/tree/main) · [Ko-fi (Support & Premium)](https://ko-fi.com/yunevoix)

YuneVoix ist eine Echtzeit-KI-Stimmenkonvertierungs-App für Windows, angetrieben von der **YUNE**-Engine. Genau wie RVC verwandelt es deine Stimme in die einer anderen Person - sowohl beim Sprechen als auch beim Singen, live oder offline - aber **ohne ein einzelnes Stimmmodell zu trainieren**. Alles läuft lokal auf deiner eigenen Grafikkarte: keine Cloud, kein Konto, und dein Audio verlässt niemals deinen PC.

> **Leitfaden-Übersicht:** [1. Übersicht & Anforderungen](overview.md) · [2. Installieren & Aktualisieren](installation.md) · [3. Voice Bank & Live-Nutzung](usage.md) · [4. Einstellungen & Audioqualität](settings.md) · [5. Song Cover & Karaoke](song-cover-karaoke.md) · [6. Premium, Lizenz & Hilfe](premium-and-troubleshooting.md) · [7. Changelog](changelog.md)

## So funktioniert es

Anstatt Stunden damit zu verbringen, ein Modell auf einem Datensatz zu trainieren, erstellt YUNE ein **Voice Bank**-Profil aus einer kurzen Referenzaufnahme der Zielstimme (**10-25 Sekunden**). *(Unabhängig davon nutzt die LIVE-Methode **FlowEdit 3+1** zusätzlich eine **5-20 Sekunden** lange Aufnahme deiner eigenen natürlichen Stimme als Ausgangspunkt - zum Beispiel 15 Sekunden der Zielstimme in der Voice Bank vs. 10 Sekunden deiner eigenen normalen Sprache unter `Settings → Voice & Timbre → Sample of your voice…`.)*

Laut Entwicklerdokumentation teilt die YUNE-Pipeline deine Stimme in *was du sagst* und *wie du es sagst* auf:

1. **Voice Bank & Sprecheridentität:** Speichert ein Stimmprofil (`.yvoice`) aus einer 10-25-sekündigen Zielaufnahme, ohne ein separates neuronales Netz von Grund auf zu trainieren.
2. **Content-Engine (`Whisper` oder `WavLM+`):** Erfasst deine Wörter, dein Timing und deine Artikulation.
3. **Pitch-Tracking:** Folgt deiner Melodie und Intonation.
4. **Diffusionsbasierte Konvertierung:** Baut das Audio mit der Voice-Bank-Referenz in der Klangfarbe der Zielstimme neu auf.
5. **Neuronaler Vocoder (`PC-NSF`):** Gibt Vollband-Audio mit **44.1 kHz** aus.
6. **Audioverarbeitung:** Wendet Eingangsreinigung, Pitch-/Autotune-Werkzeuge, EQ/Filter und Effekte an.

Im **LIVE**-Modus wird das Audio in kleinen Blöcken von etwa **160 ms** verarbeitet, mit rund **0.7 Sekunden** gesamter Ende-zu-Ende-Verzögerung bei Standardeinstellungen (laut Entwicklerangaben).

## BASIC vs. PREMIUM

| Funktion | BASIC (Kostenlos) | PREMIUM |
| --- | --- | --- |
| **LIVE-Stimmenverzerrer** (Sprechen & Singen) | Enthalten | Enthalten |
| **Voice Bank** (`.yvoice`-Stimmen erstellen & teilen) | Enthalten | Enthalten |
| **Pitch-Werkzeuge** (Shift, Autotune, Stabilizer, Harmonie) | Enthalten | Enthalten |
| **Stimmcharakter & Stimm-Effekte** | Enthalten | Enthalten |
| **Eingangsreinigung** (Rausch-/Klickentfernung, Speech Gate) | Enthalten | Enthalten |
| **Song Cover** (Gesang trennen, konvertieren, mischen) | - | Enthalten |
| **Karaoke** (mitsingen mit Liedtext auf dem Bildschirm) | - | Enthalten |
| **Offline-Lizenz** | Nicht erforderlich | `license.yvl` pro PC |

> **YuneVoix PREMIUM** steht Unterstützern auf [Ko-fi](https://ko-fi.com/yunevoix) zur Verfügung. Der Zugang wird privat über Ko-fi oder DMs abgewickelt, und die Lizenz funktioniert vollständig offline. Siehe [Song Cover & Karaoke](song-cover-karaoke.md) und [Premium, Lizenz & Hilfe](premium-and-troubleshooting.md) für Details.

## Hauptfunktionen

- **LIVE-Stimmenverzerrer**: Mikrofon rein, konvertierte Stimme raus an jedes Audiogerät (Discord, OBS, Spiele, VRChat). Funktioniert zum Sprechen und Singen.
- **Voice Bank**: erstelle ein neues `.yvoice`-Profil aus **10-25 Sekunden** klaren Aufnahmen. YuneVoix kann automatisch Stimme von Musik/Rauschen trennen und Hall entfernen.
- **Drei Modellmethoden** (laut Entwicklerdokumentation):
  - **Classic:** Verhalten früherer Versionen mit konfigurierbaren `Model steps`, `Solver` und Guidance-Reglern.
  - **Learned 4 steps:** Darauf abgestimmt, wie Classic mit 10 Schritten zu klingen, bei etwa **40%** der GPU-Zeit des Modells und weniger GPU-Speicher.
  - **FlowEdit 3+1:** Startet von deiner eigenen Quellstimme (5-20 s Eigenstimm-Sample in LIVE; die Gesangsspur im Song Cover) statt von Rauschen und zielt darauf ab, Atemzüge, Flüstern, Lachen und Artikulation besser zu erhalten (laut Angaben bei etwa **60%** der GPU-Zeit des Modells).
- YUNE 2 ist in LIVE, Song Cover und Karaoke voreingestellt. Wähle für FlowEdit Whisper oder WavLM+. Mit YUNE 2 zeigt der LIVE-Status den Rückfall auf Learned 4.
- **Pitch-Werkzeuge**: manuelle oder automatische Tonhöhenverschiebung, Autotune mit Tonarterkennung, sanfter Pitch-Stabilizer, Vibrato-Tiefe und Live-Harmonie (Terzen, Quinten).
- **Stimmcharakter, EQ & Effekte**: Timbre-Stärke, Formanten, Wärme, Weichheit, Präsenz, De-Esser, dynamischer EQ, Kompressor, Sättigung, Bitcrush, Hall und Peak-Limiter. Siehe [Einstellungen & Audioqualität](settings.md).
- **Song Cover & Karaoke (PREMIUM)**: ganze Songs mit automatischer Stimmtrennung neu singen oder zu Liedtexten auf dem Bildschirm mitsingen.
- **UI-Sprachauswahl**: Englisch, Deutsch, Italienisch, Spanisch, Polnisch und Portugiesisch.

## Systemanforderungen

YuneVoix benötigt eine **dedizierte GPU** und läuft nicht allein auf der CPU. Integrierte Intel-/Arc-Grafik, macOS und Linux werden nicht unterstützt.

| Komponente | NVIDIA (Empfohlen) | AMD |
| --- | --- | --- |
| **OS** | Windows 10 / 11 64-bit | Windows 10 / 11 64-bit |
| **GPU** | 8 GB+ VRAM (**12 GB empfohlen**), GeForce RTX empfohlen | Radeon **RX 7000-Serie** oder neuer, 12 GB+ VRAM (**16 GB empfohlen**) |
| **Treiber** | Aktueller NVIDIA-Treiber | Aktueller AMD Software: Adrenalin Edition-Treiber |
| **Audio** | Mikrofon + **Kopfhörer** (für Live-Nutzung erforderlich) | Mikrofon + **Kopfhörer** (für Live-Nutzung erforderlich) |

**NVIDIA** verwendet ONNX Runtime 1.26 mit CUDA 12 und unveränderten Treiberanforderungen. Bei **AMD** bleibt DirectML Standard. Die experimentelle Option **AMD GPU** unter **Settings → Models and GPU** nutzt AMDs Windows-ML-Provider (ONNX Runtime 1.30) anstelle von MIGraphX. DirectML startet auch, wenn Radeon nicht der erste Adapter ist. Das behebt `No requested allocator available`.

Nächster Schritt: [YuneVoix installieren und aktualisieren](installation.md).
