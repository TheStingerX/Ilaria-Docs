---
label: "Installation et premier lancement"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-gif-maker/installation/
---

# Ilaria GIF Maker · Installation et premier lancement

[Conversion, compression et montage](usage.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Gif-Maker/resolve/main/Ilaria-Gif-Maker%20v1.zip?download=true)

Ilaria GIF Maker est une application Windows qui convertit des vidéos en GIF, compresse des GIF et permet de monter des animations.

## Lancer la version portable

1. Téléchargez `Ilaria-Gif-Maker v1.zip` depuis Hugging Face.
2. Extrayez toute l’archive dans un dossier accessible en écriture.
3. Ouvrez `Ilaria Gif Maker.exe`. Le paquet inclut un environnement Python 3.11 isolé, PySide6, Pillow, FFmpeg, FFprobe et Gifsicle.

## Lancer depuis le code source

1. Installez Python 3.11, 3.12 ou 3.13 en 64 bits et téléchargez le code depuis GitHub.
2. Exécutez `App\Setup.cmd`. Le script crée `App\.venv`, installe PySide6 Essentials et Pillow et compile le lanceur si le compilateur C# de Windows est disponible.
3. Ouvrez `Ilaria Gif Maker.exe` à la racine du dépôt ou exécutez `App\Start Ilaria Gif Maker.cmd`.
4. Dans **Advanced Settings** → **Presets & System**, téléchargez ou mettez à jour FFmpeg, FFprobe et Gifsicle si nécessaire. FFprobe lit les caractéristiques du média, FFmpeg le convertit et Gifsicle optimise les GIF.

## Vérifier le premier lancement

Glissez un court MP4 dans la file et cliquez sur **Convert Now**. Vérifiez le cadrage et le mouvement dans l’aperçu du GIF avant de convertir plusieurs fichiers. Si le lanceur est absent après la configuration du code source, utilisez le script de l’étape 3.
