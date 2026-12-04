---
label: "Utilisation"
icon: ":control_knobs:"
order: 98
permalink: /ilaria-rvc/noregretsrvc/usage/
---

# NoRegretsRVC · Utilisation

NoRegretsRVC Beta 0.3.0 prépare des flux Applio via une interface web et génère des notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Utilisation

Créez un projet et choisissez fréquence, vocodeur, extracteur de hauteur, encodeur, lot et époques. Vérifiez leur compatibilité avec les poids de départ. L’estimation VRAM est indicative.

L’interface prépare les réglages. Faites l’entraînement ou la conversion dans un environnement Applio compatible.

## Entraînement et outils

Training propose quatre étapes: configuration, préparation des données, extraction de caractéristiques et entraînement. Kaggle ajoute l’export `.pth` et `.index`. Samples propose les files d’attente, réglages par clip, transposition, nettoyage dans le navigateur et six extraits à 32 kHz. Models gère les préentraînements, Voice Blender fusionne les voix et TTS utilise Edge. Vérifiez à l’écoute les suggestions de checkpoints de Diagnostics.

## Entraînement et diagnostic en 0.3.0

FP16 devient la précision par défaut. Les références à l’écrêtage des gradients disparaissent de l’interface. La normalisation en deux passes vise −23 LUFS avec un plafond de −1,0 dBTP. Le prétraitement, l’extraction et les téléchargements affichent une progression.

L’export de secours conserve la configuration du `.pth`. Les échecs à zéro époque sont détectés. L’interface se reconnecte après actualisation et bloque les redémarrages et mises à jour pendant l’entraînement.

Localtunnel attend Streamlit et les ressources manquantes sont rechargées. L’espace de travail mesure 1060 px, Step 3 se répartit en quatre groupes et les 12 voix sont dans un panneau repliable.

Kaggle lit les fichiers GitHub, synchronise les époques et vérifie RMVPE et ContentVec. L’inspecteur lit le checkpoint et affiche la confiance. Proposed Apply propose un décalage vers 155 Hz. Des WAV et voix Edge britanniques, la sélection automatique de l’index et la numérotation des doublons sont ajoutés.

Le redémarrage s’appelle **Restart NoRegretsRVC**. Les champs numériques synchronisent les curseurs et les noms précédents ne sont plus suggérés.

## Configurer et lancer l’entraînement

Dans **Model Settings**, choisissez le nom, 32, 40 ou 48 kHz, le vocodeur et le GPU. Dans **Prepare Dataset**, choisissez le dossier et lancez le prétraitement. Dans **Extract Features**, sélectionnez l’extracteur et l’encodeur. Dans **Train Model**, vérifiez lot, époques, fréquence de sauvegarde et algorithme d’index. Sur Kaggle, **Export Model** télécharge le `.pth` et le `.index` facultatif. Reprenez avec des checkpoints compatibles. Les réglages locaux restent liés au navigateur et à l’adresse. Vérifiez le tunnel et la sauvegarde à l’export.

## Essayer les extraits et les modèles

**Samples** accepte WAV, MP3, FLAC, OGG et M4A. Appliquez les réglages partagés ou adaptez-les par extrait. Commencez à 0, sur une plage de −32 à +32 demi-tons. Essayez les six extraits parlés sans effets à 32 kHz. Le nettoyage propose un passe-haut de 65 à 95 Hz et une expansion douce du bruit de 1 à 30 dB, avec export WAV PCM-16. Comparez les fichiers et vérifiez la commande `core.py` dans l’aperçu.

**Models** prépare les poids de départ via le Boot Manifest avec une URL Hugging Face ou Pixeldrain. Vérifiez la paire avant d’activer **Custom Pretrains**. Legacy Core 1.5 V2 existe à 32 kHz. Voice Blender guide le choix, le mélange et l’export. TTS applique RVC aux voix Microsoft Edge en ligne avec réglages de hauteur, débit, index et protection des consonnes.

## Lire les diagnostics

**Diagnostics** lit les données Kaggle en direct ou les fichiers `.ipynb`, `.log` et `.txt`. Examinez perte Mel, divergence KL, correspondance des caractéristiques, équilibre du discriminateur et stabilité des gradients. Comparez les checkpoints avec le même son. Settings utilise FP32 par défaut et propose RMVPE `true_pitch` et `fold` avec un plafond F0 de 1000 à 2000 Hz. L’interface comprend dix langues, dont l’arabe de droite à gauche.

[Installation](installation.md) · [Cloud](cloud.md)
