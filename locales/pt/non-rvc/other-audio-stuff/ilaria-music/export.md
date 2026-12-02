---
label: "Exportar e organizar música"
icon: ":headphones:"
order: 97
permalink: /non-rvc/ilaria-music/export/
---

# Ilaria Music · Exportar e organizar música

[GitHub](https://github.com/TheStingerX/Ilaria-Music) · [v2](https://github.com/TheStingerX/Ilaria-Music/releases/tag/v2) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Music/resolve/main/Ilaria-Music%20v2.zip?download=true)

[Instalação e primeiro arranque](installation.md) · [Pesquisa e correspondência de faixas](search.md) · [Exportar e organizar música](export.md)

## Descarregar uma faixa ou usar a fila

Nos resultados, clica com o botão direito numa faixa e escolhe **Download Now** ou **Add to Queue**. Para descarregar uma faixa da fila, clica nela com o botão direito e escolhe **Download This Track**. Escolhe o formato de áudio em **General & Audio**.

## Escolher o formato

Usa MP3 para compatibilidade ou FLAC/WAV para edição. Ouve o início e o fim. FLAC preserva o sinal descodificado, mas não recupera detalhes perdidos.

## Etiquetas, capa e letras

Confirma as etiquetas no leitor e incorpora a capa se quiseres. As letras sincronizadas do LRCLIB podem ser guardadas em `.lrc`. Testa a normalização ou a remoção de silêncios numa só faixa.

## Pastas e duplicados

Por predefinição, a aplicação guarda cada faixa diretamente na pasta Transferências do Windows com o nome `{artist} - {title}`. Para organizar os ficheiros em subpastas, abre **Advanced Settings** → **Files & Playlists** e define um modelo.

Testa `{artist}/{album}/{track_number:02d} - {title}` numa faixa. Decide o que fazer quando o ficheiro já existe. O arquivo de transferências regista itens concluídos. Exporta `.m3u8` se precisares de uma lista.
