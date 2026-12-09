---
label: "Installazione"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installazione

Ilaria Image Studio v1 è il successore di Ilaria Image Upscaler.

## Installazione portatile su Windows a 64 bit

1. Scarica lo [ZIP ufficiale della v1](https://huggingface.co/TheStinger/Ilaria-Image-Studio/resolve/main/Ilaria%20Image%20Studio%20v1.zip?download=true) ed estrai tutto in una cartella locale in cui puoi scrivere.
2. Avvia `Ilaria Image Studio.exe` e lascialo accanto alla cartella `App`.

La versione portatile include Python e PyTorch per CPU e NVIDIA CUDA: non devi installarli a parte. Se CUDA non è disponibile, l’app usa la CPU.

## Scaricare i pesi dei modelli

Scegli un profilo e premi **Download checkpoint** se richiesto. Lo ZIP non contiene i pesi: l’app li scarica in `App/checkpoints`. Dopo aver scaricato quelli che ti servono, puoi lavorare offline.

[Guida all’uso](usage.md) · [Note di rilascio](https://github.com/TheStingerX/Ilaria-Image-Studio/releases/tag/v1) · [GitHub](https://github.com/TheStingerX/Ilaria-Image-Studio)
