---
label: "Installazione e aggiornamenti"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/installation/
description: "Ilaria RVC 3.0.0 · NVIDIA CUDA 12.8 · AMD Preview ROCm 6.4.2"
---
# Installazione e aggiornamenti

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · Apri **System & Updates → Updates & App** e controlla gli aggiornamenti. Dalla **3.0.1**, installa prima la **3.0.1.1** con **Download & Restart**, poi ripeti per la **3.0.2**. Gli ZIP di aggiornamento sono destinati all’updater integrato. Per una nuova installazione, parti dal pacchetto completo Windows 3.0.0.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · Su NVIDIA apri **System → Updates & App → Check for Updates**, installa la **3.0.0.1** con **Download & Restart**, poi controlla di nuovo per installare la **3.0.1**. Per l’aggiornamento manuale su NVIDIA o AMD Preview, chiudi l’app ed estrai lo ZIP di aggiornamento nella cartella della 3.0.0 che contiene `Ilaria RVC.exe`. Accetta la sostituzione dei file e riapri l’app. Lo ZIP contiene solo i file aggiornati. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · L’app nativa Windows ha pagine dedicate a Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard e System. Premi F11 per lo schermo intero. Seleziona l’indice esplicitamente. La console System mostra i log di avvio e preparazione del training.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Estrai lo ZIP da 5,14 GB in una nuova cartella e avvia `Ilaria RVC.exe`. Per la WebUI classica usa `app/ILARIA_RVC.bat` o `app/ILARIA_RVC_LOGS.bat`. Copia in `models/` le cartelle delle voci esistenti. Il pacchetto include Python 3.10, PyTorch 2.10, CUDA 12.8 e le risorse base del training.

> [Ilaria RVC 3.0.0 AMD Preview](amd-preview.md) · [Scarica AMD Preview 3.0.0 (ZIP · 5,95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

Per le Radeon compatibili usa il pacchetto separato AMD Preview 3.0.0. Su Windows 11, configura Ubuntu 22.04 in WSL2 con WSLg e ROCm 6.4.2, poi estrai lo ZIP AMD e avvia `Ilaria RVC.exe`. Su Ubuntu 22.04 nativo usa lo script di avvio incluso. Il file `README-AMD.md` nell’archivio spiega la configurazione e i requisiti della GPU. Il pacchetto include PyTorch 2.6.0 e i pacchetti ROCm. I test su hardware Radeon sono ancora in sospeso.

[GitHub](https://github.com/TheStingerX/Ilaria-RVC) · [Hugging Face](https://huggingface.co/TheStinger/Ilaria_RVC)

[Scarica Ilaria RVC 3.0.0 per Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

## Pacchetti precedenti della serie 2.x

### Installa il pacchetto Windows

Scarica la build NVIDIA supportata da [Hugging Face](https://huggingface.co/TheStinger/Ilaria_RVC). Estrai l'intero archivio in una cartella locale scrivibile ed esegui `RUN_ILARIA_RVC.bat` lì. Il programma di avvio e il runtime in bundle devono rimanere insieme. Se non si apre alcuna scheda del browser, prova `http://127.0.0.1:6969` sullo stesso PC.


#### Perché non dovresti aggiornare manualmente PyTorch

Ilaria RVC include una combinazione testata e bloccata di **PyTorch (2.10.0)**, **CUDA (12.8 o 12.6)**, `torchaudio`, `torchvision`, `faiss` e dipendenze audio. **Non** eseguire manualmente `pip install --upgrade torch`:

- Aggiornare solo PyTorch può rompere la compatibilità binaria con `torchaudio`, `fairseq`, `onnxruntime` o estensioni C++/CUDA.
- Versioni più recenti possono rimuovere il supporto a GPU meno recenti (Maxwell, Pascal, Volta) o introdurre errori UnpicklingError.
- Attendi sempre un aggiornamento ufficiale di Ilaria RVC invece di modificare manualmente il runtime portatile.

### Prima del primo avvio

Lo ZIP completo di Windows è di circa 5,00 GB. Lasciare spazio sia per l'archivio che per i file estratti. Estrailo in una nuova cartella locale in cui puoi scrivere file. Mantieni insieme il launcher, il runtime e le risorse. ContentVec e RMVPE sono inclusi. I codificatori opzionali sono disponibili in **Altro → Scarica incorporamenti**.

### Quale runtime CUDA utilizzerà Ilaria RVC?

Apri **Task Manager → Prestazioni → GPU** e leggi il nome esatto del modello. Confrontalo con la [tabella compatibilità GPU](gpu-compatibility.md). La versione CUDA riportata di seguito si riferisce all'ambiente PyTorch utilizzato dall'app. Il driver NVIDIA è un componente di sistema separato e deve supportare tale ambiente.

| GPU presenti nel PC | Runtime | Cosa aspettarsi |
| --- | --- | --- |
| GeForce GTX 16 o RTX 20, 30, 40 o 50 | PyTorch 2.10.0 con CUDA 12.8 | Lo ZIP completo include questo runtime. Estrailo ed esegui il launcher. Su RTX 50, PyTorch è già incluso e pronto per l'uso con un driver NVIDIA compatibile. |
| Solo NVIDIA Maxwell, Pascal o Volta | PyTorch 2.10.0 con CUDA 12.6 | Al primo avvio il launcher scarica e verifica il runtime precedente. Lo mantiene in `runtime-cu126` e lo riutilizza nei lanci successivi. Lascia aperto il programma di avvio e consenti l'accesso a Internet e lo spazio su disco. |
| Nessuna GPU NVIDIA locale adatta | GPU NVIDIA remota | [Ilaria RVC nel cloud](../cloud/cloud.md) · [Kaggle](../cloud/kaggle.md) · [Google Colab](../cloud/colab.md) · [Lightning AI Studio](../cloud/lightning-ai.md) |

Se hai più di una GPU, leggi il registro del launcher per vedere quale runtime è stato effettivamente avviato. Il percorso CUDA 12.6 sopra descritto si applica quando tutte le GPU NVIDIA nel PC appartengono alle famiglie più vecchie.

### Controlla che l'app sia stata avviata correttamente

1. Esegui `RUN_ILARIA_RVC.bat` dalla cartella estratta. Attendi l'apertura dell'interfaccia. Se è in corso il download del runtime legacy, controlla `cu126-runtime-install.log` per l'avanzamento.
2. Se la finestra si chiude o l'interfaccia non si apre mai, esegui `RUN_ILARIA_RVC_LOGS.bat` e controlla il primo errore. Controlla se menziona la GPU, il driver, l'accesso al download o lo spazio libero su disco. Una pagina del browser vuota può essere il risultato di un errore del programma di avvio.
3. Una volta aperta l'interfaccia, converti un WAV breve e pulito con un modello di inferenza compatibile noto. Controllare il risultato prima di eseguire un batch di grandi dimensioni o di iniziare l'addestramento. Vedi [Inferenza singola e batch](../convert/inference.md).

I test di calcolo e backpropagation e il caricamento di ContentVec sono stati verificati su un RTX 4070. La compatibilità su altre schede è prevista dalla loro architettura e dalla selezione del runtime e non è stata garantita modello per modello.

### Aggiorna alla 2.4.7

Scarica lo ZIP completo (`ILARIA_RVC-2.4.7.zip`), estrailo in una nuova cartella e avvia `RUN_ILARIA_RVC.bat`.

Conserva la vecchia installazione come copia di sicurezza. Copia i modelli in models/, i dataset in app/datasets/ e gli esperimenti completi in app/logs/. L’aggiornamento integrato della 2.3.0 usa la struttura precedente, quindi installa dallo ZIP completo.

[GPU compatibili](gpu-compatibility.md)

#### Aggiornamento dalla 2.4.2 - 2.4.8

Se usi già una versione dalla **2.4.2** alla **2.4.8**, apri **Altro → Aggiorna Ilaria RVC → Controlla aggiornamenti** e scegli **Scarica e riavvia**. Dalla **2.4.0** o **2.4.1**, aggiorna prima alla **2.4.2** oppure estrai lo ZIP completo della **2.4.7**.
