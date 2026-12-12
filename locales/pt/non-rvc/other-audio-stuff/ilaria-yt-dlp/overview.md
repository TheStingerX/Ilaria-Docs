---
label: "Visão geral"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-yt-dlp/
---

# Ilaria YT-DLP · Visão geral

A v3 adiciona perfis Twitch para VOD e transmissões em direto, exportação opcional do chat e análise separada de clipes e arquivos. Descarrega apenas conteúdo autorizado.

[GitHub](https://github.com/TheStingerX/Ilaria-YT-DLP) · [v3](https://github.com/TheStingerX/Ilaria-YT-DLP/releases/tag/v3) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-YT-DLP/resolve/main/Ilaria-YT-DLP%20v3.zip?download=true)

[Visão geral](overview.md) · [Formatos e áudio](formats.md) · [Listas e resolução de problemas](playlists.md)

## Instalar no Windows

Descarrega o ZIP e extrai todo o conteúdo para uma pasta onde possas gravar ficheiros. Mantém `App` junto a `Ilaria YT-DLP.exe`. Abre o executável no Windows 10 ou 11 de 64 bits. Se falhar, usa `App\Start Ilaria YT-DLP.cmd` para ver o erro. O pacote inclui Python, yt-dlp, FFmpeg, FFprobe e Deno.

## Descarregar um vídeo

Cola a ligação de um vídeo que tenhas autorização para descarregar em **General & Formats**. Escolhe a pasta de destino e seleciona **Video + Audio (Best)**. Experimenta o perfil H.264/AAC de 1080p para facilitar a reprodução. Usa **Simulate** para verificar a seleção antes de descarregar.

## Extrair o áudio

Seleciona **Audio Only** e escolhe o formato em **Audio & PP**. MP3 tem ampla compatibilidade, Opus pode poupar espaço e WAV dá jeito para editar. Converter para WAV não recupera os pormenores perdidos na compressão original.

## Legendas, capítulos e cortes

Em **Subtitles, Thumbnails & Files**, escolhe os idiomas e decide se queres guardar as legendas à parte ou incorporá-las. Em **Playlist, Filters & Cuts**, escolhe capítulos ou um intervalo e testa primeiro com um excerto curto. **SponsorBlock** permite marcar segmentos como capítulos ou removê-los do ficheiro final.

## Fila, perfis e resolução de problemas

Cola um URL por linha ou importa uma lista `.txt`. Testa um URL antes de iniciar toda a fila. Exporta um perfil JSON para reutilizar as definições. Se ocorrer um erro, consulta **Log & History**. Se o FFmpeg não for encontrado, verifica `App\bin` ou indica o caminho em **Advanced & CLI**. Se falhar ao gravar, confirma as permissões e o espaço livre.

## Configurar a partir do código-fonte

Instala Python 3.10 ou posterior e FFmpeg. Se precisares de um ambiente JavaScript, instala Deno. Executa `App\Setup.cmd` para criar `App\.venv` e compilar o lançador. Se o terminal não encontrar uma ferramenta instalada, reabre-o e verifica PATH. O ZIP portátil inclui também Qt.

## Verificar a primeira transferência

Espera pela análise completa mesmo que apareça uma miniatura. Em **General & Formats**, usa **Output Folder** e experimenta **Compatible MP4 1080p** para privilegiar H.264/AAC. Desativa **Simulate** antes de **Start Download**. Após o pós-processamento, abre o resultado em **Log & History** ou encontra o ficheiro com **Show in Explorer**.

Em **Audio Only**, testa MP3 VBR ou CBR. Usa WAV ou FLAC para editar sem nova compressão com perdas. Verifica metadados e capa no leitor. Distingue legendas manuais de automáticas. Após um corte, verifica os dois limites e a sincronização das legendas.

Se o extrator falhar, atualiza yt-dlp em **Advanced & CLI → Update yt-dlp** e volta a analisar. Se iniciares uma lista por engano, carrega em **Cancel** e restringe a seleção. Ao reutilizar um perfil, verifica destino, formato e legendas. Remove ligações privadas, credenciais e caminhos locais dos perfis e registos partilhados. Compara uma definição de cada vez na pré-visualização do comando.
