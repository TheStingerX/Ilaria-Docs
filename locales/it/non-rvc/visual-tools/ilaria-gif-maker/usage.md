---
label: "Conversione, compressione e modifica"
icon: ":film_projector:"
order: 98
permalink: /non-rvc/ilaria-gif-maker/usage/
---

# Ilaria GIF Maker · Conversione, compressione e modifica

[Installazione e primo avvio](installation.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1)

## Convertire una clip

1. Trascina nella coda un video (MP4, MKV, WebM, MOV, AVI, FLV o TS), un'animazione (GIF, WebP o APNG) o una sequenza di immagini (PNG, JPG o ZIP).
2. Imposta inizio e fine con le due maniglie della timeline. Scorri i fotogrammi per controllare il taglio, poi regola il riquadro di ritaglio o usa **Auto-Crop Black Bars**.
3. Fai clic su **Convert Now**. Il preset predefinito **Original Quality (Keep Resolution · Source FPS)** mantiene risoluzione e frequenza dei fotogrammi e usa una palette Bayer in due passaggi. I video idonei vengono suddivisi in segmenti e codificati su più core con una palette condivisa.
4. Controlla il risultato fotogramma per fotogramma nell'anteprima o copia la GIF finale negli appunti di Windows. Attiva **Instant Convert on Drop** per avviare subito la conversione al trascinamento.

## Comprimere una GIF esistente

Apri **Compress GIF** e confronta i preset. **Lossless (Zero Loss)** ottimizza la GIF con Gifsicle mantenendo risoluzione, frequenza e pixel. **Visually Lossless HD** applica una leggera compressione con perdita e limita il risultato a 720p e 30 fps, mantenendo i valori già inferiori a questi limiti.

Per contenere il peso del file, prova **Compact Web (< 2 MB)** oppure imposta un obiettivo in MB in **Advanced Options**. L'ottimizzatore può ridurre colori, frequenza dei fotogrammi e risoluzione in più passaggi. Tra le opzioni avanzate trovi anche il dithering, lo scarto dei fotogrammi e la deduplicazione. Verifica peso effettivo e anteprima prima di condividere.

## Modificare ed esportare

- Regola la velocità, inverti la riproduzione, crea un boomerang o raccorda il ciclo con **Seamless Crossfade Loop**.
- Aggiungi una filigrana, testo temporizzato o sottotitoli incorporati da SRT, ASS o VTT. Usa il riquadro di censura per sfocare, pixelare o coprire un'area.
- In **Frame Studio** riordina, duplica o disattiva fotogrammi e imposta la durata di ciascuno. Con **Combiner** unisci più clip in sequenza o disponile in orizzontale, in verticale o in una griglia 2×2.
- Esporta in GIF, WebP animato, APNG, AVIF animato, MP4 (H.264 o H.265), WebM (VP9), sprite sheet PNG con metadati JSON o sequenza PNG, JPG o WebP.
