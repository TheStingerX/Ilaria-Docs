---
label: "Modèles et accélération"
icon: ":package:"
order: 97
permalink: /non-rvc/tts/voicestudio/engines/
---

# VoiceStudio · Modèles et accélération

[VoiceStudio v0.5.8 · Modèles et accélération](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/engines/README.md)

## Préparation

Chaque tâche dépend d’un moteur et de poids. Vérifiez langue, taille, licence et matériel avant de télécharger. Installez d’abord le moteur requis par votre projet.

## Premier essai

Le CPU sert de référence. CUDA concerne NVIDIA, ROCm dépend du GPU AMD et du moteur. Certains moteurs GGUF proposent Vulkan. Apple Silicon dispose de Metal. Comparez la même phrase après un changement.

## Vérification pas à pas

1. Déterminez si vous avez besoin de TTS ou d’ASR.
2. Vérifiez langue et matériel avant l’installation.
3. Comparez le CPU et le GPU avec le même texte après un premier essai.

## Choisir le mode et mesurer les performances

Pour une voix de référence ou Voice Design, vérifiez que le moteur prend en charge ce mode. Une langue proposée en ASR peut manquer en TTS. Attendez que le gestionnaire indique que le modèle est prêt.

Notez le moteur et générez une phrase de référence avec le périphérique compatible. Reprenez le même texte, la même voix et les mêmes réglages en changeant uniquement le backend. Si le GPU échoue, revenez au backend fonctionnel, relevez la première erreur et vérifiez la compatibilité du moteur et du pilote avant de télécharger un autre paquet.

[Première synthèse](first-run.md) · [Dépannage](troubleshooting.md)
