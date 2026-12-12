---
label: "Cronologia delle versioni"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Cronologia delle versioni

> **Ultima release** · [Beta 0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.1

**Lightning AI.** Importa il notebook in uno Studio. Se serve, fai il setup iniziale su CPU e passa a una GPU prima dell’avvio. Apri la porta inoltrata 6969. I file persistono tra i riavvii. Lo spegnimento per inattività scatta di default dopo 15 minuti dalla fine di un lavoro o un’ora senza lavoro. Puoi regolarlo in Settings. Sulle GPU senza BF16 nativo, come T4, il training passa a FP16.

[0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1)

## Beta 0.6.0

**Train** prepara dati, estrae feature e avvia il training. **Convert** contiene campioni, TTS e conversione. Seleziona il `.pth` e l’eventuale `.index`. La selezione automatica dell’indice è facoltativa. In **Models** trovi Voice Blender ed esportazioni. **Diagnostics** usa metriche misurate e valutazioni all’ascolto. La normalizzazione di picco è disattivata di default e, se attiva, punta a 0,9. L’indice può essere costruito indipendentemente dopo l’estrazione delle feature.

[0.6.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.0)

## Beta 0.5.0 / 0.4.0

La v0.5.0 ha riorganizzato la WebUI in cinque schede, rimosso il generatore di notebook e Kaggle Inline, fissato Applio 3.7.2 e Gradio 6.33.0 e rimosso le patch inattive per Mel multiscala ed EMA. La v0.4.0 è passata da Streamlit a Gradio e ha basato i suggerimenti sui checkpoint su metriche misurate e prove d’ascolto.

[0.5.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.5.0) · [0.4.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.4.0)

## Beta 0.3.0

### Training, recupero ed esportazione

- FP16 è la precisione predefinita. I riferimenti al clipping dei gradienti sono stati rimossi dall’interfaccia, dai log diagnostici e dalla WebUI Streamlit generata.
- La normalizzazione misura il loudness in due passaggi, con pesatura K e soglie secondo ITU-R BS.1770. Il livello obiettivo è −23 LUFS, con un limite true peak graduale di −1,0 dBTP.
- Le barre di avanzamento compaiono sotto **Preprocess Dataset**, **Extract Features** e **Download Pretrained**.
- L’esportazione di emergenza controlla la firma di `extract_model`, associa le iterazioni e carica i checkpoint con `weights_only=False`. È stato rimosso il ripiego che poteva generare un modello senza `config`.
- Il training segnala correttamente gli arresti prima della prima epoca completata, i codici di uscita diversi da zero e i messaggi di errore come ✖ o “failed”.
- Il processo di training scrive i log direttamente su file e parte in una sessione separata con `start_new_session=True`, evitando gli errori della pipe quando si riavvia l’interfaccia. Dopo un refresh la WebUI si ricollega al lavoro attivo. I pulsanti di riavvio e aggiornamento sono bloccati durante il training.

### Kaggle e Streamlit

- Localtunnel aspetta che rispondano sia `/_stcore/health` sia la pagina iniziale di Streamlit. Le risorse statiche vengono precaricate e, se mancano, l’app riprova a scaricarle. Questo riduce i controlli mancanti e gli errori di accesso e caricamento degli script.
- CSS, intestazioni, pannelli di accesso e notifiche passano da `st.html()`. Questo corregge la visualizzazione di tag CSS e HTML come testo. L’installazione npm di Localtunnel usa `--silent --no-fund --no-audit` per ridurre i messaggi.
- Localtunnel gratuito può chiedere una conferma dell’IP. Horizon e Ngrok non mostrano quella schermata.

### Interfaccia

- L’area di lavoro di Studio e Streamlit è centrata a 1060 px. L’intestazione e le schede restano più larghe, mentre pannelli e notifiche hanno bordi più morbidi.
- L’aggiornamento corregge il lampeggio di opacità al ricaricamento e introduce scorrimento fluido e dissolvenze leggere per schede, pannelli, fisarmoniche e controlli.
- **Samples** usa una barra di stato compatta e un pannello richiudibile per le 12 voci di prova. **Step 3** del training ha quattro gruppi. Le griglie di **Free Samples**, **Diagnostics**, **Models** e **Settings** sono state riviste sia nell’anteprima sia nella WebUI generata.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

### Training e diagnostica

- Per le sessioni lunghe, **Estimated Finish Time** esclude il riscaldamento della GPU e considera i salvataggi dei checkpoint. Avanzamento e stima spariscono all’ultima epoca o al salvataggio finale. Il monitor Kaggle mostra il numero effettivo di epoche completate.
- La Mel loss multiscala usa 512, 1024 e 2048. L’EMA del generatore ha decadimento 0,999. In questa beta il limite della norma dei gradienti è 50 e il loudness predefinito è −23 LUFS.
- La pulizia dei campioni cerca di mantenere respiri ed espressività e ridurre rimbombi e rumori gutturali nelle pause. La release migliora anche il recupero dei dati dall’indice FAISS.
- La diagnostica segue saturazione, perdite Mel e KL, feature matching, equilibrio tra generatore e discriminatore, clipping ed EMA. Le note indicano un tetto del 24% per il rischio di sovraddestramento mostrato quando l’audio risulta pulito, salvo instabilità numeriche gravi. È una stima diagnostica. Per scegliere il checkpoint, confronta i risultati all’ascolto.

### Kaggle e ispettore dei modelli

- Il notebook scarica file leggibili da GitHub al posto del codice codificato incorporato e dei binari Cloudflare. Offre Localtunnel, Horizon, Ngrok e Kaggle Inline senza tunnel.
- Corregge un arresto durante la generazione dei campioni e verifica o ripara automaticamente i file essenziali di RMVPE e ContentVec. Nel **Kaggle Live Monitor** c’è **Copy Errors**.
- In **Samples → Step 1**, l’ispettore legge dal checkpoint dataset, batch, epoche, step e pretrain. Mostra una percentuale di confidenza per ciascun dato.

### Campioni e controlli

- Le schede dei campioni e **Master Pitch** mostrano la frequenza fondamentale rilevata e suggeriscono uno spostamento in semitoni verso 155 Hz. **Proposed Apply** applica la proposta. I controlli supportano incrementi di 0,1 semitoni.
- Aggiunge tre WAV maschili e tre femminili con accento britannico a **Free Samples** e **Quick Test**, per 12 voci elencate contando entrambe le viste. Le voci Edge-TTS britanniche sono Ryan, Thomas, Sonia, Libby e Maisie.
- I risultati usano `ModelName-SampleName`, con numerazione dei duplicati. Selezionando il `.pth`, l’app seleziona anche il relativo `.index` se lo trova.
- Rimuove MRF HiFi-GAN e **Local UI URL**, conserva **NoRegretsRVC URL** e mostra **Training Resumed** in giallo.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Aggiunge la media mobile dei pesi del generatore (EMA), la Mel loss multiscala (512, 1024 e 2048), il clipping dei gradienti e la regolazione di `nprobe` in FAISS. La normalizzazione del dataset parte da −20 LUFS e il sample rate predefinito resta a 32 kHz.

Rimuove la parità con Applio su una GPU. Con Dual T4 un batch di 2 o 4 per GPU dà rispettivamente 4 o 8 effettivi. Migliora la stima di fine training e corregge il totale delle epoche e i marker di salvataggio duplicati. Senza dataset rilevato il percorso resta vuoto.

[Note di rilascio · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Prima beta pubblica. Le note ufficiali la indicano come versione di base.

[Note di rilascio · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
