---
label: "Microsoft Edge TTS"
icon: ":speaker:"
order: 99
permalink: /non-rvc/tts/edge/
---

# Microsoft Edge TTS

## Ouça uma página em voz alta

Abra uma página no Microsoft Edge e escolha **Ler em voz alta** no menu quando a opção estiver disponível. Use **Opções de voz** para escolher o idioma, a voz e a velocidade. O Leitor Imersivo facilita a leitura e a escuta de páginas compatíveis no navegador.

## Salve seu texto como áudio

A ferramenta comunitária `edge-tts` usa o serviço de fala on-line do Microsoft Edge. Ela funciona separadamente dos controles do navegador e do Azure Speech. Como o texto é enviado ao serviço, escolha um conteúdo que você possa compartilhar.

Com o Python instalado, instale a ferramenta e liste as vozes disponíveis. Confira o identificador da voz do exemplo antes de gerar o áudio.

~~~bash
python -m pip install edge-tts
edge-tts --list-voices
edge-tts --voice it-IT-ElsaNeural --text "Ciao, questa è una prova." --write-media prova.mp3
~~~

## Narre textos longos

Salve o roteiro em UTF-8 e use `--file script.txt` no lugar de `--text`. Escolha uma voz compatível com o idioma do roteiro. Use a pontuação para orientar as pausas e escreva por extenso abreviações ambíguas. Comece com um parágrafo e use `--rate=-10%` se a leitura estiver rápida demais. Para gerar legendas, use `--write-subtitles` com um nome de arquivo.

## Resolva problemas

Se o terminal não encontrar `edge-tts`, verifique se a ferramenta foi instalada no ambiente Python ativo. Se uma voz estiver ausente, liste as vozes de novo e copie o identificador exato. Se a solicitação falhar, verifique a conexão e teste uma frase curta. Para trabalhar sem internet, consulte [Kokoro TTS](kokoro.md).

[Documentação do Microsoft Edge](https://support.microsoft.com/en-us/topic/use-immersive-reader-in-microsoft-edge-78a7a17d-52e1-47ee-b0ac-eff8539015e1) · [Repositório do edge-tts](https://github.com/rany2/edge-tts)
