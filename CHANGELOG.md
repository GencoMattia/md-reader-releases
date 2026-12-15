# Changelog

Novità di MD Reader, versione per versione. Le release (APK per Android,
installer e zip per Windows) sono in
[GencoMattia/md-reader-releases](https://github.com/GencoMattia/md-reader-releases/releases).

## 0.3.0

- Analisi dello stile (menu ⋮ → "Analisi dello stile…"): segnala i tratti che la ricerca trova più spesso nella prosa generata da un'AI. Sono costruzioni come "non era X, era Y", espressioni abusate nella narrativa dei modelli, emozioni dichiarate invece che mostrate, trattini lunghi negli incisi, connettivi a inizio frase, frasi brevissime in serie, stesso inizio di frase, frasi ripetute nel file e paragrafi dal ritmo uniforme. Mostra anche la punteggiatura della narrazione (virgola prima di "e", punti e virgola) confrontata con la prosa italiana umana. Non dà una percentuale: indica i passaggi da rileggere. Gira tutta sul dispositivo e si aggiorna quando il testo cambia.
- "Evidenzia nel testo": sottolineatura ondulata sui passaggi segnalati (toccandola si legge il motivo) e una barretta a sinistra dei paragrafi dal ritmo uniforme.
- Modalità Suggerimento in Modifica: con l'interruttore "Suggerimento" acceso, il testo scritto diventa un'aggiunta, quello cancellato un'eliminazione (resta barrato) e scrivere sopra una selezione una sostituzione, come i suggerimenti di Google Docs. Vale anche per incolla, taglia e le correzioni della tastiera. Cancellare dentro un proprio suggerimento lo modifica davvero, Backspace salta il testo già eliminato e le modifiche accanto a un suggerimento si uniscono a quello. L'a capo e l'unione di due paragrafi non diventano suggerimenti. L'interruttore resta come lo lasci.
- Si lavora anche su più paragrafi. Un commento evidenzia ogni paragrafo e mette il commento in fondo all'ultimo; l'app lo mostra come un commento solo, e le istruzioni per l'AI lo spiegano. Eliminazioni, sostituzioni (anche dai pulsanti Elimina e Sostituisci), Suggerimento e Sposta mettono un segno per paragrafo e lasciano gli a capo.
- Sul telefono, in Modifica, una riga sopra le scorciatoie aiuta a selezionare con precisione: col cursore in un punto seleziona la parola, la frase o il paragrafo; con del testo selezionato allarga o restringe l'inizio e la fine di una parola alla volta.
- "Sposta" (nel menu della selezione e tra le scorciatoie): seleziona il testo, tocca il punto di arrivo e premi "Sposta qui". Con Suggerimento acceso diventa un'eliminazione all'origine e un'aggiunta nel punto nuovo.

## 0.2.1

- Passaggio tra lettura e modifica più chiaro: sul telefono un pulsante "Modifica" in basso a destra, sempre visibile, e "✓ Fine" in alto per tornare a leggere (anche il tasto Indietro torna alla lettura); su desktop un interruttore "Leggi | Modifica" al centro della barra, che mostra la modalità attuale.
- "Sorgente" si chiama ora "Modifica".
- Interlinea più ampia: 1,8 in lettura, 1,75 in modifica.

## 0.2.0

- Nuova interfaccia "Libro": durante la lettura le barre si nascondono e tornano scorrendo indietro (sul telefono anche toccando la pagina), con una linea di avanzamento.
- Titolo centrato, rientro di prima riga tra i paragrafi, note a margine più discrete.
- Frecce per passare al file precedente o successivo della cartella.
- Sul telefono i comandi sono in basso (Indice, Testo, Note, Sorgente, Salva). Con la tastiera aperta restano solo le scorciatoie dell'editor, con Annulla, Ripeti e Chiudi tastiera, e i commenti si scrivono in un riquadro sopra la tastiera.
- Pannello Aa per tema, dimensione e carattere.
- Commento generale su tutto il file.
- Istruzioni per l'AI: un testo Markdown da copiare o scaricare che spiega come gestire commenti e suggerimenti.
- Copia e condividi il link GitHub del file. Su Android MD Reader compare in "Condividi" e può aprire i link GitHub ai file .md.
- Nuova icona.
- Aggiornamenti dall'app: avviso nella schermata iniziale e "Cerca" nelle Impostazioni, con download e installazione.

## 0.1.0

- Prima versione: lettura di file Markdown da GitHub, commenti e suggerimenti CriticMarkup, vista sorgente, commit, temi chiaro, seppia e scuro.
