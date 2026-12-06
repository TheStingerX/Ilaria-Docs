---
label: "AMD Preview"
icon: ":desktop_computer:"
order: 98
permalink: /ilaria-rvc/amd-preview/
---

# Ilaria RVC 3.0.0 AMD Preview

> **[Ilaria RVC 3.0.1](https://github.com/TheStingerX/Ilaria-RVC/releases/tag/v3.0.1)** · Em NVIDIA, abre **System → Updates & App → Check for Updates**, instala **3.0.0.1** com **Download & Restart** e procura novamente a **3.0.1**. Para atualizar manualmente em NVIDIA ou AMD Preview, fecha a app e extrai o ZIP para a pasta da versão 3.0.0 que contém `Ilaria RVC.exe`. Substitui os ficheiros e volta a abrir a app. [3.0.1 ZIP](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.1/ILARIA_RVC-3.0.1-update.zip?download=true)

[Descarregar AMD Preview 3.0.0 (ZIP · 5,95 GB)](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/3.0.0/ILARIA_RVC-3.0.0-AMD.zip?download=true)

Para Radeon compatíveis, usa o pacote AMD Preview 3.0.0. No Windows 11, configura Ubuntu 22.04 em WSL2 com WSLg e ROCm 6.4.2, extrai o ZIP e abre `Ilaria RVC.exe`. Em Ubuntu 22.04 nativo, usa o script incluído. Consulta `README-AMD.md` para os requisitos. Inclui PyTorch 2.6.0 e pacotes ROCm. Os testes em Radeon continuam pendentes.

## AMD Preview 2.5.1 anterior

A AMD Preview é um pacote separado da versão 2.5.1 para Radeon compatíveis no Windows 11 com WSL2 ou Ubuntu 22.04 nativo. Usa Python 3.10, PyTorch 2.6.0 e ROCm 6.4.2.

!!!warning Preview
O pacote e o launcher foram verificados. O treino completo, a retoma e a conversão de voz em Radeon continuam por validar.
!!!

### Descarregar

[AMD Preview ZIP · 5.9 GB](https://huggingface.co/TheStinger/Ilaria_RVC/resolve/main/releases/2.5.1/ILARIA_RVC-2.5.1-AMD.zip?download=true) · [SHA-256](https://huggingface.co/TheStinger/Ilaria_RVC/blob/main/releases/2.5.1/ILARIA_RVC-2.5.1-AMD.zip.sha256)

Extrai o ZIP para uma pasta própria. Inclui quatro wheels da AMD para Linux, pesos base e amostras de silêncio. O primeiro arranque precisa de internet. Instala o controlador e o ROCm em separado.

### Radeon compatíveis com WSL2

A tabela segue a matriz da AMD para ROCm 6.4.2. Consulta a matriz Linux para Ubuntu nativo.

| Radeon | ROCm 6.4.2 · WSL2 |
| --- | --- |
| RX 9000 | RX 9060, RX 9060 XT, RX 9070, RX 9070 XT, RX 9070 GRE |
| RX 7000 | RX 7800 XT, RX 7900 GRE, RX 7900 XT, RX 7900 XTX |
| PRO | W7700, W7800, W7800 48GB, W7900, W7900 Dual Slot |
| AI PRO | R9700 |

[AMD · WSL2](https://rocm.docs.amd.com/projects/radeon-ryzen/en/docs-6.4.2/docs/compatibility/wsl/wsl_compatibility.html) · [AMD · Ubuntu](https://rocm.docs.amd.com/projects/radeon-ryzen/en/docs-6.4.2/docs/compatibility/native_linux/native_linux_compatibility.html)

### Instalar no Windows 11

~~~powershell
wsl --install -d Ubuntu-22.04
~~~

Instala Ubuntu 22.04 no WSL2 a partir do PowerShell. Cria o utilizador Ubuntu, instala o controlador Radeon no Windows e ROCm 6.4.2 no Ubuntu. Executa `rocminfo`, instala os pacotes e abre `RUN_ILARIA_RVC_AMD.bat` no Windows. [AMD WSL2](https://rocm.docs.amd.com/projects/radeon-ryzen/en/docs-6.4.2/docs/install/wsl/install-radeon.html)

O ROCm nativo no Windows não suporta oficialmente treino ML. O launcher usa WSL2. [AMD](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/limitations/limitationsrad.html)

### Instalar no Ubuntu nativo

Instala o controlador e ROCm 6.4.2. Verifica `rocminfo`, instala os pacotes e executa `bash RUN_ILARIA_RVC_AMD.sh` na pasta extraída. [AMD Linux](https://rocm.docs.amd.com/projects/radeon-ryzen/en/docs-6.4.2/docs/install/native_linux/install-radeon.html)

### Pacotes do Ubuntu

~~~bash
sudo apt update
sudo apt install python3.10 python3.10-venv python3.10-dev gcc-12 g++-12 make ffmpeg libsndfile1
~~~

Quando o servidor estiver pronto, abre a interface local. [Ilaria RVC](http://127.0.0.1:6969)

### Verificar a GPU

~~~powershell
.\RUN_ILARIA_RVC_AMD.bat --check
~~~

~~~bash
bash RUN_ILARIA_RVC_AMD.sh --check
~~~

O teste verifica retropropagação FP32 e ContentVec sem abrir a interface. O treino começa com uma GPU em FP32. A atualização integrada está desativada.
