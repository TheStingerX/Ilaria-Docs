---
label: "Instalación y primer inicio"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-gif-maker/installation/
---

# Ilaria GIF Maker · Instalación y primer inicio

[Conversión, compresión y edición](usage.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Gif-Maker/resolve/main/Ilaria-Gif-Maker%20v1.zip?download=true)

Ilaria GIF Maker es una aplicación de escritorio para Windows que convierte vídeos a GIF, comprime GIF y edita animaciones.

## Ejecutar la versión portátil

1. Descarga `Ilaria-Gif-Maker v1.zip` desde Hugging Face.
2. Extrae todo el archivo en una carpeta con permisos de escritura.
3. Abre `Ilaria Gif Maker.exe`. El paquete incluye Python 3.11 en un entorno aislado, PySide6, Pillow, FFmpeg, FFprobe y Gifsicle.

## Ejecutar desde el código fuente

1. Instala Python 3.11, 3.12 o 3.13 de 64 bits y descarga el código desde GitHub.
2. Ejecuta `App\Setup.cmd`. Crea `App\.venv`, instala PySide6 Essentials y Pillow y compila el lanzador si está disponible el compilador C# de Windows.
3. Abre `Ilaria Gif Maker.exe` en la raíz del repositorio o ejecuta `App\Start Ilaria Gif Maker.cmd`.
4. En **Advanced Settings** → **Presets & System**, descarga o actualiza FFmpeg, FFprobe y Gifsicle según sea necesario. FFprobe lee las propiedades, FFmpeg convierte los archivos y Gifsicle optimiza los GIF.

## Comprobar el primer inicio

Arrastra un MP4 corto a la cola y pulsa **Convert Now**. Comprueba el encuadre y el movimiento en la vista previa del GIF antes de convertir varios archivos. Si falta el lanzador tras configurar el código, usa el script del paso 3.
