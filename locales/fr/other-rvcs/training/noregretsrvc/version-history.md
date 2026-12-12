---
label: "Historique des versions"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Historique des versions

> **Dernière version** · [Beta 0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.1

**Lightning AI.** Importez le notebook, installez sur CPU si nécessaire, puis passez sur GPU avant d’ouvrir le port 6969. Les fichiers restent disponibles. Arrêt automatique configurable et passage en FP16 sans BF16 natif.

[0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.0

**Train** prépare et entraîne. **Convert** regroupe les échantillons, le TTS et la conversion avec `.pth` et index facultatif. **Models** inclut Voice Blender. **Diagnostics** utilise des mesures et l’écoute. La normalisation de crête à 0,9 est désactivée par défaut. L’index peut être construit séparément.

[0.6.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.0)

## Beta 0.5.0 / 0.4.0

La v0.5.0 a réorganisé la WebUI en cinq onglets, retiré le générateur et Kaggle Inline et fixé Applio 3.7.2 et Gradio 6.33.0. La v0.4.0 a remplacé Streamlit par Gradio et refait le diagnostic.

[0.5.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.5.0) · [0.4.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.4.0)

## Beta 0.3.0

FP16 devient la précision par défaut. Les références à l’écrêtage des gradients disparaissent de l’interface. La normalisation en deux passes vise −23 LUFS avec un plafond de −1,0 dBTP. Le prétraitement, l’extraction et les téléchargements affichent une progression.

L’export de secours conserve la configuration du `.pth`. Les échecs à zéro époque sont détectés. L’interface se reconnecte après actualisation et bloque les redémarrages et mises à jour pendant l’entraînement.

Localtunnel attend Streamlit et les ressources manquantes sont rechargées. L’espace de travail mesure 1060 px, Step 3 se répartit en quatre groupes et les 12 voix sont dans un panneau repliable.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

L’ETA exclut le préchauffage GPU et prend en compte les sauvegardes. Mel multi-échelle (512/1024/2048), EMA 0,999, norme maximale 50 et −23 LUFS sont documentés. Les diagnostics, la préservation des respirations et la recherche FAISS progressent.

Kaggle lit les fichiers GitHub, synchronise les époques et vérifie RMVPE et ContentVec. L’inspecteur lit le checkpoint et affiche la confiance. Proposed Apply propose un décalage vers 155 Hz. Des WAV et voix Edge britanniques, la sélection automatique de l’index et la numérotation des doublons sont ajoutés.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Ajoute EMA, perte Mel multi-échelle (512, 1024 et 2048), écrêtage des gradients et réglage de `nprobe` dans FAISS. Normalisation à −20 LUFS et fréquence par défaut de 32 kHz.

Supprime la parité Applio sur un GPU. Sur deux T4, des lots de 2 et 4 par GPU donnent 4 et 8 effectifs. Corrige l’ETA, le nombre d’époques et les marques de sauvegarde dupliquées. Le chemin reste vide sans données détectées.

[Notes de version · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Première bêta publique et version de base.

[Notes de version · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
