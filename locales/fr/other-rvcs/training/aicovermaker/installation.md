---
label: "AICoverMaker · Installation"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/aicovermaker/installation/
---

# AICoverMaker · Installation

AICoverMaker est une version dérivée d’Applio réalisée par Eddycrack864 pour créer des reprises par conversion de voix. Ce guide suit la version v1.0.5. Utilisez un enregistrement et un modèle vocal que vous êtes autorisé à utiliser.

## Choisir une installation

1. Dans **Assets**, choisissez le paquet précompilé pour Windows s’il est disponible. L’archive **Source code (zip)** contient le code source. Le lanceur en installe les dépendances.
2. Extrayez l’archive entière dans un dossier accessible en écriture et conservez son arborescence. Si le suffixe de version du dossier source provoque des erreurs de dépendances, renommez-le `rvc-ai-cover-maker-ui`.
3. Démarrez `run.bat` sous Windows. Sous Linux, utilisez le code source et lancez `bash run.sh` depuis le dossier du projet. Attendez la fin de la configuration avant de démarrer une autre instance.
4. Ouvrez l’adresse locale affichée dans le terminal. Laissez le terminal ouvert pendant l’utilisation et arrêtez l’application à la fin.

## Vérifier le lancement

Attendez le chargement complet avant d’importer un gros fichier. Si l’interface ne s’ouvre pas, lisez la première erreur du terminal. Vérifiez l’extraction complète, les droits d’écriture et les téléchargements. Si le navigateur ne se connecte pas, vérifiez l’adresse et le port affichés au lancement ainsi que l’état du serveur.

## Préparer un essai court

Choisissez un court extrait WAV, un checkpoint RVC prêt pour l’inférence et son index associé si vous l’avez. Une fois votre essai de référence concluant, modifiez un seul élément à la fois.

[Version officielle](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI/releases/tag/v1.0.5) · [Créer une reprise](usage.md)
