---
label: "Doppiaggio video"
icon: ":movie_camera:"
order: 95
permalink: /non-rvc/tts/voicestudio/dubbing/
---

# VoiceStudio · Doppiaggio video

VoiceStudio 0.6.0 ripristina gli aggiornamenti dal repository originale. Stories può assegnare voci ai personaggi riconosciuti nel testo e Dubbing mostra la precisione accanto a ogni traduttore.

[VoiceStudio v0.6.0 · Doppiaggio video](https://github.com/debpalash/VoiceStudio/blob/v0.6.0/docs/dubbing/multi-speaker-guide.md)

## Prepara un estratto

1. Importa un breve video e avvia la preparazione della sorgente.
2. Scegli le lingue. Correggi il testo trascritto e poi la traduzione prima di generare il doppiaggio.
3. Se il video ha più parlanti, controlla l’attribuzione dei segmenti e assegna a ciascun parlante la propria voce.
4. Genera poche righe e ascolta il risultato sulla timeline prima di elaborare l’intero video.

## Controlla i tempi ed esporta

Se una battuta è troppo lunga, accorcia la traduzione mantenendo il senso e rigenera il segmento. Controlla le battute sovrapposte e verifica i sottotitoli. Se importi un `.srt` dopo la preparazione, considera che sostituisce testo e tempi correnti. Prima dell’esportazione controlla volume della base, voci e opzioni dei sottotitoli. Riapri il file finale in un lettore separato.

## Dalla sorgente ai segmenti

1. Usa un estratto con due battute e conserva una copia del video originale.
2. Indica la lingua parlata e quella di destinazione. Se l’acquisizione produce segmenti errati, correggi la trascrizione prima della traduzione.
3. Riassegna eventuali segmenti attribuiti al parlante sbagliato. Controlla la voce del parlante e le eccezioni impostate sulla singola riga.
4. Genera solo una piccola parte. Controlla sulla timeline che i periodi di silenzio restino coerenti e che le voci non coprano parti importanti.

## Verifica l’export passo per passo

1. Se una battuta supera lo spazio disponibile, prova prima una traduzione più concisa. Rigenera e ascolta il segmento con i vicini.
2. Verifica la base a un volume che lasci comprensibile il parlato. Riascolta le parti con parlanti sovrapposti.
3. Scegli eventuali sottotitoli. I sottotitoli impressi diventano parte del video, quindi controllali prima di esportare.
4. Apri il file esportato in un lettore separato. Verifica i primi e ultimi secondi e un cambio di parlante a metà.

[Prima sintesi](first-run.md) · [Risoluzione dei problemi](troubleshooting.md)
