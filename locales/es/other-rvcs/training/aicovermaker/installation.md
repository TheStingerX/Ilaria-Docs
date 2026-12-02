---
label: "AICoverMaker · Instalación"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/aicovermaker/installation/
---

# AICoverMaker · Instalación

AICoverMaker es una variante de Applio de Eddycrack864 para crear versiones de canciones mediante conversión de voz. Esta guía se basa en la versión v1.0.5. Usa una grabación y un modelo de voz que tengas permiso para utilizar.

## Elige el método de instalación

1. Abre la sección **Assets** de la versión. En Windows, usa el paquete precompilado si está disponible. **Source code (zip)** contiene el código fuente y necesita que el lanzador instale las dependencias.
2. Extrae todo el paquete en una carpeta con permisos de escritura y conserva su estructura interna. Si el nombre de la carpeta del código fuente incluye la versión y causa errores de dependencias, cámbialo a `rvc-ai-cover-maker-ui`.
3. En Windows, ejecuta `run.bat`. En Linux, usa el código fuente y ejecuta `bash run.sh` desde la carpeta del proyecto. Espera a que termine la configuración inicial antes de iniciar otra instancia.
4. Abre la dirección local que aparece en la consola. Mantén la consola abierta mientras trabajas y detén la aplicación al terminar.

## Comprueba el primer inicio

Espera a que la interfaz termine de cargar antes de importar un archivo grande. Si no se abre, lee el primer error de la consola. Comprueba que has extraído todo el paquete, que puedes escribir en la carpeta y que las descargas se completan. Si el navegador no se conecta, verifica la dirección y el puerto que muestra la instancia actual. El servidor debe estar en ejecución para que se abra la interfaz.

## Prepara una prueba breve

Elige un fragmento WAV corto, un checkpoint RVC listo para inferencia y su índice correspondiente si lo tienes. Mantén fijos el modelo, la grabación y los ajustes hasta conseguir un resultado que sirva de referencia.

[Versión oficial](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI/releases/tag/v1.0.5) · [Crea tu primera versión](usage.md)
