---
label: "Installazione"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Installazione

NoRegretsRVC Beta 0.6.1 · Applio 3.7.2 · Gradio 6.33.0

**Kaggle.** Importa il notebook ufficiale, attiva Internet e seleziona una GPU. Esegui Setup, poi Launch. Gradio Share è il metodo predefinito. Localtunnel, Ngrok e Horizon sono alternative. Tieni privato il link temporaneo.

**Lightning AI.** Importa il notebook in uno Studio. Se serve, fai il setup iniziale su CPU e passa a una GPU prima dell’avvio. Apri la porta inoltrata 6969. I file persistono tra i riavvii. Lo spegnimento per inattività scatta di default dopo 15 minuti dalla fine di un lavoro o un’ora senza lavoro. Puoi regolarlo in Settings. Sulle GPU senza BF16 nativo, come T4, il training passa a FP16.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Installazione

Installa Node.js 22 o successivo con npm su Windows, macOS o Linux. Apri il terminale nella cartella del progetto ed esegui i comandi qui sotto. Apri l’indirizzo locale mostrato dal server e lascia aperto il terminale. `npm run build` crea la build del frontend. `npm run lint` controlla i tipi TypeScript. In caso di errore, verifica la versione di Node e leggi il primo messaggio nel terminale.

~~~bash
git clone https://github.com/HunterThatsMe/NoRegretsRVC.git
cd NoRegretsRVC
node --version
npm install
npm run dev
~~~


[Uso](usage.md) · [Cloud](cloud.md)
