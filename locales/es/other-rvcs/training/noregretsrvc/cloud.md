---
label: "Cloud"
icon: ":cloud:"
order: 97
permalink: /ilaria-rvc/noregretsrvc/cloud/
---

# NoRegretsRVC · Cloud

NoRegretsRVC Beta 0.3.0 prepara flujos de Applio desde una interfaz web y genera notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

Elige Localtunnel, Horizon, Ngrok o Kaggle Inline (No Tunnel). En 0.3.0 Localtunnel espera a Streamlit. Su confirmación de IP pertenece al servicio gratuito. Horizon y Ngrok no la muestran.

## Kaggle

Exporta el `.ipynb` e impórtalo en un notebook privado de Kaggle. Revisa las celdas. Activa GPU e internet si hay descargas, ejecuta primero la instalación y confirma la ruta de los datos.

Protege las credenciales y el enlace del túnel. Descarga el modelo y cualquier checkpoint antes de detener la sesión.

[Kaggle](https://www.kaggle.com/code)

## Recursos y recuperación en Kaggle

La WebUI detecta datasets en `/kaggle/input`. Turbo es opcional. La comprobación previa busca WAV, `.npy` y `filelist.txt`. El tiempo estimado usa el reloj del navegador. Verifica el `.pth` recuperado y guarda los checkpoints de reanudación.

## Dual T4 y lote efectivo

La beta 0.1.0 elimina la paridad con Applio en una GPU. Con dos GPU, los lotes de 2 y 4 por GPU equivalen a 4 y 8 efectivos.

Si no se detecta un conjunto de datos, la ruta queda vacía. La ETA filtra calentamiento y guardado. El monitor corrige el total de épocas y las marcas duplicadas. Los archivos `.nr_*` salen de `logs/`.

## Planificar el uso de recursos y recuperar resultados

Si hay varios conjuntos de datos montados, elige el correcto y comprueba su ruta antes de preparar el audio. El asesor compara estimaciones con objetivos de 16 GB de VRAM, 20 GB de disco y 12 horas. Comprueba en Kaggle la cuota y la duración reales. Si falla una celda, revisa su primer error y la ruta y repite desde esa etapa.

**Lossless Turbo Training** está activado de forma predeterminada. El proyecto describe cambios en el procesamiento de lotes de AdamW, cuDNN, carga de datos, DDP, caché, registros y guardado. Mide los resultados de tu propia sesión. Si faltan los pesos finales, el entorno intenta exportarlos mediante `extract_model`. Abre el resultado y conserva por separado los checkpoints de reanudación.

La ETA suaviza los tiempos por época y usa el reloj del navegador. La precisión mostrada es una estimación. Exporta tus archivos antes de actualizar la WebUI y reiniciar. `NR_BUILD_REV` impide regresar por error a una revisión anterior.

[Instalación](installation.md) · [Uso](usage.md)
