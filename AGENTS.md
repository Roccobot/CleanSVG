# AGENTS.md: le regole di `Roccobot/CleanSVG`

> **Cos'è questo file.** Quello che ogni agente legge all'avvio in questo repo: Codex lo legge
> da sé, Claude Code lo importa da `CLAUDE.md`. Contiene due blocchi: il
> **nucleo universale**, copiato da `rules/Core.md` di `Roccobot/tools` e da modificare solo là,
> e il **nucleo del repo**, cioè le sue regole in una riga col rimando a `Rules.md`, che ne dà il
> testo completo e il perché.
> ⚠️ **`Rules.md` non si carica da sé, su nessuna piattaforma** (dal 2026-10-10): si legge per
> intero prima di lavorare su una cosa di cui parla, e le righe qui sotto dicono in quale sezione.

<!-- core:begin (generated from rules/Core.md: edit there, never here) -->

# Core.md: cartello d'avvio e salvagente universale

> **Versione**: 3.44
>
> **Cos'è questo file.** L'ingresso snello che ogni agente riceve in `AGENTS.md` tramite
> `core-sync`: indirizza alla fonte unica delle regole in **One AI Memory (OAM)** e conserva solo
> il salvagente non derogabile nel caso raro in cui OAM sia irraggiungibile. Si modifica **qui**
> (`Roccobot/tools/rules/Core.md`), mai negli `AGENTS.md` dei repo, e la sua copia in OAM
> (`regole-condivise/nucleo.md`) si allinea nello stesso giro.

## 📜 Niente cronistoria nei file di regole

- **I file di regole e la documentazione operativa dei progetti dicono come stanno le cose adesso
  e perché, in poche righe.** Niente date di rilascio, storia delle versioni, formule come `fino
  al` o `dalla`, racconto di chi ha chiesto che cosa e quando, sigle di scelte, bug superati, e
  niente versioni di siti, app o script.
- **Un dato che cambia non si scrive: si dice dove si legge** (lo script, la configurazione, il
  manifest). Un valore normativo vive una volta sola, nella fonte che lo stabilisce; i documenti a
  uso interno riportano solo i numeri che servono alla loro funzione.
- **La storia vive in git, in `rules/Changelog.md` e in `docs/Removed.md`**; le copie storiche in
  `archive/` di `tools` si consultano quando servono e restano fuori dalle letture di avvio.

## 🧭 Avvio obbligatorio (One AI Memory)

- L'utente è **Rocco Casadei, a.k.a. Roccobot**: graphic designer e fotografo, con nozioni di
  sviluppo ma non programmatore. In chat gli si dà del **tu**.
- **Fonte unica delle regole**: One AI Memory (`https://one-ai-memory.roccobot-b90.workers.dev/mcp`).
  Prima di toccare un repo chiama `memory_context` con `project` uguale al nome del repository,
  leggi la scheda `progetti/<repo>.md` e apri con `memory_read` le note integrali pertinenti
  ([Mappa delle regole](https://one-ai-memory.roccobot-b90.workers.dev/memory/regole-condivise/dove-trovare-le-regole.md),
  guida piattaforme in `avvio-dei-progetti/piattaforme.md`, regole integrali in
  `regole-condivise/universali.md`).
- **Le regole si modificano solo in OAM**: una regola nuova o cambiata va nella sua nota, con
  `memory_edit` e la `version` letta. Fanno eccezione questo nucleo e gli script e le
  configurazioni dei repo. Nei repo dei progetti `Rules.md` è un rimando con i titoli delle
  sezioni; `Rules.md` dell'hub e di `tools` e `rules/Roccobot.md` sono copie generate ogni giorno
  dall'Action `oam-copies` di `tools` e non si toccano: per avere subito una regola in una copia
  si lancia l'Action a mano.
- **Ripiego senza OAM**: se la connessione MCP non è disponibile, usa le copie generate (anche
  via `rules-proxy`) e i file del repo, e segnalalo. Il brief trans-repo vive in
  `Roccobot/tools/.memo/LATEST.md`; un progetto con una nota in `consegne/` di OAM tiene lì la sua
  consegna.
- **Skill**: in `.agents/skills/` (con `.claude/skills` come collegamento); quelle di casa nascono
  in `tools`, quelle di terzi vivono nell'hub.

## ⚖️ Priorità

1. Le istruzioni esplicite dell'utente nella sessione corrente.
2. Le regole del repo in cui si lavora (scheda e note in OAM, più il nucleo del repo sotto).
3. Le regole universali (`regole-condivise/universali.md`).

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

## 🧭 Il nucleo di `CleanSVG`

- **Che cos'è**: una pagina sola, `index.html`, senza build e senza dipendenze committate, che
  ripulisce uno o più SVG dai metadati e dai residui delle applicazioni di disegno; è pubblicata
  su <https://roccobot.github.io/CleanSVG/>. Tutto avviene nel browser, e la pagina lo dice
  (`Rules.md` § '🧭 Che cos'è').
- **Ramo principale `main`**, come dice il remoto; il testo completo delle regole vive in
  `Rules.md`.
- **Versione SlimVer**, con la fonte unica nella costante `VERSIONE` in testa allo script: la
  pagina scrive da sé il numero accanto al titolo, e un secondo numero scritto a mano non si
  aggiunge (`Rules.md` § '🔢 Versione del progetto').
- **Verifica di pubblicazione**: un `curl` su `https://roccobot.github.io/CleanSVG/index.html`
  cercando `const VERSIONE` (`Rules.md` § '🔢 Versione del progetto').
- **La UI è in italiano, per deroga dichiarata** alla regola universale sui prodotti software;
  la deroga vale solo qui, e nomi e caratteri seguono le regole generali (`Rules.md` § '🗣️ Lingua
  della UI: italiano, ed è una deroga dichiarata').
- **SVGO arriva da un CDN a `@latest`**, per scelta dell'utente: tre indirizzi (jsdelivr, unpkg,
  esm.sh) provati **in parallelo**, e se nessuno risponde la pagina pulisce col suo pulitore
  interno e lo dichiara in testata (`Rules.md` § '📦 Le librerie arrivano da un CDN, e si
  aggiornano da sé').
- **La rifinitura interna gira sempre, anche con SVGO**, e lavora per URI di namespace, mai per
  prefisso: SVGO non riconosce l'URI `sodipodi-0.0.dtd` che scrive Inkscape (`Rules.md`
  § '🧹 Che cosa si toglie, e che cosa NON si tocca').
- **Non si toccano mai `viewBox`, `<title>` e `<desc>`**: il primo tiene il ridimensionamento, gli
  altri due sono accessibilità; `removeViewBox` non si attiva. Si tolgono invece gli `<script>` e
  i gestori `on...` (`Rules.md` § '🧹 Che cosa si toglie, e che cosa NON si tocca').
- **L'anteprima è un `<img>`, mai un SVG inline**: un file arrivato da fuori non entra nel DOM
  della pagina che lo esamina (`Rules.md` § '🖼️ L'anteprima e lo sfondo misurato').
- **Lo sfondo dell'anteprima si misura** sulla luminanza dei pixel non trasparenti, e la
  scacchiera resta sempre. ⚠️ La variabile dice se il **fondo** va chiaro, non il contenuto:
  scritta al rovescio ha già messo il bianco sul bianco (`Rules.md` § '🖼️ L'anteprima e lo sfondo
  misurato').
- **La coda**: ogni gruppo nuovo sostituisce il precedente, i file si lavorano uno alla volta, un
  file che fallisce non ferma il giro, e la lavorazione in volo ha una guardia che controlla che
  la voce sia ancora in coda (`Rules.md` § '📚 La coda, e perché i file si lavorano in fila').
- ⚠️ **I file scartati hanno la loro riga, `#scartati`**, e non finiscono nel riquadro d'errore
  del file scelto, che si svuota e li farebbe sparire (`Rules.md` § '📚 La coda, e perché i file
  si lavorano in fila').
- **Un solo tasto di scaricamento**, con l'etichetta che cambia da uno a più file (ZIP); nello zip
  i nomi restano quelli di partenza, deduplicati, e il suffisso `-pulito` vale solo per il file
  singolo (`Rules.md` § '⬇️ Un solo tasto di scaricamento', § '🗜️ Lo zip è scritto in casa').
- **Lo zip è scritto in casa**, senza librerie, con `CompressionStream('deflate-raw')` e le voci
  non compresse dove manca; data e ora DOS si scrivono davvero (`Rules.md` § '🗜️ Lo zip è scritto
  in casa').
- **Il pannello 'File di origine'** descrive l'originale e si calcola prima della pulizia; una voce
  senza niente da dire non compare, tranne versione, profilo e `viewBox`. ⚠️ Le dichiarazioni
  `xmlns` non contano come riferimenti esterni (`Rules.md`, la sezione '🧾' dei due pannelli).
- **Multi-tavola**: il caso affidabile sono gli `<svg>` annidati nella radice; per l'anteprima si
  clona e si tolgono le altre tavole, perché i `<defs>` restano nella radice, e il file scaricato
  le contiene tutte (`Rules.md` § '🗂️ I file multi-tavola').
- **Il confronto della resa** rasterizza originale e pulito e li confronta pixel per pixel, alfa
  compreso; la soglia dell'antialiasing è lo 0,2% e non si alza per far tacere l'avviso, che dice
  i pixel e non una percentuale arrotondata a zero (`Rules.md` § '🔬 Il confronto della resa, che è
  la promessa dello strumento').
- **Il banco Playwright** vive nello scratchpad e va rifatto se serve: due giri, con e senza SVGO.
  ⚠️ Se dànno lo stesso identico risultato, il banco sta misurando il ripiego (`Rules.md`
  § '🧪 Come si prova').
- **Le prove**: la coda con un gruppo misto, lo zip aprendolo (`zipfile` e `testzip()`), le
  posizioni coi riquadri e a due larghezze, il contenuto di una tavola dal blob dell'anteprima; una
  prova che invecchia si cambia, e si cancella solo quando sparisce la cosa che sorveglia
  (`Rules.md` § '🧪 Come si prova').
- ⚠️ **`document.createElement("li")` si scrive con le virgolette doppie**: col singolo apice il
  controllo dei caratteri legge `li'` come un accento scritto con l'apostrofo (`Rules.md` § '🧪 Come
  si prova').
- **Le scelte che il file attribuisce all'utente** (il CDN a `@latest`, la lingua della UI, il
  gruppo che sostituisce, il tasto unico, la disposizione a due colonne, il footer tolto) non si
  rovesciano senza chiederglielo.
