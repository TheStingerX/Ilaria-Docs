---
label: "Instalação"
icon: ":cd:"
order: 99
permalink: /non-rvc/tts/voicestudio/installation/
---

# VoiceStudio · Instalação

O VoiceStudio 0.6.0 volta a receber atualizações do repositório original. Stories atribui vozes às personagens e Dubbing mostra a precisão de cada tradutor.

[VoiceStudio v0.6.0](https://github.com/debpalash/VoiceStudio/releases/tag/v0.6.0) · [GitHub](https://github.com/debpalash/VoiceStudio)

## Preparação

Escolhe o pacote 0.6.0 para o teu sistema. No Windows x64 usa o EXE x64, no Apple Silicon o DMG arm64 e no Linux x64 DEB ou AppImage. No Windows ARM, o backend x64 pode correr por emulação. Num Mac Intel, verifica o backend remoto.

## Primeiro teste

Aguarda pela preparação do backend. No gestor de modelos, descarrega o motor necessário e verifica o espaço livre. Gera primeiro uma frase curta.

## Verificação passo a passo

1. Instala o pacote correspondente à arquitetura.
2. Abre a aplicação, verifica o backend, instala um só motor e gera uma frase.
3. Se a aceleração falhar, testa na CPU.

## Instalar e verificar em cada sistema

No Windows 10 ou 11, consulta **Definições → Sistema → Acerca de → Tipo de sistema**. O suporte para ARM64 é experimental e pode executar o backend x64 por emulação em CPU. Para verificar a transferência, compara a soma com `SHA256SUMS.txt`. O programa e a cache dos modelos podem estar em unidades diferentes.

No Apple Silicon, abre o DMG arm64 e move o VoiceStudio para **Aplicações**. Se o macOS impedir a abertura, verifica a origem e a assinatura do pacote. No Linux, instala o DEB na sua pasta com `sudo apt install ./package-name.deb`, usando o nome do ficheiro descarregado, ou torna o AppImage executável e abre-o.

Se o arranque ficar bloqueado, verifica a janela, o backend e por fim o modelo. Se a aceleração falhar, experimenta um motor compatível com CPU e guarda o primeiro erro. Após uma síntese bem-sucedida, reinicia e repete o teste.

[Primeira síntese](first-run.md) · [Modelos e aceleração](engines.md)
