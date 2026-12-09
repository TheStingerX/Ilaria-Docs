---
label: "Usare Ilaria Image Studio"
icon: ":mag:"
order: 97
permalink: /non-rvc/ilaria-image-upscaler/usage/
---

# Usare Ilaria Image Studio

## Apri e migliora un’immagine

1. Premi **Open image…** oppure trascina un’immagine nella finestra. Puoi aprire file PNG, JPEG, WebP, BMP e TIFF.
2. Scegli il profilo in **Model profile**, il fattore in **Scale** e il formato in **Output format**. Se appare **Download checkpoint**, scarica i pesi prima di premere **Enhance image**.
3. Trascina il divisore in **Preview** per confrontare l’originale e il risultato. Controlla texture, contorni e volti prima di salvare.
4. Premi **Save…**, scegli la destinazione e salva in PNG, JPEG o WebP. L’anteprima è temporanea. Se cambi impostazioni o formato, premi di nuovo **Enhance image** per generare il risultato aggiornato.

## Scegli il modello e il fattore di scala

| Immagine o obiettivo | Profilo e controlli |
| --- | --- |
| Fotografie | Parti da **Photos**. Regola **Denoise** e confronta l’effetto sulla grana e sui dettagli fini. |
| Anime, cartoni e disegni al tratto | Prova **Anime / Cartoons** o **RealESRGAN_x4plus_anime_6B** e controlla le linee sottili e le campiture. |
| Scala fissa su CPU | **FSRCNN**, **FSRCNN-small** ed **ESPCN** hanno profili separati da 2×, 3× e 4×. **LapSRN** offre profili da 2×, 4× e 8×. |
| Volti | Attiva **Restore faces (GFPGAN 1.3)**, scarica i pesi aggiuntivi se richiesti e verifica i dettagli del viso nell’anteprima. |

I profili Real-ESRGAN e RealESRNet consentono di scegliere una scala da 1× a 6×. A 1× le dimensioni in pixel restano uguali. I modelli a scala fissa usano la CPU e disabilitano la scelta del dispositivo. Se CUDA restituisce un errore o esaurisce la memoria, prova **CPU**, un’immagine più piccola o una scala inferiore.

## Confrontare i modelli e restaurare le immagini

Apri **Compare models** per confrontare modelli di ingrandimento e colorizzazione. Puoi scaricare i pesi mancanti direttamente da quella finestra. Per il restauro dei volti puoi usare GFPGAN o CodeFormer. Per le immagini in bianco e nero, scegli un modello di colorizzazione come DeOldify Stable o DDColor.

[Installazione e pesi](installation.md) · [Codice dell’interfaccia](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio.py) · [Profili dei modelli](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio_engine.py)
