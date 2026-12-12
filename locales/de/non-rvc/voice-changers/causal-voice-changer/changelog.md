---
label: "Changelog"
icon: ":memo:"
order: 94
permalink: /non-rvc/causal-voice-changer/changelog/
description: "Vollständiger Versionsverlauf und Changelog von Causal Voice Changer (CVC) von v0.1.0 bis v0.5.0 mit Support für ältere NVIDIA-GPUs, 100-Hz-v4-Basis und Echtzeit-Fixes."
---
# Causal Voice Changer Changelog

[GitHub-Releases](https://github.com/mojowozo/Causal-Voice-Changer/releases)

## v0.5.0 (11/12/2026)

Beim Training ist v4.5 jetzt die Standardbasis. Realtime lädt automatisch eine robustere Tonhöhenerkennung und einen robusteren Inhaltsencoder für verrauschte Eingaben herunter, verarbeitet unruhige Passagen und Oktavfehler besser, ergänzt einen Formantregler, deaktiviert den Höhenfilter standardmäßig und korrigiert die Ausrichtung der Frames im Stimmindex. Im Trainingsfenster lassen sich frühere Durchläufe über ein Menü fortsetzen oder ihre Trainingsdaten löschen.

[GitHub: v0.5.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.5.0)

---

## v0.4.7 (04/12/2026)

Realtime ergänzt einen Regler für den vorherigen Audiokontext mit 0,5 Sekunden als Standard. Die globale Eingangsverstärkung liegt jetzt unter Audio > Input, die globale Vokalglättung unter Sound cleanup. Die Hushwire-Modellauswahl ist standardmäßig auf c20 eingestellt. Die Höhenanpassung ist bei v4.5-Stimmen standardmäßig aus, Blockgrößen werden in Millisekunden angezeigt und Windows-Schieberegler folgen beim Ziehen korrekt. Das Training speichert beim Schließen die Warteschlange und mittelt die Schritte pro Sekunde über die letzten 20 Schritte.

[GitHub: v0.4.7](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.7)

---

## v0.4.6 (03/12/2026)

Ein selektiverer Upsampling-Filter unterdrückt gespiegelte Obertöne bei Stimmen, die auf Basis v4.5 trainiert wurden. Das Training läuft schneller, die Höhenanpassung wurde überarbeitet und ein seltener Absturz beim Stimmwechsel unter Windows wurde behoben.

[GitHub: v0.4.6](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.6)

---

## v0.4.5 (02/12/2026)

Ergänzt die optionale Trainingsbasis v4.5, die Aliasing hoher Obertöne verringert und Atemgeräusche verbessern soll. Die Bibliothek zeigt, welche Stimmen sich aktualisieren oder neu trainieren lassen. Realtime erhält einen Hotkey für das Monitoring und eine Filterung für Audiogeräte unter Windows, verarbeitet zu höhenreiche Mikrofonsignale besser und behebt gelegentliche Stille in Aufnahmen, zusätzliche 10 ms Latenz und Probleme beim Speichern der Blockgröße. Die Bibliothek erhält ein Ordnersymbol.

[GitHub: v0.4.5](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.5)

---

## v0.4.4.1 (30/11/2026)

Verbessert den Start und die Einrichtung unter Windows durch die Verwendung von lokalem Python, ergänzt einen Schalter für die Glättung in Realtime und behebt einen Textüberlauf bei fehlenden Modellen. Die bessere Lautstärkeverarbeitung einzelner Frames beim Training kann bei leisen Eingaben nach erneutem Training Lautstärkeschwankungen verringern.

[GitHub: v0.4.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4.1)

---

## v0.4.4 (29/11/2026)

Behebt ein Speicherleck beim Live-Wechseln von Stimmen, mildert Pufferunterläufe durch Überblendung und reduziert Oberton-Aliasing bei v4-Modellen. Ganze Stimmen lassen sich in der Bibliothek löschen. Hushwire verursacht etwa 31 ms zusätzliche Latenz und die Standardblockgröße beträgt 20 ms.

[GitHub: v0.4.4](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4)

---

## v0.4.3.1 (29/11/2026)

Behebt einen `ResBlock.soft`-Fehler unter Windows und in Release-Builds. Der Updater unterstützt vierteilige Versionsnummern.

[GitHub: v0.4.3.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3.1)

---

## v0.4.3 (29/11/2026)

Ergänzt einen standardmäßig aktiven Tiefpassfilter gegen Aliasing bei v4-Modellen und eine Tonhöhenkurve mit Voreinstellungen und bearbeitbarer Kurve.

[GitHub: v0.4.3](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3)

---

## v0.4.2.1 (24/11/2026)

Behebt kurze Audioeinbußen nach einem Stimmenwechsel im laufenden Betrieb.

[GitHub: v0.4.2.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2.1)

---

## v0.4.2 (24/11/2026)

Bereitet die neue Stimme im Hintergrund vor und wechselt im nächsten Block. Das gemeinsame Noise Gate greift nach Hushwire oder RNNoise. Eingangsfilterung und Spitzenbegrenzung wurden überarbeitet.

[GitHub: v0.4.2](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2)

---

## v0.4.1 (22/11/2026)

Verschiebt das Noise Gate nach **Audio**, ermöglicht Mono-Ausgabe über ASIO und korrigiert Markdown im Updater.

[GitHub: v0.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.1)

---

## v0.4.0 (22/11/2026)

Ergänzt 10-ms-Blöcke, eine optionale Untergrenze für die Tonhöhe, ein sanfteres Noise Gate und eine korrigierte Latenzanzeige. Kein erneutes Training erforderlich.

[GitHub: v0.4.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.0)

---

## v0.3.3.1 (21.11.2026)

- **Support für ältere NVIDIA-GPUs:** Unterstützung für ältere von CUDA 13 entfernte NVIDIA-Karten hinzugefügt (GeForce GTX 900/10-Serie, TITAN X/Xp/V, Quadro M/P) über den PyTorch-CUDA-12.6-Build (`cuda-pascal` / `run-realtime-gtx10.bat` / `run-training-gtx10.bat`).

---

## v0.3.3 (21.11.2026)

- **Echtzeit-Stabilität:** Verbesserte Echtzeit-Leistung, damit eine glottale Periode nicht die kausale Periode (`10 ms`) überschreitet und die Qualität mindert (kein Neutraining von Modellen nötig).
- **Windows- & Updater-Fixes:** Transparenz unter Windows sowie ein Fehler behoben, bei dem die App nach einem Update noch die alte Engine nutzen konnte.

---

## v0.3.2 (20.11.2026)

- Kleines Update zur Verbesserung der allgemeinen Klangqualität bei Training und Echtzeit-Inferenz.

---

## v0.3.1 (20.11.2026)

### Neu
- **Integrierter Updater** direkt in der App hinzugefügt. Automatische Update-Prüfungen laufen standardmäßig und lassen sich auf der **About**-Seite abschalten.

### Fehlerbehebungen & Verbesserungen
- Windows-Bug behoben, durch den GPUs teilweise nicht erkannt wurden.
- Verbesserte Echtzeit-Verarbeitung für tiefere Stimmen zur Steigerung der Ausgabequalität.

---

## v0.3.0 (19.11.2026)

Aktualisiert das standardmäßige 100-Hz-Basismodell auf **v4 (`causalvc-base-v4-100hz`)** bei gleicher 50-ms-Modelllatenz und voller CUDA-Graph-Unterstützung.

- **Besseres Lachen, Seufzen & Flüstern:** Binäre Voiced/Unvoiced-Umschaltung durch kontinuierliche Periodizitäts-Konfidenz (`0..1`) ersetzt.
- **CUDA-Graph-fähige Spektralkonditionierung & L2-SP-Anker:** Auf ruhiger Sprache trainierte Stimmen behalten natürliches Lachen und Flüstern.
- **Erweiterter Tonhöhenbereich (`32 Hz - 1400 Hz`):** Pitch-Tracking vom tiefen Vocal Fry bis zu Sopran-Tönen mit natürlicher Registeranpassung nach oben.
- **Stille- & Klick-Unterdrückung:** Dedizierter Silence-Floor-Loss senkt ungewollte Mikrofon-Klicks um ~33-40 dB, selbst wenn *Ignore background sounds* aus ist.
- **Nahtlose Kompatibilität:** Bestehende Installationen aktualisieren `weights/causalvc-base/` automatisch und frühere 50-Hz-/100-Hz-`.cvc`-Stimmen laufen unverändert weiter.

---

## v0.2.0 (19.11.2026)

Wechselt das Standard-Basismodell und Streaming-Frontend von **50 Hz (20-ms-Frames)** auf **100 Hz (10-ms-Frames)**.

- **Geringere Latenz (`50 ms`):** Basiert auf `causalvc-base-v3-100hz`, senkt die Modellverzögerung von `60 ms` auf `50 ms` bei doppelter Zeitauflösung für schnelle Konsonanten und Atemgeräusche.
- **Kein harmonisches Aliasing mehr:** Sanfter Nyquist-Roll-off (`exc="bandlimit"`) und kontinuierliche fraktionale Pitch-Interpolation (`smooth_in="p"`).
- **Hohe Töne (`350-1000+ Hz`):** Neu destillierter Pitch-Tracker (`-3` bis `+14` Halbtöne) und erweiterter Encoder (EARS + VCTK + LibriTTS-R) gegen Aussetzer und Oktavsprünge.
- **Trainings- & `.cvc`-Fixes:** Single-File-`--perturb`-Bug behoben, automatische Bandbreitenerkennung (`detect_fmax`) für 16/24-kHz-Daten, **Random microphone colour**-Schalter und automatisches Bündeln eigener Encoder (~46 MB).
- **CUDA-Graph-Streaming:** Voller CUDA-Graph-Support für 100 Hz bis hinunter zu `10 ms` / `20 ms`-Blöcken.

---

## v0.1.1 (17.11.2026)

- **Vorkompilierte App-Fenster in Releases:** Windows- (`.zip`) und Linux-Pakete (`.tar.gz`) enthalten fertige Fenster ohne Bedarf an `.NET 10 SDK` oder `Rust`.
- **AMD Radeon RX 6000 Fix unter Windows:** Ladereihenfolge vor PyTorch korrigiert, damit AMD ROCm startet (behebt `"The engine is not available"` / Windows-Fehler `1114`).
- **Launcher-Fixes:** Nutzt stets die vom Launcher installierte Python-Umgebung, nennt Python/PyTorch-Details bei Startfehlern und beachtet `CAUSALVC_GPU`.

---

## v0.1.0 (17.11.2026)

Erste öffentliche Version von **Causal Voice Changer**:
- 48-kHz-Streaming-Voice-Changer mit 60 ms Look-Ahead.
- **Trainings-App** (`run-training.bat` / `run-training.sh`) mit `bfloat16`, Warteschlange und ohne manuelles Schneiden.
- **Echtzeit-App** (`run-realtime.bat` / `run-realtime.sh` - WinUI 3 unter Windows, COSMIC unter Linux) mit Pitch/Index pro Stimme, Hushwire/RNNoise, **Soften sudden treble**, CUDA Graphs, Aufnahme, Dateieingang und ASIO unter Windows.
- Einzeldatei-Format `.cvc` sowie NVIDIA-CUDA- und AMD-ROCm-Support.
- **Lizenzhinweis:** Basismodell auf EARS, VCTK und LibriTTS-R trainiert (wegen EARS nicht kommerziell nutzbar).
