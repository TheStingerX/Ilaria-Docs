---
label: "Installation"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Installation

NoRegretsRVC Beta 0.6.1 · Applio 3.7.2 · Gradio 6.33.0

**Kaggle.** Importez le notebook officiel, activez Internet et un GPU, puis lancez Setup et Launch. Gradio Share est le choix par défaut. Gardez le lien privé.

**Lightning AI.** Importez le notebook, installez sur CPU si nécessaire, puis passez sur GPU avant d’ouvrir le port 6969. Les fichiers restent disponibles. Arrêt automatique configurable et passage en FP16 sans BF16 natif.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Installation

Installez Node.js 22 ou plus récent avec npm. Exécutez les commandes dans le dossier du projet. Ouvrez l’adresse du terminal et laissez le processus ouvert.

~~~bash
git clone https://github.com/HunterThatsMe/NoRegretsRVC.git
cd NoRegretsRVC
node --version
npm install
npm run dev
~~~


## Vérifier l’environnement local

Le studio s’ouvre dans le navigateur sous Windows, macOS ou Linux. Un environnement Applio compatible exécute l’entraînement et la conversion. Lancez `npm run lint` pour vérifier les types et `npm run build` pour compiler l’interface de production. Si le démarrage échoue, vérifiez la version de Node et la première erreur du terminal. Suivez le guide Cloud pour utiliser le notebook fourni.

[Utilisation](usage.md) · [Cloud](cloud.md)
