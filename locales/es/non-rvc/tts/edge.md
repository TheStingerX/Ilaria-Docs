---
label: "Microsoft Edge TTS"
icon: ":speaker:"
order: 99
permalink: /non-rvc/tts/edge/
---

# Microsoft Edge TTS

## Escucha una página en voz alta

Abre una página en Microsoft Edge y selecciona **Leer en voz alta** en el menú, si está disponible. Usa **Opciones de voz** para elegir el idioma, la voz y la velocidad. El Lector inmersivo facilita la lectura y la escucha de las páginas compatibles desde el navegador.

## Guarda tu propio texto como audio

La herramienta comunitaria `edge-tts` usa el servicio de síntesis en línea de Microsoft Edge. Funciona de forma independiente de los controles del navegador y de Azure Speech. El texto se envía al servicio en línea, así que elige contenido que puedas compartir.

Con Python disponible, instala la herramienta y lista las voces. Comprueba que aparece el identificador de ejemplo antes de generar.

~~~bash
python -m pip install edge-tts
edge-tts --list-voices
edge-tts --voice it-IT-ElsaNeural --text "Ciao, questa è una prova." --write-media prova.mp3
~~~

## Narra textos largos

Guarda el guion en UTF-8 y usa `--file script.txt` en lugar de `--text`. Elige una voz que coincida con el idioma del guion. Marca las pausas con la puntuación y desarrolla las abreviaturas ambiguas. Empieza por un párrafo y ajusta la velocidad con `--rate=-10%` si la lectura es demasiado rápida. Si necesitas subtítulos, indica un nombre de archivo con `--write-subtitles`.

## Solución de problemas

Si la terminal no encuentra `edge-tts`, comprueba si Python lo instaló en el entorno activo. Si falta una voz, vuelve a listar las voces y copia su identificador exacto. Si fallan las peticiones, comprueba la conexión a internet y prueba con una frase corta. Para trabajar sin conexión, consulta [Kokoro TTS](kokoro.md).

[Documentación de Microsoft Edge](https://support.microsoft.com/en-us/topic/use-immersive-reader-in-microsoft-edge-78a7a17d-52e1-47ee-b0ac-eff8539015e1) · [Repositorio de edge-tts](https://github.com/rany2/edge-tts)
