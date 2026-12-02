---
label: "Resolução de problemas"
icon: ":wrench:"
order: 92
permalink: /non-rvc/tts/voicestudio/troubleshooting/
---

# VoiceStudio · Resolução de problemas

[VoiceStudio v0.5.8 · Resolução de problemas](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/install/troubleshooting.md)

## Preparação

Se a aplicação não abrir, verifica pacote, arquitetura e primeiro erro. Se faltarem pesos, confirma transferência e espaço. Se o acelerador falhar, testa na CPU.

## Primeiro teste

Regista versão, sistema, GPU, motor e passos exatos. Remove dados privados dos registos e cria cópias de segurança dos projetos antes de reinstalar.

## Verificação passo a passo

1. Verifica janela, backend, transferência dos pesos, geração e exportação.
2. Testa na CPU e com áudio curto.
3. Regista a versão, o motor e a primeira mensagem de erro.

## Isolar a falha e preparar um exemplo

Se a janela abrir mas o backend não responder, verifica o estado e experimenta um motor compatível com CPU. Se a geração falhar, usa uma frase curta ou um WAV reproduzível num idioma suportado. Se a exportação falhar, confirma que o ficheiro tem conteúdo, abre-o noutro leitor e tenta exportar um só segmento.

Indica o pacote exato, o resultado esperado, se a CPU funciona e se outro modelo ou um clip mais curto altera o resultado. Usa texto de teste ou áudio autorizado e guarda o primeiro erro. Retira tokens, caminhos pessoais e excertos privados do material partilhado.

[Instalação](installation.md) · [Modelos e aceleração](engines.md)
