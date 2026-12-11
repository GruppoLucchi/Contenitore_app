# APP Gruppo Lucchi

PWA installabile e multi-cliente. Dopo il login mostra un menu con le
applicazioni disponibili per l'utente (Scontrini, Riscossione con file Excel,
Riscossione con estrazione dati, Aggiornamento Clienti, Timbrature, Piani di rientro). Tutte le
chiamate ai dati passano dai web service Wigest su `www.lucchi.com:448`.

## File

- `index.html` — tutta l'applicazione: login, menu e le quattro app.
- `config.json` — configurazione multi-cliente (clienti, url dei web service, istanze).
- `manifest.json` — manifest PWA (nome, colori, icone).
- `sw.js` — service worker (cache della sola shell statica; le chiamate ai web service vanno sempre in rete).
- `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png` —
  icone PNG dell'app installata (monogramma "C" ottone su fondo scuro), nella root
  come il logo. Sono dichiarate nel `manifest.json` e **necessarie** per poter
  installare l'app su Android.
- `gla_logo_color.jpg` — logo usato come favicon e `apple-touch-icon` (iPhone).
  Non è usato nel manifest: è piccolo (181×106 px) e in JPEG.

## Regole di aggiornamento del progetto

Valgono per ogni intervento, e vanno seguite sempre:

1. **A ogni modifica dell'app** si incrementa `CACHE_NAME` in `sw.js` (schema
   `primanota-cassa-vNN`; ultima: **v125**), si aggiorna questo README in modo dettagliato, si ricostruisce
   `Contenitore_app.zip` (`index.html`, `config.json`, `manifest.json`, `sw.js`, `README.md` e le
   4 icone) e si consegnano zip e `index.html`. Se cambia solo il README, la cache non cambia.
2. **Lo schema delle app** («Schema delle app: flusso e programmi/query richiamate») va aggiornato quando cambia il
   flusso di un'app o una delle chiamate che fa.
3. **La pagina INFO legge la versione dell'app dal nome della cache** (`primanota-cassa-vNN`): se lo schema del
   nome cambia, aggiornare `infoVersioneApp` in `index.html`.
4. **Il README documenta anche tutto ciò che sta fuori dall'app**: configurazione del server
   (Tomcat, IIS, `web.xml`), classi Java, regole CORS, test eseguiti, errori incontrati e loro
   cause. Ogni informazione di questo tipo emersa lavorando va scritta qui, anche quando non
   cambia nessun file dell'app (vedi la sezione «Configurazione lato server»).
5. Quando si restilizza una schermata non si cambiano posizione né scritte dei bottoni; si
   procede un passo alla volta e per le modifiche più grandi si mostra prima il risultato.

## Pulsanti «Chiamata» e «Risposta»: nascosti

In tutta l'app i pulsanti **Chiamata** e **Risposta** (e i pannelli che aprono) sono **nascosti, non cancellati**.
Un solo interruttore nello script, `const NASCONDI_CHIAMATA_RISPOSTA = true;` (all'inizio dello script principale),
aggiunge a `<body>` la classe `nascondi-chiamate`, e una regola di stile in fondo al CSS li nasconde con
`display: none` (senza lasciare spazi vuoti). **Per rivederli si imposta `false`** (oppure si toglie la classe
dal `<body>` dalla console del browser per una prova al volo). Il codice continua a registrare chiamata e
risposta nei pannelli (le variabili e i pannelli vengono riempiti come prima), per cui riattivandoli si
ritrova tutto. Dove stavano:

| Schermata | Pulsanti / pannelli nascosti |
|---|---|
| Login, sotto Accedi | `batch-btn-req`, `batch-btn-resp`, `batch-pan-req`, `batch-pan-resp` |
| Scontrini | i due riquadri «Chiamata inviata» e «Risposta ricevuta» (`reqPanel`, `respPanel`, dentro `.panels`) |
| Riscossione con estrazione dati | `rt-btn-qreq`, `rt-btn-qresp`, `rt-btn-wsreq`, `rt-btn-wsresp` e i pannelli `rt-pan-*` |
| Aggiornamento Clienti | `cu-btn-ereq`, `cu-btn-eresp` (elenco) e `cu-btn-ureq`, `cu-btn-uresp` (maschera) con i pannelli `cu-pan-*` |
| Timbrature | `tim-btn-req`, `tim-btn-resp` e `tim-pan-*` |
| Piani di rientro | pagine 1, 3 e 4: `pi-btn-*`, `pi3-btn-*`, `pi4-btn-*` con i pannelli `pi-pan-*`, `pi3-pan-*`, `pi4-pan-*` |

Le classi coinvolte sono `.login-dbg-row`, `.login-dbg-panel`, `.rt-debug-row`, `.rt-debug-box`, `.rt-panel`, `.pi-dbg`,
`.cu-debug-u` e `#resultWrap .panels`. **Restano visibili** i pulsanti «Scarica richiesta (.txt)» e «Scarica risposta
(.txt)» di Scontrini. Alcuni messaggi rimandano ancora a quei pulsanti: per esempio, in Timbrature, quando il
servizio non restituisce un `messaggio`, compare «Risposta ricevuta: vedi «Risposta»» e negli errori di Scontrini
«dettagli nel pannello "Risposta ricevuta"»; con i pulsanti nascosti il rimando non porta a nulla (per Scontrini
restano i file scaricabili).

## Configurazione multi-cliente (`config.json`)

Il file contiene un elenco di **profili**. Ogni profilo ha un `id` numerico, un
`nome` e una o più **aziende** (ognuna con `url` del servlet e `istanze`
selezionabili). Un profilo può anche referenziare altri profili con
`aziende_ref` (per raggruppare più clienti senza duplicare i dati).

```json
{
  "profili": [
    { "id": 1, "nome": "WIGEST Amici di GIGI",
      "aziende": [ { "nome": "…", "url": "https://www.lucchi.com:448/wigest617/servlet/", "istanze": ["SERVLET_WIGEST_AMICIGIGI_1105"] } ] },
    { "id": 4, "nome": "Multicliente", "aziende_ref": [1, 2] }
  ]
}
```

Profili attuali del `config.json`:

| id | Nome | Istanza/e |
|----|------|-----------|
| 1 | WIGEST Amici di GIGI | `SERVLET_WIGEST_AMICIGIGI_1105` |
| 2 | WIGEST MDB 7 Agosto | `SERVLET_WIGEST_MDB_07082026` |
| 3 | ANARB | `SERVLET_WIGEST_ANARB_15062026` |
| 4 | Multicliente | (aziende dei profili 1 e 2) |
| 5 | WIGEST Amici di Gigi multi istanza | `SERVLET_WIGEST_AMICIGIGI_1105`, `SERVLET_WIGEST_AMICIGIGI_1009` |
| 6 | Demo AI | `SERVLET_WIGEST_AI` |
| 7 | ANAFIBJ PRODUZIONE | `WIGEST_ANAFIBJ` (server `https://wigest.anafibj.it/wigest617/servlet/`) |
| 8 | ANAFIBJ TEST | `SERVLET_WIGEST_ANAFIBJ_09112026` (server `https://www.lucchi.com:448/wigest617/servlet/`) |

Il profilo 6 (**Demo AI**) usa lo stesso servlet degli altri
(`https://www.lucchi.com:448/wigest617/servlet/`) e si apre con `?cfg=6`. Come ogni
profilo con `aziende` proprio (non `aziende_ref`), compare anche nella combo
**Cliente** quando si apre l'app senza `cfg`.

Il profilo 7 (**ANAFIBJ PRODUZIONE**) ha **un'unica azienda**, anch'essa chiamata ANAFIBJ PRODUZIONE, e **un server
diverso** dagli altri: `https://wigest.anafibj.it/wigest617/servlet/` (nel campo `url` va sempre la
**base** che termina con `/servlet/`: l'app aggiunge da sola il nome di ogni servizio, per esempio
`bapp_login` o `bgla_chkpwd_ai_ws`; non va scritto il nome di un servizio), istanza
`WIGEST_ANAFIBJ` (senza il prefisso `SERVLET_` che hanno le altre). Si apre con `?cfg=7`; avendo una sola
azienda e una sola istanza non compaiono le combo **Cliente** e **Istanza**, e come gli altri profili con
`aziende` proprio compare nella combo **Cliente** quando si apre l'app senza `cfg`. Verificato con un
server simulato: con `?cfg=7` il batch `bapp_login`, l'elenco aziende e il login partono tutti verso
`wigest.anafibj.it` (nessuna chiamata a `lucchi.com`) e con `m_Instance` e namespace `WIGEST_ANAFIBJ`.
**Lato server**: il server di ANAFIBJ PRODUZIONE **va aggiornato** (le impostazioni di `lucchi.com` non si
applicano a un altro server): si segue la «Checklist per un nuovo server» in fondo a questo documento
(servizi e sicurezze SOA, `bapp_login`, CORS, filtro sullo `User-Agent`, `web.xml` in UTF-8, certificato).

Il profilo 8 (**ANAFIBJ TEST**) ha anch'esso **un'unica azienda**, chiamata ANAFIBJ TEST, ma sta sul **servlet di
`lucchi.com`** come i profili 1-6: `https://www.lucchi.com:448/wigest617/servlet/`, istanza `SERVLET_WIGEST_ANAFIBJ_09112026`
(con il prefisso `SERVLET_`, come le istanze dei profili 1-6). Si apre con `?cfg=8`, senza le combo **Cliente** e **Istanza**, e compare nella combo
**Cliente** quando si apre l'app senza `cfg`. Verificato con un server simulato: con `?cfg=8` il batch `bapp_login`, l'elenco
aziende e il login partono tutti verso `www.lucchi.com:448` con `m_Instance` e namespace `SERVLET_WIGEST_ANAFIBJ_09112026`; la pagina
INFO mostra «8 (ANAFIBJ TEST)». **Lato server**: poiché il servlet è quello di `lucchi.com`, valgono già il CORS, `bapp_login`
e il filtro sullo `User-Agent` descritti in «Configurazione lato server»; resta da verificare che l'**istanza
`SERVLET_WIGEST_ANAFIBJ_09112026` sia pubblicata** su quel server (si controlla in `../servlet/SPSOAP?list`) con i servizi e le
sicurezze SOA dell'app. Il nome del profilo 7 era «ANAFIBJ» prima della distinzione fra produzione e test.

Il cliente si sceglie con il parametro `?cfg=<id>` nell'URL (es.
`…/Contenitore_app/?cfg=1`). Il valore viene memorizzato in `localStorage`, così
l'app installata riapre sempre lo stesso cliente. Aprendo l'URL **senza** `cfg`
e senza un valore salvato, vengono proposti tutti i clienti reali.

Nella maschera di login compaiono, solo se servono, le combo **Cliente** (se il
profilo ha più aziende) e **Istanza** (se l'azienda ha più istanze).

## Colonna AUA negli elenchi clienti

Le query `qapp_risc_ws` (elenco clienti di Riscossione con estrazione dati e di Piani di rientro) e `qapp_cli_ws`
(elenco clienti di Aggiornamento Clienti e di Timbrature) restituiscono, in ogni `item`, anche il tag **`g19shdes`**.
L'app lo legge (`G19SHDES` in `parseRiscTabelle` e in `parseCli`; il nome del tag non distingue maiuscole e
minuscole) e lo mostra in una colonna con intestazione **AUA**, sulla stessa riga degli altri dati:

| Elenco | Colonne (da sinistra) |
|---|---|
| Riscossione con estrazione dati, Piani di rientro | **AUA** · Conto · Cliente · Ragione sociale |
| Aggiornamento Clienti, Timbrature | **AUA** · Cliente · Ragione sociale |

- La colonna AUA è la **prima**, prima del Conto (dove c'è) altrimenti prima del Cliente, col carattere normale (blu e
  grassetto restano il Conto / codice cliente). Se il tag manca o è vuoto la cella resta vuota.
- **Dimensioni (Riscossione con estrazione dati e Piani di rientro)**: AUA, Conto e Cliente sono lunghi **al massimo
  10 caratteri**, quindi le tre colonne sono **a misura di 10 caratteri** (`10ch`, `10.8ch` per il Conto in grassetto,
  `10ch`), con il carattere dei tre codici a **11 px** (la Ragione sociale resta a 13 px), **5 px** tra le colonne e
  **margini laterali di 9 px** (prima 16); tutto il resto dello spazio va alla Ragione sociale, che se lunga è troncata
  con "…". I codici da 10 cifre si leggono per intero da 360 px in su. Nessuno scorrimento orizzontale.
- **Colonna Conto condizionale (Riscossione con estrazione dati e Piani di rientro)**: dopo aver ricevuto l'elenco,
  l'app controlla (`contoDaMostrare`) se **almeno un cliente** (`A19CLIEN`) compare con **più di un conto**
  (`G20GEACC` diversi). Se **no**, la colonna **Conto è nascosta** (intestazione e celle; classe `senza-conto` sulla
  vista) e lo spazio va alla Ragione sociale (colonne `10ch 10ch 1fr`); se **sì**, la colonna è mostrata **per tutte
  le righe** (le colonne devono restare allineate). Il controllo è fatto sull'**intero elenco ricevuto**, non su quello
  filtrato dalla ricerca, così le colonne non saltano mentre si scrive. Il conto resta nei dati e viene inviato
  come prima (`p_conto` di `bapp_risc_ws`): cambia solo ciò che si vede. Non vale per Aggiornamento Clienti e
  Timbrature (non hanno il Conto).
- **Dimensioni (Aggiornamento Clienti e Timbrature)**: restano quelle precedenti (colonne `1.1fr 1fr 1.6fr`, 6 px tra
  le colonne, carattere e margini invariati).
- **Filtro**: il campo di ricerca (anche a voce) filtra ora anche su AUA, oltre che su Cliente e Ragione sociale
  (contiene, senza distinguere maiuscole e minuscole).
- Non cambia nient'altro: chiamate, `bapp_login`, parametri e bottoni sono quelli di prima. Il valore non viene
  usato in nessuna chiamata successiva.
- Colonne in CSS (regola finale «Riscossione con estrazione dati e Piani di rientro…» tra le regole di base e quelle
  di Timbrature): `#risctabelleView` e `#pianoView` → `grid-template-columns:10ch 10.8ch 10ch minmax(0,1fr)`,
  `gap:5px`, `.rt-row` a 11 px con `.rag` a 13 px, intestazioni a 10,5 px (il contenitore dell'intestazione resta a 11 px e peso normale, così le colonne in `ch` coincidono con quelle delle righe), `padding` laterale 9 px (anche sulla
  riga selezionata); `#cliforupdateView` e `#timbratureView` → `1.1fr 1fr 1.6fr`, `gap:6px`. Le intestazioni hanno
  `min-width:0` per restare allineate alle righe.

## Password: mostra / nascondi

Nel campo **Password** del login, a destra e dentro il campo, c'è un'icona a occhio
(`#pwToggle`): un tocco mostra la password digitata (icona occhio barrato,
`aria-label` «Nascondi password»), un secondo tocco la nasconde («Mostra password»).
La password torna **nascosta in automatico** premendo **Accedi** e al ritorno alla
schermata di login. Il pulsante non toglie il fuoco dal campo (`pointerdown`/`mousedown`
con `preventDefault`): la tastiera resta aperta e l'estrazione delle aziende, che parte
all'uscita dal campo password, non parte prematuramente. L'icona nativa di Edge
(`::-ms-reveal`) è nascosta, così l'occhio è uno solo.

## Flusso di login

Uscendo dal campo password (e, se serve, al submit) vengono chiamati in sequenza tre servizi:

0. **Batch pubblico `bapp_login`** — **`POST`** su `…/servlet/bapp_login`, corpo
   `application/x-www-form-urlencoded` con **`w_time1=<hh:mm:ss>`**, cioè l'**ora italiana
   (Europe/Rome, con l'ora legale)** al momento della chiamata, con i due punti codificati (per esempio
   `w_time1=16%3A27%3A53`; con i due punti non codificati il batch non funziona). Perché una
   POST e non una GET: la GET fa partire il meccanismo di sessione del framework (un 302 verso
   `m_cParameterCache` e una pagina di attesa) che dall'app su GitHub Pages, senza cookie fra
   siti diversi, non si completa mai; con la POST il batch gira subito. Il `Content-Type`
   è "semplice": niente preflight CORS, ma la risposta alla POST deve avere
   `Access-Control-Allow-Origin`. **Il batch risponde con una pagina HTML** ("Ok routine
   eseguita.") che porta il valore in un commento: `<!-- Function return value:<stringa> -->`.
   L'app legge la riga dopo `Function return value:`, toglie gli spazi ai bordi e controlla che
   sia **di esattamente 64 caratteri e non fatta di soli zeri** (la risposta in testo semplice
   di 64 caratteri è accettata lo stesso). **Quella stringa va in `m_UserName` della chiamata del
   punto 1, al posto di `ws`.** **Lo stesso vale per tutte le chiamate SOAP elencate in
   «Inventario delle chiamate di rete»** (**tutte**, nessuna esclusa): **prima di
   ciascuna** l'app chiama `bapp_login`, perché la chiave dipende dall'ora e quindi si chiede una
   chiave nuova ogni volta (una chiamata di `bapp_login` per ogni chiamata SOAP; nel login due:
   una per l'elenco aziende e una per `bgla_chkpwd_ai_ws`). La chiave si prende **subito prima**
   dell'invio, per esempio in Timbrature dopo la rilevazione della posizione. L'app **non ripiega mai su `ws`**: se il batch non risponde (15 s), dà un
   errore HTTP, la risposta non contiene `Function return value:`, il valore sono **solo
   zeri** (il batch non ha ricevuto `w_time1`) o non è di 64 caratteri, mostra un errore nel
   login e la chiamata del punto 1 non parte. Il valore ricevuto non si mostra mai a video; si
   mostra l'inizio della pagina (testo senza script) solo quando manca il marcatore.
   **Requisito lato server:** il filtro `GLA_UserAgentFilter` su `/servlet/bapp_login` (senza,
   il batch risponde con la pagina di attesa del framework): vedi «Configurazione lato server».
   **L'ora è quella italiana, con l'ora legale (GMT+1 in inverno, GMT+2 in estate), a prescindere dal
   fuso impostato sul dispositivo** (decisione confermata: il server usa l'ora italiana): l'app la calcola
   dall'istante assoluto del dispositivo con `Intl.DateTimeFormat` (`timeZone: "Europe/Rome"`), quindi un
   palmare in UTC o con un altro fuso manda comunque l'ora di Roma; **resta necessario che l'orologio del
   dispositivo sia esatto** (data e ora automatiche, soprattutto sui palmari solo Wi-Fi). Verificato con
   fusi diversi sul dispositivo (Roma, UTC, New York, Tokyo, Auckland), in estate e in inverno, a mezzanotte
   (`00:xx:xx`, mai `24:xx:xx`) e nei due passaggi all'ora legale (29/3: 01:59:59 → 03:00:00; 25/10:
   02:59:59 → 02:00:00). Se il browser non conosce il fuso si ripiega sull'ora locale del dispositivo. Il service
   worker lascia passare la POST direttamente in rete. Codice: `ottieniChiaveLogin`,
   `oraBatch`, `WS_BATCH_LOGIN_URL`.
1. **Query `start_login_companies_user_app`** — `POST` su
   `…/servlet/SQLDataProviderServer/start_login_companies_user_app`
   (namespace con l'istanza: `http://start_login_companies_user_app.<istanza>.ws.localhost/`).
   Riceve utente e istanza (e la stringa del batch in `m_UserName`); restituisce una o più
   aziende. Se ne restituisce
   più di una, compare la combo **Azienda**. Da questa risposta si ricavano i
   parametri usati da tutte le chiamate successive: `m_Company` (`CODAZI`),
   `p_Site`/`p_PhiSite` (`P801CODE`), `p_Subs` (`P801S`), `p_Sect` (`P801E`),
   `p_Branc` (`P801B`), `p_Curr` (`EUR`).
2. **`bgla_chkpwd_ai_ws`** — `POST` su `…/servlet/bgla_chkpwd_ai_ws`. Autentica
   con istanza, utente e password (più i valori del punto 1). **Il parametro
   `m_Password` (la password tecnica del servizio) è mandato VUOTO**
   (`<bgla:m_Password></bgla:m_Password>`), e **`m_UserName` è la
   stringa di 64 caratteri** di un `bapp_login` fatto subito prima (non più `ws`); la password
   dell'utente viaggia come prima in `p_Password`. La risposta JSON
   contiene `pwdok`, `nrute` (codice utente, usato come `p_user`/`p_usercassa`)
   e `listapp` (app abilitate per l'utente).

### Inventario delle chiamate di rete

Tutte e sole le richieste che l'app fa (verificato nel codice, `fetch` per `fetch`, e provato
girando tutte le app contro un server simulato che registra ogni richiesta verso `lucchi.com`;
non ci sono né `XMLHttpRequest` né altri canali). Oltre a queste ci sono solo i caricamenti
statici di `config.json` (dal sito stesso), del service worker, di Google Fonts e della libreria
Excel su cdnjs.

| Servizio | Dove si usa | `m_UserName` | `m_Password` |
|---|---|---|---|
| `bapp_login` (batch, POST `w_time1`) | prima di ogni chiamata della tabella | — | — |
| `start_login_companies_user_app` | login: elenco aziende | **chiave** | vuota |
| `bgla_chkpwd_ai_ws` | login: Accedi | **chiave** | vuota |
| `qapp_risc_ws` | elenco clienti di Riscossione con estrazione dati **e** di Piani di rientro | **chiave** | vuota |
| `qapp_cli_ws` | elenco clienti di Aggiornamento Clienti **e** di Timbrature | **chiave** | vuota |
| `bapp_cli_ws` | Aggiornamento Clienti: estrazione (E) e aggiornamento (U) | **chiave** | vuota |
| `bapp_tim_ws` | Timbrature: INGRESSO / USCITA | **chiave** | vuota |
| `bapp_piano_ws` | Piani di rientro: estrazione (E), visualizza (P), conferma (C) | **chiave** | vuota |
| `bapp_risc_ws` | Riscossione con estrazione dati: «Estrai partite aperte» | **chiave** | vuota |
| `bapp_cassa_ws` | Inserimento Scontrini: «Invia a Primanota di cassa» (la chiave si chiede dopo la lettura del file, subito prima dell'invio) | **chiave** | vuota |

**«Chiave»** = la stringa di 64 caratteri restituita da `bapp_login`, presa subito prima. **Nessuna
chiamata usa più `ws` come `m_UserName` e la password tecnica non è più nel codice dell'app** (prima restavano solo
`bapp_risc_ws` e `bapp_cassa_ws`, convertite per ultime). Per un servizio nuovo si applica lo stesso schema
(`chiaveBatchOThrow()` e un parametro `chiave` nella busta, con `m_UserName` = chiave e `m_Password`
vuota). Riscossione con file Excel non fa nessuna chiamata di rete. Nel codice: helper
`chiaveBatchOThrow()` (chiede la chiave e, se non arriva una chiave valida, lancia un errore che il
`catch` della chiamata mostra a video: **la chiamata SOAP non parte e non si ripiega mai su `ws`**),
`mascheraChiaveBusta()` (nei pannelli «Chiamata» la chiave in `m_UserName` è sostituita da «[chiave di 64
caratteri, nascosta]»; la chiamata inviata la contiene) e le buste `buildCompaniesEnvelope`,
`buildLoginEnvelope`, `buildRiscQueryEnvelope`, `buildCliQueryEnvelope`, `buildCliWsEnvelope`,
`buildTimWsEnvelope`, `buildPianoWsEnvelope`, `buildRiscWsEnvelope`, `buildEnvelope` (tutte con un parametro
finale `chiave`). In **Scontrini** anche il file scaricabile «richiesta_bapp_cassa_ws.txt» riporta la chiave nascosta, come
il pannello (la richiesta realmente inviata la contiene).

**Se `bapp_login` non risponde** (rete, CORS, HTTP, pagina di attesa, zeri, lunghezza diversa da 64) in ogni
schermata compare il motivo («Errore HTTP 500 … (bapp_login)», «Impossibile contattare il server di accesso
(bapp_login)», …) e la chiamata SOAP **non parte**: nel login nel riquadro rosso, negli elenchi al posto
dell'elenco («Chiamata non riuscita. …»), nelle azioni come messaggio (striscia o banner) della schermata.

### Pulsanti Chiamata e Risposta del batch `bapp_login`

*(Attualmente nascosti: vedi «Pulsanti «Chiamata» e «Risposta»: nascosti».)*

Nel blocco scuro del login, **subito sotto Accedi** (10 px, sopra il nome del cliente), ci sono due
pulsanti, **Chiamata** e **Risposta**, che aprono o chiudono due pannelli (si possono tenere aperti
insieme) per capire cosa succede con il batch `bapp_login`:

- **Chiamata** — l'ultima richiesta inviata: `POST <indirizzo>`, `Content-Type:
  application/x-www-form-urlencoded` e il corpo `w_time1=hh%3Amm%3Ass`.
- **Risposta** — l'ultima risposta ricevuta, **per intero**: riga `HTTP <codice>`, `Content-Type`
  e il testo della pagina (compresa l'eventuale pagina di attesa del framework, se arriva quella al
  posto di "Ok routine eseguita."). Se la chiamata fallisce (rete, CORS, nessuna risposta entro 15 s)
  il pannello lo dice, con il motivo. **Fa eccezione la stringa di 64 caratteri** quando è valida
  (nel commento `Function return value:` o come testo semplice): è sostituita da
  "[stringa di 64 caratteri, nascosta]", perché è la chiave che va in `m_UserName`. Zeri, valori di
  altra lunghezza e pagine di attesa si vedono invece interi.

Prima di qualsiasi chiamata i pannelli dicono "(nessuna chiamata effettuata)" / "(nessuna risposta
ricevuta)"; se sono aperti mentre parte una chiamata si aggiornano da soli. Si azzerano al ritorno al
login (logout). Funzioni: `batchDbgAggiorna`, `batchDbgReset`, `batchMascheraRisposta`; id
`batch-btn-req`, `batch-btn-resp`, `batch-pan-req`, `batch-pan-resp`. Sono diversi dai quattro
pulsanti di controllo della query aziende e del login, che restano nel codice ma nascosti.

### Aspetto della schermata di login (stile G)

Il login ha una grafica propria, scelta tra le proposte di restyling dell'app
(le altre schermate hanno ancora lo stile precedente e verranno aggiornate una
alla volta):

- **Testata scura** (colore `--ink`, lo stesso del menu) con l'aspetto originale
  dell'app: il logo `gla_logo_color.jpg` in un riquadro bianco arrotondato e,
  accanto, "WIGEST 5.5" con il sottotitolo "Sistema Informativo Gestionale sul
  Web", centrati. Cambia solo il fondo, che è una fascia con lo stesso leggero
  riflesso dello sfondo originale.
- **Scheda bianca "Accedi"** che sovrappone la testata, con Cliente e Istanza
  (solo se servono), Utente e Password; la combo Azienda compare dopo la query,
  come prima.
- **Blocco scuro subito sotto la scheda** (non fissato in fondo alla pagina), con
  larghezza e margini laterali uguali a quelli della scheda: contiene il pulsante
  **Accedi** (bianco), il nome del cliente con il link "Cambia configurazione" e le
  "Istruzioni per l'installazione".
- Sfondo della pagina chiaro (`#f3f6fa`).

Come è realizzato: lo stile vale **solo mentre il login è visibile**. Il `body`
ha la classe `login-mode` all'avvio; il JavaScript la toglie quando si entra nel
menu (`showMenu`) e la rimette al ritorno al login (`resetToLogin`). Tutte le
regole CSS del login sono nel blocco "LOGIN (stile G)" in fondo al `<style>` e
iniziano con `body.login-mode`, quindi non toccano le altre schermate. Per
cambiare l'aspetto del login basta modificare quel blocco. Nell'HTML il pulsante
Accedi (`loginBtn`) e la riga di configurazione (`clienteCorrenteLabel`,
`cambiaConfigLink`) stanno ora nel contenitore `.login-footer`, fuori dalla
scheda; gli id e la logica JavaScript non sono cambiati.

### Aspetto del menu delle applicazioni (stile G)

Anche la schermata con i bottoni che aprono le app usa lo stile G (le schermate
delle singole app hanno ancora lo stile precedente):

- **Testata scura** con "Benvenuto" e il nome utente su due righe (il nome è a 20 px) e, a destra,
  il pulsante **Login** (torna alla schermata di accesso). **L'Azienda** (etichetta "Azienda" e,
  sotto, la descrizione dell'azienda, `DESAZI` della query `start_login_companies_user_app`) sta **il più a destra
  possibile**: attaccata al pulsante Login (12 px a sinistra di Login) e **non accanto a "Benvenuto"**. Il blocco ha la
  larghezza del suo contenuto (`margin-left:auto`, senza filo verticale) e si restringe solo se manca lo spazio: **non si
  sovrappone** né al nome né a Login. Un nome lungo occupa lo spazio fra utente e Login, va a capo su **due righe al
  massimo** e poi è troncato con "…" (il nome intero si legge nella pagina INFO). Sotto i **370 px** di larghezza l'azienda va
  **sotto**, a tutta larghezza, e Login resta in alto a destra (verificato a 393, 375, 360 e 320 px, con un nome
  breve e uno molto lungo). Se l'azienda non è nota il blocco non compare. In questa schermata la
  testata con il logo non compare.
- **Bottoni delle app** bianchi, in griglia 2×2, che sovrappongono la testata.
  Ognuno ha un'icona in un cerchio colorato (Scontrini ambra, Riscossione con
  file Excel verde, Riscossione con estrazione dati azzurro, Aggiornamento
  autorizzazioni Clienti viola) e, **subito sotto l'icona**, il titolo: i riquadri sono compatti
  (altezza data dal contenuto). Un titolo lungo può occupare tre righe; `overflow-wrap:anywhere`
  evita che una parola troppo lunga, come "autorizzazioni" su uno schermo molto stretto,
  esca dal riquadro. Il testo descrittivo secondario è nascosto ma
  resta nel codice. Compaiono solo le app abilitate all'utente (`listapp`),
  come prima.
- **Blocco scuro subito sotto i riquadri**, come scheda arrotondata con gli stessi margini laterali, con il solo
  pulsante **INFO**: centrato e della **larghezza minima** per contenere la scritta (circondato, alto 40 px). Azienda e
  Istanza non stanno più qui: l'azienda è in alto e l'istanza è nella pagina INFO.
- Sfondo della pagina chiaro (`#f3f6fa`).

Le **istruzioni per l'installazione** compaiono solo nella schermata di login: la
regola `body:not(.login-mode) .install-card { display:none }` le nasconde in tutte
le altre schermate.

Come è realizzato: il `body` riceve la classe `menu-mode` solo mentre `#menuView`
è visibile. Un `MutationObserver` osserva la classe di `#menuView` e la attiva o
la toglie, quindi funziona da qualunque punto del codice il menu venga mostrato
o nascosto (accesso, ritorno dalle app, logout). Le regole CSS sono nel blocco
"MENU (stile G)" in fondo al `<style>` e iniziano con `body.menu-mode`. Il testo
del titolo ("Benvenuto" + nome utente) e l'azienda in alto sono
generati da `showMenu`.

### Pagina INFO (pulsante INFO del menu)

Il pulsante **INFO** in fondo al menu apre una pagina (`#infoView`, stile G come le altre app: fascia scura con
"Benvenuto" e il **Menu** per tornare indietro, titolo "Informazioni", scheda bianca con le righe). Mostra:

| Riga | Da dove viene |
|---|---|
| **Nome utente** e, di fianco, **N. utente** | l'utente digitato nel login e il `nrute` restituito da `bgla_chkpwd_ai_ws` |
| **Istanza** | l'istanza in uso (`selezione.istanza`) |
| **Azienda** e **Codice** | `DESAZI` e `CODAZI` (`m_Company`) della query delle aziende |
| **App abilitate** | il `listapp` del login |
| **Modello del dispositivo** | vedi sotto |
| **Sistema operativo** | vedi sotto |
| **Dimensioni schermo** | pixel reali (`screen` × `devicePixelRatio`); sotto, area dell'app in pixel CSS e densità. I **pollici non si possono ricavare** dal browser |
| **Browser** | nome e versione |
| **Modalità** | «Installata come app» (`display-mode: standalone`) oppure «Aperta nel browser» |
| **Versione dell'app** | il nome della cache del service worker (`primanota-cassa-vNN` → `vNN`), perché il service worker nuovo cancella le cache vecchie. **Se si cambia lo schema del nome della cache in `sw.js` va aggiornata `infoVersioneApp`.** Senza service worker: «non disponibile» |
| **URL del server (config)** | il campo `url` del config in uso (va a capo solo dopo le barre) |
| **ID config** | l'id del profilo (`?cfg=`), con il nome; «nessuno (tutti i clienti)» se non c'è |
| **Data e ora del dispositivo** | con il fuso (nome e GMT) |
| **Ora inviata al server (Roma)** | l'ora `hh:mm:ss` che l'app manda a `bapp_login` (sempre quella italiana) |
| **Rete** | Online/Offline e, dove il browser lo dice (Chrome su Android), tipo (Wi-Fi o dati mobili), tipo effettivo e velocità |
| **Permessi** | posizione, fotocamera e microfono (consentita / negata / da chiedere / non disponibile) e disponibilità della ricerca vocale |

**Modello e sistema operativo.** Con Chrome, Edge, Opera o Samsung Internet si usa `navigator.userAgentData`
(`getHighEntropyValues`: modello, piattaforma, versione): su Android dà il **codice del modello** (per esempio `CK65` o
`SM-S918B`, non il nome commerciale) e la versione vera di Android (la stringa dell'user agent di Chrome recente dice sempre
«Android 10; K»: in quel caso, senza `userAgentData`, la versione risulta «non disponibile»). Altrimenti si legge la
stringa dell'user agent (WebView Android: modello e versione ci sono; Firefox: spesso no). **iPhone/iPad**: «iOS 17.2» (dal
sistema), ma solo «iPhone» o «iPad» come modello; per iPad con Safari «iPadOS» senza versione. Windows 10/11 e macOS dalla
versione di piattaforma. Dove non si ricava, la riga dice «non disponibile» o «modello preciso non disponibile».

**Due pulsanti.** **Copia informazioni** mette tutte le righe in un testo (`Etichetta: valore`) negli appunti, da incollare
in una mail o in un messaggio all'assistenza; se la clipboard non è disponibile ripiega su una textarea temporanea;
l'esito compare sotto i pulsanti. **Verifica connessione** chiama il batch pubblico `bapp_login` (come prima di ogni
chiamata) e dice «Il server <host> risponde (N ms).» oppure l'errore con il motivo (rete, CORS, HTTP, pagina di attesa,
zeri...). **Non si mostrano né si copiano mai la password né la stringa di 64 caratteri**. Codice: `infoApri`,
`raccogliInfo`, `infoDispositivo`, `infoVersioneApp`, `infoCopia`, `infoVerifica` (in fondo allo script, prima di
`initConfig()`); la modalità grafica delle app (`aggiornaModoG`) include anche `#infoView`. Verificato nel browser con
dispositivi simulati: palmare Honeywell CK65 (Android 10), Samsung, WebView vecchio, Android con Chrome ridotto, iPhone
con Safari, computer Windows 11 con Edge; schermate a 393, 360 e 320 px senza elementi fuori dai bordi.

### Aspetto di Inserimento Scontrini (stile G)

Anche la schermata Scontrini usa lo stile G, in modo omogeneo con login e menu.
**I bottoni non sono stati spostati né rinominati**: stesso ordine, stesse
scritte, stessi id (Menu, Cambia utente [nascosto], Scegli file, Scatta foto,
Visualizza file caricato, Invia a Primanota di cassa, Scarica richiesta (.txt),
Scarica risposta (.txt)).

- **Fascia scura** in alto con "Benvenuto" e il nome utente su due righe, il
  pulsante **Menu** a destra (stessa posizione di prima), il titolo "Inserimento
  Scontrini" e il sottotitolo. La riga Benvenuto/Menu nel codice sta ora in
  `.g-band`, sopra la scheda, e non più dentro la scheda.
- **Scheda bianca** che sovrappone la fascia, con gli stessi elementi di prima
  nello stesso ordine: File da caricare (Scegli file, Scatta foto; nome del file
  e Visualizza file caricato), Descrizione, Invia a Primanota di cassa, e dopo
  l'invio la ricevuta, i pannelli Chiamata inviata / Risposta ricevuta e i due
  pulsanti di download.
- I pulsanti di scelta file sono bianchi con bordo e si dividono la riga in parti
  uguali; **Invia a Primanota di cassa** è scuro (resta dentro la scheda, sotto
  la Descrizione). Quando un file è scelto, il suo riquadro ha il bordo ambra,
  il colore di Scontrini nel menu.
- La testata con il logo non compare in questa schermata.

Come è realizzato: il `body` riceve la classe `scontrini-mode` solo mentre
`#appView` è visibile (stesso `MutationObserver` del menu). Le regole sono nel
blocco "SCONTRINI (stile G)" in fondo al `<style>`, tutte sotto
`body.scontrini-mode`. "Benvenuto" è scritto da `showMenu` in due `span`
(`mh-label`, `mh-name`); il testo letto resta "Benvenuto <utente>".

### Aspetto di Riscossione con file Excel (stile G)

Lo stile G è applicato a tutte le schermate: **Carica file**, **Elenco clienti**
(quella che compare dopo il caricamento del file), **Dettaglio cliente**,
**Report giornaliero** e la finestra **Conferma pagamento**. **I bottoni non sono
stati spostati né rinominati**: stesse scritte, stesso ordine, stessi id e
comportamenti.

- **Carica file**: fascia scura con "Benvenuto" e il nome utente su due righe, il
  pulsante **Menu** a destra, il titolo "Riscossione" e "Gestione incassi
  giornalieri"; scheda bianca con il testo, **Carica file Excel** (scuro) e, se c'è
  una sessione salvata, il riquadro verde con **Riprendi sessione**, **centrato
  sulla riga** e largo quanto il testo.
- **Elenco clienti**: fascia scura con "Benvenuto" e, in alto a destra, i pulsanti
  **Menu** (che riporta all'elenco delle app) **a sinistra** di **Nuovo file** (o
  **Clienti**, se si arriva da RISCTABELLE), che è il più a destra. Nella riga sotto, accanto al titolo
  "Clienti" con il sottotitolo (numero clienti e nome file), **Invia Report**, a
  destra e sotto Nuovo file. Un nome utente molto lungo termina con i puntini (la riga è
  condivisa dai due pulsanti). Nel codice `riscexcelBackBtn` (Menu) precede
  `riscexcelFileBtn` (Nuovo file) nella barra in alto; sulla schermata di
  caricamento il Menu è l'unico pulsante e resta all'estrema destra; il pulsante `.fab` ("Invia Report") sta
  nell'intestazione dell'elenco e non più sotto l'ultimo cliente; `mostraSchermo`
  mostra il Menu sia su Carica file sia sull'elenco (nelle altre schermate nessuno
  dei due, come prima); riepilogo "Incassato oggi" e "Fatture pagate" in
  due schede bianche che sovrappongono la fascia; schede cliente bianche,
  **verdi** se tutte le fatture sono pagate, **ambre** se solo alcune, con il
  badge "✓ n/N pagate". Il pulsante **Report →** in testata è stato tolto: resta
  solo **Invia Report**, nell'intestazione (bianco quando è attivo). **Invia Report
  è attivo solo se almeno una fattura è stata segnata come pagata**: altrimenti è
  attenuato (bianco trasparente sulla fascia scura) e non cliccabile (anche `vaiReport()`
  ignora la chiamata). Si riattiva/disattiva a ogni ritorno all'elenco, quindi anche
  dopo un "Annulla pagamento". Vale anche per Riscossione con estrazione dati, che
  usa la stessa schermata.
- **Dettaglio cliente**: fascia scura con "Benvenuto", la freccia **‹** in un
  cerchio a sinistra del codice cliente, ragione sociale e "città (prov) · n
  fatture"; le fatture sono schede bianche (verdi se pagate) che sovrappongono la
  fascia. **✓ Segna come pagata** è verde, centrato e largo quanto il testo; sulle
  fatture pagate restano la riga "Pagata" con data/ora e **Modifica**, e sotto
  **Annulla pagamento** (rosso, centrato).
- **Report giornaliero**: freccia **‹** e titolo nella fascia; scheda "Riepilogo"
  (totale incassato verde, fatture in sospeso ambra) e scheda con il testo, poi
  **Scarica Excel** (verde) e **Apri mail** (scuro), nello stesso ordine di prima.
- **Conferma pagamento**: foglio bianco dal basso sopra uno sfondo scuro, con Data
  e Ora, **Annulla** a sinistra e **✓ Conferma pagato** (verde) a destra. Il formato
  di data e ora dipende dalla lingua del telefono.
- Nessun riquadro scuro fisso in fondo: ogni blocco segue direttamente il
  precedente. La testata con il logo non compare in queste schermate.

Come è realizzato: il `body` riceve la classe `riscexcel-mode` solo mentre
`#riscexcelView` è visibile (stesso `MutationObserver` di menu e Scontrini).
`mostraSchermo` scrive la schermata attiva in `data-schermo` su `#riscexcelView`.
Le regole sono nel blocco "RISCOSSIONE CON FILE EXCEL (stile G)" in fondo al
`<style>`, tutte sotto `body.riscexcel-mode`. Nota: l'intestazione originale
(`.header`) aveva `z-index:10` perché era fissa in alto; negli stili G è
`position:static; z-index:auto`, altrimenti passerebbe sopra le schede che la
sovrappongono e ne coprirebbe la parte alta.
"Benvenuto" è scritto in due `span` (`mh-label`, `mh-name`); il testo letto resta
"Benvenuto <utente>".

### Aspetto di Riscossione con estrazione dati (stile G)

Stile G sulla pagina con l'elenco dei clienti (dopo l'estrazione si prosegue nelle
schermate di Riscossione con file Excel, già in stile G). Il bottone non è stato
spostato né rinominato: **Estrai partite aperte** resta sotto l'elenco, disattivo
finché non si sceglie un cliente.

- **Tolti** dalla testata il logo con "WIGEST 5.5" e "Sistema Informativo
  Gestionale sul Web" e la scritta **"Tabelle Riscossione"** (rimossa dall'HTML). Resta
  il sottotitolo "Seleziona un cliente per estrarre le partite aperte".
- Fascia scura con "Benvenuto" e il nome utente su due righe e il pulsante **Menu** a
  destra.
- **Scheda bianca** che sovrappone la fascia, con ricerca (e microfono, se il
  browser lo supporta), intestazione AUA / Conto / Cliente / Ragione sociale, elenco con
  scorrimento (la riga scelta è azzurra) e, in fondo alla scheda, **Estrai partite
  aperte** (scuro).
- Le regole valgono solo con `body.risctabelle-mode`, che il codice accende quando una di queste quattro viste è
  visibile: Riscossione con estrazione dati, Piani di rientro, **Aggiornamento Clienti** e **Timbrature** (funzione
  `aggiornaModoG`, con un `MutationObserver` per vista). Il blocco è "RISCOSSIONE CON ESTRAZIONE DATI (stile G)" in
  fondo al `<style>`; i selettori `body.risctabelle-mode :is(#risctabelleView,#pianoView,#cliforupdateView,#timbratureView)`
  sono condivisi dalle quattro viste. Ricerca, microfono e righe sono raggruppati nella scheda `.rt-card`; gli id non
  sono cambiati.

### Aspetto di Aggiornamento Clienti e Timbrature (stile G)

Le due app hanno lo stesso stile di Riscossione con estrazione dati e Piani di rientro, **concordato con un'anteprima
prima di modificare il codice**. **Le scritte e la posizione dei pulsanti non sono cambiate**; la logica
(messaggi, firma, pulsante disattivo, chiamate) nemmeno.

- **Comune.** Spariscono il logo con "WIGEST 5.5" e la striscia blu con il titolo (il titolo "Timbrature" e
  "Aggiornamento anagrafica" non compare più, resta il sottotitolo). Fascia scura con "Benvenuto" e il nome utente
  su due righe e il **Menu** circondato a destra (il testo di benvenuto ora è scritto con `mh-label` e `mh-name`,
  come nelle altre app). Elenco clienti identico a quello di Riscossione: scheda bianca sovrapposta alla fascia,
  ricerca con microfono blu, intestazione, righe con il **codice cliente in blu e grassetto** (`#2a6aa3`, peso 700,
  come il Conto di Piani di rientro e Riscossione: classe `conto` sul primo campo della riga) e la ragione sociale nera;
  la riga scelta (solo in Aggiornamento anagrafica) è azzurra con il codice in blu scuro (`#1f4f7d`, peso 600) e il
  testo semibold; pulsante scuro
  dentro la scheda (**Estrai anagrafica**; in Timbrature non c'è pulsante, il cliente si apre toccando la riga).
- **Timbrature, videata del cliente.** La ragione sociale sta nella fascia scura. Nella scheda bianca: data e ora, **INGRESSO** e
  **USCITA** (stesso colore scuro, prima erano blu), le note, i messaggi del servizio (sotto le note, nella
  scheda; verdi, rossi o blu, si chiudono toccando) e in fondo **Torna all'elenco** (spostato dentro la scheda,
  nella stessa posizione di prima rispetto al resto).
- **Aggiornamento Clienti, maschera.** Una scheda bianca che **scorre con la pagina** (prima i campi avevano uno
  scorrimento interno di altezza limitata), con i campi arrotondati, quelli non modificabili in grigio, le tre
  spunte di autorizzazione, l'avviso del conflitto mail/PEC e il riquadro della firma **dentro la scheda**
  (prima erano blocchi separati sotto). I due pulsanti **Aggiorna anagrafica** e **Torna all'elenco** restano in
  basso, fissi (`position: sticky`) su una barra bianca; il pulsante disattivo è grigio-azzurro, come nelle altre app.
- **Aggiornamento Clienti, conferma.** Una fascia scura vuota (`<div class="header">`) e il pulsante
  "Anagrafica correttamente aggiornata" con le azioni sul PDF in una scheda bianca.
- Verificato nel browser: 17 controlli sul funzionamento (messaggi, ritorno all'elenco, Menu con lo stile del menu
  che torna acceso, schermata di conferma), le 29 verifiche della firma e del pulsante, assenza di elementi fuori
  dai bordi a 360×640 e 320×533, e le altre app (Riscossione, Piani) identiche a pixel a prima. Il blocco di stile è
  "AGGIORNAMENTO CLIENTI e TIMBRATURE nello stile G", prima del blocco che nasconde Chiamata e Risposta.

## Schema delle app: flusso e programmi/query richiamate

Per l'accesso (prima l'estrazione delle aziende, poi il login vero e proprio) e per ogni app: il flusso delle
schermate (i pulsanti sono quelli che compaiono a video) e, **nell'ordine in cui partono**, i programmi e le query di
Wigest che richiama. I codici tra parentesi sono quelli del `listapp` del login
che abilitano l'app nel menu.

| Nome APP | Flusso | Programmi / query richiamate |
|---|---|---|
| **Estrazione delle aziende** (prima del login) | Scelta del Cliente e dell'Istanza (solo se il `config.json` ne propone più d'uno) → Utente e password → **uscita dal campo password** (oppure **Accedi**, se l'estrazione non è ancora partita) → estrazione delle aziende dell'utente → se l'azienda è **una sola** i suoi parametri sono assegnati in silenzio; se sono **più d'una** compare la combo **Azienda** (con la descrizione), si sceglie e si preme **Accedi** | `bapp_login` → `start_login_companies_user_app` — **query**, restituisce per ogni azienda il codice (`CODAZI`, che va in `m_Company`), la descrizione (`DESAZI`) e i dati di sede (`P801CODE`, `P801S`, `P801E`, `P801B`) che servono a tutte le chiamate successive. Se non arriva nessuna azienda, o la chiamata fallisce, si vede l'errore e non si prosegue |
| **Accesso (login)** | **Accedi** → controllo di utente e password → menu delle app | `bapp_login` → `bgla_chkpwd_ai_ws` — **programma**, controllo di utente e password con i parametri ricavati dall'estrazione delle aziende; restituisce `pwdok`, `nrute` (il numero utente) e `listapp` (le app abilitate) |
| **Inserimento Scontrini** (`SCONTRINI`) | **Scegli file** o **Scatta foto** → (**Visualizza file caricato**) → Descrizione → **Invia a Primanota di cassa** → ricevuta con l'esito → (**Scarica richiesta**, **Scarica risposta**) | `bapp_login` → `bapp_cassa_ws` — **programma**, registra lo scontrino in Primanota di cassa |
| **Riscossione con file Excel** (`RISCEXCEL`) | **Carica file Excel** (o **Riprendi sessione**) → Elenco clienti → Dettaglio cliente → **Segna come pagata** → Conferma pagamento → **Invia Report** → Report giornaliero (file Excel) | **Nessuna**: legge un file Excel sul dispositivo e non fa chiamate di rete |
| **Riscossione con estrazione dati** (`RISCTABELLE`) | Elenco clienti (ricerca testuale o vocale) → scelta del cliente → **Estrai partite aperte** → elenco fatture e poi lo stesso flusso di Riscossione con file Excel: Dettaglio cliente → Conferma pagamento → **Invia Report** → Report | 1. `bapp_login` → `qapp_risc_ws` — **query**, elenco clienti (Conto, Cliente, Ragione sociale)<br>2. `bapp_login` → `bapp_risc_ws` — **programma**, partite aperte del cliente scelto |
| **Aggiornamento autorizzazioni Clienti** (`CLIFORUPDATE`) | Elenco clienti → **Estrai anagrafica** → Maschera anagrafica (modifica dei dati; modificabili solo le autorizzazioni; la firma compare se cambiano) → **Aggiorna anagrafica** → «Anagrafica correttamente aggiornata» (con il PDF del consenso, se arriva) | 1. `bapp_login` → `qapp_cli_ws` — **query**, elenco clienti (Cliente, Ragione sociale)<br>2. `bapp_login` → `bapp_cli_ws` con `p_tipo` = **E** — **programma**, estrazione dell'anagrafica<br>3. `bapp_login` → `bapp_cli_ws` con `p_tipo` = **U** — **programma**, aggiornamento dell'anagrafica (con la firma in `p_firmacli`, se serve) |
| **Timbrature** (`TIMBRATURE`) | Elenco clienti → scelta del cliente → videata del cliente (data e ora, Note) → **INGRESSO** o **USCITA** (rileva la posizione) → messaggio con l'esito → **Torna all'elenco** | 1. `bapp_login` → `qapp_cli_ws` — **query**, elenco clienti<br>2. `bapp_login` → `bapp_tim_ws` — **programma**, registra la timbratura (ingresso o uscita) con la posizione rilevata e le note (la chiave di `bapp_login` si chiede dopo la rilevazione della posizione, subito prima dell'invio) |
| **Piani di rientro** (`PIANIRIENTRO`) | Pagina 1 elenco clienti → **Estrai partite aperte** → Pagina 2 partite aperte (spunta) → **PIANO DI RIENTRO** → Pagina 3 dati del piano → **VISUALIZZA PIANO** → Pagina 4 conferma piano (partite, scadenze, tasso e interessi, firma) → **CONFERMA PIANO** → messaggio con l'esito e ritorno all'elenco | 1. `bapp_login` → `qapp_risc_ws` — **query**, elenco clienti (la stessa di Riscossione con estrazione dati)<br>2. `bapp_login` → `bapp_piano_ws` con `p_tipo` = **E** — **programma**, partite aperte<br>3. `bapp_login` → `bapp_piano_ws` con `p_tipo` = **P** — **programma**, calcolo e visualizzazione del piano<br>4. `bapp_login` → `bapp_piano_ws` con `p_tipo` = **C** — **programma**, conferma del piano con la firma in `p_firma` |
| **INFO** (pulsante nel menu) | **INFO** → pagina Informazioni → **Copia informazioni** o **Verifica connessione** → **Menu** | Solo con **Verifica connessione**: `bapp_login` — **batch**, per vedere se il server risponde e in quanto tempo (le informazioni si ricavano dal dispositivo, senza altre chiamate) |

**Come leggere lo schema**

- **Query**: `…/servlet/SQLDataProviderServer/<nome>`, con l'istanza nel namespace. **Programma** (web service):
  `…/servlet/<nome>`, namespace generico, instradato con `m_Instance`. **Batch**: `bapp_login`, una POST con `w_time1` che restituisce una stringa di 64 caratteri.
- **«`bapp_login` → X»** vuol dire che l'app chiama **prima** il batch `bapp_login` e poi X: la stringa di 64 caratteri
  ricevuta va in `m_UserName` di X, con `m_Password` vuota. Succede **per ogni** chiamata a una query o a un programma,
  subito prima (vedi «Inventario delle chiamate di rete»): nel flusso completo `bapp_login` compare quindi tante volte
  quante sono le altre chiamate.
- La stessa query `qapp_risc_ws` alimenta l'elenco clienti di **Riscossione con estrazione dati** e di **Piani di
  rientro**; `qapp_cli_ws` quello di **Aggiornamento autorizzazioni Clienti** e di **Timbrature**.
- Un errore o una mancata risposta in una qualsiasi di queste chiamate si vede a video con il motivo, e la chiamata
  successiva non parte (vedi «Errori noti e cause»).

## Applicazioni

- **Scontrini** — carica un file/foto e lo invia a `bapp_cassa_ws`.
- **Riscossione con file Excel (RISCEXCEL)** — importa il tracciato Excel del
  partitario, mostra clienti e fatture, permette di marcare gli incassi ed
  esporta un report Excel (`report_incassi_<codice cliente>_<data-ora>.xlsx`, con il
  codice cliente — campo `Cli-For` della prima riga — **scritto senza spazi**, anche
  interni; se non resta nulla si usa `ND`; data e ora nel formato `AAAA-MM-GG_HH-MM-SS`).
- **Riscossione con estrazione dati (RISCTABELLE)** — chiama la query
  `qapp_risc_ws` (`…/servlet/SQLDataProviderServer/qapp_risc_ws`, namespace
  `http://qapp_risc_ws.<istanza>.ws.localhost/`) e mostra l'elenco clienti
  (AUA/Conto/Cliente/Ragione sociale) con ricerca testuale e vocale (microfono).
  Scelto un cliente, **`bapp_risc_ws`** (`…/servlet/bapp_risc_ws`) restituisce un
  JSON: se `okexp` = `N` mostra `messaggio`; se `okexp` = `Y` trasforma `dati`
  (array o Excel base64) e prosegue nello stesso flusso di RISCEXCEL. La
  "Partita" è data da `Anno\Prefisso\No`.
- **Aggiornamento Clienti (CLIFORUPDATE)** (nel menu il bottone si chiama
  **Aggiornamento autorizzazioni Clienti**) — tre sotto-schermate:
  elenco, maschera anagrafica, conferma.
- **Timbrature (TIMBRATURE)** — vedi la sezione "Timbrature" più sotto.
- **Piani di rientro (PIANIRIENTRO)** — vedi la sezione "Piani di rientro" più sotto.

  1. *Elenco*: chiama la query `qapp_cli_ws`
     (`…/servlet/SQLDataProviderServer/qapp_cli_ws`, namespace
     `http://qapp_cli_ws.<istanza>.ws.localhost/`) e mostra Cliente (`A19CLIEN`) e
     Ragione sociale (`G19DESC`) — senza la colonna Conto — con ricerca testuale e
     vocale. Sotto il pulsante **Estrai anagrafica** ci sono due bottoni di
     diagnostica (**Chiamata (E)** / **Risposta (E)**) che mostrano l'envelope e la
     risposta dell'estrazione.

  2. *Estrazione*: **Estrai anagrafica** chiama **`bapp_cli_ws`**
     (`…/servlet/bapp_cli_ws`, web service, namespace generico
     `http://bapp_cli_ws.ws.localhost/`, operazione `bapp_cli_ws_Run`) con
     `p_tipo=E` e `p_cliente` = cliente scelto (gli altri `p_*` di campo vuoti; i
     valori di contesto — `m_Company`, `m_Instance`, `p_user`, `p_Subs`, `p_Branc`,
     `p_Sect`, `p_Curr`, `p_PhiSite` — dal login). La risposta è un JSON con
     `okexp`, `messaggio` e `dati` (array): se `okexp=N` mostra `messaggio`; se
     `okexp=Y` i campi sono in **`dati[0]`** e popolano la maschera. I valori
     arrivano riempiti di spazi a lunghezza fissa e vengono ripuliti (trim).

  3. *Maschera anagrafica* — campi (nome JSON = etichetta):
     - `Cli-For` → Codice cliente — **sola lettura**
     - `Ragione Sociale` → Ragione Sociale — **sola lettura**
     - `Indirizzo` → Indirizzo — **sola lettura**
     - `Città` → Città — **sola lettura**
     - `Provincia` → Provincia — **sola lettura**
     - `Mail` → Mail — **sola lettura**
     - `Autorizzazione Spedizione Fatture via Email` → check-box (`Y`/`N`)
     - `Cellulare` → Cellulare — **sola lettura**
     - `Autorizzazione invio con Whatsapp` → check-box (`Y`/`N`)
     - `PEC Comunicazioni ordinarie` → PEC Comunicazioni ordinarie — **sola lettura**
     - `Autorizzazione Spedizione PEC` → check-box (`Y`/`N`)
     - **Campi modificabili**: nella maschera sono modificabili **solo le tre
       autorizzazioni** (check-box). Indirizzo, Città, Provincia, Mail, Cellulare e PEC
       sono in sola lettura (sfondo grigio) e l'aggiornamento li rimanda così come
       estratti.
     - **Regola**: *Autorizzazione Spedizione Fatture via Email* e *Autorizzazione
       Spedizione PEC* non possono essere attive insieme. Se lo sono (anche se
       l'anagrafica arriva già così), il bottone **Aggiorna anagrafica** è disattivato
       e sotto i campi compare il messaggio "Non possono essere selezionate
       contemporaneamente sia l'autorizzazione all'invio tramite mail che
       l'autorizzazione all'invio tramite PEC"; si riattiva appena una delle due
       viene tolta. La regola non riguarda l'autorizzazione Whatsapp.

  4. *Aggiornamento*: **Aggiorna anagrafica** richiama `bapp_cli_ws` con
     `p_tipo=U` e i valori del form, con questa mappatura:
     `p_cliente`=Cli-For, `p_cellu`=Cellulare, `p_aucell1`=Autorizzazione Whatsapp,
     `p_ladd1`=Indirizzo, `p_lemai`=Mail, `p_autsp`=Autorizzazione Spedizione
     Fatture via Email, `p_lcitt`=Città, `p_lprov`=Provincia,
     `p_l2pec`=PEC Comunicazioni ordinarie, `p_aupec`=Autorizzazione Spedizione PEC.
     Con `okexp=Y` compare il bottone "Anagrafica correttamente aggiornata" che
     torna all'elenco; con `okexp=N` mostra `messaggio`. **Torna all'elenco**
     riporta alla lista senza aggiornare.

  5. *Firma e PDF del consenso*:
     - **Quando compare la firma**: nella maschera, sotto i campi, appare il
       riquadro "Firma per le modifiche apportate" quando l'utente modifica,
       rispetto a quanto estratto, **una spunta** (sia aggiungendo sia togliendo
       l'autorizzazione: *Autorizzazione Spedizione Fatture via Email*,
       *Autorizzazione invio con Whatsapp*, *Autorizzazione Spedizione PEC*);
       una sola firma basta per tutte le modifiche. Gli altri campi sono in sola
       lettura e non richiedono firma. Se l'utente rimette le spunte com'erano,
       il riquadro scompare e la firma viene cancellata.
     - **Firma**: `<canvas>` su cui si scrive col dito/penna (Pointer Events,
       risoluzione adattata al pixel ratio del dispositivo). Pulsante *Cancella
       firma*. Viene esportata come PNG con sfondo trasparente, in base64 senza
       prefisso `data:`. **Il pulsante *Aggiorna anagrafica* è attivo solo se
       la firma è stata inserita quando il riquadro è visibile**: con il
       riquadro visibile e vuoto è **disattivato** (si attiva appena si
       appone un tratto e si disattiva di nuovo con *Cancella firma*);
       con il riquadro nascosto (nessuna spunta modificata) è attivo e la chiamata
       parte senza firma. Il pulsante resta disattivo anche con il conflitto
       Email/PEC e **per tutta la durata della chiamata** di aggiornamento
       (modificare un campo nel frattempo non lo riattiva). Se il
       riquadro viene ridimensionato (rotazione dello schermo) il disegno si
       cancella e il pulsante si disattiva. Il controllo "Apponi la firma per
       le modifiche apportate" resta come rete di sicurezza.
     - **Invio**: nessun web service aggiuntivo. La firma viaggia nella stessa
       chiamata `bapp_cli_ws`, nel parametro **`p_firmacli`** (nome nella costante
       `CLI_FIRMA_PARAM` di `index.html`), inserito dopo `p_aupec`. Il parametro è
       presente in ogni chiamata, come gli altri `p_*`: vuoto in estrazione
       (`p_tipo=E`) e in aggiornamento senza firma, valorizzato in aggiornamento
       (`p_tipo=U`) quando una spunta è stata modificata. Il contenuto è il PNG
       della firma in base64, senza prefisso `data:`, con sfondo trasparente e
       tratto nero. Lato Wigest il parametro è di tipo **memo**; va decodificato
       da base64 in byte per ottenere l'immagine da inserire nel PDF.
     - **PDF di ritorno**: Wigest crea il PDF con la firma. Se la risposta di
       `bapp_cli_ws` (U) contiene il PDF in base64 in `dati` (stringa, oppure
       `dati.pdf`) viene rilevato dal contenuto (un PDF in base64 inizia con
       `JVBER`) e reso disponibile. Se non c'è, non cambia nulla: resta il
       bottone "Anagrafica correttamente aggiornata". **Da confermare** con
       Wigest il punto esatto della risposta in cui arriva il PDF.
     - **Diagnostica dell'aggiornamento**: sotto la maschera anagrafica, e anche
       sotto la schermata di conferma (così restano consultabili dopo un
       aggiornamento riuscito), ci sono i bottoni **Chiamata (U)** e **Risposta (U)**.
       Mostrano l'envelope inviato a `bapp_cli_ws` con `p_tipo=U` e la risposta
       del web service, e si aggiornano a ogni pressione di *Aggiorna anagrafica*.
       Ripartono vuoti quando si apre un altro cliente. Nei pannelli le sequenze
       base64 molto lunghe (la firma nella chiamata, un eventuale PDF nella risposta)
       sono abbreviate con l'indicazione della lunghezza, solo per la
       visualizzazione: la chiamata inviata contiene sempre il valore intero.
     - **Dopo l'aggiornamento**, se il PDF è arrivato, la schermata di conferma
       offre: **Apri mail con il PDF** (scarica il PDF e apre `mailto:` con
       destinatario = campo *Mail* dell'anagrafica; l'allegato lo aggiunge
       l'utente, come "Apri mail" di RISCEXCEL), **Condividi PDF** (Web Share API
       con il file allegato, mostrato solo se il dispositivo lo supporta) e
       **Scarica PDF**. Nome file: `consenso_<Cli-For>_<data-ora>.pdf`.

Gli importi di RISCEXCEL e RISCTABELLE sono formattati con separatore delle
migliaia (`.`) e decimali (`,`), indipendentemente dal locale del dispositivo.

Nota: le query (`SQLDataProviderServer/...`) portano l'istanza nel namespace e
nel percorso; i web service (`bgla_chkpwd_ai_ws`, `bapp_cassa_ws`,
`bapp_risc_ws`, `bapp_cli_ws`, `bapp_tim_ws`, `bapp_piano_ws`) usano il namespace generico e instradano
tramite `m_Instance`. Gli `url` nel `config.json` contengono solo il percorso del
servlet: il nome del web service (o `SQLDataProviderServer/<query>`) viene
aggiunto dall'app.

### Pulsante "Menu"

In tutte le schermate in cui compare, il pulsante **Menu** è **circondato** (bordo
bianco semitrasparente, angoli molto arrotondati, altezza 44 px), come nella
schermata Scontrini; non è più un testo sottolineato. Le schermate sono:

- Scontrini
- Riscossione con file Excel: caricamento file ed elenco clienti
- Riscossione con estrazione dati: elenco clienti
- **Aggiornamento Clienti**: elenco, maschera anagrafica e conferma (la barra in
  alto è la stessa per le tre) — *ultimo cambiamento: prima era sottolineato*
- **Timbrature**: elenco clienti e videata del cliente — *ultimo cambiamento: prima
  era sottolineato*

Dettaglio cliente e report di Riscossione con file Excel non hanno il Menu. Nelle
tre viste già in stile G (Scontrini, Riscossione file Excel, Riscossione estrazione
dati) il pulsante è stilato dalla loro modalità grafica; in Aggiornamento Clienti e
Timbrature, ancora nello stile precedente, dalla regola
`#cliforupdateView #cliforupdateBackBtn, #timbratureView #timbratureBackBtn` in fondo
al `<style>`.

### Piani di rientro (PIANIRIENTRO)

Bottone **Piani di rientro** nel menu (icona calendario, colore terracotta), visibile
se la lista `listapp` dell'utente contiene **`PIANIRIENTRO`** (nome del codice scelto
da me: va abilitato lato Wigest, come gli altri; se ne serve un altro basta cambiare
una stringa, `apps.includes("PIANIRIENTRO")` in `showMenu`). Vista `#pianoView`,
tre pagine; stile G come RISCTABELLE.

1. **Elenco clienti — identico a RISCTABELLE.** Stessa grafica (le regole della
   modalità `risctabelle-mode` sono estese a `#pianoView` con `:is()`; l'elenco è
   identico pixel per pixel), stesso Menu in alto, stessa ricerca (anche a voce),
   stesso elenco AUA / Conto / Cliente / Ragione sociale e stesso bottone **Estrai partite
   aperte**. La query è **la stessa funzione di RISCTABELLE**: `buildRiscQueryEnvelope`
   verso `WS_RISC_QUERY_URL` = `…/servlet/SQLDataProviderServer/qapp_risc_ws`, letta
   con `parseRiscTabelle` (verificato: stesso indirizzo e stesso corpo).
   **In fondo alla pagina** (sotto la scheda, a 16 px) ci sono due pulsanti,
   **Chiamata** e **Risposta**, che aprono o chiudono due pannelli (si possono tenere
   aperti insieme): il primo mostra la **chiamata a `bapp_piano_ws`** fatta con
   *Estrai partite aperte* (la busta SOAP completa, con `p_conto` e `p_cliente`), il
   secondo la **risposta** ricevuta (JSON, anche in caso di errore HTTP; se la rete
   non risponde, "Chiamata non riuscita" con il motivo). Prima di qualsiasi
   estrazione dicono "(nessuna chiamata effettuata)" / "(nessuna risposta
   ricevuta)". Restano visibili tornando dalla pagina delle partite con ‹ e si azzerano
   a ogni apertura di Piani di rientro. La password digitata dall'utente non compare
   nella chiamata (`m_UserName` è la chiave di `bapp_login`, nascosta nel pannello, e `m_Password`
   è vuota). Sono gli
   stessi pulsanti `rt-dbg` / pannelli `rt-panel` di Timbrature e Aggiornamento
   Clienti; id `pi-btn-req`, `pi-btn-resp`, `pi-pan-req`, `pi-pan-resp`.
2. **Partite aperte.** *Estrai partite aperte* chiama **`bapp_piano_ws`** (vedi sotto)
   e apre la pagina: in alto la freccia ‹, il **codice** cliente e, a destra, il
   bottone **PIANO DI RIENTRO**; sotto la **ragione sociale** e "Città (Prov) · N
   fatture" (come il dettaglio cliente di Riscossione); poi l'elenco delle partite
   con le **stesse informazioni** di Riscossione (Partita `Anno\Prefisso\No`, Data
   Doc, Scadenza, importo) **senza "Segna come pagata"** e con un **check a sinistra**
   di ogni partita (tutta la scheda è cliccabile; la scheda spuntata diventa azzurra).
   In alto, il **codice** cliente (18 px, 17 px sotto i 380 px) e il bottone **PIANO DI
   RIENTRO** (38 px di altezza, carattere 11,5 px) sono più piccoli di prima, perché sul
   telefono si sovrapponevano; il codice ha inoltre `text-overflow:ellipsis`, quindi
   non può mai finire sotto il bottone. Lo stesso stile vale per l'intestazione della
   pagina del piano.
   Ogni partita sta su **due righe**: nella prima la **partita** (a sinistra) e
   l'**importo** (a destra), nella seconda **Data Doc** e **Scadenza**. Fino a 380 px di
   larghezza i margini si stringono un po' (`@media (max-width:380px)`) perché le due
   date restino su una riga; sotto i 340 px circa vanno a capo.
   **PIANO DI RIENTRO è attivo solo se è spuntata almeno una partita** (scelta mia: la
   specifica non lo diceva). Il Menu in alto non c'è in questa pagina né nella
   successiva, come nelle schermate successive di Riscossione; ‹ torna indietro.
3. **Piano di rientro.** In alto ‹, codice, ragione sociale e il bottone **VISUALIZZA PIANO**
   (nel resto del testo e nel codice lo chiamo "VISUALIZZA").
   Sotto la ragione sociale, "Città (Prov) · **N fatture**": **N è il numero delle
   partite spuntate** nella pagina precedente, non il totale. Sotto i dati
   dell'incaricato, nell'ordine: **Numero scadenze**, **Data prima scadenza**, **Nr
   giorni tra le scadenze**, **Tasso di interesse**, **Data di decorrenza del Tasso di
   interesse**. **VISUALIZZA PIANO è attivo quando i tre campi obbligatori sono validi:**
   **Numero scadenze** e **Nr giorni tra le scadenze** devono essere **maggiori di zero** (**0 non
   vale come campo pieno, vale come 0**: con 0 scadenze o 0 giorni il pulsante resta disattivo; un
   numero negativo non è valido) e **Data prima scadenza** deve essere una data. **Il Tasso di
   interesse e la Data di decorrenza del Tasso di interesse sono facoltativi.** Il tasso conta solo
   se è **maggiore di zero**:
   - **tasso vuoto o 0** → la **Data di decorrenza non si può inserire**: il campo è disattivato
     (grigio) e **svuotato** se conteneva una data; il pulsante si attiva con i soli tre campi
     obbligatori;
   - **tasso maggiore di zero** (anche 0,01) → la data di decorrenza si sblocca (vuota) e **serve**:
     senza data il pulsante resta disattivo; se il tasso torna a 0 o vuoto la data si cancella e
     si blocca di nuovo, e se poi si riscrive un tasso la data non ricompare da sola;
   - **tasso negativo** → non valido, pulsante disattivo.

   Il pulsante **chiama `bapp_piano_ws` con `p_tipo` = P** (vedi sotto);
   durante la chiamata mostra "ATTENDERE…" ed è disattivato. Con `okexp` N compare il
   `messaggio` e si resta qui; con `okexp` Y si apre la pagina 4. In fondo alla pagina,
   **16 px sotto il riquadro dei campi**, ci sono i pulsanti **Chiamata** e
   **Risposta**: mostrano la busta SOAP inviata (P) e la risposta ricevuta (anche in
   caso di errore HTTP o di rete). I campi si azzerano a ogni apertura della pagina; le
   spunte delle partite si conservano tornando indietro con ‹.
4. **Conferma del piano** (`#pi-schermo-conferma`). Si apre con la risposta di
   VISUALIZZA. In alto ‹ (torna ai campi, che restano compilati), codice, ragione
   sociale, "Città (Prov) · N fatture", **sotto il cliente e prima di "Partite" (nella fascia
   scura) il Tasso di interesse e il Totale interessi** e il bottone **CONFERMA PIANO**, **attivo solo
   quando la firma è presente** (si disattiva con "Cancella firma"). Sotto due elenchi,
   **Partite** e **Scadenze**, con **ogni voce su una sola riga**: identificativo
   (`anno\prefisso\numero` senza spazi, con il prefisso vuoto `anno\\numero`),
   **data scadenza** `gg/mm/aaaa` **in grassetto** e, per ultimo, **importo** a due
   decimali (in questo ordine: identificativo, data, importo; per le partite l'importo è
   il `Saldo`, per le scadenze l'`Importo`, anche se ricevuto con tre decimali: a video
   `250,62`, al server resta `250.617`). Gli importi stanno in una colonna di larghezza
   fissa (6,1 em, cioè fino a 99.999,99), allineati a destra, così **le date risultano
   incolonnate**. **Dopo l'ultima partita c'è la riga "Totale partite" e
   dopo l'ultima scadenza "Totale scadenze"** (riga azzurra, sempre su una riga, con
   l'importo allineato a quelli sopra, senza data): sono la **somma dei valori esatti**, scritta a 2
   decimali (con le scadenze d'esempio, 3 × 250,617, il totale è `751,85` anche se le
   tre righe mostrano `250,62`; sommando le righe arrotondate verrebbe 751,86). Le partite
   sommano il `Saldo`, le scadenze l'`Importo`; senza voci non c'è totale. Fino a 400 px di
   larghezza (la maggior parte dei telefoni) il carattere delle righe è 12,5 px, sotto i
   340 px 12 px e senza colonna fissa degli importi (le date non sono più incolonnate),
   perché la riga resti una; con importi enormi l'identificativo può finire con i
   puntini ma non va mai a capo. Poi il riquadro
   **Firma del cliente** (stesso di Aggiornamento Clienti: dito o penna, "Cancella
   firma") e in fondo i pulsanti **Chiamata** e **Risposta** per la chiamata C. La
   firma e i pannelli si azzerano a ogni apertura della pagina.

**Web service `bapp_piano_ws` — secondo specifica.** Una sola funzione,
`buildPianoWsEnvelope(item, tipo, dati)`, costruisce la chiamata (verso
`…/servlet/bapp_piano_ws`, namespace `http://bapp_piano_ws.ws.localhost/`, operazione
`bapp_piano_ws_Run`): `m_UserName` (la **chiave** di `bapp_login`, presa subito prima), `m_Password`
(**vuota**), `m_Company`, `m_Instance`,
`p_user`, `p_ws_call` Y, `p_Subs`, `p_Branc`, `p_Sect`, `p_Curr`, `p_PhiSite`,
`p_PaySite`/`p_PaySubs`/`p_Wareh`/`p_DefaYearS`/`p_DefaSess`/`p_UL` vuoti, **`p_conto` =
G20GEACC** e **`p_cliente` = A19CLIEN** del cliente scelto nell'elenco (**gli stessi in
entrambe le chiamate**: per VISUALIZZA si riusa la voce dell'elenco dell'estrazione,
`piItemEstratto`), poi **`p_tipo`**:

- **`p_tipo` = E** — *Estrai partite aperte*: nessun altro parametro.
- **`p_tipo` = P** — *VISUALIZZA*: in più **`p_dati`**, un **JSON** (con `escapeXml`, quindi
  le virgolette vanno come `&quot;`) costruito da `piCostruisciPDati()`:
  ```json
  { "partite": [ { "anpar": "2014", "prpar": "A", "nrpar": "28", "importo": -8907.18,
                    "data_documento": "2014-04-10", "data_scadenza": "2014-04-10" } ],
    "numero_scadenze": 6, "data_prima_scadenza": "2026-12-15",
    "giorni_tra_scadenze": 30, "tasso_interesse": 4.5,
    "data_decorrenza_tasso": "2026-11-01" }
  ```
  `anpar`, `prpar`, `nrpar` sono Anno, Prefisso e No (senza spazi) delle sole partite
  spuntate, nell'ordine dell'elenco; `importo` è il **Saldo** della partita, lo stesso
  mostrato sulla scheda, come numero col punto decimale (può essere negativo);
  `data_documento` e `data_scadenza` sono `Data_Doc` e `Scadenza` della partita, scritte
  sempre come `aaaa-mm-gg` (come le altre date) qualunque sia il formato ricevuto
  (`aaaa-mm-gg`, con ora, `aaaa-mm-ggThh:mm:ss` o `gg/mm/aaaa`); se la scadenza manca è
  una stringa vuota; numeri come numeri (decimale col punto), date
  `aaaa-mm-gg` come le dà il selettore. **Se il tasso è vuoto o 0 `tasso_interesse`
  va come `0` (numero) e `data_decorrenza_tasso` come stringa vuota `""`** (la data non si può
  inserire in quel caso). **I nomi dei campi (eccetto anpar/prpar/nrpar e `importo`, che mi hai indicato) e
  i formati sono provvisori, in attesa di indicazioni.**

- **`p_tipo` = C** — *CONFERMA PIANO*: **`p_dati`** e **`p_firma`**.
  `p_dati` è un JSON con **`tasso_interesse`** e **`tot_interessi`** (come li ha restituiti
  VISUALIZZA PIANO, numeri senza arrotondare; **se mancano nella risposta valgono 0**, e
  vanno comunque in `p_dati`), poi **`partite`** e **`scadenze` come le ha restituite
  VISUALIZZA**; le partite non sono modificate, le scadenze hanno **in più
  `Nr_Scadenza`**: il **numero progressivo** (1, 2, 3, …, intero) nell'ordine dell'elenco
  ricevuto, messo come primo campo. **A video il numero non si mostra** (per ora).
  Per il resto nessuna modifica (stesse chiavi — Anno, No, Data_Doc, Scadenza,
  Prefisso, Cli-For, Saldo, Conto per le partite; Anno, No, Scadenza, Prefisso, Cli-For,
  Conto, Importo per le scadenze — e stessi valori, spazi in fondo ai testi compresi).
  `p_firma` è la **firma in PNG codificato in base64**, senza il prefisso `data:` e con
  sfondo trasparente. **Nel pannello Chiamata la firma è abbreviata** (primi 80
  caratteri e lunghezza totale, perché è un testo di migliaia di caratteri); la
  chiamata realmente inviata la contiene tutta.

Risposta alla chiamata **E** — Risposta JSON: se **`okexp` = N** si mostra il contenuto di **`messaggio`**; se
**`okexp` = Y**, **`dati`** è l'**elenco (JSON) dei record** delle partite aperte, come in
RISCTABELLE: **non si legge nessun file Excel**. Come in RISCTABELLE valgono i record
che hanno il codice cliente (`Cli-For`); i campi usati sono Cli-For, Ragione Sociale,
Città, Provincia, Anno, Prefisso, No, Data_Doc, Scadenza e Saldo (le date possono essere
`aaaa-mm-gg`, che l'app mostra come `gg/mm/aaaa`). Provato con 22 record ricavati dal
partitario reale. Messaggi: "Nessuna partita aperta per questo cliente." se `dati` è
vuoto o senza record; "I dati ricevuti non hanno la colonna attesa (Cli-For)." se i
record non la contengono; "Dati ricevuti in un formato non atteso: era attesa una lista
di record." se `dati` non è una lista (per esempio un testo).

Risposta alla chiamata **P** (VISUALIZZA): se **`okexp` = N** si mostra **`messaggio`**; se
**`okexp` = Y** la risposta ha **`partite`** (le partite scelte, con `Saldo`),
**`scadenze`** (le scadenze calcolate, con `Importo`), **`tasso_interesse`** (tasso di
interesse) e **`tot_interessi`** (importo totale degli interessi), e si apre la pagina 4,
che mostra il tasso (virgola, almeno 2 e fino a 4 decimali: `4,50 %`, `4,125 %`) e il totale
interessi (2 decimali: `€ 12,34`) **nella fascia scura, sotto il cliente e prima di "Partite"**;
se uno dei due campi manca (o è vuoto) vale 0 (`0,00 %`, `€ 0,00`); se non c'è né
l'uno né l'altro compare "Dati ricevuti in un formato non atteso…".

Risposta alla chiamata **C** (CONFERMA PIANO): il messaggio è un **banner nella pagina di
conferma**, **subito sotto l'intestazione** (14 px dalla fascia scura, 16 px sopra
"Partite"), in qualunque caso; non compare mai sull'elenco clienti. Non si chiude da solo.

- **Verde** — `okexp` = Y: il `messaggio` del server oppure, se è vuoto, "Piano confermato".
- **Rosso, esito negativo** — `okexp` = N, con il `messaggio` del server.

  Questi due banner **restano finché l'utente NON tocca il banner stesso**; solo allora **si
  torna all'elenco clienti** (cliente deselezionato, Estrai non attivo, firma e pannelli
  azzerati, pronto per un nuovo piano). Toccare altrove, scorrere o usare gli altri bottoni
  (anche **Risposta**, per leggere la risposta di conferma) non li chiude. Dopo il **verde**
  **CONFERMA PIANO resta disattivato** (anche rifacendo la firma), così il piano non si può
  confermare due volte, e la freccia ‹ va all'elenco clienti come il tocco sul messaggio.
  Dopo il **rosso** CONFERMA PIANO resta attivo (si può riprovare dalla stessa pagina).
- **Rosso, errore tecnico** — errore HTTP, rete assente o risposta non JSON. Non è un esito del
  servizio: si chiude toccando **un punto qualunque dello schermo**, anche un altro bottone (che
  fa comunque il suo lavoro), compreso il banner; scorrere non lo chiude. **Si resta sulla pagina**
  con firma e dati, per ritentare, e il bottone torna attivo.

Un solo banner per volta; ci si porta in cima alla pagina perché si veda; il contenitore
vuoto non occupa spazio. Vale **solo per la risposta di CONFERMA PIANO**: gli altri
messaggi di Piani di rientro (estrazione, VISUALIZZA, ricerca vocale) restano la striscia
scura temporanea in basso. Codice: `piMessaggio`, `piMessaggiPulisci`,
`piPianoConfermatoChiudi`, contenitore `#pi-msg-conferma`, flag `piConfermaFatta`; tipi di banner:
`ok` (verde), `no` (rosso, esito N), `err` (rosso, errore tecnico).

Lato Wigest/Tomcat: pubblicare `bapp_piano_ws`  su ogni
istanza interessata, con CORS su `/servlet/*`; la query `qapp_risc_ws` è la stessa
già usata da RISCTABELLE.

### Timbrature (TIMBRATURE)

Nuova applicazione, chiamata dal bottone **Timbrature** del menu. Il bottone compare
solo se `listapp` (risposta di `bgla_chkpwd_ai_ws`) contiene il codice
**`TIMBRATURE`**: va quindi abilitato lato Wigest, come gli altri codici
(`SCONTRINI`, `RISCEXCEL`, `RISCTABELLE`, `CLIFORUPDATE`). L'icona è un orologio.

La grafica è **la stessa di Aggiornamento Clienti** (stesso schema: barra con
*Benvenuto* e il pulsante **Menu** per tornare al menu, testata, ricerca con
microfono, elenco): le regole di base sono condivise con CLIFORUPDATE e RISCTABELLE
tramite `:is(#risctabelleView,#cliforupdateView,#timbratureView)`. Quando si
passerà allo stile G, andranno aggiornati insieme.

1. **Elenco clienti.** All'ingresso chiama **la stessa query di CLIFORUPDATE**:
   `qapp_cli_ws` all'indirizzo `…/servlet/SQLDataProviderServer/qapp_cli_ws`
   (SQLDataProviderServer tra servlet e nome della query), con lo stesso envelope
   (`buildCliQueryEnvelope`), la stessa costante `WS_CLI_QUERY_URL` e la stessa
   lettura (`parseCli`). Mostra AUA (`g19shdes`), Cliente (`A19CLIEN`) e Ragione sociale (`G19DESC`),
   con ricerca testuale e vocale. **Toccando un cliente si apre subito la
   videata successiva** (nessun pulsante intermedio).
2. **Videata del cliente.** In alto, **centrata, la sola Ragione Sociale**. Sotto,
   **la data e l'ora** (formato `gg/mm/aaaa hh:mm:ss`, orologio del telefono,
   aggiornato ogni secondo; si ferma da solo quando si lascia la videata). Sotto
   ancora i due bottoni **INGRESSO** e **USCITA**; sotto uno spazio per digitare le **note**
   (`<textarea id="note" name="note">`); sotto i pulsanti **Chiamata** e **Risposta**,
   che mostrano/nascondono la chiamata inviata al web service e la sua risposta
   (si aggiornano a ogni timbratura; ripartono vuoti quando si apre un altro
   cliente). Aggiunto, come in CLIFORUPDATE, **Torna all'elenco** in fondo.
3. **Timbratura.** Premendo INGRESSO o USCITA l'app: (a) rileva la posizione del
   telefono (`navigator.geolocation`, precisione alta, attesa massima 10 s; al
   primo utilizzo il browser chiede il permesso); (b) chiama **`bapp_tim_ws`**
   (`…/servlet/bapp_tim_ws`, namespace `http://bapp_tim_ws.ws.localhost/`,
   operazione `bapp_tim_ws_Run`) con questi parametri, nell'ordine:
   `m_UserName` (la **chiave** di `bapp_login`, chiesta dopo la posizione e subito prima
   dell'invio, non più `ws`), `m_Password` (**vuoto**), `m_Company`, `m_Instance`,
   `p_user`, `p_ws_call`=`Y`,
   `p_Subs`, `p_Branc`, `p_Sect`, `p_Curr`, `p_PhiSite` (valorizzati dalla
   selezione fatta al login), `p_PaySite`, `p_PaySubs`, `p_Wareh`, `p_DefaYearS`,
   `p_DefaSess`, `p_UL` (vuoti), **`p_cliente`** = codice
   del cliente scelto (`A19CLIEN`), **`p_evento`** = `INGRESSO` o `USCITA`,
   **`p_latit`**, **`p_longit`**, **`p_altit`**, **`p_datageo`**, **`p_note`** = testo
   delle note.
   - `p_latit` e `p_longit`: gradi decimali con 6 decimali e punto (es.
     `40.640123`); `p_altit`: metri con 1 decimale; `p_datageo`: data e ora **in cui
     la posizione è stata rilevata**, formato `AAAA-MM-GG HH:MM:SS` (ora locale del
     telefono).
   - **Se latitudine, longitudine o altitudine mancano, viene passato `0`**: per
     tutte e tre se la posizione non è disponibile (permesso negato, GPS spento,
     tempo scaduto), e per la sola altitudine se il telefono non la fornisce. In
     questi casi la chiamata parte lo stesso e l'avviso a video aggiunge una riga
     "Posizione non disponibile: passati 0 a latitudine, longitudine e altitudine"
     (solo se manca la posizione, non per la sola altitudine). `p_datageo` resta
     **vuoto** se la posizione non è stata rilevata.
   - Il testo delle note è passato con i caratteri speciali (`&`, `<`, `>`, `"`)
     codificati in XML.
   - **USCITA** usa lo stesso web service e gli stessi parametri, con
     `p_evento` = `USCITA` (la specifica riportava solo l'esempio INGRESSO).
   - L'envelope è quello indicato, **completato** con le chiusure
     `</bapp:bapp_tim_ws_Run>` e `</soapenv:Envelope>` che nell'esempio mancavano.
   - **Avvisi con il messaggio del web service.** Compaiono **nella videata del
     cliente, subito sotto il campo note** (sopra Chiamata/Risposta), nel flusso
     della pagina. Se la risposta è JSON con `okexp`: **`Y` → sfondo verde**,
     **`N` → sfondo rosso**, con il testo di `messaggio`; se manca `messaggio`
     scrivono "INGRESSO registrato" / "USCITA registrata" (Y) o "Timbratura non
     registrata" (N). Altri casi: errore HTTP e chiamata non riuscita → rosso;
     risposta non JSON o `okexp` diverso da Y/N → blu, con "Risposta ricevuta: vedi
     «Risposta»". Il testo è inserito come testo semplice (mai interpretato come
     HTML). Funzione `timMessaggio`, contenitore `#tim-messaggi` (se è vuoto non
     occupa spazio).
   - **Quando scompaiono.** Non si chiudono da soli. Scompaiono quando l'utente
     **tocca un punto qualunque dello schermo, anche un altro bottone** (compreso
     l'avviso stesso, il campo note o Menu): il tocco chiude gli avvisi e il bottone
     toccato fa comunque il suo lavoro (per esempio USCITA parte e il suo avviso
     compare alla risposta). Il gestore è un listener `click` sul documento in fase
     di cattura, attivo solo mentre la vista Timbrature è visibile; si usa `click`
     (non l'inizio del tocco) così **scorrere la pagina non li chiude**. Poiché ogni
     azione richiede un tocco, di norma c'è un solo avviso alla volta. Gli avvisi si
     azzerano anche al logout. Le notifiche temporanee in basso (`timToast`) restano
     solo per la ricerca vocale. La risposta completa è sempre nel pannello
     **Risposta**.
   - Se manca la posizione, l'avviso ha una seconda riga "Posizione non
     disponibile: passati 0 a latitudine, longitudine e altitudine".
4. **Debug.** I pulsanti Chiamata/Risposta hanno più spazio per il tocco rispetto
   a quelli di CLIFORUPDATE (lì un azzeramento generale delle spaziature li riduce
   a 16 px di altezza).

Lato Wigest/Tomcat: pubblicare il web service `bapp_tim_ws` (e la query
`qapp_cli_ws`, già usata da CLIFORUPDATE) su ogni istanza interessata, con CORS
su `/servlet/*` come per gli altri.

## Pubblicazione su GitHub Pages

1. Carica questi file nella root del repository (`gruppolucchi.github.io/Contenitore_app/`).
2. Impostazioni repo → **Pages** → Source: branch `main`, cartella `/ (root)` → Save.
3. Dopo un paio di minuti l'app è online in HTTPS (requisito per service worker e installazione).
4. Da telefono usa "Aggiungi a schermata Home" / "Installa app".

## Installazione su telefono e diagnostica

Su Android, Chrome propone "Installa app" solo se il sito è installabile:
HTTPS, `manifest.json` valido, service worker attivo e **icone PNG di almeno 192
e 512 px** dichiarate nel manifest, con la **dimensione reale uguale a quella
dichiarata** (un'icona dichiarata 192×192 ma di altre dimensioni viene rifiutata).
I quattro file `icon-*.png` vanno caricati nel repository nella root, insieme agli
altri file.

Per capire perché un telefono non installa l'app, aprire il sito da Chrome o Edge
sul computer: F12 → scheda **Application** → **Manifest**; in fondo la sezione
**Installability** elenca gli eventuali errori. Sul telefono, `chrome://webapks`
elenca le app installate da Chrome.

Il nome dell'app sul telefono è **APP Gruppo Lucchi**. Su Android viene da `name` e
`short_name` del `manifest.json`; su iPhone da `apple-mobile-web-app-title` in
`index.html` (con `<title>` come ripiego). Per cambiarlo vanno modificati tutti e
tre i punti. Un'app già installata non si rinomina da sola: su Android il nome si
aggiorna con l'aggiornamento periodico dell'app installata, su iPhone va rimossa e
aggiunta di nuovo alla Home.

## Aggiornamenti e cache (importante)

Il service worker mette in cache la shell (`index.html`, `config.json`, ecc.)
con strategia **network-first** per pagina e config, così le modifiche si vedono
alla riapertura. A ogni modifica dei file va **incrementata la `CACHE_VERSION`**
in `sw.js` (`primanota-cassa-vNN`): il cambio del nome cache attiva la nuova
versione, pulisce la vecchia e ricarica l'app da sola, senza reinstallare.

## Configurazione lato server (Tomcat / IIS)

Quello che il server deve avere perché l'app funzioni. Le chiamate partono dal browser verso un altro
dominio (`gruppolucchi.github.io` → `www.lucchi.com:448`).

### CORS (`CorsFilter` nel `web.xml`)

Filtro `org.apache.catalina.filters.CorsFilter` con `cors.allowed.origins` =
`https://app-ris.github.io,https://gruppolucchi.github.io`, `cors.allowed.methods` =
`POST,OPTIONS,GET`, `cors.allowed.headers` = `Content-Type,SOAPAction`. È mappato su questi percorsi
(uno `<filter-mapping>` per ciascuno; in alternativa uno solo su `/servlet/*`):

`/servlet/bgla_chkpwd`, `/servlet/bgla_chkpwd_ai_ws`, `/servlet/bapp_cassa_ws`,
`/servlet/SQLDataProviderServer/start_login_companies_user_app`,
`/servlet/SQLDataProviderServer/qapp_risc_ws`, `/servlet/bapp_risc_ws`,
`/servlet/SQLDataProviderServer/qapp_cli_ws`, `/servlet/bapp_cli_ws`, `/servlet/bapp_tim_ws`,
`/servlet/bapp_piano_ws` e **`/servlet/bapp_login`**.

**Un servizio nuovo va aggiunto a questo elenco**, altrimenti il browser blocca la risposta. Sintomi:
«Failed to fetch» (CORS, certificato o rete sulla porta 448) oppure, nella console del browser, «No
'Access-Control-Allow-Origin' header is present on the requested resource». Un errore HTTP 500 è invece
un fault del servizio (servizio o istanza non pubblicati, parametro non valido, credenziali rifiutate). Le
POST SOAP (`Content-Type: text/xml`) fanno una richiesta preliminare `OPTIONS`, che il filtro gestisce;
la POST a `bapp_login` usa `application/x-www-form-urlencoded`, che è «semplice» (nessuna preliminare),
ma la risposta deve avere `Access-Control-Allow-Origin` (verificato: c'è). Per `bapp_login` non servono
`Allow-Credentials` né cookie.

### Il batch pubblico `bapp_login`

È un **batch pubblico** (dichiarato nel `web.xml` e nelle sicurezze SOA). Non è un web service: per il
framework è una **routine** («Finestra della routine») pensata per essere aperta da un browser. Risposta
riuscita: pagina HTML con «Ok routine eseguita.» e, in un commento, `Function return value:<stringa>`.
La stringa è di **64 caratteri** (lettere, cifre, `_` e `-`); l'app ne controlla solo la lunghezza e che
non siano tutti zeri. Il parametro si chiama **`w_time1`**, valore **`hh:mm:ss`** (ora italiana con
l'ora legale, indipendente dal fuso del dispositivo) **con i due punti codificati `%3A`**: con i due punti non codificati il batch non funziona
(`w_time1=09:37:33` non va, `w_time1=09%3A37%3A33` va). Se la routine vede il parametro vuoto restituisce
64 zeri.

**Perché una POST e perché serve un filtro.** Con una GET il framework apre una sessione e risponde con un
302 verso `…?m_cParameterCache=…` (seconda richiesta, che esegue la routine solo se ritrova la sessione
tramite cookie): fra due siti diversi i cookie non passano, e `curl` senza cookie rimbalza all'infinito.
Con una POST la routine gira subito, **ma solo se la richiesta non sembra venire da un browser**: quando lo
`User-Agent` è quello di un browser il framework risponde con una **pagina di attesa** (~1450 caratteri,
`<meta http-equiv="refresh" … m_cParameterCache … m_cDontLoop>` e uno script che aspetta
`JSURL.GetID()`) e con l'intestazione `JSURL-Message: cp_login 'L'accesso alla funzionalità richiede la
rilevazione preventiva dei regional settings dal browser.'`; la routine non viene eseguita. Un `fetch` non
esegue gli script di quella pagina, e il browser **non permette di cambiare lo `User-Agent`** di una
`fetch` (verificato con Chromium: l'intestazione è ignorata). Prove con `curl` (POST, `w_time1`):

| Richiesta | Risultato |
|---|---|
| senza intestazioni particolari | routine eseguita |
| `User-Agent` inventato (`ContenitoreApp/1.0`) | routine eseguita |
| solo `Origin` e `Referer` dell'app | routine eseguita (con `Access-Control-Allow-Origin`) |
| `User-Agent` da browser | pagina di attesa |
| `User-Agent` da browser + qualsiasi `Accept`, `X-Requested-With`, `Content-Type` (`text/plain`, `application/json`, `text/xml`) | pagina di attesa |

Quindi decide **solo lo `User-Agent`**. La soluzione adottata è un filtro servlet che, per `bapp_login`,
presenta al framework uno `User-Agent` non da browser. (Scartata: regola URL Rewrite su IIS che imposta
`HTTP_USER_AGENT`, e un servlet «ponte»; resta la possibilità di chiedere al fornitore un'impostazione per
non richiedere la rilevazione dei regional settings per i batch pubblici.)

### Il filtro `GLA_UserAgentFilter`

Classe Java, **senza package**, in `F:\sitepainter\wigest617\JavaServletSrc\GLA_UserAgentFilter.java`
(Tomcat 9 → `javax.servlet`; con Tomcat 10 o successivo sarebbe `jakarta.servlet`). `init` e `destroy` vanno
dichiarati anche se vuoti: senza, un compilatore con servlet-api vecchia dà l'errore *«GLA_UserAgentFilter
is not abstract and does not override abstract method destroy() in Filter»*.

```java
import java.io.IOException;
import java.util.Collections;
import java.util.Enumeration;
import javax.servlet.*;
import javax.servlet.http.*;

public class GLA_UserAgentFilter implements Filter {
  private static final String UA = "ContenitoreApp/1.0";

  public void init(FilterConfig filterConfig) throws ServletException {
    // niente da inizializzare
  }

  public void destroy() {
    // niente da liberare
  }

  public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
      throws IOException, ServletException {
    HttpServletRequest r = (HttpServletRequest) req;
    if (!r.getRequestURI().endsWith("/bapp_login")) { chain.doFilter(req, res); return; }
    chain.doFilter(new HttpServletRequestWrapper(r) {
      @Override public String getHeader(String n) {
        return "user-agent".equalsIgnoreCase(n) ? UA : super.getHeader(n);
      }
      @Override public Enumeration<String> getHeaders(String n) {
        return "user-agent".equalsIgnoreCase(n)
            ? Collections.enumeration(Collections.singletonList(UA)) : super.getHeaders(n);
      }
    }, res);
  }
}
```

Dichiarazione nel `web.xml` di `WEB-INF` (il `<filter-mapping>` va **prima di tutti gli altri**, perché i
filtri girano nell'ordine in cui compaiono):

```xml
<filter>
    <filter-name>GLA_UserAgentFilter</filter-name>
    <filter-class>GLA_UserAgentFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>GLA_UserAgentFilter</filter-name>
    <url-pattern>/servlet/bapp_login</url-pattern>
</filter-mapping>
```

La compilazione produce **due file**, `GLA_UserAgentFilter.class` e `GLA_UserAgentFilter$1.class` (la
classe anonima): vanno copiati **entrambi** nella cartella delle classi dell'applicazione (dove stanno le
altre, per esempio `AI_MailServlet.class`; di solito `WEB-INF\classes`). Poi si riavvia l'applicazione.
**Verifica:** `curl` POST con `User-Agent` da browser e `w_time1=09%3A37%3A33` deve rispondere «Ok routine
eseguita.» e non la pagina di attesa; oppure, nell'app, il pulsante **Risposta** sotto Accedi.

### `web.xml`: codifica

Il file dichiara `encoding="UTF-8"`. **Un carattere non ASCII salvato in ANSI** (tipicamente la «è» di
«perchè» in un commento) fa fallire il parsing: nel log
`MalformedByteSequenceException: Invalid byte 2 of 3-byte UTF-8 sequence` e a video **«FAIL -
Application at context path [/wigest617] could not be started»**: **l'intera applicazione non parte**.
Nei commenti si scrive in ASCII (senza accenti) oppure si salva il file come UTF-8. Controllo in
PowerShell: `Select-String -Path ".\WEB-INF\web.xml" -Pattern "[^\x00-\x7F]"` (non deve stampare nulla).

### La chiamata `start_login_companies_user_app`

`POST …/servlet/SQLDataProviderServer/start_login_companies_user_app`, busta `…_TabularQuery`:
**`m_UserName` = la stringa di 64 caratteri di `bapp_login`**, **`m_Password` vuota**, `m_Company` vuota,
`m_Instance` = istanza scelta, **`w_UserSSO` = utente digitato nel login** (per esempio `admin`, come
digitato; solo gli spazi ai bordi sono tolti). Nessun parametro chiamato `l_cUsername`: nel `.vqr`,
`l_cUsername` deve leggere **`m_UserName`** (la stringa) e non `w_UserSSO`. Se il server rifiuta la chiave
risponde **HTTP 500 con `faultstring` «Wrong credentials»**; la frase «m_Instance in SOAP request not valid
for this URL, check instance names in ../servlet/SPSOAP?list» compare per **qualsiasi** accesso rifiutato e
non indica necessariamente un'istanza sbagliata. La chiave va chiesta **subito prima** di ogni richiesta
dell'elenco aziende (l'app lo fa).

### Errori noti e cause

| Messaggio o sintomo | Causa e rimedio |
|---|---|
| «No 'Access-Control-Allow-Origin' header …» su `bapp_login` | percorso non mappato nel `CorsFilter` o metodo non ammesso: aggiungere `/servlet/bapp_login` e il metodo |
| «Risposta di bapp_login non riconosciuta: manca "Function return value:" (ricevuti 1454 caratteri)» | pagina di attesa: il filtro `GLA_UserAgentFilter` non è attivo (classe non caricata, mapping non primo, applicazione non riavviata) |
| «bapp_login ha restituito solo zeri» | la routine non ha ricevuto `w_time1` (due punti non codificati, nome sbagliato, parametro non dichiarato) |
| 500 «Wrong credentials» sulla query aziende | `m_UserName` non accettata: chiave scaduta/già usata, ora o formato di `w_time1` sbagliati, o `m_Password` richiesta |
| «Impossibile contattare il server di accesso (bapp_login)» / «Errore HTTP … (bapp_login)» in una schermata qualunque | il batch non risponde a quella chiamata: vedi le righe precedenti (CORS, filtro, `web.xml`). `bapp_login` è ora chiamato **prima di ogni chiamata SOAP** (una chiamata al batch per ogni chiamata SOAP): deve reggere questo carico |
| «FAIL - Application at context path [/wigest617] could not be started» | `web.xml` con caratteri non UTF-8 (vedi sopra) oppure filtro dichiarato ma classe non trovata |
| `ClassNotFoundException` / `NoClassDefFoundError: GLA_UserAgentFilter$1` | `.class` mancanti o in una cartella sbagliata: copiare **tutti e due** i file |
| `UnsupportedClassVersionError` | classe compilata con un Java più recente di quello di Tomcat: ricompilare con `--release` uguale |

### Checklist per un nuovo server

Da seguire per ogni cliente che ha **un server proprio** (come ANAFIBJ PRODUZIONE, profilo 7, `wigest.anafibj.it`): le
impostazioni del server di `lucchi.com` non valgono per un altro server. Il `config.json` punta alla base
`https://<server>/wigest617/servlet/` e l'app aggiunge da sola il nome dei servizi (vedi «Inventario delle
chiamate di rete» e «Configurazione lato server»).

**Sul server**

- [ ] **Servizi pubblicati** sull'istanza del cliente (si controllano in `../servlet/SPSOAP?list`):
  `bgla_chkpwd_ai_ws`, `bapp_cassa_ws`, `start_login_companies_user_app`, `qapp_risc_ws`, `bapp_risc_ws`,
  `qapp_cli_ws`, `bapp_cli_ws`, `bapp_tim_ws`, `bapp_piano_ws` e il batch pubblico **`bapp_login`**, ciascuno con
  le proprie sicurezze SOA. L'**istanza** deve avere il nome scritto nel `config.json` (per ANAFIBJ PRODUZIONE
  `WIGEST_ANAFIBJ`).
- [ ] **Credenziali dei servizi.** L'app manda in `m_UserName` la **stringa di 64 caratteri** restituita da
  `bapp_login` (chiesta subito prima di ogni chiamata) e `m_Password` **vuota**: le sicurezze SOA di tutti i
  servizi devono accettare questo schema, non più un utente e una password tecnici fissi. Un rifiuto dà HTTP 500 con «Wrong
  credentials».
- [ ] **`bapp_login`**: batch **pubblico** (dichiarato nel `web.xml` e nelle sicurezze SOA), con il parametro
  `w_time1` (ora `hh:mm:ss`, con i due punti codificati `%3A`), che risponde con «Ok routine eseguita.» e la riga
  `Function return value:<stringa di 64 caratteri>`.
- [ ] **CORS.** `CorsFilter` con origine `https://gruppolucchi.github.io`, metodi `POST,OPTIONS`, header
  `Content-Type,SOAPAction`, mappato su **tutti** i percorsi dei servizi sopra, compreso `/servlet/bapp_login`
  (elenco in «CORS»).
- [ ] **Filtro `GLA_UserAgentFilter`** (codice in «Il filtro `GLA_UserAgentFilter`»): classe compilata, con
  **entrambi** i file `GLA_UserAgentFilter.class` e `GLA_UserAgentFilter$1.class` nella cartella delle classi
  dell'applicazione, dichiarata nel `web.xml` per `/servlet/bapp_login` con il `<filter-mapping>` messo **per
  primo**. Senza, `bapp_login` risponde con la pagina di attesa del framework. Con Tomcat 9 `javax.servlet`, con
  Tomcat 10 o successivo `jakarta.servlet`.
- [ ] **`web.xml` in UTF-8**, senza caratteri accentati nei commenti (altrimenti l'applicazione non parte).
- [ ] **Certificato HTTPS valido** per il nome del server: l'app chiama solo `https`.
- [ ] **Funzioni abilitate** per gli utenti: il `listapp` della risposta del login deve contenere i codici
  delle app che l'utente può usare (per esempio `TIMBRATURE`, `PIANIRIENTRO`).
- [ ] **Riavviare l'applicazione** dopo le modifiche al `web.xml` e alle classi.

**Come verificare a server aggiornato**

1. Con `curl` (su una riga sola; in PowerShell `curl.exe`), una POST con lo `User-Agent` di un browser:
   `curl -i -X POST -H "User-Agent: Mozilla/5.0 (Linux; Android 13) AppleWebKit/537.36 (KHTML, like Gecko)
   Chrome/120.0 Mobile Safari/537.36" -d "w_time1=09%3A37%3A33" "https://<server>/wigest617/servlet/bapp_login"`
   deve rispondere **«Ok routine eseguita.»** con `Function return value:` e 64 caratteri (e, con un'`Origin`
   dell'app, `Access-Control-Allow-Origin`). Se risponde con la pagina di attesa (`meta http-equiv='refresh'`,
   `JSURL-Message: cp_login …`) il filtro non è attivo.
2. Nell'app con `?cfg=<id>` del cliente: scrivere utente e password, uscire dal campo password e premere **Risposta**
   sotto Accedi: stessa risposta (la stringa è nascosta). Poi **Accedi**: si apre il menu.
3. Provare una funzione per ogni servizio (elenco clienti di ogni app, una timbratura, un piano, uno scontrino):
   gli errori compaiono a video con il motivo (vedi «Errori noti e cause»).

