---
label: "Cloud"
icon: ":cloud:"
order: 97
permalink: /ilaria-rvc/noregretsrvc/cloud/
---

# NoRegretsRVC · Cloud

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_Kaggle.ipynb) · [Lightning AI notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_LightningAI.ipynb)

**Kaggle.** Import the official notebook. Enable internet and select a GPU. Run Setup, then Launch. Gradio Share is the default. Localtunnel, Ngrok and Horizon are alternatives. Keep the temporary share link private.

**Lightning AI.** Import the Lightning notebook into a Studio. Run initial setup on CPU if needed, switch to a GPU before launching, then open the forwarded port 6969. Files persist across restarts. Idle shutdown defaults to 15 minutes after a job or one hour without a job, configurable in Settings. BF16 falls back to FP16 on unsupported GPUs such as T4.

## Choose the notebook

Kaggle and Lightning use the same WebUI, Applio 3.7.2 and Gradio 6.33.0. Kaggle retains batch size 2 per GPU on Dual T4. Lightning defaults to batch size 4 on one GPU. Compare effective batch sizes before comparing runs.

## Recover a training job

If the share link changes or the interface reloads, open the current link to reconnect. Save checkpoints and model exports before ending a Kaggle session. In Lightning, choose Train only to resume from an existing checkpoint, or Build Index to recreate the index. Keep a separate backup of important models.
