---
label: "GPT-SoVITS"
icon: ":studio_microphone:"
order: 97
permalink: /non-rvc/tts/gpt-sovits/
---

# GPT-SoVITS

## 1. Choisir un parcours

GPT-SoVITS synthétise un texte à partir d’une voix de référence. Commencez par l’**inférence zero-shot** avec un enregistrement, sa transcription et une nouvelle phrase. Si vous avez besoin d’une voix plus régulière d’un texte à l’autre, essayez l’**entraînement d’adaptation** à partir de plusieurs extraits annotés. Utilisez des voix et des enregistrements autorisés.

GPT prédit une représentation de la parole et SoVITS la convertit en signal audio. Utilisez les poids de base GPT et SoVITS de la même famille, par exemple v2, v3, v4 ou v2Pro selon votre version.

## 2. Installer et ouvrir la WebUI

### Paquet intégré pour Windows

1. Dans **Installation** du [dépôt officiel](https://github.com/RVC-Boss/GPT-SoVITS), choisissez le paquet adapté à votre système et à la famille de modèles.
2. Extrayez l’archive complète dans un dossier accessible en écriture, par exemple `C:\AI\GPT-SoVITS`. Conservez l’arborescence des modèles et de l’environnement inclus.
3. Lancez `go-webui.bat` s’il est fourni. Si le paquet utilise un autre lanceur, suivez son README et lancez le fichier fourni.
4. Ouvrez l’adresse locale affichée et laissez le terminal ouvert. Si la page ne répond pas, vérifiez que le processus tourne et que l’adresse correspond au lancement en cours.

### Installation depuis le code source

Créez un environnement Conda isolé avec Python 3.10. L’installeur PowerShell de Windows documente CUDA et CPU. Linux documente aussi ROCm, tandis que macOS propose MPS et CPU. Choisissez une option compatible avec le système, le pilote et la version. Sur CPU, essayez d’abord une phrase courte.

Suivez les instructions de la version pour FFmpeg et les ressources des modèles. Pour une installation manuelle, placez les poids de base sous `GPT_SoVITS/pretrained_models` avec leurs sous-dossiers. Ajoutez les ressources de transcription, de séparation ou de traitement du chinois selon vos besoins. Lancez `python webui.py` depuis la racine du projet après l’installation.

#### Exemple sous Linux avec CUDA 12.8

Depuis le dossier du code source, utilisez cet exemple avec un pilote NVIDIA compatible et un installeur proposant `CU128`. Pour AMD ou CPU, suivez les options de votre version.

~~~bash
conda create -n GPTSoVits python=3.10
conda activate GPTSoVits
bash install.sh --device CU128 --source HF
python webui.py
~~~

## 3. Générer une première phrase

1. Dans **1C-inference**, lancez l’interface TTS. Si vous avez entraîné vos propres poids, actualisez d’abord la liste.
2. Sélectionnez les poids de base GPT et SoVITS de la même famille. Pour l’essai, gardez la même version et la même voix.
3. Prenez un extrait propre, sans musique, avec une personne qui prononce une phrase entière. L’ancienne interface décrite par AI Hub demande **3 à 10 secondes**. Suivez la durée affichée par votre version.
4. Renseignez la transcription exacte et sa langue. Saisissez le texte à synthétiser et sa langue dans les champs distincts.
5. Générez une phrase courte avec les réglages par défaut et vérifiez que le modèle prend en charge sa langue. Le README cite notamment le chinois, le cantonais, l’anglais, le japonais et le coréen.
6. Écoutez et enregistrez l’audio. Vérifiez les premiers et derniers mots, les pauses et la prononciation. Contrôlez les deux langues et la transcription avant de modifier les réglages avancés.

### Éviter les omissions et répétitions dans un texte long

Segmentez le texte aux limites des phrases ou paragraphes. Testez un paragraphe en gardant la même référence, les mêmes poids et les mêmes réglages pour chaque segment. Si le résultat semble plat ou précipité, comparez la même phrase avec une référence qui adopte le rythme voulu. Ajustez la vitesse ou l’échantillonnage un réglage à la fois.

## 4. Préparer les données d’adaptation

### Sélectionner et découper les enregistrements

Choisissez une seule voix sans musique, voix superposées, saturation ni silences prolongés. Mettez des phrases de test de côté. Rangez les originaux, les extraits et les transcriptions dans des dossiers séparés. Dans **Audio Slicer**, utilisez un dossier de sortie distinct et vérifiez un petit échantillon avant le découpage complet. Gardez les phrases que vous pouvez transcrire précisément.

### Transcrire et relire

Dans la transcription automatique par lots (ASR), choisissez le dossier des extraits et un moteur adapté à la langue. Le dépôt documente Faster-Whisper pour l’anglais ou le japonais et un autre procédé pour le chinois. Repérez le fichier `.list` dans le dossier de sortie et ouvrez-le dans l’éditeur d’annotations. Corrigez le texte, la langue et la ponctuation. Enregistrez et rouvrez un extrait pour vérifier. Pour créer la liste manuellement, renseignez quatre champs séparés par des barres verticales et utilisez des chemins accessibles à la WebUI.

~~~text
audio/clip01.wav|speaker01|en|This is the first recording.
~~~

## 5. Formater et entraîner

### Formater le jeu de données

Dans **1A-Dataset formatting**, indiquez un nom d’expérience unique, la famille, le `.list` relu et le dossier des extraits s’il est demandé. Exécutez les étapes ou l’action groupée si elle existe. Vérifiez le journal et les fichiers générés avant l’entraînement.

### Entraîner SoVITS puis GPT

Dans **1B-Fine-tuned training**, vérifiez l’expérience, la famille et les poids de base. Lancez SoVITS avec les valeurs par défaut. Avec un seul GPU, attendez que SoVITS enregistre un checkpoint, puis entraînez GPT avec la même expérience et sauvegardez des checkpoints intermédiaires si possible. La taille du lot détermine le nombre d’exemples traités simultanément et la consommation de mémoire. Les époques déterminent le nombre de passages sur les données. Réduisez d’abord le lot en cas de mémoire insuffisante. Laissez DPO désactivé pour ce premier essai. Comparez les checkpoints avec les mêmes références et phrases de test. Écoutez les omissions, les répétitions, la stabilité de la voix et les pauses.

### Charger et sauvegarder la voix

Actualisez les chemins d’inférence. Sélectionnez le checkpoint GPT, généralement `.ckpt`, et les poids SoVITS correspondants, généralement `.pth`. Conservez les deux fichiers avec la version, les réglages, le `.list` relu et une courte référence. Si vous déplacez les données, corrigez les chemins avant de reformater.

## 6. Dépannage

| Symptôme | Premier contrôle | Action |
| --- | --- | --- |
| Le navigateur ne se connecte pas | Processus et adresse affichée | Relancez avec le lanceur fourni et ouvrez l’adresse actuelle. |
| FFmpeg ou ressources de base manquantes | Première erreur et famille | Installez la dépendance indiquée pour la version et gardez l’arborescence. |
| Sortie ASR vide | Extraits et langue ASR | Essayez un extrait lisible, puis vérifiez le dossier d’entrée. |
| Le formatage ignore des fichiers | Chemins et quatre champs du `.list` | Corrigez les chemins et les annotations, puis relancez le formatage. |
| Poids adaptés introuvables | Checkpoints et sélecteurs | Vérifiez les deux fichiers et actualisez les chemins. |
| Mots manquants ou répétés | Transcription et segmentation | Testez une phrase courte, vérifiez les deux langues et divisez le texte. |
| VRAM insuffisante | Étape en échec et taille du lot | Fermez les autres tâches GPU, réduisez le lot et lancez les étapes à la suite. |


[GitHub · RVC-Boss](https://github.com/RVC-Boss/GPT-SoVITS)
