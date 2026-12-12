---
label: "Doblaje de vídeo"
icon: ":movie_camera:"
order: 95
permalink: /non-rvc/tts/voicestudio/dubbing/
---

# VoiceStudio · Doblaje de vídeo

VoiceStudio 0.6.0 vuelve a actualizarse desde el repositorio original. Stories asigna voces a personajes y Dubbing muestra la precisión de los traductores.

[VoiceStudio v0.6.0 · Doblaje de vídeo](https://github.com/debpalash/VoiceStudio/blob/v0.6.0/docs/dubbing/multi-speaker-guide.md)

## Preparación

Importa un clip corto, prepara la fuente y elige idiomas. Corrige la transcripción y la traducción. Si hay varias personas, revisa la atribución y asigna una voz a cada una.

## Primera prueba

Genera unas pocas líneas, escucha la sincronización y ajusta traducciones demasiado largas. Importar SRT puede reemplazar texto y tiempos. Comprueba volumen y subtítulos antes de exportar.

## Comprobación paso a paso

1. Prueba un vídeo con dos intervenciones.
2. Corrige transcripción y traducción, luego verifica cada hablante.
3. Ajusta líneas largas y revisa solapamientos y subtítulos.
4. Comprueba el archivo exportado fuera de la aplicación.

## Revisar la línea de tiempo y exportar

Conserva una copia del vídeo original. Corrige el idioma de origen y el de destino antes de generar. Reasigna las intervenciones atribuidas a otra persona y comprueba la voz asignada a cada hablante y las excepciones por línea. Escucha primero un fragmento con dos intervenciones. Revisa los silencios, los solapamientos y el volumen del fondo.

Si una línea se sale de su intervalo, acorta la traducción sin perder el sentido y vuelve a generar con las líneas vecinas. Importar un `.srt` después de preparar la fuente sustituye el texto y los tiempos actuales. Revisa los subtítulos incrustados antes de exportar. En otro reproductor, escucha el inicio, el final y un cambio de hablante.

[Primera síntesis](first-run.md) · [Solución de problemas](troubleshooting.md)
