---
label: "AICoverMaker · Instalação"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/aicovermaker/installation/
---

# AICoverMaker · Instalação

O AICoverMaker é uma versão do Applio mantida por Eddycrack864 para criar covers com conversão de voz. Este guia usa a versão v1.0.5. Comece com uma gravação e um modelo de voz que você tenha permissão para usar.

## Escolha como instalar

1. Abra a seção **Assets** da versão. No Windows, use o pacote pré-compilado se estiver disponível. A opção **Source code (zip)** contém o código-fonte e depende do iniciador para configurar as dependências.
2. Extraia o pacote inteiro para uma pasta com permissão de escrita e preserve a estrutura interna. Se o sufixo da versão no nome da pasta do código-fonte causar erros de dependências, renomeie a pasta para `rvc-ai-cover-maker-ui`.
3. No Windows, execute `run.bat`. No Linux, use o código-fonte e execute `bash run.sh` na pasta do projeto. Aguarde o fim da configuração inicial antes de abrir outra instância.
4. Abra o endereço local mostrado no terminal. Mantenha o terminal aberto enquanto trabalha e encerre o aplicativo ao terminar.

## Verifique a primeira execução

Aguarde o carregamento da interface antes de importar arquivos grandes. Se a interface não abrir, leia o primeiro erro no terminal. Verifique a extração completa, a permissão de escrita e os downloads. Se o navegador não se conectar, confira o endereço e a porta da execução atual e verifique se o servidor continua ativo.

## Prepare um teste curto

Escolha um trecho WAV curto, um checkpoint RVC pronto para inferência e seu índice correspondente, se disponível. Use a primeira execução bem-sucedida como referência e mude um elemento por vez.

[Versão oficial](https://github.com/Eddycrack864/RVC-AI-Cover-Maker-UI/releases/tag/v1.0.5) · [Crie seu primeiro cover](usage.md)
