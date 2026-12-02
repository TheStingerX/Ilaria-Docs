---
label: "Installation"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installation

Ilaria Image Upscaler v1 est une application pour Windows 64 bits qui agrandit les photos, les images d’anime et les illustrations sur votre PC.

## Installer le paquet officiel

1. Téléchargez le [ZIP officiel v1 sur Hugging Face](https://huggingface.co/TheStinger/Ilaria-Image-Upscaler/resolve/main/Ilaria%20Image%20Upscaler%20v1.zip?download=true) et extrayez-le dans un dossier local accessible en écriture. Laissez `Ilaria Image Upscaler.exe` à côté du dossier `App`. GitHub héberge le code source et les [notes de version v1](https://github.com/TheStingerX/Ilaria-Image-Upscaler/releases/tag/v1).
2. Installez **Python 3.10 ou 3.11 en 64 bits** et ajoutez la commande `python` au PATH. L’archive v1 ne contient pas Python.
3. Ouvrez `Ilaria Image Upscaler.exe`. En l’absence d’un environnement d’application ou d’un environnement d’exécution portable, le lanceur appelle `App/Setup.cmd` pour créer `App/.venv` et installer les dépendances. Une connexion Internet est nécessaire pendant cette étape.
4. Si la fenêtre ne s’ouvre pas, exécutez directement `App/Setup.cmd` pour voir les erreurs éventuelles. Vérifiez la version avec `python --version`, terminez l’installation et relancez l’EXE.

## Appareil et poids des modèles

Commencez par **Auto** ou **CPU**. Les profils Real-ESRGAN et RealESRNet compatibles peuvent utiliser **GPU (CUDA)** avec un GPU NVIDIA compatible, un pilote adapté et une version de PyTorch prenant en charge CUDA. Pour utiliser CUDA avec l’environnement créé lors de l’installation, installez une version adaptée de PyTorch dans `App/.venv`. Si vous disposez de l’environnement d’exécution portable décrit dans le [README du projet](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/README.md), le lanceur le détecte à l’emplacement `App/runtime/pythonw.exe`. Cet environnement utilise Python 3.10 et PyTorch avec CUDA 12.8.

Choisissez un profil et cliquez sur **Download checkpoint**. Les poids sont stockés dans `App/checkpoints`. Un autre profil, une modification de **Denoise** dans **Photos** ou l’activation de la restauration de visages peut nécessiter des fichiers supplémentaires. Une fois les poids choisis téléchargés, vous pouvez traiter vos images hors ligne.

[Guide d’utilisation](usage.md) · [Projet sur GitHub](https://github.com/TheStingerX/Ilaria-Image-Upscaler) · [Script d’installation](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/App/Setup.cmd)
