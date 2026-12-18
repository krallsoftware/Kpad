# Kpad

**Appunti ad albero, gratuiti e portable per Windows.**

Un progetto KRALL software di Roberto Chiminelli.

[Scarica l'ultima versione](https://github.com/krallsoftware/Kpad/releases/latest) · [Sito ufficiale](https://kpad.krallsoftware.workers.dev/) · [English](README.md)

Kpad organizza appunti, progetti e materiale di studio in un albero di rami e sottorami. Le note possono contenere testo formattato, immagini e semplici tabelle modificabili. Gli archivi sono conservati localmente nei file scelti dall'utente.

## Funzioni principali

- Creazione, spostamento e copia di rami e sottorami.
- Più archivi aperti in schede o finestre separate.
- Ricerca e sostituzione nella nota, nel ramo o nell'intero archivio.
- Testo formattato, immagini e tabelle modificabili.
- Cifratura facoltativa con password e backup datati.
- Confronto con un altro archivio o un backup.
- Esportazione HTML e Markdown e stampa di note e rami.
- Importazione dei file TreePad `.hjt` con ricostruzione della gerarchia. Non è dichiarata la compatibilità con tutti i formati e le edizioni di TreePad.
- Interfaccia italiana e inglese; la lingua cambia al riavvio.

## Download e avvio

1. Apri [Releases](https://github.com/krallsoftware/Kpad/releases/latest).
2. Scarica lo ZIP Windows x64 allegato alla versione.
3. Estrai lo ZIP in una cartella scrivibile e avvia `Kpad.exe`.

**Requisiti:** Windows 10 o 11 x64 e .NET Framework 4.5 o successivo. Kpad non richiede installazione. Il runtime .NET Framework non è incluso nel pacchetto.

Lo ZIP della release contiene programma, guida, esempi e licenze. Gli archivi sorgenti generati automaticamente da GitHub contengono la documentazione di questo repository, non il codice sorgente di Kpad o il pacchetto eseguibile Windows.

## Archivi e aggiornamenti

Gli archivi `.rnt` vengono salvati nella posizione scelta dall'utente e i backup datati accanto al file originale. Le impostazioni e lo stato della sessione rimangono accanto all'eseguibile, nei file `Kpad.settings.json` e `Kpad.state.json`.

Per aggiornare una copia esistente, chiudi Kpad, fai una copia di sicurezza e sostituisci `Kpad.exe`, conservando archivi, backup e impostazioni. Il comando facoltativo di associazione dei file `.rnt` modifica le associazioni dell'utente Windows; non è necessario per l'uso portable.

Ridimensiona le immagini molto grandi prima di inserirle e dividi le raccolte più estese in più archivi. Per creare PDF serve una stampante PDF installata.

Consulta la [guida rapida](guida-kpad.txt).

## Licenza

Kpad è **freeware proprietario**, gratuito anche per uso professionale e commerciale. Le donazioni tramite il sito ufficiale sono facoltative e non sbloccano funzioni aggiuntive.

Si applica la [licenza freeware KRALL 1.0](LICENSE.txt). Modifica e redistribuzione restano riservate salvo autorizzazione del titolare o diritti inderogabili. Questa distribuzione non è open source.

Consulta anche gli [avvisi sui componenti e sulla grafica](THIRD_PARTY_NOTICES.txt).

Copyright © 2026 Roberto Chiminelli. KRALL software è il nome pubblico del progetto, non una società distinta.

## Assistenza

Puoi aprire una [segnalazione](https://github.com/krallsoftware/Kpad/issues) o scrivere a **krallsoft.info@gmail.com**, indicando versione di Kpad, versione di Windows e passaggi per riprodurre il problema. Usa dati dimostrativi e non allegare archivi contenenti informazioni personali.
