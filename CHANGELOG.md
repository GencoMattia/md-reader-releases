# Changelog

Novità di MD Reader, versione per versione. Le release (APK per Android,
installer e zip per Windows) sono in
[GencoMattia/md-reader-releases](https://github.com/GencoMattia/md-reader-releases/releases).

## 0.5.0

- Senza rete si legge e si modifica: ogni capitolo aperto resta sul dispositivo, si apre subito e poi si aggiorna da GitHub. Se la rete manca, accanto al nome compare "copia offline" e le modifiche aspettano lì finché non puoi salvarle. Funzionano anche le frecce e l'indice della cartella, con l'ultimo elenco visto.
- Riaprendo un capitolo riprendi dal paragrafo che stavi leggendo. È sul dispositivo, come il segnapagina, che resta separato e si mette sempre a mano.
- Le note si lavorano in fila: toccandone una nell'elenco la pagina va al suo punto nel testo, la scheda ha le frecce per la precedente e la seguente, e dopo Risolvi, Accetta o Rifiuta passa da sola alla prossima.
- "Annulla" dopo aver risolto, accettato, rifiutato o eliminato una nota.
- Un commento già scritto si può correggere dalla sua scheda (matita).
- In Modifica, Annulla e Ripeti ricordano le modifiche anche dopo essere passati dalla lettura.
- Nella schermata iniziale "● da salvare su GitHub" segna i capitoli con modifiche non ancora inviate.
- Corretto: il testo scritto mentre un commit era in corso andava perso. Ora resta, come modifica da salvare.
- Corretto: se le stesse righe erano cambiate anche su GitHub, riaprendo il file i segni di conflitto comparivano senza spiegazione. Ora l'app avvisa e ti porta al punto.
- Corretto: con modifiche in sospeso non veniva proposto di andare al segnapagina.
- Corretto: i capitoli aperti con le frecce non comparivano subito tra i recenti.
- Gli errori di rete sono spiegati in italiano, e se GitHub non risponde l'app smette di aspettare dopo 20 secondi.

## 0.4.0

- Segnapagina per la revisione: tieni premuto un paragrafo in lettura e scegli "Segnapagina qui". Sotto il paragrafo compare una fascia colorata "Revisione arrivata qui", ben visibile anche scorrendo veloce, e una tacca sulla barra di avanzamento in alto. Riaprendo il file l'app ti propone di tornarci ("Vai"); dal menu ⋮ ci sono "Vai al segnapagina" e "Togli il segnapagina". Un segnapagina per file, salvato sul dispositivo: non modifica il file e non va su GitHub, quindi telefono e PC hanno ciascuno il proprio. Resta agganciato al paragrafo anche se aggiungi commenti o il testo prima cambia.
- La pressione lunga su un paragrafo apre un piccolo menu con "Commenta il paragrafo" e il segnapagina.
- Il segnapagina si vede anche in Modifica: il paragrafo segnato ha lo sfondo colorato e la sottolineatura. Da Modifica lo metti col menu della selezione ("Segnapagina", sul paragrafo del cursore) e "Vai al segnapagina" funziona anche lì.
- Passando tra lettura e Modifica resti allo stesso punto del testo, invece di tornare all'inizio del file.
- Selezione precisa sul telefono: allargando la fine, la selezione si ferma a fine parola e prende la punteggiatura un segno per volta ("bruciarmi", poi ".", poi "»"); restringendo fa lo stesso passo all'indietro. Gli apostrofi dentro le parole ("dell'altra") restano parte della parola.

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
