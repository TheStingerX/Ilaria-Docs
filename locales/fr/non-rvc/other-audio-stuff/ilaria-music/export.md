---
label: "Exporter et organiser la musique"
icon: ":headphones:"
order: 97
permalink: /non-rvc/ilaria-music/export/
---

# Ilaria Music · Exporter et organiser la musique

[GitHub](https://github.com/TheStingerX/Ilaria-Music) · [v2](https://github.com/TheStingerX/Ilaria-Music/releases/tag/v2) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Music/resolve/main/Ilaria-Music%20v2.zip?download=true)

[Installation et premier lancement](installation.md) · [Recherche et correspondance des titres](search.md) · [Exporter et organiser la musique](export.md)

## Télécharger un titre ou utiliser la file d’attente

Dans les résultats, faites un clic droit sur un titre et choisissez **Download Now** ou **Add to Queue**. Pour télécharger un titre de la file, faites un clic droit dessus et choisissez **Download This Track**. Choisissez le format audio dans **General & Audio**.

## Choisir un format

Utilisez MP3 pour la compatibilité ou FLAC/WAV pour le montage. Écoutez le début et la fin. Le FLAC conserve le signal décodé sans rétablir les détails perdus.

## Tags, pochette et paroles

Vérifiez les tags dans un lecteur et activez l’intégration de la pochette si souhaité. Les paroles synchronisées de LRCLIB peuvent être enregistrées dans un fichier `.lrc`. Testez la normalisation et la suppression des silences sur un seul titre.

## Dossiers et doublons

Par défaut, l’application enregistre chaque titre directement dans le dossier Téléchargements de Windows sous le nom `{artist} - {title}`. Pour ranger les fichiers dans des sous-dossiers, ouvrez **Advanced Settings** → **Files & Playlists** et définissez un modèle.

Testez `{artist}/{album}/{track_number:02d} - {title}` sur un titre. Choisissez quoi faire si le fichier de destination existe déjà. L’archive mémorise les téléchargements terminés. Exportez `.m3u8` si nécessaire.
