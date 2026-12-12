---
label: "Incorporadores e pré-treinamentos"
icon: ":jigsaw:"
order: 88
permalink: /ilaria-rvc/embedders/
description: "Abra Configurações do Embedder abaixo de Processamento de Áudio. Lê automaticamente os metadados do modelo armazenado e usa ContentVec quando nenhum incorporador é gravado."
---
# Incorporadores e pré-treinamentos

> **[Ilaria RVC 3.0.2](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.2)** · Os downloads de embedders e modelos pré-treinados estão em **Advanced Stuff → Training Downloads**, com pesquisa e filtro por frequência. As quatro fases de treino têm registos separados. Foram melhorados a navegação, o painel, o arrastar de modelos e a interface TTS em ecrãs pequenos.

[Descarregar Ilaria RVC 3.0.0 para Windows (ZIP NVIDIA)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0.zip?download=true)

> **Novidades da versão 2.3.0** · O Portuguese HuBERT Base é opcional na inferência. No treino RVC v2 podes carregar e guardar um HuBERT personalizado. A configuração é mantida no modelo exportado.

> **2.4.0** · No Windows, a aplicação e o runtime passam para app/ e os modelos ficam em models/ na raiz. Inclui notebooks Colab e Lightning AI Studio, indicações para descarregar embedders e Lyery’s Legacy Core V1.5v2 (32 kHz, HiFi-GAN, ContentVec). Corrige pip e inclui pywin32.

> **2.4.6** · Adiciona **KLM Vocal ContentVec** (`klm-vocal-contentvec`) como download opcional para Inferência e Treino RVC v2, e adiciona **43 pares G/D KLM verificados** em **Recommended pretraineds** (a compatibilidade varia por par). Nota: os downloads Lyery Legacy Core foram removidos na 2.4.4 após a retirada dos arquivos originais.

> **2.4.7** · Restaurados os downloads autorizados dos pretrained **Legacy Core 1.5 V2** e **Legacy Core 1.6** em 32 kHz e melhorada a recuperação de atualizações interrompidas.

## Incorporadores de inferência

Abra **Configurações do Embedder** abaixo de **Processamento de Áudio**. Lê automaticamente os metadados do modelo armazenado e usa ContentVec quando nenhum incorporador é gravado. Se o editor especificar um codificador, use-o. Um índice de recuperação precisa de recursos compatíveis do mesmo experimento. Deixe a recuperação desativada quando o emparelhamento for incerto.

Os codificadores de inferência disponíveis incluem ContentVec, Spin, Spin-v2 e HuBERT Base chinês, japonês e coreano. Abra **Outros → Baixar incorporadores** para instalar modelos opcionais, um de cada vez. Para ativos HuBERT personalizados, selecione **custom**, nomeie a pasta, forneça os pesos e arquivos de configuração correspondentes (.bin e .json) e instale-os juntos.

> Os checkpoints HuBERT genéricos são desaconselhados como codificador predefinido para conversão de voz. Foram treinados para representar a fala e podem preservar informação sobre o timbre da voz original no áudio convertido. Usa o codificador esperado pelo modelo RVC, como o ContentVec se o modelo tiver sido treinado com ele.

## Compatibilidade de treinamento

O treinamento expõe ContentVec e Spin-v2. A alteração do codificador requer novos recursos e um nome de experimento separado. Combine seu par de gerador e discriminador com o vocoder, taxa de amostragem de treinamento, geração de RVC e configuração de pitch e siga os requisitos do codificador do editor do par. O RefineGAN suporta treino e inferência a 32, 40 e 44,1 kHz com RVC v2 e Pitch Guidance.

## Descarregar um par G/D

Em **Outro → Baixar modelos pré-treinados**, use um repositório ou arquivo pré-treinado ou insira um link para o ponto de verificação G e seu ponto de verificação D correspondente se a descoberta precisar de ajuda. O seletor **Pré-treinados recomendados** mostra as variantes de catálogo disponíveis e suas taxas de amostragem. Verifique a variante escolhida antes de instalar os dois arquivos. Retorne ao Treinamento, atualize a lista e selecione o par instalado. Se estiver usando a inicialização aleatória intencionalmente, escolha Nenhum. Mantenha os modelos de inferência e os pré-treinos de treinamento separados.

Se o treinamento for encerrado imediatamente após a seleção de um par, verifique os arquivos e a configuração do experimento salvo antes de alterar o tamanho do lote ou iniciar uma nova execução.
