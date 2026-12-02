---
label: "Dépannage"
icon: ":wrench:"
order: 92
permalink: /non-rvc/tts/voicestudio/troubleshooting/
---

# VoiceStudio · Dépannage

[VoiceStudio v0.5.8 · Dépannage](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/install/troubleshooting.md)

## Préparation

Si l’application ne démarre pas, vérifiez le paquet et la première erreur. Pour un modèle manquant, vérifiez le téléchargement et l’espace. Si le GPU échoue, essayez le CPU sur un extrait court.

## Premier essai

Avant de signaler le problème, notez version, système, GPU, moteur et étapes. Retirez les données privées des journaux et sauvegardez les projets avant réinstallation.

## Vérification pas à pas

1. Vérifiez fenêtre, backend, téléchargement, génération puis export.
2. Testez sur CPU et avec un fichier court.
3. Notez version, moteur et première erreur.

## Isoler le problème et préparer un exemple

Si la fenêtre s’ouvre mais que le backend ne répond pas, vérifiez son état et essayez un moteur compatible CPU. Si la génération échoue, utilisez une phrase courte ou un WAV lisible dans une langue prise en charge. Si l’export échoue, vérifiez que le fichier contient des données, ouvrez-le dans un autre lecteur et essayez d’exporter un seul segment.

Indiquez le paquet exact, le résultat attendu, si le CPU fonctionne et si un autre modèle ou un extrait plus court change le résultat. Utilisez un texte de test ou un audio autorisé et relevez la première erreur. Retirez les jetons, chemins personnels et extraits privés des éléments partagés.

[Installation](installation.md) · [Modèles et accélération](engines.md)
