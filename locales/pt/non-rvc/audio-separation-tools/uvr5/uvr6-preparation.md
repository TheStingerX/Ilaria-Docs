---
label: "UVR6 (Instalação e utilização)"
icon: ":sparkles:"
order: 90
permalink: /non-rvc/uvr5/uvr6-preparation/
description: "Instala o Ultimate Vocal Remover 6 no Windows, escolhe o pacote para a tua GPU e separa a tua primeira faixa."
---
# Ultimate Vocal Remover 6 (UVR6) | Instalação e utilização

O **Ultimate Vocal Remover 6 (UVR6) v6.0.0** foi lançado a 11 de dezembro de 2026 para **Windows 10 e 11 de 64 bits**. O projeto prevê lançar primeiro a versão para macOS e depois a versão para Linux. Nestes sistemas, consulta o [guia do UVR5](overview.md).

## Escolher e instalar o pacote para Windows

Descarrega os ficheiros para a tua GPU na [página da versão oficial do UVR6](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0).

| Hardware | Instalador | Ficheiros |
| --- | --- | --- |
| NVIDIA GeForce GTX 900 – RTX 40 (ou apenas CPU) | UVR6 | `UVR_v6.0.0_setup.exe` |
| NVIDIA GeForce RTX 50 | UVR6 for RTX 50 Series | `UVR_v6.0.0_RTX50_setup.exe`<br>`UVR_v6.0.0_RTX50_setup-1.bin` |
| AMD Radeon RX 7000 / RX 9000 | UVR6 for AMD Radeon (ROCm) | `UVR_v6.0.0_AMD_setup.exe`<br>`UVR_v6.0.0_AMD_setup-1.bin`<br>`UVR_v6.0.0_AMD_setup-2.bin` |
| AMD Radeon RX 400 – RX 6000 / Intel Arc | UVR6 DirectML | `UVR_v6.0.0_DirectML_setup.exe` |

1. Verifica a transferência. O Windows pode mostrar um aviso do SmartScreen porque os instaladores não têm assinatura digital. Antes de os executares, compara o SHA-256 de cada ficheiro com os valores das [notas oficiais da versão](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.0#checksums-sha-256).
2. Abre o instalador. Se o pacote incluir ficheiros `.bin`, guarda todos os ficheiros na mesma pasta e executa o ficheiro `.exe`.

Podes instalar o UVR5 e o UVR6 no mesmo computador. Se o UVR6 detetar o UVR5, pergunta no primeiro arranque se queres importar os modelos e as definições. Também podes fazê-lo mais tarde através de **Bring Over from UVR5** em **Settings Guide > General**.

## Separar a primeira faixa

1. Abre **Separation**. Usa **Select Input** para escolher o áudio e **Select Output** para indicar a pasta de destino.
2. Em **Choose Model**, usa o modelo incluído **UVR-MDX-NET Inst HQ 5** para separar a voz e o instrumental, ou escolhe **Download More Models** para abrir o **Download Center**.
3. Clica em **Start Processing**. No fim do processamento, clica no botão **Play** ao lado para abrires **Finished Results**. Podes ouvir as faixas separadas, silenciá-las ou ouvi-las a solo, ajustar o volume e exportar uma mistura.

Para um conjunto de dados RVC, ouve a voz isolada e verifica se ficaram vestígios de instrumentos, coros ou artefactos. Se estiveres a preparar o instrumental para uma versão, verifica se ainda se ouvem vozes nessa faixa.

## Modelos e outras funções

- Em **Separation**, o modelo determina a arquitetura utilizada. As famílias compatíveis incluem BS-Roformer, Mel-Band Roformer, SCNet, Bandit, MDX-Net, VR e Demucs.
- **Ensemble** combina os resultados de vários modelos. Clica com o botão direito na lista de modelos para ajustares **Model Weights** quando usares um algoritmo de média.
- **Audio Tools** inclui alinhamento, alteração da duração e da altura tonal e restauro de áudio. Para executar separações e ensembles a partir de scripts, consulta o [guia oficial da linha de comandos](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/COMMAND_LINE.md).

Prime **F1** no UVR6 para abrir a ajuda integrada. Consulta o [guia oficial de instalação](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/INSTALLATION.md) e o [guia de resolução de problemas](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.0/docs/TROUBLESHOOTING.md) para questões relacionadas com a GPU e os registos.
