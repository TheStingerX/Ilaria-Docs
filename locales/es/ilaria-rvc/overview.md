---
label: "Descripción general de Ilaria RVC"
icon: ":sparkling_heart:"
order: 100
permalink: /ilaria-rvc/overview/
description: "También puedes usar Ilaria RVC en Kaggle con su GPU remota, incluso si tu ordenador no tiene una GPU NVIDIA. Ilaria RVC on Kaggle"
---
# Descripción general de Ilaria RVC

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · Las descargas de embedders y preentrenados están en **Advanced Stuff → Training Downloads**, con búsqueda y filtro por frecuencia. Las cuatro fases de entrenamiento tienen registros separados. Mejoran la navegación, el panel, el arrastre de modelos y TTS en pantallas pequeñas.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · **Use microphone** permite grabar en Single y Batch Inference. Selecciona la entrada y detén la grabación para cargarla. Batch añade cada clip a la lista. **Refresh devices** conserva la entrada mientras esté disponible. La pantalla de inicio muestra la versión instalada. En NVIDIA, abre **System → Updates & App → Check for Updates** e instala **3.0.0.1** con **Download & Restart**. Vuelve a buscar **3.0.1**. Para actualizar NVIDIA o AMD Preview manualmente, cierra la aplicación y extrae el ZIP en la carpeta de 3.0.0 que contiene `Ilaria RVC.exe`. Sustituye los archivos y vuelve a abrirla. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · La aplicación nativa incluye Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard y System. F11 activa la pantalla completa. Selecciona el índice explícitamente.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Extrae el ZIP de 5,14 GB en una carpeta nueva e inicia `Ilaria RVC.exe`. Para la WebUI clásica usa `app/ILARIA_RVC.bat` o `app/ILARIA_RVC_LOGS.bat`. Copia tus voces a `models/`. Incluye Python 3.10, PyTorch 2.10, CUDA 12.8 y recursos de entrenamiento.

> [Ilaria RVC 3.0.0 AMD Preview](install/amd-preview.md) · [Descargar AMD Preview 3.0.0 (ZIP · 5,95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

[Descargar Ilaria RVC 3.0.0 para Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

También puedes usar Ilaria RVC en Kaggle con su GPU remota, incluso si tu ordenador no tiene una GPU NVIDIA. [Ilaria RVC on Kaggle](cloud/kaggle.md)

Ilaria RVC 2.4.2 es una aplicación de Windows basada en RVC WebUI (Mainline - Original RVC). Su interfaz se abre en un navegador, mientras que el motor incluido se ejecuta en la PC. El paquete actual de Windows apunta a NVIDIA. El lanzamiento incluye inferencia, TTS, entrenamiento de modelos, una biblioteca de modelos y análisis de audio.

 | Dónde | Qué puede hacer |
| --- | --- |
 | Capacitación | Importar y verificar conjuntos de datos, preprocesar, extraer características, ejecutar o poner en cola experimentos, obtener una vista previa de los puntos de control y crear índices de recuperación. |
 | Inferencia | Convierta un clip o una carpeta, genere voz, seleccione codificadores y extractores de tono y aplique procesamiento opcional. |
 | Otro | Importar, descargar, inspeccionar, fusionar y exportar modelos. Instale integradores y preentrenamientos opcionales, analice audio, escanee hardware y actualice la aplicación. |
 | Panel de capacitación | Siga las ejecuciones activas, inspeccione los registros existentes, abra TensorBoard y genere un informe de diagnóstico. |
 | Glosario | Revisar la configuración y los flujos de trabajo dentro de la aplicación. |

Comience con [instalación](install/installation.md), luego siga [inferencia única y por lotes](convert/inference.md), [un experimento de entrenamiento](train/training-workflow.md) o [gestión de modelos](manage/model-library.md). Para ver terminología común, abra el [glosario](../reference/glossary.md).

## Qué se ejecuta localmente

El iniciador inicia un servicio local en el puerto 6969 de forma predeterminada. La conversión y el entrenamiento de archivos utilizan archivos de modelo locales. La descarga de modelos, la actualización de la aplicación y el uso de Edge TTS requieren conectividad. Para generar voz sin conexión, elija una voz de Windows instalada. En esta versión, el navegador también está vinculado al ciclo de vida del servicio. Termine o guarde de forma segura el trabajo activo antes de cerrar la última pestaña.

[Controles de entrenamiento](train/training-buttons.md) · [Controles de inferencia](convert/inference-buttons.md) · [Paneles de Other](manage/other-buttons.md)
