---
label: "Usage"
icon: ":control_knobs:"
order: 98
permalink: /ilaria-rvc/noregretsrvc/usage/
---

# NoRegretsRVC · Usage

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [0.6.1](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.6.1) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_Kaggle.ipynb) · [Lightning AI notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/v0.6.1/NoRegretsRVC_LightningAI.ipynb)

**Train** prepares data, extracts features and runs training. **Convert** includes samples, TTS and file conversion. Select the `.pth` and optional `.index`; automatic index selection is optional. **Models** includes Voice Blender and exports. **Diagnostics** uses measured training data and listening ratings. Peak normalization is off by default and targets 0.9 when enabled. Index building can run independently after feature extraction.

## Train and audition a checkpoint

1. In **Train**, choose the dataset and experiment. Preprocess the audio and extract features before training.
2. Keep the saved training checkpoints if you want to resume. After feature extraction you can build the index independently. A failed index build leaves the old index in place.
3. In **Diagnostics**, check the smoothed Mel curve, loss rebound and the suggested stop point. Auto-stop is off by default. Use the same short test clip to compare the recommended checkpoint and nearby epochs.
4. Send the selected checkpoint to **Convert** and export a sample. In **Models**, export the inference weights and the matching index if available. Keep training state separately.

The 0.6.0 diagnostics can read Applio’s 50-batch TensorBoard averages when enough samples exist. A plateau verdict is a suggestion, and listening ratings help compare candidate checkpoints.
