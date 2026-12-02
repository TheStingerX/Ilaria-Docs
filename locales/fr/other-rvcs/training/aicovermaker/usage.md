---
label: "AICoverMaker · Première reprise"
icon: ":musical_note:"
order: 98
permalink: /ilaria-rvc/aicovermaker/usage/
---

# AICoverMaker · Première reprise

## Préparer l’audio et la voix

Le séparateur isole la piste vocale de l’enregistrement, RVC convertit la voix et le résultat est mixé avec l’accompagnement. Choisissez un morceau que vous êtes autorisé à utiliser et commencez par un extrait où la voix principale est claire.

Importez le fichier ou choisissez **Download Music** pour une URL compatible dont vous avez l’autorisation. Déposez le modèle d’inférence dans la zone d’importation ou utilisez **Download Model**. Sélectionnez le checkpoint `.pth` et son fichier `.index` associé s’il existe. Désactivez la récupération par index pour le premier essai.

## Séparer, convertir et écouter

1. Sélectionnez l’audio et la voix cible. Laissez la transposition à **0**, puis ajustez-la par demi-tons si la tessiture de la voix cible le demande.
2. Si la source contient des instruments, utilisez un modèle de séparation et écoutez la voix principale isolée. Si les chœurs restent audibles, retravaillez la piste séparément avant de modifier les réglages RVC.
3. Convertissez et écoutez la voix seule. Vérifiez la note la plus forte et les fins de phrases discrètes, puis écoutez le mixage complet.
4. Enregistrez le résultat et notez le modèle, le séparateur, la transposition et les réglages de l’index. Recommencez en ne modifiant qu’un paramètre à la fois.

## Résoudre les problèmes courants

Si le modèle manque, vérifiez son importation et actualisez la liste si possible. Si vous entendez des instruments ou d’autres voix, réécoutez la piste isolée. Si les notes sautent sur une piste propre, comparez les méthodes d’extraction de la hauteur. **TTA** est une option de séparation qui peut ralentir le traitement. Comparez les résultats sur le même extrait avant de traiter tout le morceau.

[Installation](installation.md) · [Dépôt du projet](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI)
