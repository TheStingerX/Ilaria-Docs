# Documentación de Ilaria RVC

<div class="docs-welcome" data-author-note="ilaria">

**Una nota de Ilaria antes de empezar**

Hola, soy Ilaria. Escribí estas guías para compartir lo que he aprendido al desarrollar Ilaria RVC, entrenar modelos de voz y probar otras herramientas. Las explicaciones se basan en mi experiencia y en lo que sé en el momento de escribirlas. Puedo interpretar mal un ajuste, pasar por alto una excepción o describir un paso que cambie en una versión posterior.

Los mismos pasos pueden dar resultados distintos en otro ordenador. Una actualización puede mover un botón, una función puede depender de la GPU o del controlador y un ajuste que funciona con una voz puede empeorar otra. Usa los valores sugeridos como punto de partida. Prueba con un fragmento corto y cambia un ajuste cada vez. Guarda una copia antes de sustituir archivos o actualizar una instalación que funciona.

Si algo no coincide con lo que ves, comprueba el nombre y la versión del programa y el mensaje exacto de error. Consulta las notas de esa versión. Si encuentras un error en la guía, indícame la página, el paso, la versión y qué ocurrió para que pueda repetir la prueba y corregirlo.

<div style="border-left:4px solid #FFC0CB;padding:.75rem 1rem;margin:1rem 0;background:#ffc0cb12;border-radius:.3rem">

Si tienes algún problema, sugerencia o actualización, escríbeme por Discord.

[**Discord · thestingerx**](https://discord.com/users/740255187234717838)

</div>

&#45; Ilaria

</div>

<div class="docs-welcome">

**Ilaria RVC** es una aplicación de Windows para convertir grabaciones y entrenar modelos de voz. Su interfaz se abre en un navegador y el motor de conversión se ejecuta en su computadora. El paquete de Windows está diseñado para GPU NVIDIA.

Si tu ordenador no tiene una GPU NVIDIA adecuada, puedes usar Ilaria RVC en Kaggle. En la configuración del cuaderno, activa el acceso a Internet y selecciona un acelerador de GPU. Elige GPU T4 ×2 si está disponible. La GPU NVIDIA de Kaggle se encarga de la conversión de voz y del entrenamiento de modelos. La [guía de Ilaria RVC en Kaggle](ilaria-rvc/cloud/kaggle.md) explica cómo configurar el cuaderno y guardar los resultados antes de que termine la sesión.

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · En **System & Updates → Updates & App**, instala primero **3.0.1.1** desde **3.0.1** y vuelve a comprobar para instalar **3.0.2**. Los ZIP son para el actualizador integrado. Una instalación nueva parte del paquete completo 3.0.0.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · **Use microphone** permite grabar en Single y Batch Inference. Selecciona la entrada y detén la grabación para cargarla. Batch añade cada clip a la lista. **Refresh devices** conserva la entrada mientras esté disponible. La pantalla de inicio muestra la versión instalada. En NVIDIA, abre **System → Updates & App → Check for Updates** e instala **3.0.0.1** con **Download & Restart**. Vuelve a buscar **3.0.1**. Para actualizar NVIDIA o AMD Preview manualmente, cierra la aplicación y extrae el ZIP en la carpeta de 3.0.0 que contiene `Ilaria RVC.exe`. Sustituye los archivos y vuelve a abrirla. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Extrae el ZIP de 5,14 GB en una carpeta nueva e inicia `Ilaria RVC.exe`. Para la WebUI clásica usa `app/ILARIA_RVC.bat` o `app/ILARIA_RVC_LOGS.bat`. Copia tus voces a `models/`. Incluye Python 3.10, PyTorch 2.10, CUDA 12.8 y recursos de entrenamiento.

> [Ilaria RVC 3.0.0 AMD Preview](ilaria-rvc/install/amd-preview.md) · [Descargar AMD Preview 3.0.0 (ZIP · 5,95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

Para Radeon compatibles, usa el paquete separado AMD Preview 3.0.0. En Windows 11, configura Ubuntu 22.04 en WSL2 con WSLg y ROCm 6.4.2, extrae el ZIP y abre `Ilaria RVC.exe`. En Ubuntu 22.04 nativo, usa el script incluido. Consulta `README-AMD.md` para los requisitos. Incluye PyTorch 2.6.0 y paquetes ROCm. Las pruebas en Radeon siguen pendientes.

[Descargar Ilaria RVC 3.0.0 para Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true) · [Explorar demostraciones de voz](https://ilariarvc.shop/en/demos/) · [Leer el registro de cambios](ilaria-rvc/install/version-history.md)

</div>

## Herramientas para imágenes y GIF

- [**Ilaria Image Studio**](non-rvc/visual-tools/ilaria-image-upscaler/installation.md) · Amplía fotos, anime e ilustraciones de forma local en Windows. [GitHub](https://github.com/TheStingerX/Ilaria-Image-Studio)
- [**Ilaria GIF Maker**](non-rvc/visual-tools/ilaria-gif-maker/installation.md) · Convierte vídeos en GIF, edita animaciones y reduce el tamaño del archivo. [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker)

## Comience con su configuración

### Windows con una GPU NVIDIA

Verifique su modelo exacto en [Compatibilidad de GPU](ilaria-rvc/install/gpu-compatibility.md), luego siga [Instalación y actualizaciones](ilaria-rvc/install/installation.md). Cuando se abra la aplicación, utilice un WAV breve y limpio y un modelo de inferencia en [Inferencia única](ilaria-rvc/convert/inference.md). El índice coincidente es opcional. Guarde la primera salida para tener una referencia antes de cambiar los efectos o el tono.

### Una computadora sin una GPU adecuada

Utilice el [tutorial de Kaggle](ilaria-rvc/cloud/kaggle.md) para ejecutar Ilaria RVC en una GPU remota. Cubre el inicio del portátil, el acceso a la interfaz, la ejecución de una prueba y la descarga de resultados antes de que finalice la sesión.

## Elija el flujo de trabajo correcto

- **Tengo una grabación y quiero una voz diferente.** Utilice [Controles de inferencia](ilaria-rvc/convert/inference-buttons.md) para elegir un modelo, convertir el archivo y buscar el audio exportado.
- **Tengo texto y quiero audio hablado.** Comience con [Texto a voz](ilaria-rvc/convert/speech.md). Escuche la voz de origen antes de aplicar un modelo RVC para poder corregir la pronunciación con antelación.
- **Quiero crear mi propio modelo de voz.** Prepare las grabaciones que tenga permiso para usar, guarde un clip corto a un lado para probarlo y luego siga el [Capacitación paso a paso](ilaria-rvc/train/training-workflow.md). Utilice la [Referencia de controles de entrenamiento](ilaria-rvc/train/training-buttons.md) cuando necesite comprender una configuración.
- **Quiero usar un micrófono convertido en una llamada o juego.** Elija una aplicación en [Otros RVC](other-rvcs/app-guides.md), luego siga [enrutamiento de audio en vivo](conversion/real-time.md) para probar el micrófono, el convertidor y el destino en ese orden.

## Cuando algo sale mal

Si la aplicación no se inicia, mantenga el registro abierto y busque el primer error. Si la aplicación se inicia pero el audio suena mal, compare el mismo clip corto con el procesamiento opcional desactivado. La [guía de solución de problemas](reference/troubleshooting.md) agrupa las soluciones por síntoma. El [glosario](reference/glossary.md) explica términos como punto de control, incrustador e índice, y [Otros controles](ilaria-rvc/manage/other-buttons.md) muestra cómo inspeccionar, importar y exportar modelos.

 | Quiero… | Comenzar aquí |
| --- | --- |
 | Explorar la aplicación Ilaria RVC en detalle | [Descripción general de la aplicación](ilaria-rvc/overview.md), [instalación](ilaria-rvc/install/installation.md), [inferencia](ilaria-rvc/convert/inference.md) y [flujo de trabajo de entrenamiento](ilaria-rvc/train/training-workflow.md) |
 | Instalar la aplicación y convertir mi primer clip | [Cómo comenzar](start/getting-started.md) |
 | Comprender cómo funciona RVC | [Fundamentos de RVC](start/rvc-fundamentals.md) y [modelos y archivos](start/models.md) |
 | Convertir audio, comparar configuraciones o procesar una carpeta | [Conversión de voz](conversion/voice-conversion.md) y [calidad de audio](conversion/audio-quality.md) |
 | Generar una fuente hablada a partir de texto | [Texto a voz](conversion/text-to-speech.md) |
 | Convertir una señal de micrófono en vivo | [Conversión de voz en tiempo real](conversion/real-time.md) |
 | Grabar un conjunto de datos y entrenar mi propio modelo | [Preparación del conjunto de datos](model-training/dataset-preparation.md) y [entrenamiento](model-training/training.md) |
 | Separar una voz o terminar un proyecto musical | [Tablas y mezclando](conversion/stems-and-mixing.md) |
 | Compara Ilaria RVC, Vonovox, Applio y más | [Herramientas RVC](reference/tools.md) |
 | Corregir un error o recuperar una instalación | [Solución de problemas](reference/troubleshooting.md) |

Utilice la navegación para encontrar guías de configuración, conversión, capacitación y solución de problemas para Ilaria RVC y otras aplicaciones RVC.

---

## La documentación en cifras

- **Páginas totales:** **153** páginas (`152` guías + Inicio)
- **Total de páginas en los 6 idiomas (`en`, `it`, `es`, `fr`, `de`, `pt`):** **918** páginas (`en: 153`, `it: 153`, `es: 153`, `fr: 153`, `de: 153`, `pt: 153`)

## Algunas curiosidades sobre el sitio e Ilaria

- **Nacido de la experiencia real:** Ilaria (`TheStingerX` / `thestingerx` en Discord) escribió y amplió estas guías directamente mientras desarrollaba **Ilaria RVC**, entrenaba modelos de voz (como *Itaila*) y probaba entornos reales en Windows, Kaggle, Google Colab y Lightning AI.
- **De la `1.1 Beta` a la `3.0.0`:** Ilaria RVC empezó como una interfaz personalizada para Windows y evolucionó hasta soportar **NVIDIA RTX serie 50 (Blackwell)** con CUDA 12.8, **entrenamiento nativo en BF16**, **Kokoro v1.0 TTS**, conversión **Safetensors ↔ PTH**, **ONNX ↔ PTH** y catálogos integrados.
- **Más de una aplicación:** Ilaria Docs cubre **16 aplicaciones y forks de RVC**, entre ellos AICoverMaker, AICoverGen y Replay, además de RVC Model Merger y herramientas como So-VITS-SVC, GPT-SoVITS, UVR5 y MVSEP.
- **Disponible en 6 idiomas:** Inglés e italiano tienen el catálogo completo. La mayoría de las guías también están en español, francés, alemán y portugués. El selector muestra los idiomas disponibles para cada página.
