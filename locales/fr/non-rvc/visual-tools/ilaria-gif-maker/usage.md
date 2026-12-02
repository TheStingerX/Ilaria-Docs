---
label: "Conversion, compression et montage"
icon: ":film_projector:"
order: 98
permalink: /non-rvc/ilaria-gif-maker/usage/
---

# Ilaria GIF Maker · Conversion, compression et montage

[Installation et premier lancement](installation.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1)

## Convertir un clip

1. Glissez dans la file une vidéo (MP4, MKV, WebM, MOV, AVI, FLV ou TS), une animation (GIF, WebP ou APNG) ou une séquence d’images (PNG, JPG ou ZIP).
2. Définissez le début et la fin avec les deux poignées de la timeline. Parcourez les images pour vérifier la coupe, puis ajustez le cadre ou utilisez **Auto-Crop Black Bars**.
3. Cliquez sur **Convert Now**. Le préréglage **Original Quality (Keep Resolution · Source FPS)** conserve la résolution et la cadence d’origine et utilise une palette Bayer en deux passes. Les vidéos compatibles sont encodées par segments sur plusieurs cœurs avec une palette commune.
4. Consultez l’aperçu image par image ou copiez le GIF final dans le presse-papiers Windows. Activez **Instant Convert on Drop** pour lancer la conversion dès le dépôt.

## Compresser un GIF existant

Ouvrez **Compress GIF** et comparez les préréglages. **Lossless (Zero Loss)** optimise le GIF avec Gifsicle et conserve la résolution, la cadence et les pixels. **Visually Lossless HD** applique une légère compression avec perte et plafonne la sortie à 720p et 30 i/s. Les valeurs d’origine inférieures à ces limites sont conservées.

Pour respecter un poids cible, essayez **Compact Web (< 2 MB)** ou définissez une cible en Mo dans **Advanced Options**. L’optimiseur peut réduire la palette, la cadence et les dimensions en plusieurs passes. Les options avancées permettent aussi de régler le tramage, de sauter des images et de supprimer les doublons. Contrôlez le poids réel et l’aperçu avant le partage.

## Monter et exporter

- Ajustez la vitesse, inversez la lecture, créez un boomerang ou raccordez la boucle avec **Seamless Crossfade Loop**.
- Ajoutez un filigrane, du texte minuté ou des sous-titres incrustés depuis SRT, ASS ou VTT. Utilisez le cadre de censure pour flouter, pixelliser ou masquer une zone.
- Dans **Frame Studio**, réordonnez, dupliquez ou désactivez des images et réglez leur durée individuellement. Avec **Combiner**, enchaînez des clips ou disposez-les à l’horizontale, à la verticale ou en grille 2×2.
- Exportez en GIF, WebP animé, APNG, AVIF animé, MP4 (H.264 ou H.265), WebM (VP9), planche de sprites PNG avec métadonnées JSON ou séquence PNG, JPG ou WebP.
