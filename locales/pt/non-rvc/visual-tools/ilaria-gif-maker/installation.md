---
label: "Instalação e primeira execução"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-gif-maker/installation/
---

# Ilaria GIF Maker · Instalação e primeira execução

[Conversão, compressão e edição](usage.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Gif-Maker/resolve/main/Ilaria-Gif-Maker%20v1.zip?download=true)

O Ilaria GIF Maker é uma aplicação para Windows que converte vídeos em GIF, comprime GIF e edita animações.

## Executar a versão portátil

1. Transfira `Ilaria-Gif-Maker v1.zip` a partir do Hugging Face.
2. Extraia todo o arquivo para uma pasta com permissões de escrita.
3. Abra `Ilaria Gif Maker.exe`. O pacote inclui um ambiente isolado de Python 3.11, PySide6, Pillow, FFmpeg, FFprobe e Gifsicle.

## Executar a partir do código-fonte

1. Instale o Python 3.11, 3.12 ou 3.13 de 64 bits e transfira o código do GitHub.
2. Execute `App\Setup.cmd`. O script cria `App\.venv`, instala PySide6 Essentials e Pillow e compila o executável de arranque se o compilador C# do Windows estiver disponível.
3. Abra `Ilaria Gif Maker.exe` na raiz do repositório ou execute `App\Start Ilaria Gif Maker.cmd`.
4. Em **Advanced Settings** → **Presets & System**, transfira ou atualize FFmpeg, FFprobe e Gifsicle conforme necessário. O FFprobe lê as propriedades dos ficheiros, o FFmpeg converte-os e o Gifsicle otimiza os GIF.

## Verificar a primeira execução

Arraste um MP4 curto para a fila e clique em **Convert Now**. Confira o enquadramento e o movimento na pré-visualização do GIF antes de converter vários ficheiros. Se o executável de arranque não estiver disponível após a configuração do código-fonte, use o script do passo 3.
