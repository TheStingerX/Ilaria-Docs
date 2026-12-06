---
label: "Inferencia única y por lotes"
icon: ":studio_microphone:"
order: 97
permalink: /ilaria-rvc/inference/
description: "Abra Inferencia única, elija una voz y cargue un clip corto y seco. Establezca Pitch y Index Ratio en cero."
---
# Inferencia única y por lotes

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · **Use microphone** permite grabar en Single y Batch Inference. Selecciona la entrada y detén la grabación para cargarla. Batch añade cada clip a la lista. **Refresh devices** conserva la entrada mientras esté disponible. La pantalla de inicio muestra la versión instalada.

> **[Ilaria RVC 2.5.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v2.5.0)** · RefineGAN admite entrenamiento e inferencia a 32, 40 y 44,1 kHz con RVC v2 y Pitch Guidance. La aplicación genera automáticamente el audio silencioso de 44,1 kHz. Selecciona **None** para entrenar desde cero si los pesos usan otra arquitectura, como en los pares probados KLM 5 (40 kHz) y VCTK (44,1 kHz).

[Descargar Ilaria RVC 3.0.0 para Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

[Controles de inferencia](inference-buttons.md)

## Establecer una referencia

Abra **Inferencia única**, elija una voz y cargue un clip corto y seco. Establezca **Pitch** y **Index Ratio** en cero. Utilice el incrustador esperado por el modelo, comience con RMVPE y deje desactivados los efectos opcionales. Guarde un WAV y compárelo con su entrada con el mismo volumen.

## Sintonice pases separados

Si hay un índice coincidente disponible, aumente la recuperación en pequeños incrementos. Escuche un carácter de voz más claro y una posible atenuación. Baje **Proteger** para dar más protección a las consonantes y respiraciones en la conversión guiada por tono. El efecto depende de la recuperación, que contribuye sólo por encima de cero. Compare los ajustes de tono por separado.

## Procesar múltiples archivos

En **Inferencia por lotes**, agrupe las grabaciones por modelo y configuración de tono. Utilice una carpeta de destino separada. Primero ejecute un clip representativo, luego verifique el registro por lotes y escuche el resultado de cada grupo.
