# Changelog

Novità di MD Reader, versione per versione. Le release (APK per Android,
installer e zip per Windows) sono in
[GencoMattia/md-reader-releases](https://github.com/GencoMattia/md-reader-releases/releases).

## 0.7.2 - 2026-12-28

Su PC i comandi non si perdono più mentre leggi.

- Su PC, quando i comandi si nascondono, resta un tasto in alto a destra che li riapre.
- Corretto: su PC i comandi nascosti da un clic sulla pagina o dalla tastiera non tornavano girando la rotella all'indietro. Ora tornano, come sul telefono scorrendo indietro.

## 0.7.1 - 2026-12-27

La linea di avanzamento resta visibile mentre leggi e segna il punto giusto.

- La linea che mostra a che punto sei del capitolo resta visibile anche scorrendo in avanti: i comandi si nascondono come prima, la linea sale in cima alla pagina.
- Corretto: la linea di avanzamento poteva saltare avanti e tornare indietro nei capitoli che alternano battute brevi e paragrafi lunghi. Ora segue il testo, e la tacca del segnapagina usa la stessa misura.

## 0.7.0 - 2026-12-25

Una collezione per mettere da parte brani di testo, ritrovarli con precisione e inserirli dove servono.

- Collezione: metti da parte un pezzo di testo e lo ritrovi quando serve. In lettura tieni premuta una frase e scegli "Metti in collezione": la frase o il paragrafo. Con "Scegli le parole…", col mouse su PC e in Modifica vale per la selezione. Il brano è salvato subito, con capitolo e data; dall'avviso puoi aggiungere i dettagli o annullare.
- Ogni brano può avere una raccolta, delle etichette e una nota. La collezione si apre dalla schermata iniziale o dal menu ⋮ di un capitolo.
- Nella collezione si cerca per inizio di parola, per frase esatta tra virgolette, escludendo una parola con il meno davanti, e si filtra per raccolta, etichetta, capitolo e periodo. "Alla lettera" distingue accenti e maiuscole.
- "Inserisci brano" in Modifica: tocca il punto, scegli il brano e finisce lì, con "Annulla". Con Suggerimento attivo entra come proposta da accettare o rifiutare.
- I brani stanno solo su questo dispositivo e si perdono disinstallando l'app. Dal menu ⋮ della collezione li esporti in uno zip e li importi, anche su un altro dispositivo.

## 0.6.0 - 2026-12-24

Si commenta, si cerca e si propongono modifiche direttamente dalla lettura, e si confrontano le versioni del capitolo.

- Si commenta una frase mentre si legge, senza passare da Modifica. Tieni premuta la frase: si evidenzia e il menu propone "Commenta la frase", accanto a "Commenta il paragrafo" e al segnapagina. Con "Scegli le parole…" allarghi o restringi la selezione con le stesse frecce di Modifica, oppure tocchi una parola per allungarla fin lì, anche nel paragrafo dopo.
- Su PC in lettura si seleziona il testo col mouse: in basso compaiono "Commenta" e "Copia", che sono anche nel menu del tasto destro. Ctrl+C copia il testo senza i numerini delle note.
- Mentre scrivi un commento vedi sopra il passo a cui si riferisce. Se la frase ha già una nota o un suggerimento, l'app lo dice prima di farti scrivere.
- Cerca nel capitolo: la lente in alto (Ctrl+F su PC) evidenzia le occorrenze e ti porta dall'una all'altra. In lettura trova anche le frasi interrotte da un corsivo o da una nota.
- In Modifica la ricerca sostituisce, una per una o tutte insieme con "Annulla". "Tutte" non tocca commenti, testo da eliminare e indirizzi dei link; con Suggerimento attivo ogni sostituzione diventa una proposta.
- Si propone una modifica mentre si legge: tieni premuta la frase, "Proponi una modifica", e riscrivila. Nel file si segnano solo le parole cambiate; lasciandola vuota proponi di eliminarla. Su PC la voce compare selezionando col mouse.
- Anteprima pulita, dal menu ⋮ o dall'elenco delle note: il capitolo senza segni, con tutti i suggerimenti accettati o com'era prima. Da lì "Accetta tutti" e "Rifiuta tutti", con "Annulla".
- Cronologia e confronto, dal menu ⋮: le versioni passate del capitolo, cosa è cambiato in ognuna e rispetto a oggi, oppure due file a confronto, per esempio la v8 e la v9. Si possono ignorare le note.
- Nel riepilogo prima del commit un paragrafo ritoccato si legge una volta sola, con le parole cambiate evidenziate.
- Accanto al nome del file ci sono le parole del capitolo e la differenza dall'ultima versione su GitHub.
- Nell'analisi dello stile un tocco su un passaggio ti porta al suo punto nel testo, e si possono vedere tutti i passaggi di ogni tipo.
- Su PC la tastiera scorre la lettura (frecce, Spazio, Pag su e giù, Inizio, Fine). Ctrl+E passa da lettura a Modifica, Ctrl+S apre il riepilogo del commit, Esc chiude la ricerca o torna alla lettura.
- Novità nell'app: dopo un aggiornamento, alla prima apertura, un pannello mostra cosa è cambiato, comprese le versioni saltate.
- Impostazioni → "Storico aggiornamenti" elenca tutte le versioni con data e novità. Si legge anche senza rete.
- Prima di aggiornare si vede cosa porta la versione nuova: "Cosa porta" nell'avviso della schermata iniziale, e "Cerca" nelle Impostazioni lo mostra prima di installare.
- Corretto: gli avvisi temporanei coprivano i comandi in basso e bisognava aspettare che sparissero. Ora stanno sopra: in lettura, in Modifica anche con la tastiera aperta, e nel riepilogo del commit.
- Corretto: se arrivava una versione nuova da GitHub mentre scrivevi il commento a un paragrafo, il commento poteva finire nel punto sbagliato.
- Corretto: in Modifica, "Frase" con il cursore subito dopo un punto prendeva anche la frase seguente.
- Corretto: l'analisi dello stile contava come testo anche il percorso nascosto dei wikilink.

## 0.5.0 - 2026-12-24

Si legge e si modifica anche senza rete, e riaprendo un capitolo riprendi da dove eri.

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

## 0.4.0 - 2026-12-19

Segnapagina per la revisione e selezione più precisa sul telefono.

- Segnapagina per la revisione: tieni premuto un paragrafo in lettura e scegli "Segnapagina qui". Sotto il paragrafo compare una fascia colorata "Revisione arrivata qui", ben visibile anche scorrendo veloce, e una tacca sulla barra di avanzamento in alto. Riaprendo il file l'app ti propone di tornarci ("Vai"); dal menu ⋮ ci sono "Vai al segnapagina" e "Togli il segnapagina". Un segnapagina per file, salvato sul dispositivo: non modifica il file e non va su GitHub, quindi telefono e PC hanno ciascuno il proprio. Resta agganciato al paragrafo anche se aggiungi commenti o il testo prima cambia.
- La pressione lunga su un paragrafo apre un piccolo menu con "Commenta il paragrafo" e il segnapagina.
- Il segnapagina si vede anche in Modifica: il paragrafo segnato ha lo sfondo colorato e la sottolineatura. Da Modifica lo metti col menu della selezione ("Segnapagina", sul paragrafo del cursore) e "Vai al segnapagina" funziona anche lì.
- Passando tra lettura e Modifica resti allo stesso punto del testo, invece di tornare all'inizio del file.
- Selezione precisa sul telefono: allargando la fine, la selezione si ferma a fine parola e prende la punteggiatura un segno per volta ("bruciarmi", poi ".", poi "»"); restringendo fa lo stesso passo all'indietro. Gli apostrofi dentro le parole ("dell'altra") restano parte della parola.

## 0.3.0 - 2026-12-15

Analisi dello stile, modalità Suggerimento e lavoro su più paragrafi.

- Analisi dello stile (menu ⋮ → "Analisi dello stile…"): segnala i tratti che la ricerca trova più spesso nella prosa generata da un'AI. Sono costruzioni come "non era X, era Y", espressioni abusate nella narrativa dei modelli, emozioni dichiarate invece che mostrate, trattini lunghi negli incisi, connettivi a inizio frase, frasi brevissime in serie, stesso inizio di frase, frasi ripetute nel file e paragrafi dal ritmo uniforme. Mostra anche la punteggiatura della narrazione (virgola prima di "e", punti e virgola) confrontata con la prosa italiana umana. Non dà una percentuale: indica i passaggi da rileggere. Gira tutta sul dispositivo e si aggiorna quando il testo cambia.
- "Evidenzia nel testo": sottolineatura ondulata sui passaggi segnalati (toccandola si legge il motivo) e una barretta a sinistra dei paragrafi dal ritmo uniforme.
- Modalità Suggerimento in Modifica: con l'interruttore "Suggerimento" acceso, il testo scritto diventa un'aggiunta, quello cancellato un'eliminazione (resta barrato) e scrivere sopra una selezione una sostituzione, come i suggerimenti di Google Docs. Vale anche per incolla, taglia e le correzioni della tastiera. Cancellare dentro un proprio suggerimento lo modifica davvero, Backspace salta il testo già eliminato e le modifiche accanto a un suggerimento si uniscono a quello. L'a capo e l'unione di due paragrafi non diventano suggerimenti. L'interruttore resta come lo lasci.
- Si lavora anche su più paragrafi. Un commento evidenzia ogni paragrafo e mette il commento in fondo all'ultimo; l'app lo mostra come un commento solo, e le istruzioni per l'AI lo spiegano. Eliminazioni, sostituzioni (anche dai pulsanti Elimina e Sostituisci), Suggerimento e Sposta mettono un segno per paragrafo e lasciano gli a capo.
- Sul telefono, in Modifica, una riga sopra le scorciatoie aiuta a selezionare con precisione: col cursore in un punto seleziona la parola, la frase o il paragrafo; con del testo selezionato allarga o restringe l'inizio e la fine di una parola alla volta.
- "Sposta" (nel menu della selezione e tra le scorciatoie): seleziona il testo, tocca il punto di arrivo e premi "Sposta qui". Con Suggerimento acceso diventa un'eliminazione all'origine e un'aggiunta nel punto nuovo.

## 0.2.1 - 2026-12-14

Passaggio tra lettura e modifica più chiaro.

- Passaggio tra lettura e modifica più chiaro: sul telefono un pulsante "Modifica" in basso a destra, sempre visibile, e "✓ Fine" in alto per tornare a leggere (anche il tasto Indietro torna alla lettura); su desktop un interruttore "Leggi | Modifica" al centro della barra, che mostra la modalità attuale.
- "Sorgente" si chiama ora "Modifica".
- Interlinea più ampia: 1,8 in lettura, 1,75 in modifica.

## 0.2.0 - 2026-12-13

Nuova interfaccia "Libro" e aggiornamenti dall'app.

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

## 0.1.0 - 2026-12-13

- Prima versione: lettura di file Markdown da GitHub, commenti e suggerimenti CriticMarkup, vista sorgente, commit, temi chiaro, seppia e scuro.
