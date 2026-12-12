---
label: "Visão geral do Ilaria RVC"
icon: ":sparkling_heart:"
order: 100
permalink: /ilaria-rvc/overview/
description: "Também podes usar o Ilaria RVC no Kaggle com a GPU remota, mesmo que o teu computador não tenha uma GPU NVIDIA. Ilaria RVC on Kaggle"
---
# Visão geral do Ilaria RVC

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · Os downloads de embedders e modelos pré-treinados estão em **Advanced Stuff → Training Downloads**, com pesquisa e filtro por frequência. As quatro fases de treino têm registos separados. Foram melhorados a navegação, o painel, o arrastar de modelos e a interface TTS em ecrãs pequenos.

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · **Use microphone** permite gravar em Single e Batch Inference. Seleciona a entrada e termina a gravação para carregar o excerto. Batch adiciona cada gravação à lista. **Refresh devices** mantém a entrada enquanto estiver disponível. O ecrã inicial mostra a versão instalada. Em NVIDIA, abre **System → Updates & App → Check for Updates**, instala **3.0.0.1** com **Download & Restart** e procura novamente a **3.0.1**. Para atualizar manualmente em NVIDIA ou AMD Preview, fecha a app e extrai o ZIP para a pasta da versão 3.0.0 que contém `Ilaria RVC.exe`. Substitui os ficheiros e volta a abrir a app. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

> **[3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · A app nativa inclui Training, Inference, TTS, Models, Audio Analyzer, Training Dashboard e System. F11 alterna o ecrã inteiro. Seleciona o índice explicitamente.

> **[Ilaria RVC 3.0.0](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.0)** · Extrai o ZIP de 5,14 GB para uma pasta nova e abre `Ilaria RVC.exe`. Para a WebUI clássica, usa `app/ILARIA_RVC.bat` ou `app/ILARIA_RVC_LOGS.bat`. Copia as pastas das vozes para `models/`. Inclui Python 3.10, PyTorch 2.10, CUDA 12.8 e recursos de treino.

> [Ilaria RVC 3.0.0 AMD Preview](install/amd-preview.md) · [Descarregar AMD Preview 3.0.0 (ZIP · 5,95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

[Descarregar Ilaria RVC 3.0.0 para Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

Também podes usar o Ilaria RVC no Kaggle com a GPU remota, mesmo que o teu computador não tenha uma GPU NVIDIA. [Ilaria RVC on Kaggle](cloud/kaggle.md)

Ilaria RVC 2.4.2 é um aplicativo do Windows baseado no RVC WebUI (Mainline - Original RVC). Sua interface abre em um navegador, enquanto o mecanismo integrado é executado no PC. O pacote atual do Windows é direcionado à NVIDIA. O lançamento inclui inferência, TTS, treinamento de modelo, biblioteca de modelos e análise de áudio.

 | Onde | O que você pode fazer |
| --- | --- |
 | Treinamento | Importar e verificar conjuntos de dados, pré-processar, extrair recursos, executar ou enfileirar experimentos, visualizar pontos de verificação e criar índices de recuperação. |
 | Inferência | Converta um clipe ou pasta, gere fala, selecione codificadores e extratores de pitch e aplique processamento opcional. |
 | Outros | Importe, baixe, inspecione, mescle e exporte modelos. Instale incorporadores e pré-treinos opcionais, analise áudio, verifique hardware e atualize o aplicativo. |
 | Painel de treinamento | Siga execuções ativas, inspecione logs existentes, abra o TensorBoard e gere um relatório de diagnóstico. |
 | Glossário | Revise as configurações e fluxos de trabalho dentro do aplicativo. |

Comece com [instalação](install/installation.md), depois siga [inferência única e em lote](convert/inference.md), [um experimento de treinamento](train/training-workflow.md) ou [gerenciamento de modelo](manage/model-library.md). Para terminologia comum, abra o [glossário](../reference/glossary.md).

## O que é executado localmente

O inicializador inicia um serviço local na porta 6969 por padrão. A conversão e o treinamento de arquivos usam arquivos de modelo local. Baixar modelos, atualizar o aplicativo e usar o Edge TTS requerem conectividade. Para geração de fala offline, escolha uma voz do Windows instalada. O navegador também está vinculado ao ciclo de vida do serviço nesta versão. Conclua ou salve com segurança o trabalho ativo antes de fechar a última guia.

[Controlos de treino](train/training-buttons.md) · [Controlos de inferência](convert/inference-buttons.md) · [Painéis de Other](manage/other-buttons.md)
