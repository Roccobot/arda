# Proxy admin sicuro: Cloudflare Worker

Questo Worker custodisce il **GitHub PAT** e la **parola d'ordine admin** come
secret lato server, così non compaiono più nel codice pubblico del sito.

Il browser manda la password al Worker; il Worker la valida e, solo se
corretta, esegue il commit su GitHub col PAT. Se qualcuno legge il sorgente
del sito, **non trova alcuna credenziale**.

## Cosa ti serve

1. Un account Cloudflare (gratuito): https://dash.cloudflare.com/sign-up
2. Un **PAT fine-grained** di GitHub con scope minimo:
   - Repository access: **solo** `roccobot/arda`
   - Permissions → Repository → **Contents: Read and write**
   - (niente altro: meno permessi = meno danni in caso di abuso)
   - Crealo qui: https://github.com/settings/tokens?type=beta

## Deploy con Wrangler (CLI), consigliato

```bash
# 1. Installa Wrangler (una volta)
npm install -g wrangler

# 2. Login Cloudflare (apre il browser)
wrangler login

# 3. Dalla cartella worker/ di questo repo
cd worker

# 4. Imposta i secret (te li chiede in modo nascosto)
wrangler secret put GITHUB_PAT        # incolla il PAT fine-grained
wrangler secret put ADMIN_PASSWORD    # digita la parola d'ordine admin

# 5. Pubblica
wrangler deploy
```

Al termine Wrangler stampa l'URL pubblico, del tipo:

```
https://arda-admin-proxy.<tuo-sottodominio>.workers.dev
```

Quell'URL va messo nel sito (costante `ADMIN_PROXY_URL_DEFAULT` in
`index.src.html` del repo `Roccobot/arda`, oppure impostabile al volo dal campo **Proxy**
nell'editor admin). Comunicalo e lo cablo nel codice.

## Deploy dal dashboard (senza CLI)

1. Dashboard Cloudflare → **Workers & Pages** → **Create** → **Create Worker**.
2. Nome: `arda-admin-proxy` → **Deploy** (crea uno scheletro).
3. **Edit code**: incolla il contenuto di `arda-admin-proxy.js` → **Deploy**.
4. **Settings → Variables**:
   - **Secrets** → Add: `GITHUB_PAT` = il PAT; `ADMIN_PASSWORD` = la parola d'ordine.
   - (traduzione automatica IT↔EN, opzionale) **Secrets** → Add: `GEMINI_API_KEY` = la API key di Google Gemini (da https://aistudio.google.com/apikey).
   - **Variables** (plain) → Add: `ALLOWED_ORIGIN` = `https://roccobot.github.io`.
   - (opzionale) **Variables** (plain) → `GEMINI_MODEL` = override del modello; default `gemini-flash-latest`.
5. Copia l'URL `*.workers.dev` mostrato in alto.

## Versione del sito: auto-bump a ogni salvataggio

A ogni commit dell'editor admin il Worker legge `var datiVersion` da `dati.js`,
applica l'incremento **minore** e la riscrive in testa al file, restituendola
nella risposta (`{"ok":true,"version":"x.xx","sha":"..."}`); il sito aggiorna il badge senza
reload. Il Worker è **bi-formato**: sul nuovo schema `x.xx` fa **+0.01** (con
riporto, es. 1.99 → 2.00), sul vecchio SemVer `x.y.z` fa **+0.0.1**. La versione
è quindi un contatore di revisioni dei contenuti: gli incrementi maggiori
(il decimale o l'intero successivo) restano decisi solo dai commit di codice.

> **Deploy automatico.** Il repo ha una *Git integration* di Cloudflare
> (Workers Builds, vedi `wrangler.toml`): il Worker viene ricostruito e
> ridistribuito **da solo** a ogni push su `main` che tocca `worker/`.
> ⚠️ **I percorsi osservati vanno limitati a `worker/*`** (Settings -> Build ->
> Build watch paths): ogni salvataggio admin è un commit in questo stesso repo, e
> senza quel filtro ricostruirebbe il Worker a ogni salvataggio. In dashboard:
> repo `Roccobot/arda`, ramo `main`, root directory `worker`. Quindi una modifica ad `arda-admin-proxy.js` non richiede
> `wrangler deploy` manuale (che resta come fallback). Nella breve finestra in
> cui il nuovo Worker non fosse ancora attivo, l'auto-bump non parte ma il sito
> mostra comunque la versione dal fallback nel badge.

## Da quale file parte un salvataggio

Il sito manda sempre l'elenco intero delle voci, quindi una pagina coi dati vecchi (una scheda
rimasta aperta, o una pagina ricaricata mentre la cache dà ancora il file di prima) cancellerebbe il
salvataggio precedente senza un errore. Per questo ogni `commit` dichiara in **`baseSha`** lo SHA del
`dati.js` da cui la pagina è partita, e il Worker scrive solo se è quello del file nel repo.

- Se il file è cambiato risponde `409` con `stale`, e la pagina dice di copiare i testi non salvati e
  di ricaricare. Senza `baseSha` risponde `409` con un messaggio leggibile, perché quella è una
  pagina aperta prima di questo controllo e mostra l'errore così com'è.
- Si confronta lo SHA e non la versione, perché i salvataggi di ordine, colori ed effetti
  (`keepVersion`) non la alzano.
- `auth` e `commit` restituiscono lo **`sha`** corrente: dal primo la pagina sa allo sblocco se i suoi
  dati sono vecchi, dal secondo prende la base del salvataggio dopo.

## Test rapido

```bash
# Password errata → 401
curl -s -X POST https://arda-admin-proxy.<sub>.workers.dev \
  -H 'Content-Type: application/json' \
  -d '{"action":"auth","password":"sbagliata"}'
# atteso: {"ok":false,"error":"auth"}

# Password corretta → 200
curl -s -X POST https://arda-admin-proxy.<sub>.workers.dev \
  -H 'Content-Type: application/json' \
  -d '{"action":"auth","password":"LA-TUA-PAROLA"}'
# atteso: {"ok":true,"sha":"..."}
```

## Rotazione / revoca

- Cambiare PAT: `wrangler secret put GITHUB_PAT` (o dashboard): nessun deploy del sito.
- Cambiare parola d'ordine: `wrangler secret put ADMIN_PASSWORD`.
- In caso di abuso sospetto: revoca il PAT su GitHub e rigenera. Il sito resta
  intatto perché non ha mai contenuto la credenziale.

## Sicurezza: note

- Il PAT non è mai esposto: vive solo come secret del Worker.
- La parola d'ordine è validata server-side con confronto a tempo costante e
  non compare nel sorgente del sito.
- CORS limitato a `ALLOWED_ORIGIN`.
- Lo scope minimo del PAT (un solo repo, solo Contents) limita il danno
  massimo a quel repository.

## Dopo un ricollegamento della Git integration

⚠️ **Ricollegare il repo in dashboard NON avvia una build** (misurato il 2026-09-26, spostando i
due Worker nei repo dei loro siti): la spia `rev` resta quella di prima finché non arriva un
push che tocca `worker/`, oppure finché non si avvia una build a mano dalla scheda delle build.
La verifica è sempre la spia: un GET al Worker deve mostrare il `rev` del codice appena
pubblicato. L'avviso *logpush is not enabled for this account* che la pagina delle impostazioni
mostra a ogni apertura riguarda l'esportazione dei log, a pagamento, e non c'entra.
