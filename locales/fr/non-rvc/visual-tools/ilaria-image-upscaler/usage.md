---
label: "Utiliser Ilaria Image Studio"
icon: ":mag:"
order: 97
permalink: /non-rvc/ilaria-image-upscaler/usage/
---

# Utiliser Ilaria Image Studio

## Ouvrir et améliorer une image

1. Cliquez sur **Open image…** ou faites glisser une image dans la fenêtre. Vous pouvez ouvrir des fichiers PNG, JPEG, WebP, BMP et TIFF.
2. Sélectionnez **Model profile**, **Scale** et **Output format**. Si **Download checkpoint** s’affiche, téléchargez les poids avant de cliquer sur **Enhance image**.
3. Déplacez le séparateur dans **Preview** pour comparer l’original au résultat. Examinez les textures, les contours et les visages.
4. Cliquez sur **Save…**, choisissez une destination et enregistrez en PNG, JPEG ou WebP. L’aperçu est temporaire. Si vous modifiez les réglages ou le format de sortie, cliquez de nouveau sur **Enhance image** pour obtenir le résultat correspondant.

## Choisir un modèle et un facteur d’agrandissement

| Image ou objectif | Profil et réglages |
| --- | --- |
| Photos | Commencez par **Photos**. Réglez **Denoise** et comparez l’effet sur le grain et les détails fins. |
| Anime, dessins animés et dessins au trait | Essayez **Anime / Cartoons** ou **RealESRGAN_x4plus_anime_6B**, puis vérifiez les traits fins et les aplats de couleur. |
| Facteur fixe sur CPU | **FSRCNN**, **FSRCNN-small** et **ESPCN** proposent des profils distincts en 2×, 3× et 4×. **LapSRN** propose 2×, 4× et 8×. |
| Visages | Activez **Restore faces (GFPGAN 1.3)**, téléchargez les poids supplémentaires si nécessaire, puis vérifiez les détails des visages dans l’aperçu. |

Les profils Real-ESRGAN et RealESRNet proposent des facteurs de sortie de 1× à 6×. Avec 1×, les dimensions en pixels restent identiques. Les modèles à facteur fixe sont exécutés sur le CPU et désactivent le sélecteur d’appareil. Si CUDA échoue ou manque de mémoire, essayez **CPU**, une image plus petite ou un facteur inférieur.

## Comparer les modèles et restaurer des images

Ouvrez **Compare models** pour comparer les modèles d’agrandissement et de colorisation. Vous pouvez télécharger les poids manquants depuis cette fenêtre. Pour restaurer des visages, utilisez GFPGAN ou CodeFormer. Pour des images en noir et blanc, choisissez un modèle de colorisation comme DeOldify Stable ou DDColor.

[Installation et poids](installation.md) · [Code de l’interface](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio.py) · [Profils des modèles](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio_engine.py)
