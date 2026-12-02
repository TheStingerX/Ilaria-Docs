---
label: "Instalação"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Instalação

O NoRegretsRVC Beta 0.1.0 prepara fluxos Applio numa interface web e gera notebooks.

[GitHub](https://github.com/HunterThatsMe/NoRegretsRVC) · [Changelog](version-history.md) · [Kaggle notebook](https://github.com/HunterThatsMe/NoRegretsRVC/blob/main/NoRegretsRVC_Kaggle.ipynb)

## Instalação

Instala Node.js 22 ou posterior com npm. Executa os comandos na pasta do projeto. Abre o endereço no terminal e mantém o processo ativo.

~~~bash
git clone https://github.com/HunterThatsMe/NoRegretsRVC.git
cd NoRegretsRVC
node --version
npm install
npm run dev
~~~

O repositório inclui um notebook Kaggle pronto a importar e um fluxo Streamlit.

## Verificar o ambiente local

O estúdio abre no navegador em Windows, macOS ou Linux. O treino e a conversão são executados num ambiente Applio compatível. Usa `npm run lint` para verificar os tipos e `npm run build` para compilar a interface de produção. Se o arranque falhar, verifica a versão do Node e o primeiro erro no terminal. Segue o guia Cloud para usar o notebook incluído.

[Utilização](usage.md) · [Cloud](cloud.md)
