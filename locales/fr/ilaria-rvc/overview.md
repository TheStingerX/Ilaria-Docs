---
label: "Présentation d'Ilaria RVC"
icon: ":sparkling_heart:"
order: 100
permalink: /ilaria-rvc/overview/
description: "Vous pouvez aussi utiliser Ilaria RVC sur Kaggle avec son GPU distant, même si votre ordinateur n’a pas de GPU NVIDIA. Ilaria RVC on Kaggle"
---
# Présentation d'Ilaria RVC

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · Les téléchargements d’embedders et de modèles préentraînés sont dans **Advanced Stuff → Training Downloads**, avec recherche et filtre par fréquence. Les quatre étapes ont des journaux séparés. La navigation, le tableau de bord, le glisser-déposer et le TTS sur petit écran évoluent.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · **Use microphone** permet d’enregistrer dans Single et Batch Inference. Sélectionnez une entrée, enregistrez puis arrêtez pour charger le clip. Batch ajoute chaque clip à la liste. **Refresh devices** conserve l’entrée si elle est disponible. La version installée s’affiche au démarrage. Sur NVIDIA, ouvrez **System → Updates & App → Check for Updates**, installez **3.0.0.1** avec **Download & Restart**, puis recherchez **3.0.1**. Pour NVIDIA ou AMD Preview, fermez l’application et extrayez le ZIP de mise à jour dans le dossier 3.0.0 qui contient `Ilaria RVC.exe`. Remplacez les fichiers et relancez. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · L’application native inclut Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard et System. F11 active le plein écran. Sélectionnez l’index explicitement.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Extrayez le ZIP de 5,14 Go dans un nouveau dossier et lancez `Ilaria RVC.exe`. Pour la WebUI classique, utilisez `app/ILARIA_RVC.bat` ou `app/ILARIA_RVC_LOGS.bat`. Copiez les voix dans `models/`. Le paquet inclut Python 3.10, PyTorch 2.10, CUDA 12.8 et les ressources d’entraînement.

> [Ilaria RVC 3.0.0 AMD Preview](install/amd-preview.md) · [Télécharger AMD Preview 3.0.0 (ZIP · 5,95 Go)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

[Télécharger Ilaria RVC 3.0.0 pour Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

Vous pouvez aussi utiliser Ilaria RVC sur Kaggle avec son GPU distant, même si votre ordinateur n’a pas de GPU NVIDIA. [Ilaria RVC on Kaggle](cloud/kaggle.md)

Ilaria RVC 2.4.2 est une application Windows basée sur RVC WebUI (Mainline - Original RVC). Son interface s'ouvre dans un navigateur, tandis que son moteur fourni fonctionne sur le PC. Le package Windows actuel cible NVIDIA. La version comprend l'inférence, le TTS, la formation de modèles, une bibliothèque de modèles et l'analyse audio.

 | Où | Ce que vous pouvez faire |
| --- | --- |
 | Formation | Importez et vérifiez des ensembles de données, prétraitez, extrayez des fonctionnalités, exécutez ou mettez en file d'attente des expériences, prévisualisez les points de contrôle et créez des index de récupération. |
 | Inférence | Convertissez un clip ou un dossier, générez de la parole, sélectionnez des encodeurs et des extracteurs de hauteur et appliquez un traitement facultatif. |
 | Autre | Importez, téléchargez, inspectez, fusionnez et exportez des modèles. Installez des intégrations et des pré-entraînements en option, analysez l'audio, analysez le matériel et mettez à jour l'application. |
 | Tableau de bord des formations | Suivez les exécutions actives, inspectez les journaux existants, ouvrez TensorBoard et générez un rapport de diagnostic. |
 | Glossaire | Consultez les paramètres et les flux de travail dans l'application. |

Commencez par [installation](install/installation.md), puis suivez [inférence unique et par lots](convert/inference.md), [une expérience de formation](train/training-workflow.md) ou [gestion de modèles](manage/model-library.md). Pour la terminologie courante, ouvrez le [glossaire](../reference/glossary.md).

## Ce qui fonctionne localement

Le lanceur démarre un service local sur le port 6969 par défaut. La conversion de fichiers et la formation utilisent des fichiers de modèle locaux. Le téléchargement de modèles, la mise à jour de l'application et l'utilisation d'Edge TTS nécessitent une connectivité. Pour la génération vocale hors ligne, choisissez une voix Windows installée. Le navigateur est également lié au cycle de vie du service dans cette version. Terminez ou enregistrez en toute sécurité le travail actif avant de fermer le dernier onglet.

[Commandes d’entraînement](train/training-buttons.md) · [Commandes d’inférence](convert/inference-buttons.md) · [Panneaux de Other](manage/other-buttons.md)
