---
label: "Usar Ilaria Image Studio"
icon: ":mag:"
order: 97
permalink: /non-rvc/ilaria-image-upscaler/usage/
---

# Usar Ilaria Image Studio

## Abrir y mejorar una imagen

1. Pulsa **Open image…** o arrastra una imagen a la ventana. Puedes abrir archivos PNG, JPEG, WebP, BMP y TIFF.
2. Elige el perfil en **Model profile**, la escala en **Scale** y el formato en **Output format**. Si aparece **Download checkpoint**, descarga los pesos antes de pulsar **Enhance image**.
3. Arrastra el separador en **Preview** para comparar la imagen original con el resultado. Revisa las texturas, los contornos y los rostros.
4. Pulsa **Save…**, elige una ubicación y guarda en PNG, JPEG o WebP. La vista previa es temporal. Si cambias los ajustes o el formato, pulsa **Enhance image** otra vez para actualizar el resultado.

## Elegir un modelo y una escala

| Imagen u objetivo | Perfil y controles |
| --- | --- |
| Fotografías | Empieza con **Photos**. Ajusta **Denoise** y compara el efecto en el grano y los detalles finos. |
| Anime, dibujos animados e ilustraciones de línea | Prueba **Anime / Cartoons** o **RealESRGAN_x4plus_anime_6B**. Revisa las líneas finas y los colores planos. |
| Escala fija con CPU | **FSRCNN**, **FSRCNN-small** y **ESPCN** ofrecen perfiles separados de 2×, 3× y 4×. **LapSRN** ofrece perfiles de 2×, 4× y 8×. |
| Rostros | Activa **Restore faces (GFPGAN 1.3)**. Descarga los pesos adicionales si la aplicación los solicita y comprueba los detalles en la vista previa. |

Los perfiles Real-ESRGAN y RealESRNet ofrecen una escala de salida de 1× a 6×. Con 1× las dimensiones en píxeles se conservan. Los modelos de escala fija usan la CPU y desactivan el selector de dispositivo. Si CUDA falla o agota la memoria, prueba **CPU**, una imagen más pequeña o una escala menor.

## Comparar modelos y restaurar imágenes

Abre **Compare models** para comparar modelos de ampliación y de colorización. Puedes descargar los pesos que falten desde esa ventana. Para restaurar rostros, prueba GFPGAN o CodeFormer. Para imágenes en blanco y negro, selecciona un modelo de colorización como DeOldify Stable o DDColor.

[Instalación y pesos](installation.md) · [Código de la interfaz](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio.py) · [Perfiles de modelos](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio_engine.py)
