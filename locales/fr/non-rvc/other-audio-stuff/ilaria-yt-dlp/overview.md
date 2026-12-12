---
label: "Présentation"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-yt-dlp/
---

# Ilaria YT-DLP · Présentation

La v3 ajoute des préréglages Twitch pour VOD et directs, l’export facultatif du chat et une analyse distincte des clips et archives. Téléchargez uniquement les contenus autorisés.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Présentation](overview.md) · [Formats et audio](formats.md) · [Listes et dépannage](playlists.md)

## Installer sur Windows

Téléchargez le ZIP et extrayez-le dans un dossier accessible en écriture. Gardez `App` à côté de `Ilaria YT-DLP.exe`. Lancez l’exécutable sous Windows 10 ou 11 64 bits. En cas de problème, utilisez `App\Start Ilaria YT-DLP.cmd` pour lire le message d’erreur. Le paquet contient Python, yt-dlp, FFmpeg, FFprobe et Deno.

## Télécharger une vidéo

Collez le lien d’une vidéo que vous êtes autorisé à télécharger dans **General & Formats**. Choisissez le dossier de destination, puis **Video + Audio (Best)**. Pour faciliter la lecture sur différents appareils, essayez le préréglage H.264/AAC 1080p. Utilisez **Simulate** pour vérifier la sélection avant de télécharger.

## Extraire la piste audio

Choisissez **Audio Only**, puis le format dans **Audio & PP**. Utilisez MP3 pour la compatibilité, Opus pour réduire la taille ou WAV pour le montage. La conversion en WAV ne restaure pas les détails perdus lors de la compression initiale.

## Sous-titres, chapitres et découpage

Dans **Subtitles, Thumbnails & Files**, choisissez les langues et décidez si les sous-titres seront séparés ou intégrés. Dans **Playlist, Filters & Cuts**, sélectionnez des chapitres ou une plage horaire et testez sur un extrait court. **SponsorBlock** peut marquer des segments sous forme de chapitres ou les retirer du fichier final.

## File d’attente, préréglages et dépannage

Collez une URL par ligne ou importez une liste `.txt`. Testez une URL avant de lancer toute la file. Exportez un préréglage JSON pour reprendre les mêmes réglages. En cas d’échec, consultez **Log & History**. Si FFmpeg est introuvable, vérifiez `App\bin` ou indiquez le chemin dans **Advanced & CLI**. Si l’enregistrement échoue, vérifiez aussi les droits d’écriture et l’espace disque.

## Configurer depuis le code source

Installez Python 3.10 ou ultérieur et FFmpeg. Installez Deno si vous en avez besoin pour exécuter JavaScript. Lancez `App\Setup.cmd` pour créer `App\.venv` et compiler le lanceur. Si le terminal ne trouve pas un outil installé, rouvrez-le et vérifiez PATH. Le ZIP portable contient aussi Qt.

## Vérifier le premier téléchargement

Attendez l’analyse complète, même si la miniature apparaît. Dans **General & Formats**, utilisez **Output Folder** et essayez **Compatible MP4 1080p** pour privilégier H.264/AAC. Désactivez **Simulate** avant **Start Download**. Après le post-traitement, ouvrez le résultat dans **Log & History** ou repérez le fichier avec **Show in Explorer**.

En **Audio Only**, testez le MP3 en VBR ou CBR. Pour le montage, utilisez WAV ou FLAC afin d’éviter un encodage supplémentaire avec perte. Vérifiez métadonnées et pochette dans votre lecteur. Distinguez les sous-titres manuels et automatiques. Après une coupe, vérifiez les deux limites et la synchronisation.

Si l’extracteur échoue, lancez **Advanced & CLI → Update yt-dlp** et relancez l’analyse. Si une liste démarre par erreur, cliquez sur **Cancel** et réduisez la sélection. Avant de réutiliser un profil, vérifiez destination, format et sous-titres. Retirez liens privés, identifiants et chemins locaux des profils et journaux partagés. Comparez les réglages un à un dans l’aperçu de la commande.
