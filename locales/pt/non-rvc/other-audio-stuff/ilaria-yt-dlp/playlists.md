---
label: "Listas e resolução de problemas"
icon: ":headphones:"
order: 97
permalink: /non-rvc/ilaria-yt-dlp/playlists/
---

# Ilaria YT-DLP · Listas e resolução de problemas

A v3 adiciona perfis Twitch para VOD e transmissões em direto, exportação opcional do chat e análise separada de clipes e arquivos. Descarrega apenas conteúdo autorizado.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Visão geral](overview.md) · [Formatos e áudio](formats.md) · [Listas e resolução de problemas](playlists.md)

## Smart Auto na V2

Uma ligação de vídeo com parâmetro de lista ou Mix trata apenas desse vídeo. Uma ligação direta para uma lista pode tratar toda a coleção. Confirma o intervalo e simula antes de iniciar um lote.

## Encontrar o erro

Consulta **Log & History**. Se faltarem fluxos, aguarda a análise ou verifica yt-dlp e Deno. Se faltar o ficheiro final, verifica FFmpeg, a pasta e o espaço livre. Atualiza yt-dlp em **Advanced & CLI**.

## Limitar um lote e rever o registo

O Smart Auto pode colocar toda a coleção na fila através de uma ligação direta para um álbum, conjunto ou canal. Verifica o intervalo, testa um pequeno lote e considera um arquivo de transferências para evitar repetições. Confirma a seleção com **Simulate**. Se falhar, procura o primeiro erro. Se faltarem fluxos, verifica o ambiente JavaScript selecionado. Se faltar o resultado final, verifica o processamento pelo FFmpeg.
