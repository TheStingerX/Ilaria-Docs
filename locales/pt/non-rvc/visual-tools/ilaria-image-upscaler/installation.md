---
label: "Instalação"
icon: ":cd:"
order: 98
permalink: /non-rvc/ilaria-image-upscaler/installation/
---

# Instalação

O Ilaria Image Upscaler v1 é um aplicativo para Windows de 64 bits que amplia fotos, imagens de anime e ilustrações no próprio PC.

## Instalar o pacote oficial para Windows

1. Baixe o [ZIP oficial v1 no Hugging Face](https://huggingface.co/TheStinger/Ilaria-Image-Upscaler/resolve/main/Ilaria%20Image%20Upscaler%20v1.zip?download=true) e extraia os arquivos em uma pasta local com permissão de gravação. Mantenha `Ilaria Image Upscaler.exe` ao lado da pasta `App`. O GitHub disponibiliza o código-fonte e as [notas da versão v1](https://github.com/TheStingerX/Ilaria-Image-Upscaler/releases/tag/v1).
2. Instale o **Python 3.10 ou 3.11 de 64 bits** e adicione o comando `python` ao PATH. O ZIP v1 não inclui o Python.
3. Abra `Ilaria Image Upscaler.exe`. Se o ambiente do aplicativo e o ambiente de execução portátil estiverem ausentes, o inicializador executará `App/Setup.cmd` para criar `App/.venv` e instalar as dependências. Mantenha a conexão com a Internet durante a instalação.
4. Se a janela não abrir, execute `App/Setup.cmd` diretamente para ver possíveis erros. Confira a versão com `python --version`, termine a instalação e abra novamente o executável.

## Dispositivo e pesos dos modelos

Comece com **Auto** ou **CPU**. Os perfis compatíveis de Real-ESRGAN e RealESRNet podem usar **GPU (CUDA)** com uma GPU NVIDIA compatível, um driver apropriado e uma versão do PyTorch com suporte a CUDA. Para usar CUDA com o ambiente criado pela instalação, instale uma versão apropriada do PyTorch em `App/.venv`. Se você já tiver o ambiente portátil separado descrito no [README do projeto](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/README.md), o inicializador o encontrará em `App/runtime/pythonw.exe`. Esse ambiente usa Python 3.10 e PyTorch com CUDA 12.8.

Escolha um perfil e clique em **Download checkpoint**. Os pesos ficam em `App/checkpoints`. Trocar o perfil, ajustar **Denoise** em **Photos** ou ativar a restauração facial pode exigir outros arquivos. Depois de baixar os pesos para as configurações escolhidas, você pode processar imagens sem conexão.

[Guia de uso](usage.md) · [Projeto no GitHub](https://github.com/TheStingerX/Ilaria-Image-Upscaler) · [Script de instalação](https://github.com/TheStingerX/Ilaria-Image-Upscaler/blob/v1/App/Setup.cmd)
