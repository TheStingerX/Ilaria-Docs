---
label: "Microsoft Edge TTS"
icon: ":speaker:"
order: 99
permalink: /non-rvc/tts/edge/
---

# Microsoft Edge TTS

## Écouter une page

Dans Microsoft Edge, ouvrez une page puis choisissez **Lire à voix haute** dans le menu si la fonction est disponible. Dans **Options vocales**, choisissez la langue, la voix et la vitesse. Le Lecteur immersif facilite la lecture et l’écoute des pages compatibles dans le navigateur.

## Enregistrer votre texte en audio

L’outil communautaire `edge-tts` utilise le service vocal en ligne de Microsoft Edge et fonctionne indépendamment du navigateur et d’Azure Speech. Comme il envoie le texte au service en ligne, choisissez un texte que vous pouvez partager.

Avec Python installé, installez l’outil et affichez les voix. Vérifiez l’identifiant de la voix d’exemple avant de générer.

~~~bash
python -m pip install edge-tts
edge-tts --list-voices
edge-tts --voice it-IT-ElsaNeural --text "Ciao, questa è una prova." --write-media prova.mp3
~~~

## Lire un texte long

Enregistrez le texte en UTF-8 et utilisez `--file script.txt` à la place de `--text`. Choisissez une voix dans la langue du texte. Soignez la ponctuation et développez les abréviations ambiguës. Commencez par un paragraphe et ralentissez au besoin avec `--rate=-10%`. Ajoutez `--write-subtitles` suivi d’un nom de fichier si vous souhaitez des sous-titres.

## Dépannage

Si `edge-tts` est introuvable, vérifiez l’environnement Python actif. Si une voix manque, relistez les voix et copiez son identifiant exact. En cas d’échec des requêtes, vérifiez la connexion Internet et essayez une phrase courte. Pour travailler hors ligne, consultez [Kokoro TTS](kokoro.md).

[Documentation Microsoft Edge](https://support.microsoft.com/en-us/topic/use-immersive-reader-in-microsoft-edge-78a7a17d-52e1-47ee-b0ac-eff8539015e1) · [Dépôt edge-tts](https://github.com/rany2/edge-tts)
