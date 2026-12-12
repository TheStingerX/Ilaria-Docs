---
label: "Aperçu et Configuration Requise"
icon: ":book:"
order: 99
permalink: /non-rvc/yunevoix/overview/
description: "YuneVoix est une application de conversion vocale par IA en temps réel pour Windows, propulsée par le moteur YUNE."
---
# YuneVoix (YUNE)

**YUNE 2** est le moteur de contenu par défaut de YUNE Base dans LIVE, Song Cover et Karaoke. Il filtre le bruit, clarifie les mots, conserve les souffles et les chuchotements doux, restitue les rires avec la voix cible et rapproche légèrement le timbre. Le temps GPU passe d’environ 56 à 50 ms par bloc et la mémoire d’environ 5,3 à 4,3 Go. Whisper et WavLM+ restent dans **Engine & timbre → Content engine**. Avec YUNE 2, FlowEdit revient à **Learned 4**, comme indiqué dans LIVE. Choisissez Whisper ou WavLM+ pour utiliser FlowEdit.

**YUNE Light** intègre l’encodeur YUNE 2. Les mots sont plus nets dans tous les préréglages et le bruit du clavier et de la souris diminue de 6–11 dB dans les pauses. Le timbre s’améliore légèrement et le chant, les rires et les chuchotements sont préservés. Sur CPU, l’encodeur passe d’environ 70 à 21 ms par bloc (environ 3× plus rapide). Les threads en attente sollicitent moins le CPU. La hauteur déjà émise n’est plus recalculée aux frontières. La correction commence après les premiers sons voisés et évolue progressivement. **Silence stays silent** utilise des fondus et les blocs sont raccordés par un fondu à puissance constante de 40 ms.

[Hugging Face (Téléchargement)](https://huggingface.co/JohnBlvck/YUNE/tree/main) · [Ko-fi (Soutien et Premium)](https://ko-fi.com/yunevoix)

YuneVoix est une application de conversion vocale par IA en temps réel pour Windows, propulsée par le moteur **YUNE**. Tout comme RVC, elle transforme votre voix en celle d'une autre personne - pour la parole comme pour le chant, en direct ou hors ligne - mais **sans entraîner de modèle vocal individuel**. Tout s'exécute localement sur votre carte graphique : sans cloud, sans compte, et votre audio ne quitte jamais votre PC.

> **Plan du guide :** [1. Aperçu et Configuration Requise](overview.md) · [2. Installer et Mettre à Jour](installation.md) · [3. Voice Bank et Utilisation en Direct](usage.md) · [4. Paramètres et Qualité Audio](settings.md) · [5. Song Cover et Karaoke](song-cover-karaoke.md) · [6. Premium, Licence et Aide](premium-and-troubleshooting.md) · [7. Journal des Modifications](changelog.md)

## Comment ça fonctionne

Au lieu de passer des heures à entraîner un modèle sur un jeu de données, YUNE crée un profil **Voice Bank** à partir d'un court enregistrement de référence de la voix cible (**10-25 secondes**). *(Par ailleurs, la méthode LIVE **FlowEdit 3+1** utilise également un échantillon de **5-20 secondes** de votre propre voix naturelle comme point de départ - par exemple, 15 secondes de la voix cible dans Voice Bank contre 10 secondes de votre propre parole naturelle dans `Settings → Voice & Timbre → Sample of your voice…`.)*

Selon la documentation du développeur, le pipeline YUNE sépare votre voix en *ce que vous dites* et *comment vous le dites* :

1. **Voice Bank et identité du locuteur :** Enregistre un profil vocal (`.yvoice`) à partir d'un extrait cible de 10-25 secondes sans entraîner un réseau neuronal distinct à partir de zéro.
2. **Moteur de contenu (`Whisper` ou `WavLM+`) :** Capture vos mots, votre rythme et votre articulation.
3. **Suivi de la hauteur (pitch) :** Suit votre mélodie et votre intonation.
4. **Conversion par diffusion :** Reconstruit l'audio avec le timbre du locuteur cible grâce à la référence Voice Bank.
5. **Vocodeur neuronal (`PC-NSF`) :** Produit un signal audio pleine bande à **44.1 kHz**.
6. **Traitement audio :** Applique le nettoyage d'entrée, les outils de pitch/autotune, l'égalisation/filtres et les effets.

En mode **LIVE**, l'audio est traité par petits blocs d'environ **160 ms**, avec une latence totale de bout en bout d'environ **0.7 seconde** avec les réglages par défaut (selon le développeur).

## BASIC vs. PREMIUM

| Fonctionnalité | BASIC (Gratuit) | PREMIUM |
| --- | --- | --- |
| **Modificateur de voix LIVE** (parole et chant) | Inclus | Inclus |
| **Voice Bank** (créer et partager des voix `.yvoice`) | Inclus | Inclus |
| **Outils de hauteur** (transposition, autotune, stabilisateur, harmonie) | Inclus | Inclus |
| **Caractère vocal et effets vocaux** | Inclus | Inclus |
| **Nettoyage d'entrée** (suppression bruit/clics, speech gate) | Inclus | Inclus |
| **Song Cover** (séparer les voix, convertir, remixer) | - | Inclus |
| **Karaoke** (chanter avec paroles à l'écran) | - | Inclus |
| **Licence hors ligne** | Non requise | `license.yvl` par PC |

> **YuneVoix PREMIUM** est proposé aux soutiens sur [Ko-fi](https://ko-fi.com/yunevoix). L'accès est géré en privé via Ko-fi ou message privé, et la licence fonctionne entièrement hors ligne. Consultez [Song Cover et Karaoke](song-cover-karaoke.md) et [Premium, Licence et Aide](premium-and-troubleshooting.md) pour les détails.

## Fonctionnalités clés

- **Modificateur de voix LIVE** : microphone en entrée, voix convertie vers n'importe quel périphérique audio (Discord, OBS, jeux, VRChat). Fonctionne pour parler et chanter.
- **Voice Bank** : créez un nouveau profil `.yvoice` à partir de **10-25 secondes** d'enregistrements propres. YuneVoix peut séparer automatiquement la voix de la musique/du bruit et supprimer la réverbération.
- **Trois méthodes de modèle** (selon la documentation du développeur) :
  - **Classic :** Comportement des versions précédentes avec contrôles configurables de `Model steps`, `Solver` et guidance.
  - **Learned 4 steps :** Conçu pour obtenir des résultats proches de Classic 10 étapes tout en utilisant environ **40%** du temps GPU du modèle et moins de VRAM.
  - **FlowEdit 3+1 :** Part de votre propre voix source (échantillon de 5-20 secondes de votre voix en LIVE ; la voix du morceau dans Song Cover) au lieu du bruit et vise à mieux préserver respirations, chuchotements, rires et articulation (environ **60%** du temps GPU du modèle selon les notes).
- YUNE 2 est le moteur par défaut dans LIVE, Song Cover et Karaoke. Choisissez Whisper ou WavLM+ pour FlowEdit. Avec YUNE 2, le statut LIVE indique le repli Learned 4.
- **Outils de hauteur** : transposition manuelle ou automatique, autotune avec détection de tonalité, stabilisateur de hauteur doux, profondeur de vibrato et harmonie en direct (tierces, quintes).
- **Caractère vocal, EQ et effets** : force du timbre, formants, chaleur, douceur, présence, dé-esseur, EQ dynamique, compresseur, saturation, bitcrush, réverbération et limiteur de crête. Voir [Paramètres et Qualité Audio](settings.md).
- **Song Cover et Karaoke (PREMIUM)** : rechantez des morceaux complets avec séparation vocale automatique ou chantez sur des paroles à l'écran.
- **Sélecteur de langue de l'interface** : anglais, allemand, italien, espagnol, polonais et portugais.

## Configuration requise

YuneVoix nécessite un **GPU dédié** et ne peut pas fonctionner uniquement sur CPU. Les puces intégrées/Arc Intel, macOS et Linux ne sont pas pris en charge.

| Composant | NVIDIA (Recommandé) | AMD |
| --- | --- | --- |
| **OS** | Windows 10 / 11 64-bit | Windows 10 / 11 64-bit |
| **GPU** | 8 Go+ VRAM (**12 Go recommandés**), GeForce RTX recommandé | Radeon **série RX 7000** ou plus récente, 12 Go+ VRAM (**16 Go recommandés**) |
| **Pilote** | Pilote NVIDIA à jour | Pilote AMD Software: Adrenalin Edition à jour |
| **Audio** | Microphone + **casque** (indispensable en direct) | Microphone + **casque** (indispensable en direct) |

**NVIDIA** utilise ONNX Runtime 1.26 avec CUDA 12 et les mêmes exigences de pilote. Sur **AMD**, DirectML reste par défaut. L’option expérimentale **AMD GPU** dans **Settings → Models and GPU** utilise le fournisseur AMD de Windows ML (ONNX Runtime 1.30) à la place de MIGraphX. DirectML démarre aussi lorsque Radeon n’est pas le premier adaptateur, ce qui corrige `No requested allocator available`.

Étape suivante : [Installer et mettre à jour YuneVoix](installation.md).
