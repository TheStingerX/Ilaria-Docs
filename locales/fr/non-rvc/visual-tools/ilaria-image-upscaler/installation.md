---
label: "Installation"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Installation

Ilaria Image Studio v1 succède à Ilaria Image Upscaler.

## Installation portable sous Windows 64 bits

1. Téléchargez le [ZIP officiel de la v1](https://huggingface.co/TheStinger/Ilaria-Image-Studio/resolve/main/Ilaria%20Image%20Studio%20v1.zip?download=true) et extrayez l’intégralité de l’archive dans un dossier local accessible en écriture.
2. Lancez `Ilaria Image Studio.exe` et laissez-le à côté du dossier `App`.

La version portable inclut Python et PyTorch pour le CPU et NVIDIA CUDA. Il n’est pas nécessaire de les installer séparément. L’application utilise CUDA s’il est disponible, sinon elle utilise le CPU.

## Télécharger les poids des modèles

Sélectionnez un profil et cliquez sur **Download checkpoint** si l’application vous le demande. Le ZIP n’inclut pas les poids : l’application les télécharge dans `App/checkpoints`. Une fois les poids nécessaires téléchargés, vous pouvez travailler hors ligne.

[Guide d’utilisation](usage.md) · [Notes de version](https://github.com/TheStingerX/Ilaria-Image-Studio/releases/tag/v1) · [GitHub](https://github.com/TheStingerX/Ilaria-Image-Studio)
