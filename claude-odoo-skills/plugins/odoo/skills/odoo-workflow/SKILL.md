---
name: odoo-workflow
description: "Routine di lavoro da seguire sempre quando si scrive o si modifica un modulo Odoo - commenti e test scritti insieme al codice, verifica su un DB di prova, cicli ripetuti di refactoring, revisione del codice e controllo di sicurezza, documentazione, commit e aggiornamento del repo, rapporto finale. Usa questa skill ogni volta che scrivi, correggi, porti o estendi codice di un modulo Odoo, anche se l'utente non la nomina e anche per piccole modifiche (in forma ridotta); richiama le altre skill odoo-* nell'ordine giusto."
---

# Routine per i moduli Odoo

L'obiettivo è un codice semplice da leggere e da mantenere, che resta tale a ogni modifica. La qualità non si aggiunge alla fine: ogni modifica passa dalla stessa routine, proporzionata alla sua dimensione.

Questa skill dice **quando** e **in che ordine**; il **come** è nelle skill richiamate: `odoo-conventions`, `commenti-codice`, `odoo-test`, `odoo-refactor`, `odoo-code-review`, `odoo-security-audit`, `odoo-docs`, `odoo-migrate`.

## Regole che valgono sempre

- Il comportamento cambia solo nei commit `feat`/`fix`; refactoring, commenti e documentazione non lo cambiano.
- Le correzioni che cambiano **chi può fare cosa** (permessi, gruppi, regole, rotte pubbliche) o un comportamento visibile all'utente si elencano e si fanno confermare, anche quando il resto si fa in autonomia.
- Nessun dato aziendale nel codice pubblico: nomi dell'azienda o delle persone, host, indirizzi, password, token. Nei test solo dati inventati.
- Si lavora su un DB di prova **neutralizzato** (posta in uscita, cron, integrazioni spente); dopo ogni `-i`/`-u` si ricontrolla che cron e server di posta attivi siano a 0, perché i record nuovi nascono attivi.
- Commit e push: il commit a fine ciclo; il **push su un repo pubblico solo dopo la conferma** dell'utente.

## Fase 0 - Prima di scrivere

- Versione di Odoo, repo e branch, stile (OCA o interno); leggi il codice padre che estendi.
- Perimetro: cosa cambia e cosa resta fuori; requisiti non chiari → domande prima, non dopo.
- DB di prova pronto e neutralizzato; checkpoint (`pg_dump -Fc` + filestore) prima di migrazioni o operazioni sui dati.
- Cambia schema o dati esistenti → pianifica la migrazione e il version bump (`odoo-migrate`).

## Fase 1 - Mentre scrivi

- Convenzioni di `odoo-conventions` (struttura, nomi, ordine dei membri, XML id, sintassi della versione).
- **Commenti insieme al codice** (`commenti-codice`): intestazione Summary / Parameters / Return a ogni funzione, paragrafi commentati, il *perché* di ogni `sudo()`, lock, eccezione, limite. Mai "li aggiungo dopo".
- **Struttura dei file** (`odoo-refactor`): file entro 500-550 righe, una funzione del software per file, codice condiviso in helper. Se un file sta per superare il limite, dividilo subito.
- **Test insieme al codice** (`odoo-test`): ogni comportamento nuovo e ogni bug corretto ha un test; test di accesso con utenti dei gruppi reali.
- Testi per l'utente in `_()`; sicurezza pensata subito: ACL, regole per azienda, `sudo()` stretto, controller con `auth`/`csrf`/`methods` giusti.

## Fase 2 - Prima verifica

- `-i` su un DB nuovo e `-u` sul DB di prova con i dati reali: nessun errore né warning nuovo.
- `--test-tags /my_module`: tutti verdi; annota il numero dei test (serve come riferimento nei cicli seguenti).
- `python -m pyflakes` su `models`, `controllers`, `wizards`, `tests`; per il JS un controllo di sintassi.

## Fase 3 - Cicli di qualità

Ogni giro lavora sul risultato del giro precedente e si chiude con i test verdi (stesso numero o più). Un giro senza problemi conta comunque: dillo nel rapporto.

| Passo | Giri | Skill | Cosa guarda in più a ogni giro |
|---|---|---|---|
| Refactoring | 3 | `odoo-refactor` | 1° struttura dei file e helper; 2° duplicazioni e metodi lunghi; 3° nomi, codice morto, import |
| Revisione del codice | 3 | `odoo-code-review` | 1° correttezza ORM e casi limite; 2° multi-azienda, prestazioni, viste; 3° migrazioni, traduzioni, test mancanti |
| Controllo di sicurezza | 2 | `odoo-security-audit` | 1° ACL, regole, `sudo`, metodi RPC, controller; 2° input, XSS, injection, segreti, dati personali, log |

- I problemi trovati si correggono con un test che fallisce senza la correzione, salvo quelli da far confermare (vedi *Regole*).
- Un commit per tipo di intervento: `refactor(...)`, `fix(...)`, `test(...)`.

### Forma ridotta

Per una modifica piccola (una correzione, poche decine di righe, nessun file nuovo): 1 giro di refactoring sul codice toccato, 1 di revisione, 1 di sicurezza se tocca permessi, `sudo`, controller, input o dati personali. Se durante la modifica un file supera il limite di righe, si applica comunque la struttura dei file.

## Fase 4 - Documentazione e commenti

- Rileggi i commenti dei file toccati: corrispondono ancora al codice? Descrizione in cima a ogni file nuovo o diviso.
- README (`odoo-docs`): funzionalità, configurazione, sicurezza, limiti noti, sezione *Sviluppo* con la struttura dei file.
- CHANGELOG: Added / Changed / Fixed / Security / Upgrade, con i cambi di comportamento e di permessi in evidenza.
- `.pot` riesportato e `.po` aggiornati se ci sono testi nuovi; traduzioni fatte da te segnalate per la rilettura.
- Version bump nel manifest se cambiano schema o dati.

## Fase 5 - Verifica finale

- [ ] `--test-tags /my_module` verde, con il numero dei test
- [ ] `-u` sul DB di prova senza errori; cron e server di posta attivi a 0
- [ ] pyflakes pulito; nessun file oltre 500-550 righe
- [ ] copia di lavoro del modulo allineata a quella usata dal server di prova (`diff -rq`)
- [ ] nessun dato aziendale né segreto nel diff (`git diff | grep -iE "<azienda>|<host>|password|token"`)
- [ ] DB di test temporanei eliminati

## Fase 6 - Repo

- `git status` pulito a parte il lavoro fatto; niente `__pycache__`, log, dump, file di configurazione con credenziali.
- Commit con messaggio che dice cosa cambia per chi usa il modulo (`feat|fix|refactor|docs|test(modulo): ...`).
- README del repo aggiornato se il modulo è nuovo o cambia la sua descrizione.
- **Push solo dopo la conferma** dell'utente; prima `git fetch` e controllo che il branch remoto non sia andato avanti.

## Fase 7 - Rapporto

Breve, nella lingua dell'utente:
- cosa è cambiato e perché; file principali e loro lunghezza se la struttura è cambiata;
- risultato dei cicli (anche "nessun problema"), numero dei test, aggiornamento del DB di prova;
- cosa non è stato provato (es. interfaccia in un browser vero) e cosa va fatto dall'utente (riavvio dell'istanza, prova manuale);
- decisioni da confermare, e la domanda sul push in un paragrafo finale a sé.
