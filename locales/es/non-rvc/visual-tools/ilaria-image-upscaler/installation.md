---
label: "Instalación"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Instalación

Ilaria Image Upscaler v1 amplía fotos, anime e ilustraciones en un PC con Windows de 64 bits.

## Configurar el paquete oficial

1. Descarga el [ZIP oficial v1 de Hugging Face](https://huggingface.co/TheStinger/Ilaria-Image-Upscaler/resolve/main/Ilaria%20Image%20Upscaler%20v1.zip?download=true) y extráelo en una carpeta local con permisos de escritura. Mantén `Ilaria Image Upscaler.exe` junto a la carpeta `App`. En GitHub están el código fuente y las [notas de la versión v1](https://github.com/TheStingerX/Ilaria-Image-Upscaler/releases/tag/v1).
2. Instala **Python 3.10 o 3.11 de 64 bits** y añade el comando `python` al PATH. El ZIP v1 no incluye Python.
3. Abre `Ilaria Image Upscaler.exe`. Si no hay un entorno de la aplicación ni un runtime portátil, el lanzador ejecuta `App/Setup.cmd` para crear `App/.venv` e instalar las dependencias. Necesitas conexión a Internet durante la instalación.
4. Si la ventana no aparece, ejecuta `App/Setup.cmd` directamente para ver los errores, comprueba la versión con `python --version` y vuelve a abrir el ejecutable cuando termine la instalación.

## Dispositivo y pesos

Empieza con **Auto** o **CPU**. Los perfiles Real-ESRGAN y RealESRNet compatibles permiten usar **GPU (CUDA)** con una tarjeta NVIDIA compatible, sus controladores y una versión de PyTorch con CUDA. Para usar CUDA con el entorno del instalador, instala una versión apropiada de PyTorch en `App/.venv`. Si ya tienes el runtime portátil separado que describe el [README del proyecto](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/README.md), el lanzador lo detecta en `App/runtime/pythonw.exe`. Ese runtime usa Python 3.10 y PyTorch con CUDA 12.8.

Elige un perfil y pulsa **Download checkpoint**. Los pesos se guardan en `App/checkpoints`. Cambiar de perfil, ajustar **Denoise** en **Photos** o activar la restauración facial puede requerir más archivos. Cuando tengas los pesos de tu configuración, podrás procesar imágenes sin conexión.

[Guía de uso](usage.md) · [Proyecto en GitHub](https://github.com/TheStingerX/Ilaria-Image-Upscaler) · [Script de instalación](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/App/Setup.cmd)
