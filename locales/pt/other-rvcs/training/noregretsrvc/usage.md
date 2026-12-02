---
label: "Utilização"
icon: ":control_knobs:"
order: 98
permalink: /ilaria-rvc/noregretsrvc/usage/
---

# NoRegretsRVC · Utilização

O NoRegretsRVC Beta 0.1.0 prepara fluxos Applio numa interface web e gera notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Utilização

Cria um projeto e escolhe frequência, vocoder, extrator de tom, encoder, lote e épocas. Confirma a compatibilidade dos pesos base. A estimativa de VRAM é indicativa.

Usa a interface para preparar definições. Executa o treino ou a conversão num ambiente Applio compatível.

## Fluxo de treino e ferramentas

Training tem quatro passos: configuração, preparação dos dados, extração de características e treino. O Kaggle acrescenta exportação de `.pth` e `.index`. Samples permite filas, definições por excerto, transposição, limpeza no browser e seis exemplos de 32 kHz. Models gere pretrains, Voice Blender combina modelos e o TTS usa Edge. Confirma de ouvido as sugestões de checkpoints de Diagnostics.

## Treino e diagnóstico na 0.1.0

A normalização aponta para −20 LUFS por predefinição e a frequência continua em 32 kHz. Foram adicionados EMA, perda Mel com janelas 512/1024/2048, clipping de gradientes e ajustes ao FAISS `nprobe`. Confirma checkpoints por audição.

O botão chama-se **Restart NoRegretsRVC**. Os campos numéricos sincronizam os controlos e os nomes antigos deixam de ser sugeridos.

## Configurar e executar o treino

Em **Model Settings**, escolhe nome, 32, 40 ou 48 kHz, vocoder e GPU. Em **Prepare Dataset**, escolhe a pasta de áudio e pré-processa. Em **Extract Features**, seleciona o extrator de tom e o embedder. Em **Train Model**, confirma lote, épocas, intervalo de gravação e algoritmo de índice. No Kaggle, **Export Model** descarrega o `.pth` e o `.index` opcional. Retoma apenas com checkpoints compatíveis. As definições locais ficam associadas ao navegador e ao endereço. Verifica o túnel e a cópia de segurança ao exportar.

## Testar amostras e modelos

**Samples** aceita WAV, MP3, FLAC, OGG e M4A com definições partilhadas ou próprias por ficheiro. Começa no tom 0, num intervalo de −32 a +32 semitons. Experimenta os seis excertos falados sem efeitos a 32 kHz. A limpeza oferece passa-alto de 65–95 Hz e expansão suave do ruído de 1–30 dB, com exportação WAV PCM-16. Compara os ficheiros e verifica o comando `core.py` na pré-visualização.

**Models** prepara pesos iniciais através do Boot Manifest, usando Hugging Face ou Pixeldrain. Verifica o par antes de ativar **Custom Pretrains**. Legacy Core 1.5 V2 está disponível a 32 kHz. Voice Blender orienta a seleção, mistura e exportação. TTS aplica RVC às vozes online do Microsoft Edge e permite regular tom, velocidade, índice e proteção de consoantes.

## Ler o diagnóstico

**Diagnostics** lê métricas Kaggle em direto ou ficheiros `.ipynb`, `.log` e `.txt`. Verifica perda Mel, divergência KL, correspondência de características, equilíbrio do discriminador e estabilidade dos gradientes. Compara checkpoints com o mesmo áudio. Settings usa FP32 por predefinição e inclui RMVPE `true_pitch` e `fold`, com teto F0 de 1000–2000 Hz. A interface tem dez idiomas, incluindo árabe da direita para a esquerda.

[Instalação](installation.md) · [Cloud](cloud.md)
