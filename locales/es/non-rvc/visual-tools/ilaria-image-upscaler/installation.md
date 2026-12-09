---
label: "Instalación"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Instalación

Ilaria Image Studio v1 sucede a Ilaria Image Upscaler.

## Instalación portátil en Windows de 64 bits

1. Descarga el [ZIP oficial de la v1](https://huggingface.co/TheStinger/Ilaria-Image-Studio/resolve/main/Ilaria%20Image%20Studio%20v1.zip?download=true) y extrae todo el contenido en una carpeta local con permisos de escritura.
2. Ejecuta `Ilaria Image Studio.exe` y mantenlo junto a la carpeta `App`.

La versión portátil incluye Python y PyTorch para CPU y NVIDIA CUDA. No hace falta instalarlos por separado. La aplicación usa CUDA cuando está disponible y, si no, usa la CPU.

## Descargar los pesos de los modelos

Selecciona un perfil de modelo y pulsa **Download checkpoint** si se te solicita. El ZIP no incluye los pesos: la aplicación los descarga en `App/checkpoints`. Una vez descargados los que necesites, puedes trabajar sin conexión.

[Guía de uso](usage.md) · [Notas de la versión](https://github.com/TheStingerX/Ilaria-Image-Studio/releases/tag/v1) · [GitHub](https://github.com/TheStingerX/Ilaria-Image-Studio)
