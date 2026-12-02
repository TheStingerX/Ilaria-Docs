---
label: "AICoverMaker · Primeiro cover"
icon: ":musical_note:"
order: 98
permalink: /ilaria-rvc/aicovermaker/usage/
---

# AICoverMaker · Primeiro cover

## Prepare o áudio e a voz

O separador isola a faixa vocal da gravação, o RVC converte a voz e o resultado é mixado com o acompanhamento. Use uma música que você tenha autorização para usar. Para o primeiro teste, escolha um trecho com uma voz principal clara.

Envie o arquivo ou use **Download Music** com uma URL compatível que você tenha permissão para usar. Arraste um modelo de inferência para a área de envio ou use **Download Model**. Selecione o checkpoint `.pth` e seu `.index` correspondente, se houver. Deixe a busca no índice desativada na primeira comparação.

## Separe, converta e escute

1. Selecione o áudio e a voz de destino. Mantenha a transposição em **0** no primeiro teste e depois ajuste em semitons, conforme a extensão da voz de destino.
2. Use um modelo de separação vocal se a gravação incluir instrumentos. Escute a voz principal isolada. Se ainda houver vozes de apoio, avalie ou prepare a faixa separadamente antes de mudar os ajustes do RVC.
3. Converta e escute primeiro a voz isolada. Confira a nota mais forte e as partes mais baixas no fim das frases. Em seguida, ouça a mixagem completa.
4. Salve o resultado e anote o modelo, o separador, a transposição e os ajustes do índice. Altere um ajuste a cada teste.

## Resolva problemas comuns

Se o modelo não aparecer, verifique a importação e atualize a lista quando possível. Se ouvir outros instrumentos ou cantores, revise a faixa isolada. Se houver saltos de notas em uma faixa limpa, compare os métodos de extração de altura tonal. **TTA** é uma opção de separação que pode aumentar o tempo de processamento. Compare a qualidade no mesmo trecho curto antes de aplicá-la à música toda.

[Instalação](installation.md) · [Repositório do projeto](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI)
