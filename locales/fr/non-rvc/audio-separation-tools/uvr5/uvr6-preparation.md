---
label: "UVR6 (Installation et utilisation)"
icon: ":sparkles:"
order: 90
permalink: /non-rvc/uvr5/uvr6-preparation/
description: "Installez Ultimate Vocal Remover 6 sous Windows, choisissez le paquet adapté à votre GPU et séparez votre première piste."
---
# Ultimate Vocal Remover 6 (UVR6) | Installation et utilisation

**Ultimate Vocal Remover 6 (UVR6) v6.0.0** est sorti le 11 décembre 2026 pour **Windows 10 et 11 en 64 bits**. Le projet prévoit une version macOS, puis une version Linux. Sur ces systèmes, consultez le [guide UVR5](overview.md).

## Choisir et installer le paquet Windows

Téléchargez les fichiers adaptés à votre GPU depuis la [version officielle d'UVR6](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0).

| Matériel | Programme d'installation | Fichiers |
| --- | --- | --- |
| NVIDIA GeForce GTX 900 – RTX 40 (ou processeur seul) | UVR6 | `UVR_v6.0.0_setup.exe` |
| NVIDIA GeForce RTX 50 | UVR6 for RTX 50 Series | `UVR_v6.0.0_RTX50_setup.exe`<br>`UVR_v6.0.0_RTX50_setup-1.bin` |
| AMD Radeon RX 7000 / RX 9000 | UVR6 for AMD Radeon (ROCm) | `UVR_v6.0.0_AMD_setup.exe`<br>`UVR_v6.0.0_AMD_setup-1.bin`<br>`UVR_v6.0.0_AMD_setup-2.bin` |
| AMD Radeon RX 400 – RX 6000 / Intel Arc | UVR6 DirectML | `UVR_v6.0.0_DirectML_setup.exe` |

1. Vérifiez les fichiers téléchargés. Windows peut afficher un avertissement SmartScreen, car les programmes d'installation sont dépourvus de signature. Avant de les lancer, comparez le SHA-256 de chaque fichier avec les valeurs des [notes de version officielles](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0#checksums-sha-256).
2. Lancez l’installation. Si le paquet comprend des fichiers `.bin`, placez tous les fichiers dans le même dossier et lancez le fichier `.exe`.

UVR5 et UVR6 peuvent cohabiter sur le même ordinateur. Si UVR6 détecte UVR5, il propose d'importer ses modèles et ses réglages au premier lancement. Vous pouvez aussi le faire plus tard via **Bring Over from UVR5** dans **Settings Guide > General**.

## Séparer votre première piste

1. Ouvrez **Separation**. Utilisez **Select Input** pour choisir votre audio et **Select Output** pour définir le dossier de destination.
2. Dans **Choose Model**, utilisez le modèle inclus **UVR-MDX-NET Inst HQ 5** pour séparer la voix et l'instrumental, ou sélectionnez **Download More Models** pour ouvrir le **Download Center**.
3. Cliquez sur **Start Processing**. Une fois le traitement terminé, cliquez sur le bouton **Play** voisin pour ouvrir **Finished Results**. Vous pouvez y écouter les pistes séparées, les couper ou les écouter en solo, régler leur volume et exporter un mixage.

Pour un jeu de données RVC, vérifiez à l'écoute que la voix isolée contient aussi peu que possible de résidus instrumentaux, de chœurs et d'artefacts. Pour préparer l'accompagnement d'une reprise, vérifiez s'il reste de la voix dans la piste instrumentale.

## Modèles et autres fonctions

- Dans **Separation**, le modèle détermine l'architecture utilisée. Les familles prises en charge comprennent BS-Roformer, Mel-Band Roformer, SCNet, Bandit, MDX-Net, VR et Demucs.
- **Ensemble** combine les résultats de plusieurs modèles. Lors d'un calcul par moyenne, faites un clic droit sur la liste des modèles pour régler **Model Weights**.
- **Audio Tools** propose l'alignement, la modification de la durée et de la hauteur, ainsi que la restauration audio. Pour automatiser les séparations et les ensembles, consultez le [guide officiel de la ligne de commande](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/COMMAND_LINE.md).

Appuyez sur **F1** dans UVR6 pour ouvrir l'aide intégrée. Consultez le [guide d'installation officiel](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/INSTALLATION.md) et le [guide de dépannage](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/TROUBLESHOOTING.md) pour les problèmes de GPU et les journaux.
