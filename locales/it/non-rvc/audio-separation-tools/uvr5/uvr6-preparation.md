---
label: "UVR6 (Installazione e utilizzo)"
icon: ":sparkles:"
order: 90
permalink: /non-rvc/uvr5/uvr6-preparation/
description: "Installa Ultimate Vocal Remover 6 su Windows, scegli il pacchetto per la tua GPU e separa la tua prima traccia."
---
# Ultimate Vocal Remover 6 (UVR6) | Installazione e utilizzo

**Ultimate Vocal Remover 6 (UVR6) v6.0.0** è uscito l'11 dicembre 2026 per **Windows 10 e 11 a 64 bit**. Il progetto prevede prima la versione per macOS e poi quella per Linux. Su questi sistemi consulta la [guida a UVR5](overview.md).

## Scelta e installazione del pacchetto per Windows

Scarica i file per la tua GPU dalla [release ufficiale di UVR6](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0).

| Hardware | Programma di installazione | File |
| --- | --- | --- |
| NVIDIA GeForce GTX 900 – RTX 40 (o solo CPU) | UVR6 | `UVR_v6.0.0_setup.exe` |
| NVIDIA GeForce RTX 50 | UVR6 for RTX 50 Series | `UVR_v6.0.0_RTX50_setup.exe`<br>`UVR_v6.0.0_RTX50_setup-1.bin` |
| AMD Radeon RX 7000 / RX 9000 | UVR6 for AMD Radeon (ROCm) | `UVR_v6.0.0_AMD_setup.exe`<br>`UVR_v6.0.0_AMD_setup-1.bin`<br>`UVR_v6.0.0_AMD_setup-2.bin` |
| AMD Radeon RX 400 – RX 6000 / Intel Arc | UVR6 DirectML | `UVR_v6.0.0_DirectML_setup.exe` |

1. Verifica i file scaricati. Windows può mostrare un avviso di SmartScreen perché i programmi di installazione sono privi di firma. Prima di eseguirli, confronta l'hash SHA-256 di ogni file con i valori nelle [note di rilascio ufficiali](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0#checksums-sha-256).
2. Avvia il programma di installazione. Se il pacchetto contiene file `.bin`, tieni tutti i file nella stessa cartella ed esegui il file `.exe`.

Puoi installare UVR5 e UVR6 sullo stesso computer. Se UVR6 rileva UVR5, al primo avvio propone di importarne i modelli e le impostazioni. Puoi farlo anche in seguito con **Bring Over from UVR5** in **Settings Guide > General**.

## Separare la prima traccia

1. Apri **Separation**. Usa **Select Input** per scegliere l'audio e **Select Output** per impostare la cartella di destinazione.
2. In **Choose Model**, usa il modello incluso **UVR-MDX-NET Inst HQ 5** per separare voce e base strumentale, oppure scegli **Download More Models** per aprire il **Download Center**.
3. Fai clic su **Start Processing**. Al termine, premi **Play** accanto al pulsante per aprire **Finished Results**. Qui puoi ascoltare le tracce separate, silenziarle o ascoltarle singolarmente, regolarne il volume ed esportare un mix.

Per un dataset RVC, ascolta la voce isolata e controlla che non contenga residui strumentali, cori o artefatti. Se prepari la base per una cover, controlla che nella traccia strumentale non siano rimasti residui vocali.

## Modelli e altre funzioni

- In **Separation**, il modello determina l'architettura utilizzata. Tra le famiglie supportate ci sono BS-Roformer, Mel-Band Roformer, SCNet, Bandit, MDX-Net, VR e Demucs.
- **Ensemble** combina i risultati di più modelli. Fai clic con il pulsante destro sull'elenco dei modelli per impostare i **Model Weights** quando usi un algoritmo basato sulla media.
- **Audio Tools** include allineamento, modifica della durata e dell'intonazione e ripristino audio. Per eseguire separazioni ed ensemble da script, consulta la [guida ufficiale alla CLI](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/COMMAND_LINE.md).

Premi **F1** in UVR6 per aprire la guida integrata. Consulta la [guida ufficiale all'installazione](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/INSTALLATION.md) e la [guida alla risoluzione dei problemi](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/TROUBLESHOOTING.md) per i problemi con la GPU e i log.
