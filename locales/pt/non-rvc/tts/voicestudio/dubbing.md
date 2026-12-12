---
label: "Dobragem de vídeo"
icon: ":movie_camera:"
order: 95
permalink: /non-rvc/tts/voicestudio/dubbing/
---

# VoiceStudio · Dobragem de vídeo

O VoiceStudio 0.6.0 volta a receber atualizações do repositório original. Stories atribui vozes às personagens e Dubbing mostra a precisão de cada tradutor.

[VoiceStudio v0.6.0 · Dobragem de vídeo](https://github.com/debpalash/VoiceStudio/blob/v0.6.0/docs/dubbing/multi-speaker-guide.md)

## Preparação

Importa um vídeo curto, prepara a origem e escolhe os idiomas. Corrige a transcrição e a tradução. Confirma quem fala em cada segmento e atribui as vozes.

## Primeiro teste

Gera algumas falas e verifica a sincronização. Encurta traduções demasiado longas. Importar SRT pode substituir texto e tempos. Confirma volume e legendas antes de exportar.

## Verificação passo a passo

1. Testa um excerto com duas falas.
2. Corrige transcrição e tradução antes de confirmar os intervenientes.
3. Ajusta falas longas e verifica sobreposições e legendas.
4. Abre o ficheiro final noutro leitor.

## Rever a linha temporal e exportar

Guarda uma cópia do vídeo original. Seleciona o idioma de origem e o de destino antes de gerar. Reatribui as falas mal identificadas e verifica a voz de cada pessoa e as definições específicas de cada linha. Escuta primeiro um excerto com duas falas. Verifica silêncios, sobreposições e o volume de fundo.

Se uma fala exceder o seu intervalo, encurta a tradução preservando o sentido, gera-a de novo e ouve as falas adjacentes. Importar um `.srt` após preparar a fonte substitui o texto e a temporização atuais. Revê as legendas incorporadas na imagem antes de exportar. Num leitor separado, verifica o início, o fim e uma mudança de orador.

[Primeira síntese](first-run.md) · [Resolução de problemas](troubleshooting.md)
