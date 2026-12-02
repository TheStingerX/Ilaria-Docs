---
label: "Conversão, compressão e edição"
icon: ":film_projector:"
order: 98
permalink: /non-rvc/ilaria-gif-maker/usage/
---

# Ilaria GIF Maker · Conversão, compressão e edição

[Instalação e primeira execução](installation.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1)

## Converter um clipe

1. Arraste para a fila um vídeo (MP4, MKV, WebM, MOV, AVI, FLV ou TS), uma animação (GIF, WebP ou APNG) ou uma sequência de imagens (PNG, JPG ou ZIP).
2. Marque o início e o fim com os dois controlos da linha temporal. Percorra os fotogramas para verificar o corte e ajuste a área de recorte ou use **Auto-Crop Black Bars**.
3. Clique em **Convert Now**. **Original Quality (Keep Resolution · Source FPS)** mantém a resolução e a taxa de fotogramas e usa uma paleta Bayer em duas passagens. Os vídeos compatíveis são divididos em segmentos e codificados em vários núcleos com uma paleta partilhada.
4. Confira a pré-visualização fotograma a fotograma ou copie o GIF final para a área de transferência do Windows. Ative **Instant Convert on Drop** para converter os ficheiros assim que os largar.

## Comprimir um GIF existente

Abra **Compress GIF** e compare as predefinições. **Lossless (Zero Loss)** otimiza com o Gifsicle e mantém a resolução, a taxa de fotogramas e os píxeis. **Visually Lossless HD** aplica uma compressão ligeira com perdas e limita o resultado a 720p e 30 fps. Os valores de origem abaixo desses limites são preservados.

Para respeitar um tamanho máximo, experimente **Compact Web (< 2 MB)** ou defina um objetivo em MB em **Advanced Options**. O otimizador pode reduzir as cores da paleta, a taxa de fotogramas e as dimensões em várias passagens. As opções avançadas também permitem ajustar o pontilhado, saltar fotogramas e eliminar duplicados. Confira o tamanho real e a pré-visualização antes de partilhar.

## Editar e exportar

- Ajuste a velocidade, inverta a reprodução, crie um efeito bumerangue ou suavize a junção da repetição com **Seamless Crossfade Loop**.
- Adicione uma marca de água, texto temporizado ou legendas incorporadas a partir de SRT, ASS ou VTT. Use a caixa de censura para desfocar, pixelizar ou tapar uma área.
- Em **Frame Studio**, reordene, duplique ou desative fotogramas e ajuste a duração de cada um. Use **Combiner** para concatenar clipes ou dispô-los na horizontal, na vertical ou numa grelha 2×2.
- Exporte para GIF, WebP animado, APNG, AVIF animado, MP4 (H.264 ou H.265), WebM (VP9), folha de sprites PNG com metadados JSON ou uma sequência PNG, JPG ou WebP.
