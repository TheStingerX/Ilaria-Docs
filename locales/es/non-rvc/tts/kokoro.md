---
label: "Kokoro TTS"
icon: ":musical_note:"
order: 98
permalink: /non-rvc/tts/kokoro/
---

# Kokoro TTS

## Instala la herramienta de línea de comandos

La herramienta independiente de nazdridoy convierte texto en voz con voces predefinidas. Instálala en un entorno aislado de Python o mediante `uv tool install kokoro-tts`.

~~~bash
python -m pip install kokoro-tts
kokoro-tts --help
~~~

Descarga [kokoro-v1.0.onnx](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/kokoro-v1.0.onnx) y [voices-v1.0.bin](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/voices-v1.0.bin) del repositorio de la herramienta. Guárdalos junto a un archivo `input.txt` en UTF-8 y abre la terminal en esa carpeta. Tras la instalación, el modelo se ejecuta en local. Si falta el archivo predeterminado del modelo, comprueba la carpeta actual y el nombre del archivo descargado.

## Genera el primer WAV

~~~bash
kokoro-tts --help-languages
kokoro-tts --help-voices
kokoro-tts input.txt output.wav --lang en-us --voice af_sarah --speed 1.0
~~~

Elige un idioma disponible en tu versión que coincida con el texto y selecciona una voz adecuada. Escucha cómo pronuncia nombres y abreviaturas. Corrige el texto antes de cambiar la velocidad. Comprueba el código de idioma y las voces disponibles en los listados de la herramienta.

## Lee documentos largos y mezcla voces

Para probar un audiolibro, empieza por un capítulo corto. La herramienta admite EPUB y PDF, pero al extraer texto de un PDF puede desordenar los encabezados o las columnas, o no obtener texto de páginas escaneadas. Revisa la extracción o convierte primero el documento a un TXT limpio. Usa `--split-output ./chunks/` para generar archivos separados. Para mezclar voces, prueba `--voice "af_sarah:60,am_adam:40"`. Usa la misma frase para comparar la mezcla y cada voz por separado.

## Diagnostica fallos

Si el comando no aparece, comprueba la instalación y el entorno. Si faltan voces o archivos del modelo, revisa la carpeta de trabajo y los nombres de los archivos. Si falla la pronunciación, verifica primero el idioma y la puntuación. Si falla la reproducción, genera un WAV y ábrelo en otro reproductor para aislar posibles fallos del dispositivo de sonido.

[Repositorio de la herramienta](https://github.com/nazdridoy/kokoro-tts)
