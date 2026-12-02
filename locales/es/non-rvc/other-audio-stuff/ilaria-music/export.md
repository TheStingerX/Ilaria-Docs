---
label: "Exportar y organizar música"
icon: ":headphones:"
order: 97
permalink: /non-rvc/ilaria-music/export/
---

# Ilaria Music · Exportar y organizar música

[GitHub](https://github.com/TheStingerX/Ilaria-Music) · [v2](https://github.com/TheStingerX/Ilaria-Music/releases/tag/v2) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Music/resolve/main/Ilaria-Music%20v2.zip?download=true)

[Instalación y primer inicio](installation.md) · [Búsqueda y coincidencias](search.md) · [Exportar y organizar música](export.md)

## Descargar una pista o usar la cola

En los resultados, haz clic derecho en una pista y elige **Download Now** o **Add to Queue**. Para descargar una pista de la cola, haz clic derecho sobre ella y elige **Download This Track**. Selecciona el formato de audio en **General & Audio**.

## Elegir el formato

Usa MP3 para compatibilidad y FLAC o WAV si vas a editar el archivo. Escucha el principio y el final. FLAC conserva lo que se ha decodificado, pero no recupera detalles perdidos.

## Etiquetas, portada y letras

Comprueba los datos en un reproductor. Activa la portada si quieres incrustarla. Puedes guardar letras sincronizadas de LRCLIB como `.lrc` cuando estén disponibles. Prueba primero la normalización o el recorte de silencios en una pista.

## Carpetas y duplicados

De forma predeterminada, la aplicación guarda cada pista directamente en la carpeta Descargas de Windows con el nombre `{artist} - {title}`. Si quieres organizar los archivos en subcarpetas, abre **Advanced Settings** → **Files & Playlists** y configura una plantilla.

Prueba `{artist}/{album}/{track_number:02d} - {title}` con una sola pista. Elige qué hacer si existe un archivo con el mismo nombre. El archivo de descargas registra elementos completados. Exporta `.m3u8` si necesitas una lista.
