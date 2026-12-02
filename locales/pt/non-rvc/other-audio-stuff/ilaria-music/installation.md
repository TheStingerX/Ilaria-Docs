---
label: "Instalação e primeiro arranque"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-music/
---

# Ilaria Music · Instalação e primeiro arranque

[GitHub](https://github.com/TheStingerX/Ilaria-Music) · [v2](https://github.com/TheStingerX/Ilaria-Music/releases/tag/v2) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Music/resolve/main/Ilaria-Music%20v2.zip?download=true)

[Instalação e primeiro arranque](installation.md) · [Pesquisa e correspondência de faixas](search.md) · [Exportar e organizar música](export.md)

## Instalar o ZIP para Windows x64

Extrai todo o ZIP para Windows x64 para uma pasta onde possas guardar ficheiros e abre `Ilaria Music.exe`. O pacote inclui Python 3.11.9, PySide6 Essentials, yt-dlp e as dependências do Python. Consulta o README incluído para obter detalhes sobre a configuração.

## Verificar as ferramentas

Abre **Advanced Settings** → **Presets & System** para instalar ou atualizar o FFmpeg e o FFplay, o ambiente de execução Deno e o yt-dlp. Usa **Update All Tools** para os atualizar em conjunto. O FFmpeg trata da conversão e do pós-processamento do áudio. O FFplay é usado para reproduzir excertos.

A aplicação tem três separadores. Usa **General & Audio** para as definições de áudio, **Search** para pesquisar e ouvir faixas e **Advanced Settings** para gerir as ferramentas e ajustar as correspondências, as etiquetas e a saída.
