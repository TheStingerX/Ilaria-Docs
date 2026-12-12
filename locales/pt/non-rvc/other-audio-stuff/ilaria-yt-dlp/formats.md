---
label: "Formatos e áudio"
icon: ":mag:"
order: 98
permalink: /non-rvc/ilaria-yt-dlp/formats/
---

# Ilaria YT-DLP · Formatos e áudio

A v3 adiciona perfis Twitch para VOD e transmissões em direto, exportação opcional do chat e análise separada de clipes e arquivos. Descarrega apenas conteúdo autorizado.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Visão geral](overview.md) · [Formatos e áudio](formats.md) · [Listas e resolução de problemas](playlists.md)

## Ler os detalhes dos fluxos

Aguarda a análise completa. `Max:` indica a maior resolução detetada na fonte. Em **Formats / subs / chapters…** escolhes fluxos, idiomas e capítulos. O FFmpeg pode juntar áudio e vídeo separados.

## Codecs e áudio

Experimenta **Compatible MP4 1080p** para H.264/AAC. O remux troca o contentor e preserva os fluxos. A recodificação muda o codec. Em **Audio Only**, VBR ajusta o débito e CBR define um alvo fixo.

## Comparar fluxos e testar o resultado

O fluxo escolhido pode ter resolução inferior a `Max:` consoante as preferências de codec, formato ou resolução. Após a análise completa, verifica resolução, FPS, codec e idioma. Seleciona um fluxo combinado ou fluxos separados de vídeo e áudio para o FFmpeg juntar. Recodificar demora mais que remultiplexar. Experimenta um ficheiro no dispositivo de destino.
