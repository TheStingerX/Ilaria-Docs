---
label: "Kokoro TTS"
icon: ":musical_note:"
order: 98
permalink: /non-rvc/tts/kokoro/
---

# Kokoro TTS

## Instale a ferramenta de linha de comando

A ferramenta independente de nazdridoy gera fala a partir de texto com vozes predefinidas. Instale em um ambiente Python isolado ou use `uv tool install kokoro-tts`.

~~~bash
python -m pip install kokoro-tts
kokoro-tts --help
~~~

Baixe [kokoro-v1.0.onnx](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/kokoro-v1.0.onnx) e [voices-v1.0.bin](https://github.com/nazdridoy/kokoro-tts/releases/download/v1.0.0/voices-v1.0.bin). Coloque ambos em uma pasta com um arquivo `input.txt` em UTF-8 e abra o terminal nessa pasta. Após a configuração, o modelo roda localmente. Se o arquivo padrão do modelo não for encontrado, confira a pasta atual e os nomes dos arquivos.

## Gere o primeiro WAV

~~~bash
kokoro-tts --help-languages
kokoro-tts --help-voices
kokoro-tts input.txt output.wav --lang en-us --voice af_sarah --speed 1.0
~~~

Escolha um código de idioma que sua versão ofereça e que corresponda ao texto. Selecione uma voz adequada. Confira a pronúncia de nomes e abreviações e corrija o texto antes de alterar a velocidade.

## Leia documentos longos e misture vozes

Para testar um audiolivro, comece com um capítulo curto. A ferramenta lê EPUB e PDF, mas a extração de PDF pode trocar a ordem de cabeçalhos e colunas ou ficar vazia em páginas digitalizadas. Revise o texto extraído ou converta o documento em um TXT limpo. Use `--split-output ./chunks/` para gerar arquivos separados. Para misturar duas vozes, experimente `--voice "af_sarah:60,am_adam:40"`. Compare a mistura e cada voz na mesma frase.

## Diagnostique falhas

Se o comando estiver ausente, verifique a instalação e o ambiente. Se faltarem vozes ou arquivos do modelo, confira a pasta de trabalho e os nomes dos arquivos. Para problemas de pronúncia, verifique primeiro o idioma e a pontuação. Se a reprodução local falhar, gere um WAV e abra em um reprodutor para distinguir falhas de síntese de problemas no dispositivo de som.

[Repositório da ferramenta](https://github.com/nazdridoy/kokoro-tts)
