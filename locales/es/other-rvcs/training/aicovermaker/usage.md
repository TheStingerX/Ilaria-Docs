---
label: "AICoverMaker · Primera versión"
icon: ":musical_note:"
order: 98
permalink: /ilaria-rvc/aicovermaker/usage/
---

# AICoverMaker · Primera versión

## Prepara el audio y la voz

Parte de un audio grabado. El separador extrae la pista vocal, RVC convierte la voz y la salida se mezcla con el acompañamiento. Usa una canción que tengas permiso para utilizar. Para una prueba rápida, elige un fragmento con una voz principal clara.

Carga el archivo de audio o usa **Download Music** con una URL compatible que puedas utilizar. Arrastra un modelo de inferencia a la zona de carga o usa **Download Model**. Selecciona el checkpoint de voz `.pth` y su archivo `.index` si está disponible. Desactiva la búsqueda en el índice para la primera comparación.

## Separa, convierte y escucha

1. Selecciona el audio y la voz de destino en la interfaz de conversión. Deja la transposición en **0** para la primera prueba y luego ajústala en semitonos si la voz necesita otro registro.
2. Usa un modelo de separación vocal si la entrada incluye instrumentos. Escucha la voz principal aislada. Si se cuelan coros, revisa o prepara la pista por separado antes de cambiar los ajustes de RVC.
3. Convierte el audio y escucha primero la voz sola. Reproduce la nota más fuerte y los finales suaves de las frases. Luego escucha la mezcla completa.
4. Guarda el resultado y anota el modelo, el separador, la transposición y los ajustes del índice. Cambia un ajuste cada vez.

## Soluciona problemas habituales

Si no aparece el modelo, revisa la importación y actualiza la lista si la interfaz lo permite. Si se cuelan instrumentos u otras voces, vuelve a escuchar la pista aislada. Si saltan notas con una pista limpia, compara los métodos de extracción del tono por separado. **TTA** es un ajuste opcional de separación que puede tardar más. Pruébalo con el mismo fragmento corto antes de usarlo con toda la canción.

[Instalación](installation.md) · [Repositorio del proyecto](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI)
