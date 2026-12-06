---
label: "Inférence unique et par lots"
icon: ":studio_microphone:"
order: 97
permalink: /ilaria-rvc/inference/
description: "Ouvrez Single Inference, choisissez une voix et chargez un clip court et sec. Réglez Pitch et Index Ratio sur zéro."
---
# Inférence unique et par lots

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · **Use microphone** permet d’enregistrer dans Single et Batch Inference. Sélectionnez une entrée, enregistrez puis arrêtez pour charger le clip. Batch ajoute chaque clip à la liste. **Refresh devices** conserve l’entrée si elle est disponible. La version installée s’affiche au démarrage.

> **[Ilaria RVC 2.5.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v2.5.0)** · RefineGAN prend en charge l’entraînement et l’inférence à 32, 40 et 44,1 kHz avec RVC v2 et Pitch Guidance. L’application génère automatiquement l’audio silencieux à 44,1 kHz. Choisissez **None** pour entraîner à partir de zéro si les poids utilisent une autre architecture, comme pour les paires testées KLM 5 (40 kHz) et VCTK (44,1 kHz).

[Télécharger Ilaria RVC 3.0.0 pour Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

[Commandes d’inférence](inference-buttons.md)

## Établir une référence

Ouvrez **Single Inference**, choisissez une voix et chargez un clip court et sec. Réglez **Pitch** et **Index Ratio** sur zéro. Utilisez l'intégrateur attendu par le modèle, commencez par RMVPE et laissez les effets facultatifs désactivés. Enregistrez un WAV et comparez-le avec votre entrée avec un volume sonore correspondant.

## Réglez des passes séparées

Si un index correspondant est disponible, augmentez la récupération par petits incréments. Écoutez le caractère de la voix plus clair et un éventuel assourdissement. Réduisez **Protect** pour donner aux consonnes et aux respirations plus de protection lors de la conversion guidée par la tonalité. L'effet dépend de la récupération, qui ne contribue qu'au-dessus de zéro. Comparez les paramètres de hauteur séparément.

## Traiter plusieurs fichiers

Dans **Batch Inference**, regroupez les enregistrements par modèle et paramètre de hauteur. Utilisez un dossier de destination distinct. Exécutez d’abord un clip représentatif, puis vérifiez le journal du lot et écoutez le résultat de chaque groupe.
