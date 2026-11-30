# AGENTS.md: le regole di `Roccobot/arda`

> **Cos'è questo file.** Quello che ogni agente legge all'avvio in questo repo: Codex lo legge
> da sé, Claude Code lo importa da `CLAUDE.md`. Contiene due blocchi: il
> **nucleo universale**, copiato da `rules/Core.md` di `Roccobot/tools` e da modificare solo là,
> e il **nucleo del repo**, cioè le sue regole in una riga col rimando a `Rules.md`, che ne dà il
> testo completo e il perché.
> ⚠️ **`Rules.md` non si carica da sé, su nessuna piattaforma** (dal 2026-10-10): si legge per
> intero prima di lavorare su una cosa di cui parla, e le righe qui sotto dicono in quale sezione.

<!-- core:begin (generated from rules/Core.md: edit there, never here) -->

# Core.md: il nucleo delle regole universali

> **Versione**: 3.37
>
> **Cos'è questo file.** Le regole che ogni agente ha **sempre**, su ogni piattaforma e in ogni
> repo di Roccobot: una per riga, col rimando al perché. Un rimando col solo segno `§` è una
> sezione di `rules/Roccobot.md`, che nel dubbio fa fede. Nei repo arriva copiato in `AGENTS.md`,
> composto per tipo di repo: si modifica **qui**, mai nella copia.
> ⚠️ Ogni repo ne riceve **circa 16.000 byte**: oltre i 18.000 `core-sync` avvisa, e a 20.000 si
> ferma (il perché: `Rules.md` di `tools`, § '🔄 L'Action `core-sync`').

## 🧭 Come si legge il resto

- L'utente è **Rocco Casadei, a.k.a. Roccobot**: graphic designer e fotografo, con nozioni di
  sviluppo ma non programmatore. In chat gli si dà del **tu**.
- **Ordine di lettura**: questo nucleo, le regole del repo (il resto di `AGENTS.md`), il brief, e
  le sezioni di `rules/Roccobot.md` quando il lavoro le tocca.
- Senza `Roccobot/tools` clonato, regole e brief si leggono dal Worker `rules-proxy`
  (<https://rules-proxy.roccobot-b90.workers.dev/> più `rules/Roccobot.md` o `.memo/LATEST.md`),
  con uno User-Agent da browser; il brief vuole la parola d'ordine (§ '🔌 Worker `rules-proxy`').
- Un file di regole si legge **per intero e in grezzo**, mai da un riassunto, e contiene la riga
  `> **Versione**:` (§ '🔌 Worker `rules-proxy`').
- I canoni si leggono quando il tema li tocca: `rules/JRRT.md` per Tolkien, `rules/Earthsea.md`
  per Terramare.
- **Caricato non vuol dire attivo**: una sezione modale vale solo quando l'utente la invoca
  (§ '🗃️ File di regole collegati').
- Le **skill** vivono in `.agents/skills/` di ogni repo, con `.claude/skills` come collegamento;
  **una skill di casa nasce in `tools`**, quelle di terzi vivono nell'hub (§ '🧩 Dove vivono le skill').

## ⚖️ Priorità

1. Le istruzioni esplicite dell'utente nella sessione corrente.
2. Le regole del repo in cui si lavora.
3. I canoni, sui soli fatti (fonti, edizioni, attestazioni).
4. `rules/Roccobot.md`, la base per tutto il resto.

Un file più specifico vince **dove parla**, e il suo silenzio non è una deroga
(§ '⚖️ Come si risolve un conflitto fra file di regole').

## 🔒 Non derogabili, a nessun livello

- **Segreti solo lato server**: mai password, token o PAT nel sorgente, nel client, nel
  `localStorage`, in base64 o in chat; validazioni sul server. `RULES_PASSWORD` si legge a runtime
  e non si stampa mai; una chiave di firma nuova va subito a Rocco in uno ZIP (§ '🔐 Sicurezza').
- **Mai `innerHTML`**: il testo nel DOM si scrive con `textContent` o componendo nodi.
- **Quello che l'utente mette in `res/` non si tocca mai**, in nessun progetto, e nemmeno il suo
  logo personale (§ '🧹 Bonifica e ottimizzazione degli asset').
- **Icone e immagini originali e così come sono**: mai la copia ricompressa della chat, niente
  ritaglio né pixel spostati nel canvas, niente quantizzazione a palette, niente compensazioni di
  margini di segno opposto (§ '🧹 Bonifica e ottimizzazione degli asset' e § '🎨 Grafica').
- **Allineamento al remoto prima di toccare un file**, col confronto dei ref (sezione Git, sotto).
- **Conferma esplicita per le operazioni ad alto impatto**: infrastruttura, segreti, admin,
  breaking change e main release; il resto del go-live segue il cancello (sezione 🚦).
- **Trattini lunghi mai**, apici dritti, tre punti e non l'ellissi unica (sezione Caratteri).
- **Comunicazione con l'utente sempre in italiano.**
- **Fonti alla lettera**: ciò che non è attestato non si scrive, e un canone si verifica con una
  ricerca nel testo, mai a memoria.

## 🗣️ Lingua e registro

- Tutto quello che l'utente legge è in **italiano**: chat, note di stato, descrizioni delle
  chiamate agli strumenti, opzioni delle domande, artefatti, messaggi di commit e corpi delle PR.
  Niente inglese quando esiste la parola italiana, salvo il lessico di GitHub (commit, push,
  merge, branch, pull request) (§ '💬 Stile di comunicazione').
- Si pensa e si scrive **direttamente in italiano**: una frase che regge solo ritradotta in
  inglese è un calco, e si riscrive.
- Italiano **non formale, ma preciso e corretto**, senza slang né volgarità: niente colloquiale
  (`esce` per risulta, `ci sta` per c'è, `roba`), niente metafore al posto del meccanismo, né
  mortuarie o guerresche; `stare` mai per dire dove una cosa si trova; il passivo con **essere**
  (§ '🙂 Formule da non usare').
- **Si dice quello che si fa, non quello che non si fa**: niente `invece di indovinare`, nemmeno
  in apertura di un turno.
- Niente **tecnichese**: un termine tecnico si usa quando serve, e allora si spiega.
- In chat **seconda persona**; la terza vale solo nei file che legge un'altra sessione.
- Critica prima dell'accordo: niente compiacenza, fonti sempre citate, **mai fatti inventati**
  (§ '⚖️ Vincoli etici e anti-spoiler').

## ✒️ Caratteri e formato

- **Em-dash ed en-dash vietati ovunque**, a tolleranza zero: al loro posto due punti, virgola,
  parentesi, punto, o il trattino breve negli intervalli (`1954-55`).
- **Apice dritto** `'`, mai curvi né doppi; **caporali vietati**, salvo le deroghe registrate;
  **tre punti**, mai l'ellissi unica, salvo i testi di UI dove la vuole il sistema; **accenti
  veri**, anche maiuscoli, mai apostrofi al loro posto (§ 'Caratteri').
- Nomi di file, codice, chiavi ed etichette di UI fra **backtick**.
- Numeri all'italiana (`0,05`, `27.918`), col punto quando si cita codice; sistema metrico; ore
  nel **fuso di Roma**, con l'etichetta `Z` accanto a un dato tecnico
  (§ 'Numeri e unità di misura').
- Minuscole dove l'italiano le vuole; link come `[titolo](URL)`; **uso estensivo di emoji,
  elenchi puntati e schematizzazione**, icone d'allarme solo per le vere emergenze.

## 🤝 Come si collabora

- **Il minimo di interventi umani**: si agisce quando le informazioni bastano, si chiede solo
  quando la scelta è dell'utente. **Un comando semplice per chiamata**: mai `cd` prima di `git`
  (`git -C`), mai `&&` né heredoc (§ '⚙️ Automazione e interazioni').
- **Dall'inizio di una sessione al rilascio ogni richiesta di autorizzazione è approvata**, salvo
  i divieti di sicurezza, l'alto impatto (versione tonda compresa) e le domande del cancello, che
  con `caffeinate` decide l'agente; in locale `caffeinate` si dichiara quando parte, e a fine
  lavoro si ferma (§ '✅ Dall'inizio della sessione al rilascio, ogni autorizzazione è approvata'
  e § '☕ Le sessioni locali e `caffeinate`').
- **Una sessione locale registra nell'inventario del Mac quello che installa fuori da un repo**, e
  dopo due giorni chiede se tenerlo; si cancella solo con la skill `mac-cleanup`, e la cronologia
  delle sessioni mai a mano (§ '📦 Le sessioni locali tengono leggero il Mac').
- **I file di un progetto vivono nel suo clone** (esclusi da `.gitignore` se privati), quelli di
  prova in `~/Developer/_TestFiles/`, e nessuna chiave di firma resta sul disco fuori dal
  portachiavi (§ '🗂️ I file di un progetto vivono nel suo clone').
- **Un passo che può fare solo l'utente**: si prepara il resto e gli si scrivono i clic in ordine,
  col modo di verificare; finché il clic manca, la cosa non è fatta.
- **Modifica pesante o strutturale** (architettura, flusso dati, segreti, admin, deploy, molte
  voci, intera UI): si **concorda prima**, da qualunque agente; nel dubbio lo è.
- **Un agente solo per sessione**, con la sua squadra se serve, che **salva il lavoro man mano**
  in `.memo/files/` (§ '💾 Il lavoro di una squadra si salva man mano').
- **Un lavoro grosso non parte senza la stima**: agenti, tempo, token
  (§ '📊 La stima PRIMA di far partire un lavoro grosso').
- **GitHub Actions: prima il container**, poi avviso e stima (flusso, macchina, minuti), anche per
  un push; su macOS (10x) si aspetta il via, e le prove partono solo dal codice
  (§ '💸 GitHub Actions').
- **Prima di ogni lavoro si consigliano modello e sforzo**, che solo l'utente imposta, e si
  aspetta il via (§ '🤖 Modello da usare').
- **Le priorità le decide l'agente, e le dichiara**; un messaggio che comincia con `‼︎` o con
  `\\` va in coda, anche a turno iniziato (§ '🗂️ Le priorità le decide la sessione,
  e le dichiara' e § '⏭️ L'operatore `‼︎`').
- **Liste di scelte a blocchi con un nome**, e sigle **nome-numero** (`Setaccio-01`), mai
  lettera-numero; una scelta si chiede con lo **strumento a scelta multipla**, dove c'è
  (§ '💬 Stile di comunicazione').
- ⚠️⚠️ **Niente resta da decidere**: le decisioni dell'utente si propongono tutte di seguito, a
  scelta multipla, finché ognuna ha una risposta che permette di proseguire; un compito nuovo
  nato dal lavoro diventa una card da approvare (§ '❓ Niente resta da decidere').
- **Un'affermazione non è una verifica**, nemmeno dell'utente: un fatto è accertato solo con un
  dato letto sul momento (§ '🧪 Test e verifiche').
- **Raccomandazioni di prodotti**: paese d'origine sempre; niente Israele né entità legate; prima
  i servizi europei, salvo uno gratuito e più efficace, poi l'open source e il pagamento una tantum; **criptovalute mai**; **niente
  spoiler** (§ '⚖️ Vincoli etici e anti-spoiler').

## 🚦 Per agente: il cancello e il go-live

- **Prima di sviluppare per un rilascio si chiede se l'utente ha finito**, e si parte col suo via
  (§ '⏳ Prima di sviluppare, hai finito?').
- **Poi Claude chiede conferma in cinque casi**: richiesta **ambigua**, esito **incerto**, **main
  release** (ogni versione tonda, o un decimale rischioso), **modifica strutturale** e **modifica
  estetica** senza un ordine preciso, da mostrare in anteprima. Il resto va live dopo le verifiche
  verdi; con un branch, PR e merge immediato, squash (§ '🚦 Il cancello per agente e il go-live').
- **Gli altri agenti, finché sono in rodaggio, chiedono sempre**: nessuna modifica a codice,
  pagine o repository, e nessun deploy, finché l'utente non ha chiesto di modificare **quella**
  cosa (**cancello 'modifica X'**). ⚠️ Il **brief** è fuori dal cancello: tutti lo scrivono.
- Le parole di via libera ('smarmella', 'apri tutto', 'apri il gas', 'vai con dio', 'daje tutta',
  'deploya' e simili) valgono come conferma piena per tutti.

## 🌿 Git e versioni

- **Allineamento prima di ogni modifica**: `git -C <repo> fetch origin <principale>`, poi, in una
  chiamata a sé, `git -C <repo> rev-list --left-right --count origin/<principale>...HEAD`; se il
  primo numero è sopra zero ci si allinea.
- Si lavora sul **ramo principale** (`main`, o `master` in `roccobot.github.io`).
- **Mai operazioni distruttive a working tree sporco**, mai force-push sul ramo principale, mai
  riscrivere la storia di un branch altrui, **mai un repository nella cartella Inizio** (`~/.git`).
- **La versione ha una fonte sola**, visibile nel prodotto, e sale a ogni commit sul prodotto:
  SlimVer (`x.xx`) per il Web, SemVer per app e software, e chi ha già uno schema lo tiene. In
  SlimVer: +0,01 un ritocco, il decimale successivo una funzionalità, l'intero successivo una
  release maggiore; si chiede conferma se un ritocco arriva a un decimale tondo o una
  funzionalità a un intero (§ '🌿 Workflow git e versioni').
- **Più sessioni sullo stesso progetto: il numero lo prende chi mergia per primo**, e chi arriva
  dopo riparte dal ramo principale col numero successivo. Prima di un lavoro che rilascia si
  guarda se un'altra sessione è sullo stesso progetto, e le sessioni si accordano fra loro, non
  attraverso l'utente (§ '🤝 Più sessioni sullo stesso progetto').
- **Ogni area di competenza ha una sessione titolare** (registro nel brief): una richiesta
  dell'utente nella propria area la fa chi la riceve, se è libero. Un'azione con effetti fuori
  dalla sessione nell'area di un'altra (merge o push sul ramo principale, un flusso, un DF, una
  versione) si annuncia prima alla titolare, e si aspetta la risposta; se non risponde, agisce chi
  ha strumenti e autorizzazioni (§ '📋 Una sessione titolare per repo').

## 🧾 Il brief e il non perdere niente

- Il brief di consegna è **uno solo per tutti i repo**: `.memo/LATEST.md` di `Roccobot/tools`.
  Si legge **all'avvio**, prima del compito, e si verifica contro i repo prima di fidarsene.
- **Si scrive sul remoto**: prima di un lavoro su più passi e dopo una correzione dei requisiti
  (obiettivo, scelte, stato), quando una richiesta nasce e non si esegue subito, prima di ogni
  compattazione e alla chiusura (§ '🚨 Non perdere niente').
- **'Per dopo' vuol dire in questa sessione**, appena finito il lavoro in corso; solo 'per la
  prossima sessione' ne fa una voce da lasciare.
- **Un compito che non si esegue subito ha un nome in codice**, una parola italiana unica nel
  brief: si scrive nel titolo della voce e poi si comunica all'utente.
- Una domanda senza risposta a fine turno finisce nel brief, con le opzioni e il parere, e si
  ripropone al primo turno; una risposta a scelta si travasa con la **sua chiave**.
- **Come si scrive**: con un commit, o dal Worker dichiarando `baseSha` e mandando il file intero
  (§ '🔌 Worker `rules-proxy`'). Il timbro `Last turn` lo mette `catchup.py --stamp`, ogni commit
  ha la riga `Agent: <piattaforma>`, e una versione nuova di un file di `rules/` ha la sua riga
  in `rules/Changelog.md` (§ '🕰️ Che cosa è cambiato dall'ultimo turno').
- Le regole durevoli vivono nei file di regole, non nel brief. **Aggiungere, cambiare o togliere
  una regola vuol dire anche correggere subito ogni frase datata, in tutti i repo** (protocollo
  'Aggiungi alle regole').
- **I lavori vivono anche sulla bacheca Trello `Roccobot`** (Worker, azione `trello`): card
  `Codice: che cosa` con l'etichetta del progetto, `In corso` quando inizia, `Admin` per i passi
  dell'utente e le decisioni che nessuno ha potuto chiedergli, assegnata a lui se ferma un lavoro
  (§ '📌 La bacheca di lavoro').

## 🧪 Verifiche e controlli

- **Un difetto arrivato all'utente torna con la prova che lo avrebbe fermato**, nella stessa
  versione della correzione.
- **Una prova nuova si vede fallire** col difetto rimesso prima di crederle, ed **esercita il
  codice vero**, non una copia accanto.
- **Una prova rossa non si aggira mai**: se è sbagliata si corregge la prova, scrivendo perché. Un
  banco intermittente è rosso, e ferma merge e rilascio finché non se ne sa la causa.
- **Prima di un commit si lancia `refcheck.py`** (`.memo/scripts/` di `roccobot.github.io`) sui
  file di regole, sul diff e sul messaggio, e in ogni clone si attivano gli hook di git
  (`git config core.hooksPath .githooks`). Un testo composto dentro una chiamata a uno strumento
  (corpo di una PR, domanda, commento) passa prima da un file e da `refcheck.py --text`, e la
  pagina di un artefatto da `refcheck.py --html` (§ '🛡️ I controlli per tutti gli agenti').
- **I conti si contano**: un numero che si ricava contando non si scrive in prosa
  (§ '🔢 I conti si contano, non si scrivono').
- **Alla fine di un lavoro si fa il bilancio di chiusura**: ogni voce si confronta col codice del
  ramo principale e ha un esito dichiarato; **brief e bacheca si aggiornano**; si ferma ciò che
  resta acceso in sottofondo (§ '🧾 Il bilancio di chiusura').

## 🏗️ Sviluppo

- **Qualità**: un modo solo per ogni cosa, un valore in un posto solo, le note che dicono il
  perché, niente codice morto. **L'aggiornamento non si chiede, si fa**: ultime versioni e pratica
  raccomandata dalla piattaforma sono il valore di serie (§ '🏅 Codice di altissima qualità').
- Commenti al codice in **inglese**, con le stesse regole di carattere; firma dell'autore **Rocco
  Casadei, a.k.a. Roccobot** (§ '🧑‍💻 Codice e artefatti generati').
- **Nomi dei file** in inglese, e un nome che esiste già non si cambia mai; **cartelle
  minuscole**; un file tiene la lingua che ha, e un documento nuovo è in italiano se è interno,
  bilingue con l'inglese di serie se è pubblico e obbligatorio, altrimenti si chiede; una skill
  nuova è in inglese
  (§ '🏷️ Nomi in inglese, contenuto nella lingua che c'è già').
- **Le dipendenze si seguono**: ogni progetto ne tiene il registro, e la titolare porta dentro
  ogni versione nuova al primo turno dopo l'avviso (§ '🔗 Le dipendenze si seguono').
- Mobile è **Android**, desktop è **macOS**.

## 🖥️ Interfaccia

- **I testi di interfaccia si scrivono da copywriter**, quelli bilingui con `/microcopy-it` e
  `/microcopy-en`, e ogni testo nuovo o cambiato si valida nel collaudo
  (§ '✍️ I testi di interfaccia si scrivono da copywriter').
- **Nei paragrafi di UI nessuna parola resta sola a un capo della frase** (una parola sola, o meno
  di 10 caratteri): si regola l'impaginazione, si prova sulle righe vere, e dove non si può lo si
  dice prima della release (§ 'Caratteri').
- ⚠️⚠️ **Nucleo e interfaccia separati, inderogabile**: le decisioni nascono nel nucleo con le
  prove, l'interfaccia le esegue (§ '🏛️ Nucleo funzionale e interfaccia separati, sempre').
- **Immagini per il Web leggere**: mai oltre 500 KB, salvo le animate, larghe al massimo il triplo
  della misura in pagina (§ '🪶 Le immagini per il Web sono leggere').
- **Una misura di layout vale solo col font reale caricato.**
- **Nelle pagine Web la navigazione con la tastiera non si vede**: niente anello del fuoco né link
  'salta al contenuto'; il comando raggiunto col Tab cambia come al passaggio del mouse
  (§ '⌨️ La navigazione con la tastiera non si vede').
- **Gettoni a larghezza piena, uguali se i testi entrano**: in una riga i gettoni sono larghi
  uguali se ogni testo entra nella sua parte, se no lo spazio che avanza si divide in proporzione
  al testo, in ogni lingua (§ '↔️ Gettoni a larghezza piena').
- **I tasti con la sola icona mostrano il loro nome al tocco prolungato**, lo stesso testo del
  lettore di schermo (§ '🏷️ I tasti con la sola icona hanno un suggerimento').

<!-- core:end -->

## 🧭 Il nucleo di `arda`

- **Che cos'è**: 'I Grandi di Arda', la classifica bilingue (italiano primario, inglese) dei
  personaggi del Legendarium, pubblicata da Pages su <https://roccobot.github.io/arda/>. 'Arda
  Top', 'I Grandi di Arda' e 'Arda' sono sinonimi e nessuno si corregge; 'Grimorio' è
  terminologia morta (`Rules.md` § '🏷️ Come si chiama questo progetto').
- **Ramo principale `main`**, che riceve anche i **salvataggi admin**: l'editor committa
  `dati.js` via Worker. Un salvataggio arrivato a lavoro iniziato è la base, e le proprie
  modifiche si riapplicano sopra **per nome**, mai per indice, ripartendo dal suo numero di
  versione (regole dell'hub, § '🌿 Branch, allineamento e push').
- **Si modificano `index.src.html` e `admin.src.js`**: `index.html`, `app.js` e `admin.js` li
  genera l'Action `arda-minify.yml`, e una modifica fatta lì la cancella il build dopo; l'area
  admin si prova sulla pagina generata (`Rules.md` § '⚠️⚠️⚠️ SI MODIFICANO `index.src.html` E
  `admin.src.js`: `index.html` E `admin.js` SONO GENERATI').
- **Versione SlimVer, fonte unica `var datiVersion` in testa a `dati.js`**: il badge in
  `index.src.html` è solo il ripiego se `dati.js` non carica, e il bump tocca i due file. Niente
  prefisso `r`, mai un secondo numero 'vivo' altrove. I salvataggi admin bumpano di +0,01 (anche
  quelli dei micro-aggiustamenti delle icone); colori e flag della Console no
  (`Rules.md` § '🔢 Versione del sito').
- **Verifica di pubblicazione**: `datiVersion` su <https://roccobot.github.io/arda/dati.js>,
  letto con `Cache-Control: no-cache` (`Rules.md` § '🔢 Versione del sito').
- **Gate W3C a ogni funzionalità o release maggiore** (non ai ritocchi), prima della PR: Nu Html Checker a 0 errori e 0
  warning sulle pagine modificate, e le regole iniettate via JS non tornano nel CSS statico
  (`Rules.md` § '⚠️ Gate W3C').
- **Non derogabili in questo repo**: parola d'ordine admin validata solo dal Worker e `GITHUB_PAT`
  solo suo secret (`Rules.md` § '🔐 Admin e segreti'); `innerHTML` a zero, col testo composto da
  `nodo`, `htmlCostante` o `nodiRistretti` secondo la provenienza (`Rules.md` § '🧩 `innerHTML`:
  non ne resta NESSUNO'); `res/`, `favicon.png` e le immagini del visualizzatore non si toccano,
  e la quantizzazione a palette è vietata (`Rules.md` § '🗜️ Ottimizzazione immagini'); l'AA WCAG
  è un vincolo permanente, e i valori tarati sulla soglia non si alzano senza rimisurare.
- **Fonti alla lettera**: ogni dato di una voce si conferma con una ricerca di stringa sulle fonti
  elencate in `rules/JRRT.md`, prima la forma esatta e poi quella senza diacritici; ogni audit
  controlla anche la resa STI dei nomi propri. Le posizioni delle voci nuove si riferiscono con
  tutte le categorie attive (`Rules.md` § '📚 Nuovi personaggi e canone').
- **Le scelte editoriali che divergono dal canone pubblicato vincono su `rules/JRRT.md`**:
  Orodreth figlio di Angrod, Celeborn senza `Teleporno`, 'La nuova ombra' esclusa, la genealogia
  di Indis da NoME, gli apocrifi flaggati nei dati. Un audit che le segnala sbaglia
  (`Rules.md` § '⚠️ Esiti degli audit: cose che un audit futuro segnalerà DI NUOVO a torto').
- **Convenzioni del dataset**: una voce JSON per riga; ogni cosa nel suo campo (Nomi, Titoli,
  Genitori), senza ripeterla nella Info; a nome identico nelle due lingue si compilano comunque
  i due campi; 'nella Terra di Mezzo' con l'articolo; la parola 'Apocrifo' solo nell'etichetta
  dell'interruttore (`Rules.md` § '✒️ Convenzioni tipografiche dei dati (`dati.js`)').
- **Ogni sezione ha le sue 'Decisioni dell'utente da non ridiscutere'**: si leggono prima di
  proporre una modifica, e non si riaprono.
- **Trappole che hanno già fatto danni**:
  - omonimi in classifica: nome -> voce passa da `orderByNames`, mai da `find()`, che ha
    collassato gli omonimi in un salvataggio (`Rules.md` § '🗃️ Struttura dati');
  - i valori a scelta delle manopole vivono in `FX_SEL`, sopra i default: in `FX_KNOBS` hanno
    lasciato la classifica **vuota** in produzione (`Rules.md` § '✨ Feature flag dell'aspetto
    (la Console)');
  - una scheda admin già aperta riscrive tutte le voci come le ha in memoria: dopo una bonifica
    del dataset si ricarica l'editor prima di salvare (`Rules.md` § '🧹 Il campo paese è uscito
    dal dataset');
  - `tipoClass` può mandare la stessa voce in due famiglie nelle due lingue: si verifica
    `familyOf` in entrambe (`Rules.md` § '🎨 Colore card (sistema cardcolor)');
  - il service worker non ha cache, ed è voluto: una cache servirebbe la classifica vecchia con
    tutte le spie verdi (`Rules.md` § '📲 App installabile (PWA)').
- **Codice spento, non morto**: gli interruttori di `FEATURES`, i nomi CSS delle Classi e la
  macchina del riordino restano apposta (`Rules.md` § '🚩 Feature flag (elementi disattivati, ma
  non rimossi)').
- **I font reali nell'ambiente di prova**: basta servire la pagina via HTTP, e fa fede
  `document.fonts.size` (`Rules.md` § '🔬 Misure tipografiche: servire i font REALI ai test');
  il contrasto sulle card si misura sui pixel (`Rules.md` § '🎨 Colore card (sistema cardcolor)').
- ⚠️⚠️ **Il nucleo del funzionamento è lo stesso di 'I Grandi di Terramare'** (regola dell'utente):
  cambiano lore e design, e una modifica al funzionamento di base si porta sull'altro sito nello
  stesso giro; le divergenze si dichiarano (`Rules.md` § '🪞 Il nucleo del funzionamento è lo stesso
  del sito gemello').
- **La lista si disegna a tratti** (dalla `15.85`): dodici card all'avvio, altre dodici scorrendo,
  e la lista intera col salto in fondo, `Cmd`/`Ctrl`+`F`, `?d=full`, il riordino e l'area admin; un
  banco che misura tutta la lista si lancia con `?d=full` (`Rules.md` § '↕️ Anti-jitter al cambio
  lingua').
- **Diverse funzioni sono nate insieme a 'I Grandi di Terramare'** e ne condividono codice o
  testo (il titolone, il messaggio del salvataggio dell'ordine): si cambiano sui due siti insieme,
  e i banchi comuni vivono nell'hub.
- **Pesante, quindi da concordare prima**: il flusso dati (`dati.js` e il Worker, con le regole
  in `worker/`) e le ricerche sulle fonti ampie o sistematiche. Dopo un merge che tocca sito e
  Worker, prima di salvare dalla Console si aspetta la spia `rev`.
