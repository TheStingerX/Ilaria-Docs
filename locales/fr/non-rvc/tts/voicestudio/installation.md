---
label: "Installation"
icon: ":cd:"
order: 99
permalink: /non-rvc/tts/voicestudio/installation/
---

# VoiceStudio · Installation

VoiceStudio 0.6.0 restaure les mises à jour depuis le dépôt original. Stories attribue des voix aux personnages et Dubbing affiche la précision des traducteurs.

[VoiceStudio v0.6.0](https://github.com/debpalash/VoiceStudio/releases/tag/v0.6.0) · [GitHub](https://github.com/debpalash/VoiceStudio)

## Préparation

Choisissez le paquet 0.6.0 adapté au système. Sous Windows x64, prenez l’EXE x64. Sur Apple Silicon, prenez le DMG arm64. Sous Linux x64, choisissez DEB ou AppImage. Sous Windows ARM, le backend x64 peut tourner en émulation. Sur Mac Intel, examinez le backend distant.

## Premier essai

Attendez la préparation du backend. Dans le gestionnaire de modèles, installez le moteur de votre premier essai et vérifiez l’espace disponible. Générez une phrase courte.

## Vérification pas à pas

1. Installez le paquet correspondant à l’architecture.
2. Ouvrez l’application, vérifiez le backend, installez un seul moteur et synthétisez une phrase.
3. En cas d’échec GPU, refaites l’essai sur CPU.

## Vérifier l’installation selon le système

Sous Windows 10 ou 11, ouvrez **Paramètres → Système → Informations système** et vérifiez le type de système. ARM64 est expérimental et peut exécuter le backend x64 en émulation CPU. Pour vérifier le téléchargement, comparez son empreinte avec `SHA256SUMS.txt`. Le programme et le cache des modèles peuvent se trouver sur des disques différents.

Sur Apple Silicon, ouvrez le DMG arm64 et déplacez VoiceStudio dans **Applications**. Si macOS bloque le lancement, vérifiez l’origine et la signature du paquet. Sous Linux, installez le DEB depuis son dossier avec `sudo apt install ./package-name.deb` en utilisant le nom du fichier téléchargé, ou rendez l’AppImage exécutable et lancez-le.

Si le démarrage bloque, vérifiez la fenêtre, puis le backend et enfin le modèle. En cas d’échec de l’accélération, essayez un moteur compatible CPU et conservez la première erreur. Si l’essai réussit, redémarrez et répétez la synthèse.

[Première synthèse](first-run.md) · [Modèles et accélération](engines.md)
