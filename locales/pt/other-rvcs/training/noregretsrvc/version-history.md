---
label: "Histórico de versões"
icon: ":scroll:"
order: 96
permalink: /ilaria-rvc/noregretsrvc/version-history/
---

# NoRegretsRVC · Histórico de versões

> **Última versão** · [Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.3.0

FP16 passa a ser a predefinição. As referências ao clipping de gradientes saem da interface. A normalização em dois passos usa −23 LUFS e um teto de −1,0 dBTP. O pré-processamento, a extração e as transferências mostram o progresso.

A exportação de recuperação preserva a configuração do `.pth`. As falhas a zero épocas são detetadas. A interface volta a ligar-se ao atualizar e bloqueia reinícios e atualizações durante o treino.

O Localtunnel aguarda pelo Streamlit e os recursos em falta voltam a ser pedidos. A área de trabalho tem 1060 px, Step 3 tem quatro grupos e as 12 vozes ficam numa secção recolhível.

[GitHub · Beta 0.3.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.3.0)

## Beta 0.2.0

A estimativa exclui o aquecimento da GPU e inclui as gravações. A versão documenta Mel multiescala (512/1024/2048), EMA 0,999, norma máxima 50 e −23 LUFS. Melhoram o diagnóstico, a preservação da respiração e a recuperação FAISS.

O Kaggle carrega ficheiros legíveis do GitHub, sincroniza épocas e verifica RMVPE e ContentVec. O inspetor lê o checkpoint e mostra a confiança. Proposed Apply sugere um ajuste para 155 Hz. Há WAV e vozes Edge britânicas, seleção automática do índice e numeração de duplicados.

[GitHub · Beta 0.2.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.2.0)

## Beta 0.1.0

Adiciona EMA, perda Mel multiescala (512, 1024 e 2048), clipping de gradientes e ajuste de `nprobe` no FAISS. Normalização a −20 LUFS e frequência predefinida de 32 kHz.

Remove a paridade com Applio numa GPU. Com duas T4, lotes de 2 e 4 por GPU equivalem a 4 e 8 efetivos. Corrige a ETA, o total de épocas e as marcas duplicadas. Sem dados detetados, o caminho fica vazio.

[Notas de lançamento · 0.1.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.1.0) · [Cloud](cloud.md)

## Beta 0.0.0

Primeira beta pública e versão base.

[Notas de lançamento · 0.0.0](https://github.com/HunterThatsMe/NoRegretsRVC/releases/tag/v0.0.0)
