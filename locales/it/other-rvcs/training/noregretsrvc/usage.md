---
label: "Uso"
icon: ":control_knobs:"
order: 98
permalink: /ilaria-rvc/noregretsrvc/usage/
---

# NoRegretsRVC · Uso

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_Kaggle.ipynb) · [Lightning AI notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_LightningAI.ipynb)

**Train** prepara dati, estrae feature e avvia il training. **Convert** contiene campioni, TTS e conversione. Seleziona il `.pth` e l’eventuale `.index`. La selezione automatica dell’indice è facoltativa. In **Models** trovi Voice Blender ed esportazioni. **Diagnostics** usa metriche misurate e valutazioni all’ascolto. La normalizzazione di picco è disattivata di default e, se attiva, punta a 0,9. L’indice può essere costruito indipendentemente dopo l’estrazione delle feature.

## Addestra e ascolta un checkpoint

1. In **Train**, scegli dataset ed esperimento. Completa il preprocessing e l’estrazione delle feature prima del training.
2. Conserva i checkpoint completi se vuoi riprendere il training. Dopo l’estrazione puoi costruire l’indice separatamente. Se la nuova costruzione fallisce, l’indice precedente rimane disponibile.
3. In **Diagnostics**, controlla la curva Mel smussata, eventuali risalite della loss e l’epoca suggerita per fermarti. L’arresto automatico è disattivato di default. Confronta il checkpoint suggerito e quelli vicini sulla stessa clip.
4. Carica quello scelto in **Convert** ed esporta una prova. Usa **Models** per esportare i pesi di inferenza e l’indice abbinato, se disponibile. Conserva a parte lo stato completo del training.

Dalla 0.6.0 la diagnostica usa le medie TensorBoard di Applio su 50 batch quando ci sono abbastanza misure. Il punto di arresto è un suggerimento. Le valutazioni all’ascolto aiutano a scegliere tra i checkpoint.
