---
label: "Uso"
icon: ":control_knobs:"
order: 98
permalink: /ilaria-rvc/noregretsrvc/usage/
---

# NoRegretsRVC · Uso

NoRegretsRVC Beta 0.3.0 prepara flujos de Applio desde una interfaz web y genera notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Uso

Crea un proyecto y configura frecuencia, vocoder, extractor de tono, encoder, lote y épocas. Comprueba que coincidan con los pesos base. La estimación VRAM es orientativa.

Usa el estudio para preparar ajustes. Ejecuta el entrenamiento o la conversión en un entorno compatible con Applio.

## Flujo de entrenamiento y herramientas

Training organiza cuatro pasos: configuración, preparación de datos, extracción de características y entrenamiento. Kaggle añade la exportación de `.pth` e `.index`. Samples admite colas y ajustes por clip, transposición, limpieza en el navegador y seis ejemplos de 32 kHz. Models gestiona pretrains, Voice Blender fusiona voces y TTS convierte resultados de Edge. Diagnostics muestra métricas y sugerencias de checkpoints que conviene comprobar escuchando.

## Entrenamiento y diagnóstico en 0.3.0

FP16 es el valor predeterminado. La interfaz elimina referencias al recorte de gradientes. La normalización en dos etapas usa −23 LUFS y limita el pico real a −1,0 dBTP. Hay indicadores de progreso para preparación, extracción y descarga.

El exportador de rescate conserva la configuración del `.pth`. Los fallos a cero épocas se detectan. La interfaz se reconecta al actualizar y bloquea reinicios y actualizaciones durante el entrenamiento.

Localtunnel espera a Streamlit y reintenta recursos. El espacio de trabajo mide 1060 px, Step 3 tiene cuatro grupos y las 12 voces de prueba están en un panel plegable.

Kaggle descarga archivos legibles de GitHub, sincroniza épocas y comprueba RMVPE y ContentVec. El inspector lee datos del checkpoint y muestra confianza. Proposed Apply sugiere un ajuste hacia 155 Hz. Se añaden WAV y voces Edge británicas, selección automática del índice y nombres numerados para duplicados.

La acción de reinicio se llama **Restart NoRegretsRVC**. Los campos numéricos sincronizan los controles y se desactiva la sugerencia de nombres anteriores.

## Configurar y ejecutar el entrenamiento

En **Model Settings** elige nombre, 32, 40 o 48 kHz, vocoder y GPU. En **Prepare Dataset** selecciona el directorio y preprocesa. En **Extract Features** elige el extractor y el embedder. En **Train Model** comprueba lote, épocas, intervalo de guardado y algoritmo de índice. En Kaggle, **Export Model** descarga `.pth` y el `.index` opcional. Reanuda solo con checkpoints compatibles. La configuración local queda vinculada al navegador y a la URL. Revisa túnel y copias de seguridad al exportar.

## Probar muestras y modelos

**Samples** admite WAV, MP3, FLAC, OGG y M4A. Mantén los ajustes comunes o sobrescríbelos por clip. Empieza con tono 0. El rango va de −32 a +32 semitonos. Prueba los seis ejemplos hablados sin efectos a 32 kHz. La limpieza ofrece paso alto de 65–95 Hz y expansión suave de ruido de 1–30 dB con exportación WAV PCM-16. Compara los audios y revisa el comando `core.py` en la vista previa.

**Models** prepara pesos base desde el Boot Manifest, con URL de Hugging Face o Pixeldrain. Comprueba el par antes de activar **Custom Pretrains**. Legacy Core 1.5 V2 está disponible a 32 kHz. Voice Blender guía la selección, mezcla y exportación. TTS aplica el modelo RVC a voces en línea de Microsoft Edge con controles de tono, velocidad, índice y protección de consonantes.

## Leer el diagnóstico

**Diagnostics** lee Kaggle en directo o archivos `.ipynb`, `.log` y `.txt`. Revisa pérdida Mel, divergencia KL, coincidencia de características, equilibrio del discriminador y estabilidad de gradientes. Compara los checkpoints con el mismo audio. Settings usa FP32 por defecto y ofrece modos RMVPE `true_pitch` y `fold` y un techo F0 de 1000–2000 Hz. La interfaz incluye diez idiomas, entre ellos árabe de derecha a izquierda.

[Instalación](installation.md) · [Cloud](cloud.md)
