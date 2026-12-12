---
label: "Doublage vidéo"
icon: ":movie_camera:"
order: 95
permalink: /non-rvc/tts/voicestudio/dubbing/
---

# VoiceStudio · Doublage vidéo

VoiceStudio 0.6.0 restaure les mises à jour depuis le dépôt original. Stories attribue des voix aux personnages et Dubbing affiche la précision des traducteurs.

[VoiceStudio v0.6.0 · Doublage vidéo](https://github.com/debpalash/VoiceStudio/blob/v0.6.0/docs/dubbing/multi-speaker-guide.md)

## Préparation

Importez un extrait court, préparez la source et choisissez les langues. Corrigez la transcription et sa traduction. Vérifiez les attributions des intervenants et leurs voix.

## Premier essai

Générez quelques répliques, écoutez sur la timeline et raccourcissez les lignes trop longues. Un SRT importé peut remplacer les segments. Vérifiez le volume et les sous-titres avant l’export.

## Vérification pas à pas

1. Testez un extrait à deux répliques.
2. Corrigez transcription et traduction, puis vérifiez chaque intervenant.
3. Ajustez les lignes longues et vérifiez chevauchements et sous-titres.
4. Ouvrez l’export ailleurs.

## Vérifier la piste de montage et exporter

Conservez une copie de la vidéo originale. Choisissez les langues source et cible avant la génération. Réattribuez les répliques mal identifiées et vérifiez la voix de chaque intervenant ainsi que les réglages propres à une réplique. Écoutez d’abord un extrait à deux répliques. Vérifiez silences, chevauchements et volume du fond.

Si une réplique dépasse son créneau, raccourcissez la traduction en préservant le sens, puis régénérez-la et écoutez les répliques voisines. Un `.srt` importé après la préparation de la source remplace le texte et les repères temporels actuels. Relisez les sous-titres incrustés avant l’export. Dans un autre lecteur, écoutez le début, la fin et un changement d’intervenant.

[Première synthèse](first-run.md) · [Dépannage](troubleshooting.md)
