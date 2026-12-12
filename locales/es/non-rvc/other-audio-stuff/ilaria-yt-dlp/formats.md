---
label: "Formatos y audio"
icon: ":mag:"
order: 98
permalink: /non-rvc/ilaria-yt-dlp/formats/
---

# Ilaria YT-DLP · Formatos y audio

La v3 añade perfiles Twitch para VOD y directos, exportación opcional del chat y análisis diferenciado de clips y archivos. Descarga solo contenido autorizado.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Introducción](overview.md) · [Formatos y audio](formats.md) · [Listas y solución de problemas](playlists.md)

## Leer los detalles del flujo

Espera al análisis completo. `Max:` muestra la resolución máxima detectada en la fuente. Usa **Formats / subs / chapters…** para elegir flujos, idiomas o capítulos. FFmpeg puede unir pistas de audio y vídeo separadas.

## Códecs y audio

Prueba **Compatible MP4 1080p** para H.264/AAC. Remultiplexar cambia el contenedor y conserva los flujos. Recodificar cambia el códec. En **Audio Only**, VBR permite que varíe la tasa y CBR fija un objetivo.

## Comparar los flujos y probar el resultado

El flujo seleccionado puede tener menos resolución que `Max:` por las preferencias de códec, formato o resolución. Tras el análisis completo, revisa resolución, FPS, códec e idioma. Elige un flujo combinado o vídeo y audio separados para que FFmpeg los una. Recodificar tarda más que remultiplexar. Prueba un solo archivo en el dispositivo donde lo reproducirás.
