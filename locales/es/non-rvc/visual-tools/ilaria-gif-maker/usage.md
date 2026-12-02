---
label: "Conversión, compresión y edición"
icon: ":film_projector:"
order: 98
permalink: /non-rvc/ilaria-gif-maker/usage/
---

# Ilaria GIF Maker · Conversión, compresión y edición

[Instalación y primer inicio](installation.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1)

## Convertir un clip

1. Arrastra a la cola un vídeo (MP4, MKV, WebM, MOV, AVI, FLV o TS), una animación (GIF, WebP o APNG) o una secuencia de imágenes (PNG, JPG o ZIP).
2. Marca el inicio y el fin con los dos controles de la línea de tiempo. Revisa los fotogramas del corte y ajusta el marco de recorte o usa **Auto-Crop Black Bars**.
3. Pulsa **Convert Now**. **Original Quality (Keep Resolution · Source FPS)** conserva la resolución y los fotogramas por segundo y usa una paleta Bayer en dos pasadas. Los vídeos compatibles se codifican por segmentos en varios núcleos con una paleta compartida.
4. Revisa la vista previa fotograma a fotograma o copia el GIF final al portapapeles de Windows. Activa **Instant Convert on Drop** para iniciar la conversión al soltar archivos.

## Comprimir un GIF existente

Abre **Compress GIF** y compara los preajustes. **Lossless (Zero Loss)** usa Gifsicle y conserva la resolución, la frecuencia y los píxeles. **Visually Lossless HD** aplica una compresión ligera con pérdida y limita la salida a 720p y 30 fps. Conserva los valores inferiores a estos límites.

Para ajustarte a un tamaño de archivo, prueba **Compact Web (< 2 MB)** o fija un objetivo en MB en **Advanced Options**. El optimizador puede reducir colores, frecuencia y dimensiones en varias pasadas. También puedes controlar el tramado, eliminar fotogramas y quitar duplicados. Comprueba el tamaño real y la vista previa antes de compartir.

## Editar y exportar

- Ajusta la velocidad, invierte la reproducción, crea un bumerán o suaviza la unión del bucle con **Seamless Crossfade Loop**.
- Añade una marca de agua, texto con tiempos o subtítulos incrustados desde SRT, ASS o VTT. Usa el cuadro de censura para difuminar, pixelar o cubrir una zona.
- En **Frame Studio**, reordena, duplica o desactiva fotogramas y ajusta su duración individual. Con **Combiner**, concatena clips o colócalos en horizontal, en vertical o en una cuadrícula 2×2.
- Exporta a GIF, WebP animado, APNG, AVIF animado, MP4 (H.264 o H.265), WebM (VP9), una hoja de sprites PNG con metadatos JSON o una secuencia PNG, JPG o WebP.
