---
label: "Modelos y aceleración"
icon: ":package:"
order: 97
permalink: /non-rvc/tts/voicestudio/engines/
---

# VoiceStudio · Modelos y aceleración

[VoiceStudio v0.5.8 · Modelos y aceleración](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/engines/README.md)

## Preparación

Cada tarea usa su propio motor y pesos. Antes de descargar, comprueba idioma, tamaño, licencia y dispositivo compatible. Empieza con el motor que realmente necesitas.

## Primera prueba

CPU sirve como referencia. CUDA es para NVIDIA. ROCm depende de la tarjeta AMD y del motor. Algunos motores GGUF admiten Vulkan y Apple Silicon dispone de Metal. Compara la misma frase al cambiar de dispositivo.

## Comprobación paso a paso

1. Identifica si necesitas TTS o ASR.
2. Comprueba idioma y dispositivo del motor antes de instalar.
3. Compara CPU y GPU con el mismo texto, después de una prueba de calentamiento.

## Elegir el modo y medir el rendimiento

Para una voz de referencia o Voice Design, comprueba que el motor admite ese modo. Un idioma disponible en ASR puede faltar en TTS. Espera a que el gestor indique que el modelo está listo.

Anota el motor y genera una frase de referencia con el dispositivo compatible. Repite con el mismo texto, voz y ajustes cambiando solo el backend. Si falla la GPU, vuelve al backend que funcionaba, guarda el primer error y comprueba la compatibilidad del motor y el controlador antes de descargar otro paquete.

[Primera síntesis](first-run.md) · [Solución de problemas](troubleshooting.md)
