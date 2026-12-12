---
label: "Changelog"
icon: ":memo:"
order: 94
permalink: /non-rvc/causal-voice-changer/changelog/
description: "Cronologia completa delle versioni e changelog di Causal Voice Changer (CVC) dalla v0.1.0 alla v0.5.0, con supporto GPU NVIDIA datate, base 100 Hz v4 e fix realtime."
---
# Changelog di Causal Voice Changer

[Release su GitHub](https://github.com/mojowozo/Causal-Voice-Changer/releases)

## v0.5.0 (11/12/2026)

La base v4.5 diventa quella predefinita per l’addestramento. Realtime scarica automaticamente un rilevatore di intonazione e un encoder del contenuto più robusti al rumore, gestisce meglio i passaggi irregolari e gli errori di ottava, aggiunge un cursore per le formanti, disattiva di default l’attenuazione degli acuti e corregge l’allineamento dei frame dell’indice. La finestra di addestramento aggiunge un menu per riprendere le sessioni precedenti o rimuovere i dati di addestramento che non servono più.

[GitHub: v0.5.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.5.0)

---

## v0.4.7 (04/12/2026)

Realtime aggiunge un controllo del contesto precedente con un valore predefinito di 0,5 secondi, sposta il guadagno d’ingresso globale in Audio > Input e lo smoothing globale delle vocali in Sound cleanup. Hushwire aggiunge un selettore di modelli con c20 predefinito. Il rimodellamento degli acuti è disattivato di default per le voci v4.5. La durata dei blocchi è espressa in millisecondi e i cursori di Windows rispondono correttamente al trascinamento. L’addestramento salva la coda alla chiusura e mostra la velocità media degli ultimi 20 step.

[GitHub: v0.4.7](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.7)

---

## v0.4.6 (03/12/2026)

Un filtro di sovracampionamento più selettivo riduce le armoniche speculari nelle voci addestrate con la base v4.5. L’addestramento è più veloce, il rimodellamento degli acuti è stato ritoccato e un raro arresto anomalo durante il cambio di voce su Windows è stato corretto.

[GitHub: v0.4.6](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.6)

---

## v0.4.5 (02/12/2026)

Aggiunge la base opzionale v4.5 per l’addestramento, con meno aliasing delle armoniche acute e modifiche pensate per migliorare i respiri. La Libreria indica quali voci puoi aggiornare o riaddestrare. Realtime aggiunge una scorciatoia per il monitoraggio e filtri per i dispositivi audio su Windows, gestisce meglio i microfoni troppo brillanti e corregge i silenzi intermittenti nelle registrazioni, 10 ms di latenza in più e il salvataggio della dimensione dei blocchi. La Libreria aggiunge un’icona per la cartella.

[GitHub: v0.4.5](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.5)

---

## v0.4.4.1 (30/11/2026)

Rende più affidabili avvio e configurazione su Windows usando Python locale, aggiunge un interruttore per lo smoothing in Realtime e corregge il testo che debordava quando non c’erano modelli. La gestione del volume dei frame durante l’addestramento può ridurre le oscillazioni con input deboli dopo il riaddestramento.

[GitHub: v0.4.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4.1)

---

## v0.4.4 (29/11/2026)

Corregge una perdita di memoria al cambio di voce in diretta, attenua le interruzioni del buffer con dissolvenze e riduce l’aliasing delle armoniche nei modelli v4. La Libreria può eliminare voci intere, Hushwire aggiunge circa 31 ms di latenza e i blocchi sono da 20 ms per impostazione predefinita.

[GitHub: v0.4.4](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4)

---

## v0.4.3.1 (29/11/2026)

Corregge l’errore `ResBlock.soft` su Windows e nelle build di rilascio. Il sistema di aggiornamento gestisce ora le versioni a quattro componenti.

[GitHub: v0.4.3.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3.1)

---

## v0.4.3 (29/11/2026)

Aggiunge un filtro passa-basso attivo di default per ridurre l’aliasing del modello v4 e una curva del pitch con preset e grafico personalizzabile.

[GitHub: v0.4.3](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3)

---

## v0.4.2.1 (24/11/2026)

Corregge il breve peggioramento dell’audio dopo un cambio di voce in diretta.

[GitHub: v0.4.2.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2.1)

---

## v0.4.2 (24/11/2026)

Prepara la nuova voce in background e passa al nuovo modello al blocco successivo. Il noise gate è condiviso tra le voci e interviene dopo Hushwire o RNNoise. Cambiano anche i filtri d’ingresso e la gestione dei picchi.

[GitHub: v0.4.2](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2)

---

## v0.4.1 (22/11/2026)

Sposta il noise gate in **Audio**, abilita l’uscita ASIO mono e corregge il Markdown nell’aggiornamento integrato.

[GitHub: v0.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.1)

---

## v0.4.0 (22/11/2026)

Aggiunge blocchi da 10 ms, un limite minimo opzionale per le voci gravi, un noise gate più graduale e una lettura della latenza corretta. Le voci esistenti non richiedono un nuovo addestramento.

[GitHub: v0.4.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.0)

---

## v0.3.3.1 (21/11/2026)

- **Supporto GPU NVIDIA datate:** Aggiunto il supporto per le schede NVIDIA precedenti escluse da CUDA 13 (serie GeForce GTX 900/10, TITAN X/Xp/V, Quadro M/P) tramite la build PyTorch CUDA 12.6 (`cuda-pascal` / `run-realtime-gtx10.bat` / `run-training-gtx10.bat`).

---

## v0.3.3 (21/11/2026)

- **Stabilità realtime:** Migliorate le prestazioni in tempo reale in modo che il periodo glottale non superi il periodo causale (`10 ms`) causando degrado audio (non richiede di riallenare i modelli).
- **Fix Windows e updater:** Risolto il problema della trasparenza su Windows e corretto un bug per cui, dopo un aggiornamento, l'app poteva tentare di usare il vecchio motore.

---

## v0.3.2 (20/11/2026)

- Rilascio minore che migliora la qualità audio complessiva sia in training che nell'inferenza in tempo reale.

---

## v0.3.1 (20/11/2026)

### Novità
- Aggiunto un **updater integrato** direttamente nell'app. Il controllo automatico degli aggiornamenti è attivo di default e può essere disattivato dalla pagina **About**.

### Correzioni e miglioramenti
- Risolto un bug su Windows che poteva impedire il rilevamento delle GPU.
- Migliorata la gestione in tempo reale delle voci più gravi per aumentare la qualità in uscita.

---

## v0.3.0 (19/11/2026)

Aggiorna il modello base predefinito a 100 Hz alla **v4 (`causalvc-base-v4-100hz`)** mantenendo la stessa latenza di 50 ms e il supporto completo ai CUDA Graph.

- **Risate, sospiri e sussurri migliorati:** Sostituita la commutazione binaria voiced/unvoiced con una confidenza continua di periodicità (`0..1`), sfumando in modo fluido armoniche e respiro.
- **Condizionamento spettrale CUDA-Graph e ancoraggio L2-SP:** Le voci allenate su parlato calmo mantengono comunque risate e sussurri naturali.
- **Estensione pitch più ampia (`32 Hz - 1400 Hz`):** Tracciamento ed elaborazione dal vocal fry più profondo fino alle note di soprano, alleggerendo in modo naturale gli spostamenti verso l'alto.
- **Soppressione silenzi e click del microfono:** Aggiunta una loss dedicata al pavimento di silenzio che riduce click e scatti di circa 33-40 dB anche con *Ignore background sounds* disattivato.
- **Compatibilità trasparente:** Le installazioni esistenti aggiornano automaticamente `weights/causalvc-base/` al prossimo avvio, e tutte le voci `.cvc` precedenti (50 Hz e 100 Hz) continuano a funzionare senza modifiche.

---

## v0.2.0 (19/11/2026)

Passa il modello base predefinito e il front-end streaming da **50 Hz (frame da 20 ms)** a **100 Hz (frame da 10 ms)**.

- **Latenza ridotta (`50 ms`):** Basato su `causalvc-base-v3-100hz`, riduce il ritardo algoritmico da `60 ms` a `50 ms` raddoppiando la risoluzione temporale su consonanti rapide e respiri.
- **Eliminazione aliasing armonico e ronzii:** Roll-off Nyquist morbido (`exc="bandlimit"`) e interpolazione frazionaria continua del pitch (`smooth_in="p"`) per glissati e vibrati fluidi.
- **Tracciamento note alte (`350-1000+ Hz`):** Pitch tracker ri-distillato (`-3` a `+14` semitoni) ed encoder esteso (EARS + VCTK + LibriTTS-R) per evitare buchi o salti di ottava sugli acuti.
- **Fix training e `.cvc`:** Risolto bug su dataset a file singolo con `--perturb`, rilevamento automatico banda (`detect_fmax`) per dataset a 16/24 kHz, opzione **Random microphone colour** e inclusione automatica di encoder/pitch tracker personalizzati nei `.cvc` (~46 MB standard).
- **Streaming CUDA Graph:** Supporto completo CUDA Graph a 100 Hz fino a blocchi da `10 ms` / `20 ms`.

---

## v0.1.1 (17/11/2026)

- **Finestre app già compilate nelle release:** I pacchetti Windows (`.zip`) e Linux (`.tar.gz`) includono già le finestre compilate, evitando di dover installare `.NET 10 SDK` o `Rust` al primo avvio.
- **Fix AMD Radeon RX 6000 su Windows:** Corretto l'ordine di caricamento librerie prima di PyTorch per permettere l'avvio di ROCm (risolvendo `"The engine is not available"` / errore Windows `1114`).
- **Fix launcher e ambiente:** Usa sempre l'ambiente Python installato dai launcher, mostra dettagli Python/PyTorch in caso di errore e rispetta `CAUSALVC_GPU`.

---

## v0.1.0 (17/11/2026)

Prima release pubblica di **Causal Voice Changer**:
- Voice changer streaming a 48 kHz con look-ahead da 60 ms.
- **App di training** (`run-training.bat` / `run-training.sh`) in `bfloat16`, con coda di allenamento e senza dover tagliare manualmente i silenzi.
- **App Realtime** (`run-realtime.bat` / `run-realtime.sh` - WinUI 3 su Windows, COSMIC su Linux) con pitch/Index per voce, riduzione rumore Hushwire/RNNoise, **Soften sudden treble**, CUDA Graphs, registrazione, file input e ASIO su Windows.
- Formato singolo `.cvc` e supporto GPU NVIDIA CUDA e AMD ROCm.
- **Nota licenza:** Modello base allenato su EARS, VCTK e LibriTTS-R (solo uso non commerciale a causa di EARS).
