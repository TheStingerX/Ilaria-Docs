---
label: "Changelog"
icon: ":memo:"
order: 94
permalink: /non-rvc/causal-voice-changer/changelog/
description: "Historial completo de versiones y changelog de Causal Voice Changer (CVC) desde la v0.1.0 hasta la v0.5.0, con soporte para GPUs NVIDIA antiguas, base 100 Hz v4 y mejoras realtime."
---
# Changelog de Causal Voice Changer

[Lanzamientos en GitHub](https://github.com/mojowozo/Causal-Voice-Changer/releases)

## v0.5.0 (11/12/2026)

La base v4.5 pasa a ser la predeterminada para entrenar. Realtime descarga automáticamente un detector de tono y un codificador de contenido más resistentes al ruido, gestiona mejor los pasajes irregulares y los errores de octava, añade un control de formantes, desactiva por defecto la atenuación de agudos y corrige la alineación de los fotogramas del índice. La ventana de entrenamiento incorpora un menú para reanudar sesiones anteriores o eliminar sus datos.

[GitHub: v0.5.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.5.0)

---

## v0.4.7 (04/12/2026)

Realtime añade un control de contexto previo con un valor predeterminado de 0,5 segundos, mueve la ganancia de entrada global a Audio > Input y el suavizado global de vocales a Sound cleanup. Hushwire añade un selector de modelos con c20 como opción predeterminada. El ajuste de agudos queda desactivado por defecto para las voces v4.5, los bloques se expresan en milisegundos y los deslizadores de Windows responden bien al arrastre. El entrenamiento guarda la cola al cerrar y muestra la media de pasos por segundo calculada sobre los últimos 20 pasos.

[GitHub: v0.4.7](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.7)

---

## v0.4.6 (03/12/2026)

Un filtro de sobremuestreo más selectivo reduce los armónicos reflejados en las voces entrenadas con la base v4.5. El entrenamiento es más rápido, se ajusta el tratamiento de los agudos y se corrige un fallo poco frecuente al cambiar de voz en Windows.

[GitHub: v0.4.6](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.6)

---

## v0.4.5 (02/12/2026)

Añade la base opcional v4.5 para el entrenamiento, con menos aliasing en los armónicos altos y cambios para mejorar las respiraciones. La biblioteca indica qué voces se pueden actualizar o volver a entrenar. Realtime añade un atajo para la monitorización y filtros para dispositivos de audio en Windows, gestiona mejor los micrófonos demasiado brillantes y corrige silencios intermitentes en las grabaciones, 10 ms de latencia extra y el guardado del tamaño de bloque. La biblioteca añade un icono de carpeta.

[GitHub: v0.4.5](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.5)

---

## v0.4.4.1 (30/11/2026)

Refuerza el inicio y la configuración de Windows con Python local, añade un control de suavizado en Realtime y corrige un desbordamiento de texto cuando no hay modelos. La gestión del volumen por trama durante el entrenamiento puede reducir las oscilaciones con entradas débiles tras volver a entrenar.

[GitHub: v0.4.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4.1)

---

## v0.4.4 (29/11/2026)

Corrige una fuga de memoria al cambiar de voz en directo, aplica fundidos para atenuar los cortes del búfer y reduce el aliasing de los armónicos de v4. La biblioteca permite borrar voces completas, Hushwire añade unos 31 ms de latencia y el tamaño de bloque predeterminado es de 20 ms.

[GitHub: v0.4.4](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4)

---

## v0.4.3.1 (29/11/2026)

Corrige un error de `ResBlock.soft` en Windows y en las compilaciones de distribución. El actualizador admite versiones de cuatro componentes.

[GitHub: v0.4.3.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3.1)

---

## v0.4.3 (29/11/2026)

Añade un filtro de paso bajo activo por defecto para reducir el aliasing de v4 y una curva de tono con ajustes predefinidos y un gráfico personalizado.

[GitHub: v0.4.3](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3)

---

## v0.4.2.1 (24/11/2026)

Corrige la degradación breve del audio tras cambiar de voz en directo.

[GitHub: v0.4.2.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2.1)

---

## v0.4.2 (24/11/2026)

Prepara la nueva voz en segundo plano y cambia en el bloque siguiente. La puerta de ruido común se aplica después de Hushwire o RNNoise. También cambian los filtros de entrada y la gestión de picos.

[GitHub: v0.4.2](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2)

---

## v0.4.1 (22/11/2026)

Mueve la puerta de ruido a **Audio**, habilita la salida ASIO mono y corrige el Markdown del actualizador.

[GitHub: v0.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.1)

---

## v0.4.0 (22/11/2026)

Añade bloques de 10 ms, un umbral de tono opcional, una puerta de ruido más suave y una lectura de latencia corregida. No requiere volver a entrenar.

[GitHub: v0.4.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.0)

---

## v0.3.3.1 (21/11/2026)

- **Soporte para GPUs NVIDIA antiguas:** Añadido soporte para tarjetas NVIDIA anteriores excluidas de CUDA 13 (series GeForce GTX 900/10, TITAN X/Xp/V, Quadro M/P) usando la compilación PyTorch CUDA 12.6 (`cuda-pascal` / `run-realtime-gtx10.bat` / `run-training-gtx10.bat`).

---

## v0.3.3 (21/11/2026)

- **Estabilidad en tiempo real:** Mejoras de rendimiento para que el periodo glotal no supere el periodo causal (`10 ms`) causando degradación (no requiere reconstruir modelos).
- **Arreglos en Windows y actualizador:** Corregida la transparencia en Windows y un fallo por el que tras actualizar la app podía intentar usar el motor antiguo.

---

## v0.3.2 (20/11/2026)

- Lanzamiento menor que mejora la calidad de sonido general tanto en entrenamiento como en inferencia en tiempo real.

---

## v0.3.1 (20/11/2026)

### Novedades
- Añadido un **actualizador integrado** dentro de la aplicación. La comprobación automática está activa por defecto y puede desactivarse en la página **About**.

### Correcciones y mejoras
- Corregido un fallo en Windows que podía impedir la detección de las GPUs.
- Mejorado el manejo en tiempo real para voces graves con el fin de mejorar la salida.

---

## v0.3.0 (19/11/2026)

Actualiza el modelo base predeterminado de 100 Hz a **v4 (`causalvc-base-v4-100hz`)** manteniendo 50 ms de latencia de modelo y soporte completo de CUDA Graphs.

- **Risas, suspiros y susurros mejorados:** Sustituido el cambio binario con/sin voz por confianza continua de periodicidad (`0..1`), mezclando armónicos y aire de forma fluida.
- **Acondicionamiento espectral CUDA-Graph y anclaje L2-SP:** Las voces entrenadas con habla tranquila conservan risas y susurros naturales.
- **Rango de pitch ampliado (`32 Hz - 1400 Hz`):** Seguimiento desde vocal fry profundo hasta notas de soprano, aligerando de forma natural los saltos hacia arriba.
- **Silencio limpio y rechazo de clics:** Añadida pérdida dedicada de suelo de silencio que reduce clics de micrófono unos ~33-40 dB incluso con *Ignore background sounds* desactivado.
- **Compatibilidad sin cambios:** Las instalaciones actuales actualizan `weights/causalvc-base/` automáticamente y todas las voces `.cvc` anteriores (50 Hz y 100 Hz) siguen funcionando igual.

---

## v0.2.0 (19/11/2026)

Cambia el modelo base predeterminado y el front-end de streaming de **50 Hz (20 ms)** a **100 Hz (10 ms)**.

- **Menor latencia (`50 ms`):** Basado en `causalvc-base-v3-100hz`, reduce el retardo del modelo de `60 ms` a `50 ms` duplicando la resolución en consonantes rápidas y respiraciones.
- **Sin aliasing armónico ni zumbido:** Corte suave raised-cosine (`exc="bandlimit"`) e interpolación fraccional continua del tono (`smooth_in="p"`).
- **Seguimiento en notas agudas (`350-1000+ Hz`):** Pitch tracker re-destilado (`-3` a `+14` semitonos) y codificador ampliado (EARS + VCTK + LibriTTS-R) para evitar cortes o saltos de octava.
- **Arreglos de entrenamiento y `.cvc`:** Corregido fallo con `--perturb` en un solo archivo, detección automática de ancho de banda (`detect_fmax`) para audios de 16/24 kHz, opción **Random microphone colour** y empaquetado automático de codificadores personalizados en `.cvc` (~46 MB).
- **Streaming CUDA Graph:** Soporte completo de CUDA Graph a 100 Hz hasta bloques de `10 ms` / `20 ms`.

---

## v0.1.1 (17/11/2026)

- **Ventanas precompiladas en los lanzamientos:** Los archivos de Windows (`.zip`) y Linux (`.tar.gz`) ya traen las ventanas listas sin exigir `.NET 10 SDK` ni `Rust` al inicio.
- **Corrección AMD Radeon RX 6000 en Windows:** Corregido el orden de carga de librerías antes de PyTorch para iniciar ROCm (`"The engine is not available"` / error Windows `1114`).
- **Mejoras del lanzador:** Usa siempre el entorno Python instalado por los lanzadores, muestra detalles de Python/PyTorch en errores y respeta `CAUSALVC_GPU`.

---

## v0.1.0 (17/11/2026)

Primer lanzamiento público de **Causal Voice Changer**:
- Cambiador de voz en streaming a 48 kHz con look-ahead de 60 ms.
- **App de entrenamiento** (`run-training.bat` / `run-training.sh`) en `bfloat16`, con cola de trabajos y sin necesidad de cortar silencios manualmente.
- **App en tiempo real** (`run-realtime.bat` / `run-realtime.sh` - WinUI 3 en Windows, COSMIC en Linux) con pitch/Index por voz, Hushwire/RNNoise, **Soften sudden treble**, CUDA Graphs, grabación, entrada de archivo y ASIO en Windows.
- Formato único `.cvc` y soporte para NVIDIA CUDA y AMD ROCm.
- **Nota de licencia:** Modelo base entrenado con EARS, VCTK y LibriTTS-R (uso no comercial por EARS).
