---
label: "Instalação"
icon: ":cd:"
order: 99
permalink: /ilaria-rvc/noregretsrvc/installation/
---

# NoRegretsRVC · Instalação

NoRegretsRVC Beta 0.6.1 · Applio 3.7.2 · Gradio 6.33.0

**Kaggle.** Importa o notebook oficial, ativa Internet e GPU e corre Setup e Launch. Gradio Share é a predefinição. Mantém a ligação privada.

**Lightning AI.** Importa o notebook, instala em CPU se necessário e muda para GPU antes de abrir a porta 6969. Os ficheiros persistem. O desligamento automático é configurável. Sem BF16 nativo usa FP16.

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


## Verificar o ambiente local

O estúdio abre no navegador em Windows, macOS ou Linux. O treino e a conversão são executados num ambiente Applio compatível. Usa `npm run lint` para verificar os tipos e `npm run build` para compilar a interface de produção. Se o arranque falhar, verifica a versão do Node e o primeiro erro no terminal. Segue o guia Cloud para usar o notebook incluído.

[Utilização](usage.md) · [Cloud](cloud.md)
