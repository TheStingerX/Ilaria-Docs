---
label: "Historial de versiones"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Historial de versiones

> **Última versión** · [Beta 0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.1

**Lightning AI.** Importa el cuaderno, instala en CPU si es necesario y cambia a GPU antes de abrir el puerto 6969. Los archivos persisten. Apagado automático configurable y cambio a FP16 en GPU sin BF16.

[0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.0

**Train** prepara, extrae y entrena. **Convert** reúne muestras, TTS y conversión con `.pth` e índice opcional. **Models** incluye Voice Blender. **Diagnostics** usa datos medidos y escucha. La normalización de pico 0,9 está desactivada por defecto. El índice puede construirse por separado.

[0.6.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.0)

## Beta 0.5.0 / 0.4.0

La v0.5.0 reorganizó la WebUI en cinco pestañas, eliminó el generador y Kaggle Inline y fijó Applio 3.7.2 y Gradio 6.33.0. La v0.4.0 migró de Streamlit a Gradio y rehízo el diagnóstico.

[0.5.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.5.0) · [0.4.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.4.0)

## Beta 0.3.0

FP16 es el valor predeterminado. La interfaz elimina referencias al recorte de gradientes. La normalización en dos etapas usa −23 LUFS y limita el pico real a −1,0 dBTP. Hay indicadores de progreso para preparación, extracción y descarga.

El exportador de rescate conserva la configuración del `.pth`. Los fallos a cero épocas se detectan. La interfaz se reconecta al actualizar y bloquea reinicios y actualizaciones durante el entrenamiento.

Localtunnel espera a Streamlit y reintenta recursos. El espacio de trabajo mide 1060 px, Step 3 tiene cuatro grupos y las 12 voces de prueba están en un panel plegable.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

La ETA excluye el calentamiento GPU e incluye los guardados. Se documentan Mel multiescala (512/1024/2048), EMA 0,999, norma máxima 50 y −23 LUFS. Mejoran el diagnóstico, la conservación de respiraciones y la recuperación FAISS.

Kaggle descarga archivos legibles de GitHub, sincroniza épocas y comprueba RMVPE y ContentVec. El inspector lee datos del checkpoint y muestra confianza. Proposed Apply sugiere un ajuste hacia 155 Hz. Se añaden WAV y voces Edge británicas, selección automática del índice y nombres numerados para duplicados.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Añade EMA del generador, pérdida Mel multiescala (512, 1024 y 2048), recorte de gradientes y ajuste de `nprobe` en FAISS. Normalización a −20 LUFS y frecuencia predeterminada de 32 kHz.

Elimina la paridad con Applio en una GPU. Con dos T4, los lotes 2 y 4 por GPU equivalen a 4 y 8 efectivos. Corrige la ETA, el total de épocas y las marcas duplicadas. Sin datos detectados, la ruta queda vacía.

[Notas de publicación · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Primera beta pública y versión base.

[Notas de publicación · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
