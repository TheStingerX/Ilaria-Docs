---
label: "Panoramica di Ilaria RVC"
icon: ":sparkling_heart:"
order: 100
permalink: /ilaria-rvc/overview/
description: "Puoi usare Ilaria RVC anche su Kaggle con la GPU remota, anche se il tuo computer ha una GPU AMD, Intel, integrata o poco potente. Ilaria RVC on Kaggle"
---
# Panoramica di Ilaria RVC

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · Nell’app desktop, scarica embedder e pretrained da **Advanced Stuff → Training Downloads**. Puoi cercare nel catalogo o filtrare per frequenza di campionamento. Le quattro fasi del training hanno log separati e stati di avanzamento, errore e salvataggio più chiari. Sono stati rivisti navigazione, trascinamento dei modelli, dashboard e layout TTS su schermi piccoli.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · Nell’app desktop, **Use microphone** è disponibile in Single e Batch Inference. Seleziona un ingresso, registra e interrompi per caricare la clip. In Batch ogni clip viene aggiunta all’elenco degli input. **Refresh devices** aggiorna l’elenco e mantiene l’ingresso selezionato finché è disponibile. All’avvio viene mostrata la versione installata. Su NVIDIA apri **System → Updates & App → Check for Updates**, installa la **3.0.0.1** con **Download & Restart**, poi controlla di nuovo per installare la **3.0.1**. Per l’aggiornamento manuale su NVIDIA o AMD Preview, chiudi l’app ed estrai lo ZIP di aggiornamento nella cartella della 3.0.0 che contiene `Ilaria RVC.exe`. Accetta la sostituzione dei file e riapri l’app. Lo ZIP contiene solo i file aggiornati. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · L’app nativa Windows ha pagine dedicate a Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard e System. Premi F11 per lo schermo intero. Seleziona l’indice esplicitamente. La console System mostra i log di avvio e preparazione del training.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Estrai lo ZIP da 5,14 GB in una nuova cartella e avvia `Ilaria RVC.exe`. Per la WebUI classica usa `app/ILARIA_RVC.bat` o `app/ILARIA_RVC_LOGS.bat`. Copia in `models/` le cartelle delle voci esistenti. Il pacchetto include Python 3.10, PyTorch 2.10, CUDA 12.8 e le risorse base del training.

> [Ilaria RVC 3.0.0 AMD Preview](install/amd-preview.md) · [Scarica AMD Preview 3.0.0 (ZIP · 5,95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

[Scarica Ilaria RVC 3.0.0 per Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

Puoi usare Ilaria RVC anche su Kaggle con la GPU remota, anche se il tuo computer ha una GPU AMD, Intel, integrata o poco potente. [Ilaria RVC on Kaggle](cloud/kaggle.md)

Ilaria RVC 2.4.2 è un'applicazione Windows basata su RVC WebUI (Mainline - Original RVC). La sua interfaccia si apre in un browser, mentre il motore in bundle funziona sul PC. L'attuale pacchetto Windows è destinato a NVIDIA. La versione include inferenza, TTS, addestramento del modello, una libreria di modelli e analisi audio.

 | Dove | Cosa puoi fare |
| --- | --- |
 | Formazione | Importa e controlla set di dati, preelabora, estrai funzionalità, esegui o accoda esperimenti, visualizza in anteprima checkpoint e crea indici di recupero. |
 | Inferenza | Converti una clip o una cartella, genera parlato, seleziona codificatori ed estrattori di tonalità e applica elaborazioni opzionali. |
 | Altro | Importa, scarica, ispeziona, unisci ed esporta modelli. Installa incorporatori e pre-training opzionali, analizza l'audio, scansiona l'hardware e aggiorna l'applicazione. |
 | Pannello di formazione | Segui le corse attive, ispeziona i log esistenti, apri TensorBoard e genera un report diagnostico. |
 | Glossario | Rivedi le impostazioni e i flussi di lavoro all'interno dell'app. |

Inizia con [installazione](install/installation.md), quindi segui [inferenza singola e batch](convert/inference.md), [un esperimento di formazione](train/training-workflow.md) o [gestione del modello](manage/model-library.md). Per la terminologia comune, apri il [glossario](../reference/glossary.md).

## Cosa funziona localmente

Per impostazione predefinita, il launcher avvia un servizio locale sulla porta 6969. La conversione e l'addestramento dei file utilizzano file di modello locali. Il download dei modelli, l'aggiornamento dell'app e l'utilizzo di Edge TTS richiedono la connettività. Per la generazione vocale offline, scegli una voce Windows installata. Anche il browser è legato al ciclo di vita del servizio in questa versione. Termina o salva in sicurezza il lavoro attivo prima di chiudere l'ultima scheda.

[Controlli di addestramento](train/training-buttons.md) · [Controlli di inferenza](convert/inference-buttons.md) · [Pannelli di Other](manage/other-buttons.md)
