---
label: "Cloud"
icon: ":cloud:"
order: 97
permalink: /ilaria-rvc/noregretsrvc/cloud/
---

# NoRegretsRVC · Cloud

NoRegretsRVC Beta 0.3.0 prépare des flux Applio via une interface web et génère des notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

Choisissez Localtunnel, Horizon, Ngrok ou Kaggle Inline (No Tunnel). En 0.3.0 Localtunnel attend que Streamlit soit prêt. La confirmation d’IP vient du service gratuit. Horizon et Ngrok ne l’affichent pas.

## Kaggle

Exportez le `.ipynb` et importez-le dans un notebook Kaggle privé. Lisez les cellules. Activez le GPU et internet si nécessaire, commencez par l’installation et vérifiez le dossier de données.

Protégez les identifiants et l’adresse du tunnel. Téléchargez le modèle et ses checkpoints avant de fermer la session.

[Kaggle](https://www.kaggle.com/code)

## Ressources et récupération sur Kaggle

La WebUI détecte les jeux de données dans `/kaggle/input`. Turbo est facultatif. Le contrôle préliminaire vérifie WAV, `.npy` et `filelist.txt`. L’heure estimée utilise l’horloge du navigateur. Vérifiez le `.pth` récupéré et sauvegardez les checkpoints de reprise.

## Dual T4 et lot effectif

La bêta 0.1.0 supprime la parité avec Applio sur un GPU. Sur deux GPU, des lots de 2 ou 4 par GPU donnent 4 ou 8 au total.

Si aucun jeu de données n’est détecté, le chemin reste vide. L’ETA filtre l’échauffement et les sauvegardes. Le moniteur corrige le total d’époques et les marqueurs en double. Les fichiers `.nr_*` quittent `logs/`.

## Planifier les ressources et récupérer les résultats

Si plusieurs jeux de données sont montés, sélectionnez le bon et vérifiez son chemin avant le prétraitement. Le conseiller compare les estimations aux objectifs de 16 Go de VRAM, 20 Go de disque et 12 heures. Consultez les quotas et la durée réels dans Kaggle. Si une cellule échoue, vérifiez sa première erreur et le chemin, puis reprenez à cette étape.

**Lossless Turbo Training** est activé par défaut. Le projet décrit des changements dans le regroupement des opérations AdamW, cuDNN, le chargement, DDP, le cache, les journaux et les sauvegardes. Mesurez les résultats de votre session. Si les poids finaux manquent, l’environnement tente de les exporter via `extract_model`. Ouvrez le fichier et gardez séparément les points de reprise.

L’ETA lisse les durées des époques et utilise l’horloge du navigateur. La précision affichée est une estimation. Exportez les fichiers avant de mettre à jour et de redémarrer la WebUI. `NR_BUILD_REV` empêche un retour accidentel à une révision antérieure.

[Installation](installation.md) · [Utilisation](usage.md)
