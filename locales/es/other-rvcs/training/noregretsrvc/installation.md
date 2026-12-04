---
label: "Instalación"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Instalación

NoRegretsRVC Beta 0.3.0 prepara flujos de Applio desde una interfaz web y genera notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Instalación

Instala Node.js 22 o posterior con npm. Ejecuta los comandos desde la carpeta del proyecto. Abre la URL de la terminal y deja el proceso activo.

~~~bash
git clone https://github.com/HunterThatsMe/NoRegretsRVC.git
cd NoRegretsRVC
node --version
npm install
npm run dev
~~~

El repositorio ofrece un notebook Kaggle listo para importar y un flujo Streamlit.

## Comprobar el entorno local

El estudio funciona en el navegador de Windows, macOS o Linux. El entorno de Applio compatible ejecuta el entrenamiento y la conversión. Para verificar los tipos ejecuta `npm run lint`. Usa `npm run build` para compilar la interfaz de producción. Si no arranca, comprueba la versión de Node y la primera línea de error de la terminal. Sigue la guía de Cloud para usar el notebook incluido.

[Uso](usage.md) · [Cloud](cloud.md)
