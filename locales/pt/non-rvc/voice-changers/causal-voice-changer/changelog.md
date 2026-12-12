---
label: "Changelog"
icon: ":memo:"
order: 94
permalink: /non-rvc/causal-voice-changer/changelog/
description: "Histórico completo de versões e changelog do Causal Voice Changer (CVC) da v0.1.0 à v0.5.0, com suporte a GPUs NVIDIA antigas, base 100 Hz v4 e melhorias em tempo real."
---
# Changelog do Causal Voice Changer

[Lançamentos no GitHub](https://github.com/mojowozo/Causal-Voice-Changer/releases)

## v0.5.0 (11/12/2026)

A v4.5 passa a ser a base predefinida do treino. O Realtime transfere automaticamente um detetor de tom e um codificador de conteúdo mais resistentes ao ruído, lida melhor com passagens irregulares e erros de oitava, adiciona um controlo de formantes, desativa por predefinição a atenuação de agudos e corrige o alinhamento das tramas do índice. A janela de treino inclui um menu para retomar sessões anteriores ou apagar os respetivos dados.

[GitHub: v0.5.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.5.0)

---

## v0.4.7 (04/12/2026)

O Realtime acrescenta um controlo de contexto anterior com uma predefinição de 0,5 segundos, move o ganho de entrada global para Audio > Input e a suavização global de vogais para Sound cleanup. O Hushwire ganha um seletor de modelos com c20 por predefinição. O ajuste de agudos está desativado por predefinição nas vozes v4.5, a duração dos blocos é indicada em milissegundos e os controlos de deslize no Windows acompanham o arrasto corretamente. O treino guarda a fila ao fechar e mostra a média de passos por segundo dos últimos 20 passos.

[GitHub: v0.4.7](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.7)

---

## v0.4.6 (03/12/2026)

Um filtro de sobreamostragem mais seletivo reduz os harmónicos espelhados nas vozes treinadas com a base v4.5. O treino é mais rápido, o ajuste de agudos foi revisto e foi corrigida uma falha rara no Windows ao trocar de voz.

[GitHub: v0.4.6](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.6)

---

## v0.4.5 (02/12/2026)

Adiciona a base de treino opcional v4.5, com menos aliasing nos harmónicos agudos e ajustes para melhorar as respirações. A biblioteca indica que vozes podem ser atualizadas ou treinadas de novo. O Realtime inclui um atalho para a monitorização e filtros de dispositivos de áudio no Windows, lida melhor com microfones demasiado brilhantes e corrige silêncios intermitentes nas gravações, 10 ms de latência adicional e a gravação do tamanho dos blocos. A biblioteca inclui um ícone de pasta.

[GitHub: v0.4.5](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.5)

---

## v0.4.4.1 (30/11/2026)

Torna o arranque e a configuração no Windows mais fiáveis com Python local, adiciona um botão de suavização no Realtime e corrige texto cortado quando não há modelos. O tratamento do volume por trama no treino pode reduzir as oscilações com entradas baixas depois de voltar a treinar.

[GitHub: v0.4.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4.1)

---

## v0.4.4 (29/11/2026)

Corrige uma fuga de memória ao trocar de voz em direto, suaviza as falhas do buffer com transições e reduz o aliasing dos harmónicos nos modelos v4. A biblioteca permite eliminar vozes completas, o Hushwire acrescenta cerca de 31 ms de latência e os blocos têm 20 ms por predefinição.

[GitHub: v0.4.4](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.4)

---

## v0.4.3.1 (29/11/2026)

Corrige um erro `ResBlock.soft` no Windows e nas compilações distribuídas. O atualizador passa a aceitar números de versão de quatro componentes.

[GitHub: v0.4.3.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3.1)

---

## v0.4.3 (29/11/2026)

Adiciona um filtro passa-baixo ligado por predefinição para reduzir o aliasing do modelo v4 e uma curva de pitch com predefinições e um gráfico personalizável.

[GitHub: v0.4.3](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.3)

---

## v0.4.2.1 (24/11/2026)

Corrige a breve degradação do áudio após mudar de voz em direto.

[GitHub: v0.4.2.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2.1)

---

## v0.4.2 (24/11/2026)

Prepara a nova voz em segundo plano e muda no bloco seguinte. O noise gate comum atua depois de Hushwire ou RNNoise. Foram revistos os filtros de entrada e a gestão dos picos.

[GitHub: v0.4.2](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.2)

---

## v0.4.1 (22/11/2026)

Move o noise gate para **Audio**, permite saída ASIO mono e corrige Markdown no atualizador.

[GitHub: v0.4.1](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.1)

---

## v0.4.0 (22/11/2026)

Adiciona blocos de 10 ms, um limite inferior opcional de tom, um noise gate mais suave e uma leitura de latência corrigida. Não é preciso voltar a treinar.

[GitHub: v0.4.0](https://github.com/mojowozo/Causal-Voice-Changer/releases/tag/v0.4.0)

---

## v0.3.3.1 (21/11/2026)

- **Suporte a GPUs NVIDIA antigas:** Adicionado suporte para placas NVIDIA anteriores removidas pelo CUDA 13 (séries GeForce GTX 900/10, TITAN X/Xp/V, Quadro M/P) usando a build PyTorch CUDA 12.6 (`cuda-pascal` / `run-realtime-gtx10.bat` / `run-training-gtx10.bat`).

---

## v0.3.3 (21/11/2026)

- **Estabilidade em tempo real:** Melhorias de desempenho para que um período glotal não exceda o período causal (`10 ms`) causando degradação (não exige reconstruir modelos).
- **Correções no Windows e atualizador:** Corrigida a transparência no Windows e um bug em que, após atualizar, o app podia tentar usar o motor antigo.

---

## v0.3.2 (20/11/2026)

- Atualização menor que melhora a qualidade sonora geral tanto no treino quanto na inferência em tempo real.

---

## v0.3.1 (20/11/2026)

### Novidades
- Adicionado um **atualizador integrado** diretamente no aplicativo. A verificação automática fica ativa por padrão e pode ser desativada na página **About**.

### Correções e melhorias
- Corrigido um bug no Windows que podia impedir a detecção de GPUs.
- Melhorado o tratamento em tempo real para vozes graves, aprimorando a saída.

---

## v0.3.0 (19/11/2026)

Atualiza o modelo base padrão de 100 Hz para a **v4 (`causalvc-base-v4-100hz`)** mantendo 50 ms de latência de modelo e suporte completo a CUDA Graphs.

- **Risadas, suspiros e sussurros melhores:** Troca binária voz/sem voz substituída por confiança contínua de periodicidade (`0..1`), mesclando harmônicos e sopro suavemente.
- **Condicionamento espectral CUDA-Graph e âncora L2-SP:** Vozes treinadas com fala calma preservam risadas e sussurros naturais.
- **Faixa de pitch ampliada (`32 Hz - 1400 Hz`):** Rastreamento do vocal fry grave até notas de soprano com adaptação natural de registro para cima.
- **Rejeição de silêncio e cliques:** Nova loss dedicada ao piso de silêncio reduz cliques de microfone em ~33-40 dB mesmo com *Ignore background sounds* desligado.
- **Compatibilidade transparente:** Instalações existentes atualizam `weights/causalvc-base/` automaticamente e vozes `.cvc` anteriores (50 Hz e 100 Hz) seguem funcionando sem alterações.

---

## v0.2.0 (19/11/2026)

Muda o modelo base padrão e o front-end de streaming de **50 Hz (quadros de 20 ms)** para **100 Hz (quadros de 10 ms)**.

- **Menor latência (`50 ms`):** Baseado no `causalvc-base-v3-100hz`, reduz o atraso do modelo de `60 ms` para `50 ms` dobrando a resolução em consoantes rápidas e respirações.
- **Fim do aliasing harmônico:** Roll-off Nyquist suave (`exc="bandlimit"`) e interpolação fracionária contínua do pitch (`smooth_in="p"`).
- **Rastreamento em notas agudas (`350-1000+ Hz`):** Pitch tracker re-destilado (`-3` a `+14` semitons) e codificador ampliado (EARS + VCTK + LibriTTS-R) evitando falhas ou saltos de oitava.
- **Correções de treino e `.cvc`:** Corrigido bug de `--perturb` em arquivo único, detecção automática de largura de banda (`detect_fmax`) para áudios 16/24 kHz, opção **Random microphone colour** e empacotamento automático de codificadores personalizados (~46 MB).
- **Streaming CUDA Graph:** Suporte total a CUDA Graph em 100 Hz até blocos de `10 ms` / `20 ms`.

---

## v0.1.1 (17/11/2026)

- **Janelas pré-compiladas nos releases:** Os pacotes Windows (`.zip`) e Linux (`.tar.gz`) já trazem as janelas prontas sem exigir `.NET 10 SDK` nem `Rust`.
- **Correção AMD Radeon RX 6000 no Windows:** Corrigida a ordem de carregamento de bibliotecas antes do PyTorch para iniciar o ROCm (`"The engine is not available"` / erro Windows `1114`).
- **Correções no launcher:** Garante uso do ambiente Python instalado pelos launchers, exibe detalhes de Python/PyTorch em erros de inicialização e respeita `CAUSALVC_GPU`.

---

## v0.1.0 (17/11/2026)

Primeiro lançamento público do **Causal Voice Changer**:
- Trocador de voz em streaming 48 kHz com look-ahead de 60 ms.
- **App de treino** (`run-training.bat` / `run-training.sh`) em `bfloat16`, com fila de treinos e sem precisar cortar silêncios manualmente.
- **App em tempo real** (`run-realtime.bat` / `run-realtime.sh` - WinUI 3 no Windows, COSMIC no Linux) com pitch/Index por voz, Hushwire/RNNoise, **Soften sudden treble**, CUDA Graphs, gravação, entrada de arquivo e ASIO no Windows.
- Formato único `.cvc` e suporte a GPUs NVIDIA CUDA e AMD ROCm.
- **Nota de licença:** Modelo base treinado com EARS, VCTK e LibriTTS-R (uso não comercial devido ao EARS).
