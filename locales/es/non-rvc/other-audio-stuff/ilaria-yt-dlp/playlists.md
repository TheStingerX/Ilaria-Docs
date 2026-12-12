---
label: "Listas y solución de problemas"
icon: ":headphones:"
order: 97
permalink: /non-rvc/ilaria-yt-dlp/playlists/
---

# Ilaria YT-DLP · Listas y solución de problemas

La v3 añade perfiles Twitch para VOD y directos, exportación opcional del chat y análisis diferenciado de clips y archivos. Descarga solo contenido autorizado.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Introducción](overview.md) · [Formatos y audio](formats.md) · [Listas y solución de problemas](playlists.md)

## Smart Auto en V2

Un enlace a un vídeo con un parámetro de lista o Mix descarga solo ese vídeo. Un enlace directo a una lista puede procesarla entera. Revisa el intervalo y simula antes de iniciar un lote.

## Encontrar el error

Consulta **Log & History**. Si faltan los flujos, espera al análisis completo o revisa yt-dlp y Deno. Si falta el archivo final, comprueba FFmpeg, el destino y el espacio libre. Actualiza yt-dlp desde **Advanced & CLI**.

## Limitar un lote y revisar el registro

Smart Auto puede añadir la colección completa de un enlace directo a un álbum, conjunto o canal. Comprueba el intervalo de entradas, prueba un lote pequeño y considera un archivo de descargas para evitar repetir elementos. Usa **Simulate** para revisar qué se ha seleccionado. En caso de fallo, busca el primer error. Si faltan flujos, comprueba el entorno JavaScript seleccionado. Si falta el resultado tras la descarga, revisa la etapa de procesamiento con FFmpeg.
