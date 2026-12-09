---
label: "Usar o Ilaria Image Studio"
icon: ":mag:"
order: 97
permalink: /non-rvc/ilaria-image-upscaler/usage/
---

# Usar o Ilaria Image Studio

## Abrir e melhorar uma imagem

1. Clique em **Open image…** ou arraste uma imagem até a janela. Você pode abrir arquivos PNG, JPEG, WebP, BMP e TIFF.
2. Selecione **Model profile**, **Scale** e **Output format**. Se **Download checkpoint** aparecer, baixe os pesos antes de clicar em **Enhance image**.
3. Arraste a divisória em **Preview** para comparar o original com o resultado. Confira texturas, contornos e rostos.
4. Clique em **Save…**, escolha o destino e salve em PNG, JPEG ou WebP. A prévia é temporária. Se você alterar as configurações ou o formato de saída, clique novamente em **Enhance image** para gerar o resultado atualizado.

## Escolher um modelo e um fator de ampliação

| Imagem ou objetivo | Perfil e controles |
| --- | --- |
| Fotografias | Comece com **Photos**. Ajuste **Denoise** e compare o efeito na granulação e nos detalhes finos. |
| Anime, desenhos animados e ilustrações com traços | Experimente **Anime / Cartoons** ou **RealESRGAN_x4plus_anime_6B** e confira as linhas finas e as áreas de cor uniforme. |
| Ampliação fixa na CPU | **FSRCNN**, **FSRCNN-small** e **ESPCN** oferecem perfis separados de 2×, 3× e 4×. **LapSRN** oferece 2×, 4× e 8×. |
| Rostos | Ative **Restore faces (GFPGAN 1.3)**, baixe os pesos adicionais se o aplicativo solicitar e confira os detalhes faciais na prévia. |

Os perfis Real-ESRGAN e RealESRNet oferecem uma escala de saída de 1× a 6×. Em 1×, as dimensões em pixels permanecem iguais. Os modelos de escala fixa usam a CPU e desativam a seleção de dispositivo. Se houver erro no CUDA ou falta de memória, experimente **CPU**, uma imagem menor ou um fator de ampliação mais baixo.

## Comparar modelos e restaurar imagens

Abra **Compare models** para comparar modelos de ampliação e colorização. Você pode baixar os pesos ausentes nessa janela. Para restaurar rostos, use GFPGAN ou CodeFormer. Para imagens em preto e branco, escolha um modelo de colorização como DeOldify Stable ou DDColor.

[Instalação e pesos](installation.md) · [Código da interface](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio.py) · [Perfis de modelos](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio_engine.py)
