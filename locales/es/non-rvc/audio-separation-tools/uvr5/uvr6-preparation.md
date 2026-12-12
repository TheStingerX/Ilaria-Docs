---
label: "UVR6 (Instalación y uso)"
icon: ":sparkles:"
order: 90
permalink: /non-rvc/uvr5/uvr6-preparation/
description: "Instala Ultimate Vocal Remover 6 en Windows, elige el paquete para tu GPU y separa tu primera pista."
---
# Ultimate Vocal Remover 6 (UVR6) | Instalación y uso

**Ultimate Vocal Remover 6 (UVR6) v6.0.0** se publicó el 11 de diciembre de 2026 para **Windows 10 y 11 de 64 bits**. El proyecto prevé lanzar primero la versión de macOS y después la de Linux. En esos sistemas, consulta la [guía de UVR5](overview.md).

## Elegir e instalar el paquete de Windows

Descarga los archivos para tu GPU desde la [versión oficial de UVR6](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0).

| Hardware | Instalador | Archivos |
| --- | --- | --- |
| NVIDIA GeForce GTX 900 – RTX 40 (o solo CPU) | UVR6 | `UVR_v6.0.0_setup.exe` |
| NVIDIA GeForce RTX 50 | UVR6 for RTX 50 Series | `UVR_v6.0.0_RTX50_setup.exe`<br>`UVR_v6.0.0_RTX50_setup-1.bin` |
| AMD Radeon RX 7000 / RX 9000 | UVR6 for AMD Radeon (ROCm) | `UVR_v6.0.0_AMD_setup.exe`<br>`UVR_v6.0.0_AMD_setup-1.bin`<br>`UVR_v6.0.0_AMD_setup-2.bin` |
| AMD Radeon RX 400 – RX 6000 / Intel Arc | UVR6 DirectML | `UVR_v6.0.0_DirectML_setup.exe` |

1. Verifica la descarga. Windows puede mostrar un aviso de SmartScreen porque los instaladores carecen de firma. Antes de ejecutarlos, compara el SHA-256 de cada archivo con los valores de las [notas oficiales de la versión](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0#checksums-sha-256).
2. Abre el instalador. Si el paquete incluye archivos `.bin`, guarda todos los archivos en la misma carpeta y ejecuta el `.exe`.

Puedes instalar UVR5 y UVR6 en el mismo equipo. Si UVR6 detecta UVR5, al iniciarse por primera vez te ofrece importar sus modelos y ajustes. También puedes hacerlo más tarde con **Bring Over from UVR5** en **Settings Guide > General**.

## Separar tu primera pista

1. Abre **Separation**. Usa **Select Input** para elegir el audio y **Select Output** para indicar la carpeta de destino.
2. En **Choose Model**, usa el modelo incluido **UVR-MDX-NET Inst HQ 5** para separar la voz y el acompañamiento instrumental, o selecciona **Download More Models** para abrir el **Download Center**.
3. Haz clic en **Start Processing**. Al terminar, usa el botón **Play** situado al lado para abrir **Finished Results**, donde puedes escuchar las pistas separadas, silenciarlas o aislarlas, ajustar el volumen y exportar una mezcla.

Si preparas un conjunto de datos para RVC, escucha la voz aislada y comprueba si quedan restos de instrumentos, coros o artefactos. Para la base de una versión, comprueba si quedan voces en la pista instrumental.

## Modelos y otras funciones

- En **Separation**, el modelo determina la arquitectura que se utiliza. Las familias compatibles incluyen BS-Roformer, Mel-Band Roformer, SCNet, Bandit, MDX-Net, VR y Demucs.
- **Ensemble** combina los resultados de varios modelos. Haz clic con el botón derecho en la lista de modelos para ajustar **Model Weights** cuando uses un algoritmo de promedio.
- **Audio Tools** incluye alineación, cambios de duración y tono, y restauración. Para ejecutar separaciones y conjuntos desde un script, consulta la [guía oficial de la CLI](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/COMMAND_LINE.md).

Pulsa **F1** en UVR6 para abrir la ayuda integrada. Consulta la [guía oficial de instalación](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/INSTALLATION.md) y la [guía de resolución de problemas](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/TROUBLESHOOTING.md) para incidencias con la GPU y los registros.
