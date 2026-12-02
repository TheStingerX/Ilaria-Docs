---
label: "Installazione"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installazione

Ilaria Image Upscaler v1 è un’app per Windows a 64 bit che ingrandisce foto, anime e illustrazioni sul PC.

## Configura il pacchetto ufficiale per Windows

1. Scarica lo [ZIP ufficiale v1 da Hugging Face](https://huggingface.co/TheStinger/Ilaria-Image-Upscaler/resolve/main/Ilaria%20Image%20Upscaler%20v1.zip?download=true) ed estrailo in una cartella locale scrivibile. Lascia `Ilaria Image Upscaler.exe` accanto alla cartella `App`. Su GitHub trovi il codice sorgente e le [note della versione v1](https://github.com/TheStingerX/Ilaria-Image-Upscaler/releases/tag/v1).
2. Installa **Python 3.10 o 3.11 a 64 bit** e rendi disponibile il comando `python` nel PATH. Lo ZIP v1 non include Python.
3. Avvia `Ilaria Image Upscaler.exe`. In assenza del runtime portatile e dell’ambiente dell’app, il launcher esegue `App/Setup.cmd` per creare `App/.venv` e installare le dipendenze. Mantieni attiva la connessione a Internet durante la configurazione.
4. Se la finestra non si apre, esegui direttamente `App/Setup.cmd` per vedere eventuali errori. Controlla la versione con `python --version`, completa la configurazione e riapri l’EXE.

## Dispositivo e pesi dei modelli

Inizia con **Auto** o **CPU**. I profili Real-ESRGAN e RealESRNet compatibili supportano **GPU (CUDA)** con una GPU NVIDIA, un driver compatibile e una versione di PyTorch con CUDA. Per usare CUDA con l’ambiente creato dal setup, installa una versione adatta di PyTorch in `App/.venv`. Se hai già il runtime portatile separato descritto nel [README del progetto](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/README.md), il launcher lo rileva in `App/runtime/pythonw.exe`. Quel runtime usa Python 3.10 e PyTorch con CUDA 12.8.

Scegli un profilo e premi **Download checkpoint**. I pesi vengono salvati in `App/checkpoints`. Cambiare profilo, regolare **Denoise** in **Photos** o attivare il restauro dei volti può richiedere altri file. Dopo aver scaricato i pesi per le impostazioni scelte, puoi elaborare immagini offline.

[Guida all’uso](usage.md) · [Progetto su GitHub](https://github.com/TheStingerX/Ilaria-Image-Upscaler) · [Script di configurazione](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/App/Setup.cmd)
