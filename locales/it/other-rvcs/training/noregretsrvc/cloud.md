---
label: "Cloud"
icon: ":cloud:"
order: 97
permalink: /ilaria-rvc/noregretsrvc/cloud/
---

# NoRegretsRVC · Cloud

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_Kaggle.ipynb) · [Lightning AI notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_LightningAI.ipynb)

**Kaggle.** Importa il notebook ufficiale, attiva Internet e seleziona una GPU. Esegui Setup, poi Launch. Gradio Share è il metodo predefinito. Localtunnel, Ngrok e Horizon sono alternative. Tieni privato il link temporaneo.

**Lightning AI.** Importa il notebook in uno Studio. Se serve, fai il setup iniziale su CPU e passa a una GPU prima dell’avvio. Apri la porta inoltrata 6969. I file persistono tra i riavvii. Lo spegnimento per inattività scatta di default dopo 15 minuti dalla fine di un lavoro o un’ora senza lavoro. Puoi regolarlo in Settings. Sulle GPU senza BF16 nativo, come T4, il training passa a FP16.

## Scegli il notebook

Kaggle e Lightning usano la stessa WebUI con Applio 3.7.2 e Gradio 6.33.0. Su Kaggle, Dual T4 mantiene il batch predefinito di 2 per GPU. Su Lightning il valore predefinito è 4 su una GPU. Confronta il batch effettivo prima di confrontare le prove.

## Riprendi un training

Se cambia il link o si ricarica l’interfaccia, apri il link corrente per ricollegarti. Salva checkpoint e modelli prima di chiudere la sessione Kaggle. Su Lightning usa Train only per riprendere da un checkpoint o Build Index per ricostruire l’indice. Conserva una copia separata dei modelli importanti.
