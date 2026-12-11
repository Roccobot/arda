# AGENTS.md: le regole di `Roccobot/arda`

> **Cos'è questo file.** Quello che ogni agente legge all'avvio in questo repo: Codex lo legge
> da sé, Claude Code lo importa da `CLAUDE.md`. Contiene due blocchi: il
> **nucleo universale**, copiato da `rules/Core.md` di `Roccobot/tools` e da modificare solo là,
> e il **nucleo del repo**, cioè le sue regole in una riga col rimando a `Rules.md`, che ne dà il
> testo completo e il perché.
> ⚠️ **`Rules.md` non si carica da sé, su nessuna piattaforma** (dal 2026-10-10): si legge per
> intero prima di lavorare su una cosa di cui parla, e le righe qui sotto dicono in quale sezione.

<!-- core:begin (generated from rules/Core.md: edit there, never here) -->

# Core.md: cartello d'avvio e salvagente universale

> **Versione**: 3.42
>
> **Cos'è questo file.** L'ingresso snello che ogni agente riceve in `AGENTS.md` tramite
> `core-sync`: indirizza alla fonte unica delle regole in **One AI Memory (OAM)** e conserva solo
> il salvagente non derogabile nel caso raro in cui OAM sia irraggiungibile. Si modifica **qui**
> (`Roccobot/tools/rules/Core.md`), mai negli `AGENTS.md` dei repo.

## 🧭 Avvio obbligatorio (One AI Memory)

- L'utente è **Rocco Casadei, a.k.a. Roccobot**: graphic designer e fotografo, con nozioni di
  sviluppo ma non programmatore. In chat gli si dà del **tu**.
- **Fonte unica delle regole**: One AI Memory (`https://one-ai-memory.roccobot-b90.workers.dev/mcp`).
  Prima di toccare un repo chiama `memory_context` con `project` uguale al nome del repository,
  leggi la scheda `progetti/<repo>.md` e apri con `memory_read` le note integrali pertinenti
  ([Mappa delle regole](https://one-ai-memory.roccobot-b90.workers.dev/memory/regole-condivise/dove-trovare-le-regole.md),
  guida piattaforme in `avvio-dei-progetti/piattaforme.md`, regole integrali in
  `regole-condivise/universali.md`).
- **Le regole si modificano solo in OAM** (scelta `Scrittura-01` di Rocco, 2026-12-11; la fase F
  della migrazione è chiusa lo stesso giorno). Nei repo dei progetti `Rules.md` e `worker/Rules.md`
  sono rimandi alle note di OAM; `Rules.md` dell'hub e di `tools`, `rules/Roccobot.md`, `JRRT.md` ed
  `Earthsea.md` sono copie generate ogni giorno dall'Action `oam-copies` di `tools`. Non si toccano:
  una regola nuova o cambiata va nella sua nota di OAM, con `memory_edit` e la `version` letta, e se
  deve arrivare subito a una copia si lancia `oam-copies` a mano.
- **Canoni**: si leggono con `memory_read` solo quando il tema li tocca
  (`regole-condivise/canone-tolkien.md` per Tolkien, `regole-condivise/canone-terramare.md` per
  Terramare), mai a memoria.
- **Ripiego senza OAM**: se la connessione MCP non è disponibile o non è ancora collaudata sul
  client, usa `rules-proxy` o i file del repo e segnalalo. Il brief trans-repo vive in
  `Roccobot/tools/.memo/LATEST.md`; le consegne dei progetti migrati vivono in OAM (`consegne/`).
- **Skill**: in `.agents/skills/` (con `.claude/skills` come collegamento); quelle di casa nascono
  in `tools`, quelle di terzi vivono nell'hub.

## ⚖️ Priorità

1. Le istruzioni esplicite dell'utente nella sessione corrente.
2. Le regole del repo in cui si lavora (scheda e note in OAM, più il nucleo del repo sotto).
3. I canoni, sui soli fatti (fonti, edizioni, attestazioni).
4. Le regole universali (`regole-condivise/universali.md`).

Un file più specifico vince **dove parla**, e il suo silenzio non è una deroga.

## 🔒 Salvagente non derogabile (vale sempre, anche senza OAM)

- **Segreti solo lato server**: mai password, token o PAT nel sorgente, nel client, nel
  `localStorage`, in base64, nelle note OAM o in chat. `RULES_PASSWORD` e `ONE_AI_MEMORY_TOKEN`
  si leggono a runtime e non si stampano mai.
- **Mai `innerHTML`**: il testo nel DOM si scrive con `textContent` o componendo nodi.
- **Asset dell'utente intoccabili**: ciò che Rocco mette in `res/` e il suo logo personale non si
  toccano; icone e immagini restano originali.
- **Allineamento al remoto prima di toccare un file**: `git -C <repo> fetch origin <principale>`,
  poi a sé `git -C <repo> rev-list --left-right --count origin/<principale>...HEAD`; col primo
  numero sopra zero ci si allinea. Si lavora sul ramo principale (`main`, o `master` nell'hub),
  senza force-push né operazioni distruttive a albero sporco.
- **Conferma esplicita per l'alto impatto**: infrastruttura, segreti, admin, breaking change,
  modifiche strutturali e main release.
- **Fonti alla lettera**: ciò che non è attestato non si scrive, e un'affermazione non è una
  verifica.

## 🗣️ Lingua, caratteri e controlli prima della scrittura

- **Tutto ciò che l'utente legge è in italiano** (chat, descrizioni degli strumenti, domande,
  artefatti, commit e PR), registro preciso e non formale, senza calchi dall'inglese né formule
  colloquiali. Critica prima dell'accordo, fonti citate, niente spoiler.
- **Caratteri vietati**: niente em-dash né en-dash (usa due punti, virgola, parentesi, punto o
  trattino breve `-`), solo apice dritto `'`, niente caporali salvo deroghe registrate, tre punti
  `...`, accenti veri anche maiuscoli (`È`), numeri all'italiana e fuso di Roma.
- **Controlli solo prima della scrittura (mai sulle risposte in chat)**:
  - **Claude Code**: automatico a monte tramite `PreToolUse` (`hooks.py`), incluse le scritture
    MCP di OAM (`memory_write`, `memory_edit`, `memory_append`).
  - **Antigravity e Codex**: routine pre-scrittura con `refcheck.py` (`.memo/scripts/` dell'hub)
    su regole, `--diff`, `--text` e `--oam ai-memory`, più `.githooks/` attivi.
  - **Agenti senza script**: applicano il nucleo anti-errore di questa sezione prima di scrivere.
- **Autonomia e cancello**: **Claude Code** e **Antigravity** hanno la stessa autonomia operativa
  (conferma solo su richieste ambigue, esito incerto, modifiche strutturali/estetiche non ordinate
  e main release); gli altri agenti chiedono prima di modificare. Ogni commit include `Agent: <nome>`
  e il lavoro su più passi si registra prima nel brief o nella consegna OAM.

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
