---
label: "Listes et dépannage"
icon: ":headphones:"
order: 97
permalink: /non-rvc/ilaria-yt-dlp/playlists/
---

# Ilaria YT-DLP · Listes et dépannage

La v3 ajoute des préréglages Twitch pour VOD et directs, l’export facultatif du chat et une analyse distincte des clips et archives. Téléchargez uniquement les contenus autorisés.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Présentation](overview.md) · [Formats et audio](formats.md) · [Listes et dépannage](playlists.md)

## Smart Auto dans la V2

Un lien vidéo contenant un paramètre de liste ou de Mix reste un téléchargement individuel. Un lien consacré à une liste peut traiter tous ses titres. Vérifiez la plage et simulez avant un traitement par lot.

## Trouver l’erreur

Consultez **Log & History**. Si les flux manquent, attendez l’analyse ou vérifiez yt-dlp et Deno. Si le fichier final manque, vérifiez FFmpeg, le dossier et l’espace libre. Mettez yt-dlp à jour depuis **Advanced & CLI**.

## Limiter le lot et lire le journal

Smart Auto peut ajouter toute la collection depuis un lien direct vers un album, un ensemble ou une chaîne. Vérifiez la plage, essayez un petit lot et envisagez une archive des téléchargements pour éviter les doublons. Utilisez **Simulate** pour contrôler la sélection. En cas d’échec, cherchez la première erreur. Si les flux manquent, vérifiez le moteur JavaScript sélectionné. Si le fichier final manque, examinez le traitement FFmpeg.
