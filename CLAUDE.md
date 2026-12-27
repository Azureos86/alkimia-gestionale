# Gestionale Alkimia: istruzioni per Claude

Gestionale dell'**Associazione Culturale Alkimia** di Gubbio (associazione culturale, **non** è una APS).
Lo usa soprattutto Andrea, il tesoriere, che è anche l'amministratore. Altri membri del direttivo
possono avere accessi per modulo.

Rispondi e scrivi sempre in **italiano**: interfaccia, messaggi, commit.

## Regole fisse

- **Push su `main` solo dopo una conferma esplicita di Andrea** ("push", "fai il push"…).
  Prima del push fai il commit in locale, spiega cosa cambia e chiedi.
- **Il repository è pubblico** (GitHub Pages): non deve mai contenere dati personali (codici fiscali,
  indirizzi, telefoni, email dei soci), dati dei tesserati, importi o documenti contabili.
  Questi dati stanno solo nel database Supabase.
- Non chiedere e non usare mai la chiave `service_role`/secret di Supabase né la chiave SMTP di Brevo.
  La chiave *publishable* nel codice è pubblica per natura: va bene.
- Prima di modifiche **distruttive** al database (delete, drop, update di massa) chiedi ad Andrea.
  Le modifiche additive (nuove colonne, tabelle, funzioni) si possono fare, spiegandole.
- Non inserire credenziali nei browser.

## Architettura

- **Frontend**: un solo file, `index.html` (HTML + CSS + JS vanilla, nessun build step).
  Contiene in testa il CSS e il logo in base64. Si modifica direttamente.
  Librerie da jsDelivr: supabase-js 2.45.4 (sempre); caricate solo quando servono:
  ExcelJS 4.4.0 (stampe), PizZip 3.3.0 + docxtemplater 3.71.1 (documenti Word),
  pdf-lib 1.17.1 (fascicolo PDF).
- **Hosting**: GitHub Pages da `main` → https://azureos86.github.io/alkimia-gestionale/
  PWA con `manifest.webmanifest` e icone (Andrea la usa su iPhone 17 Pro Max). Nessun service worker.
- **Database e login**: Supabase, progetto `adrmsohqaeactqgaybwe`
  (`https://adrmsohqaeactqgaybwe.supabase.co`). Usa il connettore Supabase (MCP) per SQL e migrazioni.
  Prima di cambiare lo schema guarda lo stato reale con `list_tables`/`list_migrations`
  e dopo le modifiche lancia `get_advisors` (security).
- **Login**: codice OTP via email (8 cifre) o magic link, niente password. SMTP custom con Brevo.
  Tiscali a volte rifiuta le mail di Brevo: se Andrea non riceve il codice, il codice si legge
  nei log transazionali di Brevo (lui è loggato nel browser).
- **Modelli Word**: cartella `modelli/` (docx con segnaposto `{campo}` per docxtemplater).
  Non contengono dati personali: i dati arrivano dal DB al momento della generazione.

## Permessi

- Tabella `utenti` (email → `is_admin`, `permessi` jsonb per modulo: `none` / `read` / `write`).
- Moduli: `rendiconto` (cruscotto e rendiconto), `prima_nota`, `eventi`, `tessere`, `adempimenti`, `soci`.
- RLS su tutte le tabelle con le funzioni `can_read(modulo)`, `can_write(modulo)`, `is_admin()`.
  Ogni nuova tabella deve avere RLS e policy coerenti con un modulo.
- `registro`: audit automatico (trigger `trg_registro`) visibile solo agli amministratori.
- `presidente_privato` (dati personali del presidente per le dichiarazioni) e `allegati_import`:
  solo amministratori.

## Tabelle principali

- `movimenti`: prima nota. `tipo` E/U, `importo` sempre positivo, `causale` (codice del piano dei conti;
  **null = "da classificare"**), `esercizio` (anno di competenza, separato dalla `data`), `evento`, `voce`,
  `conto` (cc / contanti / prepagata / paypal), `rendicontabile` + `documento` (spese da rendicontare
  al contributo del Comune).
- `esercizi`: saldo iniziale per anno, calcolato in automatico dal saldo finale dell'anno prima.
  Non c'è chiusura d'esercizio. Funzioni `riepilogo(p_anno)` e `anni_disponibili()`.
- `eventi`: festival e altre iniziative, con `data`/`data_fine`, `edizione`, `preventivo` (jsonb con
  voci di entrata e uscita, codice, importo).
- `tesserati`, `tessere`: tessere annuali anche di non soci; **la tessera dell'anno dopo si paga l'anno prima**.
- `soci`: libro soci, senza quote.
- `adempimenti`: checklist per anno (stato, scadenza, link al file sul Drive, `dati` jsonb per i documenti).
  `associazione`: una riga con i dati dell'associazione.
- `partite` (sezione "Partite aperte"): soldi in sospeso tra Alkimia e una persona. `verso` = `da_restituire`
  (spesa anticipata da qualcuno, codici B) o `da_incassare` (incasso tenuto da qualcuno da versare, codici A);
  `stato` aperta/chiusa. Non sono in prima nota finché aperte: `chiudi_partite(ids, conto, data, esercizio)`
  crea un movimento per partita (U o E), sposta gli allegati e chiude, in una transazione. Se si elimina quel
  movimento la partita torna aperta (trigger `mov_partita`). Nessuna funzione "rinuncia": si usa solo "Elimina" sulla riga. C'è un riquadro per persona, chiuso all'apertura; nella finestra di chiusura si tolgono le spunte a quelle da lasciare aperte. Nel cruscotto non si
  mostra nulla; nella scheda evento compaiono i totali da restituire/incassare.
- `allegati`: file dei movimenti nel bucket Storage privato `allegati` (percorso `<id movimento>/<uuid>-<nome>`, oppure `p-<id partita>/…` per le partite aperte;
  ogni allegato ha `movimento` e/o `partita`).
  Lettura con `can_read('prima_nota')`, caricamento ed eliminazione con `can_write('prima_nota')`.

## Regole contabili

- Piano dei conti: entrate **A1** quote associative, **A2** erogazioni liberali, **A3** contributi enti
  pubblici, **A4** contributi da non soci; uscite **B1** materie prime/merci, **B2** servizi,
  **B3** prodotti per attività, **B4** bolli e oneri statali, **B5** uscite diverse.
- I rimborsi ricevuti si registrano come **entrate con causale B** (riducono la spesa nel rendiconto).
- Gli eventi 2023–2025 contengono solo le edizioni del festival Alkimia (XV, XVI, XVII); per gli importi
  fa fede il movimento in prima nota.
- Il contributo del Comune (contributo partecipativo) si chiede a marzo–aprile e si rendiconta a inizio
  anno successivo con Allegato 4 (consuntivo), Allegato 5 e dichiarazione ritenuta. Le spese da
  rendicontare sono i movimenti `rendicontabile` dell'esercizio, anche non collegati all'evento.

## Convenzioni dell'interfaccia

- Tema chiaro sempre. Tre impaginazioni: **computer** (le modifiche pensate per il telefono non lo devono toccare),
  **telefono dritto** (`stretto.matches`: ≤ 700 px) e **telefono in orizzontale** (`telefono.matches` ma non `stretto`),
  dove ci sono le stesse tabelle del computer, che però scorrono con la pagina.
- Su telefono dritto gli elenchi non sono tabelle ma `<ul class="lista">` di `riga({apre, titolo, chip, valore, sotto, nota})`
  (testi già passati da `esc()`): si tocca la riga per aprirla, con `apre` = `tipo:id` e il tipo descritto in `APRE`.
  In un elenco le righe sono tutte alte uguali: i testi lunghi stanno su una riga e si tagliano (`.tt`; in `sotto` ogni testo va in uno `<span>`,
  `data` = non si accorcia, `cede` = si accorcia per primo). Nelle tabelle (computer e orizzontale) lo stesso si ottiene con `<td class="una"><div><span class="tt">`
  (larghezza `--l`). Il testo intero si legge aprendo la riga, passandoci sopra con il mouse o, se la riga non si apre, toccandola (`testoTagliato`).
  Libro soci e rendiconto sono rimasti tabelle e devono stare in 440 px: colonne secondarie `hs`, "Modifica" ridotto a ✎.
  Classi `hs`/`hs-i` = nascondi su telefono dritto, `ss`/`ss-i` = mostra solo lì.
- Testata di ogni sezione con `testa(titolo, comandoPrincipale, altriComandi, spiegazione)`: su telefono dritto gli altri comandi
  e la spiegazione stanno sotto "⋯". Pulsante principale con `nuovo(id, lungo, corto)`, ricerca con `cerca(...)`,
  filtri a scomparsa con `btnFiltri(n)`. L'ordinamento su telefono si sceglie nei filtri: `ordina(v)` + `bindOrdina()`, voci in `ORDINI`.
  Scelte con i conteggi con `schede(...)`; parti che si aprono con `apriRiga(nome, ...)`, che restano aperte dopo un salvataggio.
- Finestre su telefono dritto: un campo per riga, quelli corti (classe `meta`) affiancati a due a due; nel movimento i dati meno usati
  (classe `raro`) stanno sotto "Altri dati" (`altriDati`). Importi con `inputmode="decimal"`,
  tranne i saldi dei conti: possono essere negativi e quel tastierino non ha il segno meno.
  I campi di finestre e filtri sono tutti alti uguali (38 px, 44 su telefono); i menu a tendina hanno `appearance: none` e una freccia disegnata, perché Safari ignora l'altezza di quelli di sistema.
  Su telefono i campi devono avere testo da almeno 16 px, altrimenti iOS ingrandisce la pagina.
- Su telefono (`telefono.matches`: ≤ 700 px, oppure touch in orizzontale alto ≤ 500 px) l'app si apre sul menu con le icone (`vMenu`, vista `menu`, indirizzo senza `#`)
  e nelle sezioni resta fisso in alto "‹ Menu"; sul computer c'è la barra delle sezioni e il menu non esiste.
  Una sezione nuova va aggiunta in `views()` e in `ICONE`. Chi ha una sola sezione non vede il menu.
  La cronologia del browser ricorda la posizione (`segnaPagina`, `tornaAlMenu`): il gesto "indietro" torna al menu
  e, se c'è una finestra aperta, chiude quella.
- Selettore anno unico in alto (`ANNO`, salvato in localStorage) valido per tutte le sezioni.
- Colonne delle tabelle ordinabili con `sh(view, key, label)` + `sortList(...)`; sul computer le intestazioni restano fisse.
- I codici A1–B5 mostrati come `.chip` hanno la spiegazione al passaggio del mouse / al tocco
  (`tooltipCodici`).
- Stampe in Excel nello stile dei PDF di Andrea: file separati per movimenti, rendiconto, cruscotto,
  eventi (singolo o tutti) e tessere.
- Le finestre (`<dialog>`) hanno i loro listener: il gestore globale dei click ignora i click dentro i dialog.
- Salvataggi: le finestre usano `alSalva(form, fn)` (un solo invio alla volta) e gli update passano da
  `aggiorna(tabella, riga, colonna, valore)`, che segnala se la riga non esiste più.
- Dopo un salvataggio: `fatto(finestra, messaggio, DOPO.xxx)` chiude, conferma e ricarica solo i dati toccati.
  Ogni dato di `S` è descritto in `FONTI` (permesso, valore vuoto, lettura); in `DOPO` c'è cosa ricaricare.
  Una nuova tabella va aggiunta in `FONTI` e, se serve, in `DOPO`.
- Le finestre con dati si aprono con `apri(id)`: se si chiudono con modifiche non salvate chiedono conferma. Le altre con `mostra(id)`.
- `render(true)` mantiene la posizione nell'elenco (dopo i salvataggi); `render()` riparte dall'alto.
- Librerie esterne con `libreria(percorso)`, download con `scaricaBlob(blob, nome)`.
- `loadAll()` raccoglie i dati in `N` e li passa in `S` tutti insieme; `ANNO` cambia solo a caricamento riuscito
  (nel frattempo l'anno scelto è in `annoRichiesto`).
- Eliminazioni con allegati: prima le righe nel database, poi i file nello Storage.
- Stampe Excel: `calcolaFormule(wb)` scrive i risultati delle formule per le anteprime; se si usa una funzione
  Excel nuova va aggiunta lì.

## Come provare prima del push

- Controllo sintassi: estrai lo `<script>` principale ed eseguilo con `new Function(...)` in Node.
- Prove funzionali con jsdom e un finto client Supabase (tabelle in memoria, `storage` finto).
- Per vedere l'impaginazione: screenshot con Chrome headless a 440 px (telefono dritto), 956×440 touch (telefono in orizzontale)
  e 1280 px (computer: se la modifica è per il telefono deve restare identico).

## Questioni aperte

- Quadratura 2026: differenza di 104,87 € tra i saldi dei conti e la prima nota (da verificare con Andrea).
- Fattura Ro.si Tessuti 2/2026 da 84,03 € senza movimento in prima nota.
- Evento XVII (2025): premi lotteria da 100 € e voci da 80 € + 8 € del prospetto senza movimento corrispondente.
- Pulizia futura: eliminare la tabella `config` e il wrapper `riepilogo()` senza argomenti.
- Prima di invitare il direttivo valutare una casella Gmail dell'associazione come mittente SMTP.
