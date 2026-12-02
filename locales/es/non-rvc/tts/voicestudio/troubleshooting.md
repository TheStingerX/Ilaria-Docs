---
label: "Solución de problemas"
icon: ":wrench:"
order: 92
permalink: /non-rvc/tts/voicestudio/troubleshooting/
---

# VoiceStudio · Solución de problemas

[VoiceStudio v0.5.8 · Solución de problemas](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/install/troubleshooting.md)

## Preparación

Si la app no abre, comprueba sistema, arquitectura y primer error. Si faltan pesos, revisa espacio y descarga. Si falla la aceleración, repite con CPU y un fragmento corto.

## Primera prueba

Para informar de un fallo, anota versión, sistema, GPU, motor y paso exacto. Quita datos privados del registro y haz una copia de los proyectos antes de reinstalar.

## Comprobación paso a paso

1. Comprueba en orden ventana, backend, descarga del modelo, generación y exportación.
2. Prueba CPU y archivos breves.
3. Anota la versión, motor y primera línea del error.

## Aislar el fallo y preparar un ejemplo

Si la ventana abre pero el backend no responde, comprueba el estado y prueba un motor compatible con CPU. Si la generación falla, usa una frase breve o un WAV reproducible con un idioma compatible. Si falla la exportación, comprueba que el resultado tenga contenido, ábrelo en otro reproductor e intenta exportar un solo segmento.

Indica el instalador exacto, el resultado esperado, si CPU funciona y si otro modelo o un clip más corto cambia el resultado. Comparte texto de prueba o audio autorizado y conserva el primer error. Elimina tokens, rutas personales y clips privados del material compartido.

[Instalación](installation.md) · [Modelos y aceleración](engines.md)
