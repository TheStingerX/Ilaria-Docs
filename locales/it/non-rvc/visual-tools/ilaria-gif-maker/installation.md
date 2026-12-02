---
label: "Installazione e primo avvio"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-gif-maker/installation/
---

# Ilaria GIF Maker · Installazione e primo avvio

[Conversione, compressione e modifica](usage.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Gif-Maker/resolve/main/Ilaria-Gif-Maker%20v1.zip?download=true)

Ilaria GIF Maker è un'app desktop per Windows che converte video in GIF, comprime GIF esistenti e modifica animazioni.

## Avviare il pacchetto portatile

1. Scarica `Ilaria-Gif-Maker v1.zip` da Hugging Face.
2. Estrai l'intero archivio in una cartella in cui puoi scrivere.
3. Apri `Ilaria Gif Maker.exe` nella cartella estratta. Il pacchetto include un ambiente isolato con Python 3.11, PySide6, Pillow, FFmpeg, FFprobe e Gifsicle.

## Avviare dal codice sorgente

1. Installa Python 3.11, 3.12 o 3.13 a 64 bit e scarica il sorgente da GitHub.
2. Esegui `App\Setup.cmd`. Lo script crea `App\.venv`, installa PySide6 Essentials e Pillow e compila il programma di avvio se il compilatore C# di Windows è disponibile.
3. Apri `Ilaria Gif Maker.exe` nella cartella principale del repository oppure esegui `App\Start Ilaria Gif Maker.cmd`.
4. In **Advanced Settings** → **Presets & System**, scarica o aggiorna FFmpeg, FFprobe e Gifsicle se necessario. FFprobe legge le proprietà dei file, FFmpeg gestisce la conversione e Gifsicle ottimizza le GIF.

## Verificare il primo avvio

Trascina un breve MP4 nella coda e fai clic su **Convert Now**. Apri la GIF risultante nell'anteprima e controlla inquadratura e movimento prima di convertire più file. Se il programma di avvio manca dopo la configurazione dal sorgente, usa lo script del punto 3.
