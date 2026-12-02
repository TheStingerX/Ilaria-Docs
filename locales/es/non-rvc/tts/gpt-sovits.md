---
label: "GPT-SoVITS"
icon: ":studio_microphone:"
order: 97
permalink: /non-rvc/tts/gpt-sovits/
---

# GPT-SoVITS

## 1. Elige un flujo de trabajo

GPT-SoVITS sintetiza texto usando una voz de referencia. Empieza con la **inferencia zero-shot** mediante una grabación, su transcripción y el texto que quieres generar. Si necesitas una voz más uniforme en distintos guiones, puedes hacer un **ajuste fino** con varios fragmentos etiquetados. Usa grabaciones y voces que tengas permiso para usar.

GPT predice una representación del habla a partir del texto y SoVITS genera la forma de onda. Elige los pesos base de ambos componentes para la misma familia de modelos, como v2, v3, v4 o v2Pro, según tu versión de la WebUI.

## 2. Instala y abre la WebUI

### Paquete integrado de Windows

1. En el [repositorio oficial](https://github.com/RVC-Boss/GPT-SoVITS), busca el paquete integrado en **Installation** y comprueba que es compatible con tu equipo y la familia elegida.
2. Extrae todo en una carpeta con permisos de escritura, como `C:\AI\GPT-SoVITS`, y conserva la estructura del entorno y los modelos.
3. Ejecuta `go-webui.bat` si está incluido. Si el paquete usa otro lanzador, consulta su README y usa el archivo presente en la carpeta.
4. Abre la dirección local de la consola y deja el proceso activo. Si no se abre, comprueba el proceso y la dirección de la ejecución actual.

### Instalación desde el código fuente

Usa un entorno Conda aislado con Python 3.10. El instalador PowerShell de Windows documenta CUDA y CPU. Linux también documenta ROCm, y macOS ofrece MPS y CPU. Elige un entorno compatible con el sistema, el controlador y la compilación. Prueba primero una frase corta si usas CPU.

Instala las dependencias y los recursos de la versión elegida, incluido FFmpeg según sus instrucciones. En una instalación manual, coloca los pesos base en `GPT_SoVITS/pretrained_models` con sus subcarpetas originales. Añade los recursos de ASR, separación o procesamiento de chino cuando los requiera tu flujo. Ejecuta `python webui.py` desde la raíz del proyecto.

#### Ejemplo en Linux con CUDA 12.8

Ejecuta estos comandos desde el directorio del código fuente si tu controlador NVIDIA es compatible y el instalador ofrece `CU128`. Para AMD o CPU, sigue las opciones de la compilación elegida.

~~~bash
conda create -n GPTSoVits python=3.10
conda activate GPTSoVits
bash install.sh --device CU128 --source HF
python webui.py
~~~

## 3. Genera la primera frase

1. Abre **1C-inference** e inicia la interfaz TTS. Actualiza la lista primero si has entrenado pesos propios.
2. Carga pesos GPT y SoVITS de la misma familia. Evita mezclar versiones o voces durante la primera prueba.
3. Usa una grabación con una frase completa, una sola voz y sin música. La interfaz antigua descrita por AI Hub pide **3–10 segundos**. Sigue el intervalo mostrado por tu versión.
4. Escribe la transcripción exacta y selecciona su idioma. Usa los campos separados para el texto de destino y su idioma.
5. Genera una frase corta con los valores predeterminados y comprueba que el modelo admite su idioma. El README enumera chino, cantonés, inglés, japonés y coreano entre las opciones generales.
6. Guarda y escucha el audio. Comprueba los extremos de la frase, las pausas y la pronunciación. Si algo falla, revisa la transcripción y los idiomas antes de tocar los controles avanzados.

### Evita omisiones y repeticiones en textos largos

Divide el guion en frases o párrafos. Prueba primero un párrafo y utiliza la misma referencia, el mismo par de pesos y los mismos ajustes. Si la interpretación suena plana o apresurada, compara la misma frase con una referencia que tenga el estilo buscado. Ajusta la velocidad o el muestreo de uno en uno.

## 4. Prepara los datos para el ajuste fino

### Selecciona y recorta las grabaciones

Elige voz limpia de una sola persona. Retira silencios largos, audio saturado, música, voces superpuestas y tomas defectuosas. Reserva varias frases de prueba. Guarda originales, fragmentos y transcripciones en carpetas separadas. En **Audio Slicer**, usa una salida distinta, recorta una muestra y comprueba que los cortes respetan las palabras antes de procesar todo. Conserva frases que se puedan transcribir con precisión.

### Transcribe y revisa

En ASR por lotes, selecciona la carpeta de fragmentos y un reconocedor para el idioma. El proyecto documenta Faster-Whisper para inglés o japonés y un método separado para chino. Localiza el `.list` generado y ábrelo en el editor de etiquetas. Escucha las muestras y corrige palabras, idioma y puntuación. Guarda y vuelve a abrir una muestra para comprobar los cambios. Si creas la lista manualmente, escribe cuatro campos por grabación separados por barras verticales y usa rutas accesibles desde la WebUI.

~~~text
audio/clip01.wav|speaker01|en|This is the first recording.
~~~

## 5. Formatea los datos y entrena

### Formatea los datos

En **1A-Dataset formatting**, elige la familia, un nombre de experimento único y el `.list` revisado. Indica la carpeta de fragmentos si la interfaz la pide. Ejecuta las etapas por separado o usa la acción conjunta si está disponible. Antes de entrenar, revisa el registro y confirma que se han generado los archivos del experimento.

### Entrena SoVITS y luego GPT

En **1B-Fine-tuned training**, confirma el nombre, la familia y los pesos base. Empieza SoVITS con los ajustes predeterminados. Con una GPU, espera a que SoVITS guarde un checkpoint antes de entrenar GPT con el mismo experimento. Guarda checkpoints intermedios si es posible. El tamaño del lote determina cuántos ejemplos se procesan juntos y cuánta memoria se usa. Las épocas marcan cuántas veces se recorren los datos. Si falta memoria, reduce primero el lote. Deja DPO desactivado y compara las frases reservadas con la misma referencia y el mismo texto. Escucha si hay omisiones, repeticiones, cambios de voz o pausas poco naturales.

### Carga y guarda una copia de la voz

Actualiza la lista de modelos de inferencia. Selecciona el checkpoint GPT, normalmente `.ckpt`, y los pesos SoVITS asociados, normalmente `.pth`. Guarda ambos con la versión, los ajustes, el `.list` corregido y una referencia breve. Si mueves los datos, corrige las rutas del `.list` antes de formatear de nuevo.

## 6. Solución de problemas

| Síntoma | Primera comprobación | Acción |
| --- | --- | --- |
| El navegador no se conecta | Proceso y dirección de la consola | Reinicia con el lanzador suministrado y abre la dirección actual. |
| Faltan FFmpeg o recursos base | Primer error y familia elegida | Instala el recurso indicado para la versión y conserva la estructura. |
| ASR devuelve una lista vacía | Fragmentos e idioma de ASR | Prueba con un fragmento reproducible y verifica la carpeta de entrada. |
| El formateo omite archivos | Rutas y cuatro campos del `.list` | Corrige rutas y anotaciones y vuelve a formatear. |
| Faltan pesos ajustados | Checkpoints y selector de modelos | Comprueba que existen los dos archivos y actualiza la lista. |
| Faltan palabras o se repiten | Transcripción y segmentación del texto | Prueba una frase corta, comprueba ambos idiomas y divide el texto largo. |
| Se agota la VRAM | Etapa que falló y tamaño del lote | Cierra las demás tareas de GPU, reduce el lote y ejecuta las etapas en orden. |


[GitHub · RVC-Boss](https://github.com/RVC-Boss/GPT-SoVITS)
