---
label: "Cronologia delle versioni"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Cronologia delle versioni

> **Ultima release** · [Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.3.0

**Training.** FP16 è la precisione predefinita. I riferimenti al clipping dei gradienti sono stati rimossi dall’interfaccia e dalla diagnostica. La normalizzazione misura il loudness in due passaggi secondo ITU-R BS.1770, punta a −23 LUFS e applica un limite true peak di −1,0 dBTP. Preprocessing, estrazione e download dei pretrained mostrano l’avanzamento.

**Recupero.** L’esportazione di emergenza controlla la firma di `extract_model`, associa le iterazioni e mantiene la configurazione richiesta dal `.pth`. Gli errori e le interruzioni a zero epoche vengono indicati come fallimenti. La WebUI si ricollega al training al refresh e blocca aggiornamenti e riavvii durante il lavoro.

**Kaggle e interfaccia.** Localtunnel aspetta che Streamlit risponda e la WebUI riprova a caricare le risorse mancanti. Lo spazio di lavoro è centrato a 1060 px, Step 3 ha quattro gruppi e le 12 voci di prova sono in un pannello richiudibile.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

**Training.** La stima esclude il riscaldamento della GPU e tiene conto dei salvataggi. Avanzamento e orario stimato spariscono a fine training. La release descrive Mel multiscala (512/1024/2048), EMA 0,999, clipping con norma massima 50 e −23 LUFS. La diagnostica comprende saturazione, perdite Mel e KL, feature matching, equilibrio G/D, clipping ed EMA. Il post-processing riduce i rimbombi cercando di preservare respiri ed espressività. Migliora anche il recupero FAISS.

**Kaggle e campioni.** Il notebook scarica file leggibili da GitHub e offre Localtunnel, Horizon, Ngrok o Kaggle Inline. Le epoche sono sincronizzate, RMVPE e ContentVec vengono verificati e riparati e il Live Monitor permette di copiare gli errori. L’ispettore legge dataset, batch, epoche, step e pretrain dal checkpoint e mostra la confidenza per ciascuna voce. Proposed Apply suggerisce un cambio di semitoni verso 155 Hz a partire dall’F0 rilevata. Ci sono sei WAV britannici e cinque voci Edge UK. L’indice abbinato viene selezionato automaticamente e i file usano ModelName-SampleName, con numeri per i duplicati.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Aggiunge la media mobile dei pesi del generatore (EMA), la Mel loss multiscala (512, 1024 e 2048), il clipping dei gradienti e la regolazione di `nprobe` in FAISS. La normalizzazione del dataset parte da −20 LUFS e il sample rate predefinito resta a 32 kHz.

Rimuove la parità con Applio su una GPU. Con Dual T4 un batch di 2 o 4 per GPU dà rispettivamente 4 o 8 effettivi. Migliora la stima di fine training e corregge il totale delle epoche e i marker di salvataggio duplicati. Senza dataset rilevato il percorso resta vuoto.

[Note di rilascio · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Prima beta pubblica. Le note ufficiali la indicano come versione di base.

[Note di rilascio · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
