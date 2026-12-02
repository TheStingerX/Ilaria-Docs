---
label: "Modelos e aceleração"
icon: ":package:"
order: 97
permalink: /non-rvc/tts/voicestudio/engines/
---

# VoiceStudio · Modelos e aceleração

[VoiceStudio v0.5.8 · Modelos e aceleração](https://github.com/debpalash/VoiceStudio/blob/v0.5.8/docs/engines/README.md)

## Preparação

Cada tarefa usa um motor e pesos adequados. Confirma idiomas, tamanho, dispositivo e licença antes de descarregar.

## Primeiro teste

Usa CPU como referência. CUDA é para NVIDIA. ROCm depende da placa AMD e do motor. Alguns motores GGUF usam Vulkan e Apple Silicon dispõe de Metal. Compara sempre a mesma frase.

## Verificação passo a passo

1. Decide entre TTS e ASR.
2. Confirma o idioma e dispositivo do motor antes de instalar.
3. Compara CPU e GPU com o mesmo texto após uma geração de teste.

## Escolher o modo e medir o desempenho

Para usar uma voz de referência ou Voice Design, verifica se o motor admite esse modo. Um idioma disponível em ASR pode faltar em TTS. Espera até o gestor indicar que o modelo está pronto.

Anota o motor e gera uma frase de referência com o dispositivo compatível. Repete com o mesmo texto, voz e definições, mudando apenas o backend. Se a GPU falhar, volta ao backend funcional, guarda o primeiro erro e verifica a compatibilidade do motor e do controlador antes de descarregar outro pacote.

[Primeira síntese](first-run.md) · [Resolução de problemas](troubleshooting.md)
