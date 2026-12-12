---
label: "Formats et audio"
icon: ":mag:"
order: 98
permalink: /non-rvc/ilaria-yt-dlp/formats/
---

# Ilaria YT-DLP · Formats et audio

La v3 ajoute des préréglages Twitch pour VOD et directs, l’export facultatif du chat et une analyse distincte des clips et archives. Téléchargez uniquement les contenus autorisés.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Présentation](overview.md) · [Formats et audio](formats.md) · [Listes et dépannage](playlists.md)

## Lire les détails du flux

Attendez l’analyse complète. `Max:` indique la résolution maximale de la source. **Formats / subs / chapters…** permet de choisir les flux, langues et chapitres. FFmpeg peut assembler l’audio et la vidéo séparés.

## Codecs et audio

Essayez **Compatible MP4 1080p** pour H.264/AAC. Le remux change le conteneur en conservant les flux. Le réencodage change le codec. Dans **Audio Only**, VBR adapte le débit et CBR fixe une cible.

## Comparer les flux et tester la sortie

Le flux retenu peut avoir une résolution inférieure à `Max:` selon les préférences de codec, de format ou de résolution. Après l’analyse complète, vérifiez résolution, images par seconde, codec et langue. Choisissez un flux combiné ou des pistes vidéo et audio séparées que FFmpeg réunira. Le réencodage est plus lent que le remuxage. Testez un seul fichier sur l’appareil cible.
