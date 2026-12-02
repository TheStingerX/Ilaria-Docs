---
label: "GPT-SoVITS"
icon: ":studio_microphone:"
order: 97
permalink: /non-rvc/tts/gpt-sovits/
---

# GPT-SoVITS

## 1. Escolher um fluxo

O GPT-SoVITS transforma texto em fala a partir de uma voz de referência. Começa pela **inferência zero-shot** com uma gravação, a sua transcrição e o texto a sintetizar. Para obter uma voz mais consistente em vários textos, experimenta o **ajuste fino** com excertos anotados. Usa gravações e vozes para as quais tens autorização.

O GPT prevê uma representação da fala e o SoVITS gera a forma de onda. Escolhe pesos de base GPT e SoVITS da mesma família, como v2, v3, v4 ou v2Pro, consoante a versão da WebUI.

## 2. Instalar e abrir a WebUI

### Pacote integrado para Windows

1. Na secção **Installation** do [repositório oficial](https://github.com/RVC-Boss/GPT-SoVITS), escolhe o pacote compatível com o teu sistema e a família pretendida.
2. Extrai o arquivo completo para uma pasta com permissões de escrita, como `C:\AI\GPT-SoVITS`. Mantém a estrutura dos modelos e do ambiente incluído.
3. Executa `go-webui.bat` se estiver incluído. Se o pacote tiver outro iniciador, consulta o seu README e usa o ficheiro fornecido.
4. Abre o endereço local da consola e deixa o processo ativo. Se a página não abrir, confirma o processo e o endereço apresentado nesta execução.

### Instalação a partir do código-fonte

Cria um ambiente Conda isolado com Python 3.10. O instalador PowerShell do Windows documenta CUDA e CPU. O Linux também documenta ROCm, e o macOS oferece MPS e CPU. Escolhe uma opção compatível com o sistema, o controlador e a versão. Em CPU, testa uma frase curta antes de avançar.

Segue as instruções da versão quanto ao FFmpeg e aos recursos dos modelos. Na instalação manual, coloca os pesos de base em `GPT_SoVITS/pretrained_models` e mantém as subpastas. Adiciona recursos de transcrição, separação ou processamento de chinês quando necessários. Depois da configuração, executa `python webui.py` na raiz do projeto.

#### Exemplo no Linux com CUDA 12.8

Executa estes comandos na pasta do código-fonte se o controlador NVIDIA for compatível e o instalador oferecer `CU128`. Para AMD ou CPU, usa a opção documentada para a tua versão.

~~~bash
conda create -n GPTSoVits python=3.10
conda activate GPTSoVits
bash install.sh --device CU128 --source HF
python webui.py
~~~

## 3. Gerar a primeira frase

1. Abre **1C-inference** e inicia a interface TTS. Se treinaste pesos próprios, atualiza primeiro a lista de modelos.
2. Escolhe pesos de base GPT e SoVITS da mesma família. No primeiro teste, usa uma só versão e uma só voz.
3. Escolhe uma gravação limpa, sem música, com uma única pessoa a dizer uma frase completa. A interface antiga descrita pelo AI Hub pede **3 a 10 segundos**. Segue a duração apresentada pela tua versão.
4. Escreve a transcrição exata e escolhe o idioma correspondente. Introduz o texto a gerar e o respetivo idioma nos campos separados.
5. Gera uma frase curta com os valores predefinidos e confirma se o modelo suporta o idioma. A visão geral do README inclui chinês, cantonês, inglês, japonês e coreano.
6. Ouve e guarda o áudio. Verifica as primeiras e últimas palavras, as pausas e a pronúncia. Confirma a transcrição e os idiomas antes de alterar as opções avançadas.

### Evitar omissões e repetições em textos longos

Divide o guião por frases ou parágrafos. Experimenta primeiro um parágrafo e mantém a mesma referência, o mesmo par de pesos e as mesmas opções. Se a fala soar monótona ou apressada, compara a mesma frase com uma referência que tenha a entoação pretendida. Muda as opções de velocidade ou amostragem uma de cada vez.

## 4. Preparar os dados de ajuste fino

### Selecionar e cortar as gravações

Usa gravações limpas de uma única pessoa. Remove silêncios longos, saturação, música, vozes sobrepostas e gravações inutilizáveis. Reserva algumas frases para teste. Guarda os originais, os excertos e as transcrições em pastas distintas. Em **Audio Slicer**, usa uma pasta de saída separada e ouve alguns excertos para confirmar que as palavras ficam completas. Mantém frases que possas transcrever com precisão.

### Transcrever e rever

Na ferramenta de transcrição automática em lote (ASR), seleciona a pasta dos excertos e um reconhecedor para o idioma. O repositório documenta Faster-Whisper para inglês ou japonês e outro método para chinês. Abre o `.list` gerado no editor de anotações e confirma os caminhos, as palavras, o idioma e a pontuação. Guarda as correções e reabre um excerto para verificar. Para criares a lista manualmente, escreve quatro campos por excerto separados por barras verticais e usa caminhos acessíveis pela WebUI.

~~~text
audio/clip01.wav|speaker01|en|This is the first recording.
~~~

## 5. Formatar e treinar

### Formatar o conjunto de dados

Em **1A-Dataset formatting**, escolhe um nome único, a família e o `.list` revisto. Indica a pasta dos excertos se for pedida. Executa as etapas ou a ação conjunta, se disponível. Confirma no registo se há erros e verifica se foram gerados ficheiros na pasta da experiência.

### Treinar SoVITS e depois GPT

Em **1B-Fine-tuned training**, confirma a experiência, a família e os pesos de base. Começa com os valores predefinidos de SoVITS. Com uma só GPU, espera até que SoVITS guarde um checkpoint e treina depois GPT com a mesma experiência. Guarda versões intermédias se possível. O tamanho do lote determina quantos exemplos são processados em conjunto e afeta a memória. O número de épocas determina quantas passagens são feitas pelos dados. Se faltar memória, reduz primeiro o lote. Mantém DPO desativado no primeiro teste e compara os checkpoints com as mesmas referências e frases reservadas. Escuta possíveis omissões, repetições, alterações da voz e pausas pouco naturais.

### Carregar e guardar uma cópia da voz

Atualiza os caminhos na inferência e seleciona o checkpoint GPT, normalmente `.ckpt`, e os pesos SoVITS correspondentes, normalmente `.pth`. Guarda ambos com a versão, as opções, o `.list` corrigido e uma referência curta. Se moveres os dados, atualiza os caminhos no `.list` antes de formatar.

## 6. Resolução de problemas

| Sintoma | Primeira verificação | Ação |
| --- | --- | --- |
| O navegador não se liga | Processo e endereço da consola | Reinicia com o iniciador fornecido e abre o endereço atual. |
| Falta FFmpeg ou recursos de base | Primeiro erro e família | Instala a dependência documentada para a versão e mantém a estrutura. |
| A saída de ASR está vazia | Excertos e idioma do ASR | Testa um excerto reproduzível e confirma a pasta de entrada. |
| A formatação ignora ficheiros | Caminhos e quatro campos do `.list` | Corrige os caminhos e as anotações e volta a formatar. |
| Faltam pesos treinados | Checkpoints e lista de modelos | Verifica os dois ficheiros e atualiza os caminhos. |
| Há palavras em falta ou repetidas | Transcrição e segmentação | Testa uma frase curta, confirma os dois idiomas e divide os textos longos. |
| Falta VRAM | Etapa que falhou e tamanho do lote | Fecha outras tarefas da GPU, reduz o lote e executa as etapas em sequência. |


[GitHub · RVC-Boss](https://github.com/RVC-Boss/GPT-SoVITS)
