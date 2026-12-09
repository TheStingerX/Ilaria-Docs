---
label: "Instalação"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Instalação

O Ilaria Image Studio v1 é o sucessor do Ilaria Image Upscaler.

## Instalação portátil no Windows de 64 bits

1. Baixe o [ZIP oficial da v1](https://huggingface.co/TheStinger/Ilaria-Image-Studio/resolve/main/Ilaria%20Image%20Studio%20v1.zip?download=true) e extraia todo o conteúdo em uma pasta local com permissão de gravação.
2. Abra `Ilaria Image Studio.exe` e mantenha-o ao lado da pasta `App`.

A versão portátil inclui Python e PyTorch para CPU e NVIDIA CUDA. Não é necessário instalá-los separadamente. O aplicativo usa CUDA quando disponível e, caso contrário, usa a CPU.

## Baixar os pesos dos modelos

Escolha um perfil e clique em **Download checkpoint** quando solicitado. O ZIP não inclui os pesos: o aplicativo baixa esses arquivos em `App/checkpoints`. Após baixar os pesos necessários, você pode trabalhar offline.

[Guia de uso](usage.md) · [Notas da versão](https://github.com/TheStingerX/Ilaria-Image-Studio/releases/tag/v1) · [GitHub](https://github.com/TheStingerX/Ilaria-Image-Studio)
