---
label: "Kokoro TTS"
icon: ":musical_note:"
order: 98
permalink: /non-rvc/tts/kokoro/
---

# Kokoro TTS

## Installer l’outil en ligne de commande

L’outil autonome de nazdridoy synthétise la parole avec des voix prédéfinies. Installez-le dans un environnement Python isolé ou avec `uv tool install kokoro-tts`.

~~~bash
python -m pip install kokoro-tts
kokoro-tts --help
~~~

Téléchargez [kokoro-v1.0.onnx](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/kokoro-v1.0.onnx) et [voices-v1.0.bin](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/voices-v1.0.bin). Placez-les avec un fichier `input.txt` en UTF-8 dans un même dossier et ouvrez-y le terminal. Une fois configuré, le modèle fonctionne localement. Si le modèle par défaut est introuvable, vérifiez le dossier courant et le nom des fichiers.

## Générer un premier WAV

~~~bash
kokoro-tts --help-languages
kokoro-tts --help-voices
kokoro-tts input.txt output.wav --lang en-us --voice af_sarah --speed 1.0
~~~

Choisissez un code de langue proposé par votre version qui correspond au texte et une voix adaptée. Écoutez la prononciation des noms et des abréviations. Corrigez le texte avant de modifier la vitesse.

## Lire des documents longs et mélanger les voix

Commencez par un chapitre court pour tester un livre audio. L’outil lit les fichiers EPUB et PDF. Dans un PDF, l’extraction peut mélanger les en-têtes et les colonnes ou ne trouver aucun texte dans les pages numérisées. Vérifiez le texte extrait ou convertissez-le d’abord en TXT. Utilisez `--split-output ./chunks/` pour créer des fichiers séparés. Essayez `--voice "af_sarah:60,am_adam:40"` pour mélanger deux voix, puis comparez-les séparément sur la même phrase.

## Diagnostiquer les échecs

Si la commande est introuvable, vérifiez l’installation et l’environnement. Si des fichiers manquent, vérifiez le dossier de travail et leurs noms. En cas de mauvaise prononciation, vérifiez la langue et la ponctuation. Si la lecture audio échoue, générez un WAV et ouvrez-le dans un lecteur pour distinguer un problème de périphérique d’un échec de synthèse.

[Dépôt de l’outil](https://github.com/nazdridoy/kokoro-tts)
