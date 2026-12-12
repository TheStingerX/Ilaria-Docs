---
label: "Instalación"
icon: ":cd:"
order: 99
permalink: /non-rvc/tts/voicestudio/installation/
---

# VoiceStudio · Instalación

VoiceStudio 0.6.0 vuelve a actualizarse desde el repositorio original. Stories asigna voces a personajes y Dubbing muestra la precisión de los traductores.

[VoiceStudio v0.6.0](https://github.com/debpalash/VoiceStudio/releases/tag/v0.6.0) · [GitHub](https://github.com/debpalash/VoiceStudio)

## Preparación

Elige el instalador de la versión 0.6.0 para tu sistema. Usa EXE x64 en Windows habitual, DMG arm64 en Apple Silicon, y DEB o AppImage en Linux x64. En Windows ARM, el backend x64 puede ejecutarse por emulación. En Mac Intel, comprueba la opción de backend remoto.

## Primera prueba

Tras abrir la aplicación, espera a que se prepare el backend. Descarga en el gestor el motor de tu primer proyecto. Comprueba espacio y conexión, y sintetiza una frase como prueba.

## Comprobación paso a paso

1. Instala el paquete que corresponda a la arquitectura.
2. Abre la app, comprueba el backend, instala un solo motor y genera una frase.
3. Si un acelerador falla, repite con CPU.

## Instalar y comprobar por sistema

En Windows 10 u 11, consulta **Configuración → Sistema → Acerca de → Tipo de sistema**. ARM64 es experimental y puede ejecutar el backend x64 por emulación de CPU. Si quieres verificar la descarga, compara su suma con `SHA256SUMS.txt`. La carpeta de instalación y la caché de modelos pueden estar en unidades distintas.

En Apple Silicon, abre el DMG arm64 y mueve VoiceStudio a **Aplicaciones**. Si macOS impide abrirlo, comprueba el origen y la firma del paquete. En Linux instala el DEB desde su carpeta con `sudo apt install ./package-name.deb` usando el nombre descargado, o marca el AppImage como ejecutable y ábrelo.

Si el inicio se atasca, verifica primero la ventana, después el backend y por último el modelo. Ante un fallo de aceleración prueba un motor compatible con CPU y conserva el primer error. Si funciona, reinicia y repite la síntesis.

[Primera síntesis](first-run.md) · [Modelos y aceleración](engines.md)
