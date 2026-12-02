---
label: "Modelle und Beschleunigung"
icon: ":package:"
order: 97
permalink: /non-rvc/tts/voicestudio/engines/
---

# VoiceStudio · Modelle und Beschleunigung

[VoiceStudio v0.5.8 · Modelle und Beschleunigung](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/engines/README.md)

## Vorbereitung

Jede Aufgabe benötigt eine Engine und passende Gewichte. Prüfe Sprache, Größe, Lizenz und unterstütztes Gerät vor dem Download.

## Erster Test

Die CPU dient als Referenz. CUDA ist für NVIDIA. Bei AMD hängt ROCm von Karte und Engine ab. Einige GGUF-Engines bieten Vulkan und Apple Silicon unterstützt Metal. Teste beim Wechsel denselben Satz.

## Schrittweise Prüfung

1. Entscheide zwischen TTS und ASR.
2. Prüfe Sprache und Gerät der Engine vor dem Download.
3. Vergleiche CPU und GPU nach einem Probelauf mit demselben Text.

## Modus wählen und Leistung messen

Prüfe für Referenzstimmen oder Voice Design, ob die Engine den Modus unterstützt. Eine ASR-Sprache kann bei TTS fehlen. Warte, bis die Modellverwaltung das Modell als bereit meldet.

Notiere die Engine und erzeuge einen Referenzsatz auf dem kompatiblen Gerät. Wiederhole den Versuch mit demselben Text, derselben Stimme und denselben Einstellungen und wechsle nur das Backend. Kehre bei einem GPU-Fehler zum funktionierenden Backend zurück, notiere den ersten Fehler und prüfe Engine und Treiber vor einem weiteren Download.

[Erste Synthese](first-run.md) · [Fehlerbehebung](troubleshooting.md)
