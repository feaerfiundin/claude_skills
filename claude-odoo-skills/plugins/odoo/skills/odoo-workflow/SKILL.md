---
name: odoo-workflow
description: "Routine di lavoro da seguire sempre quando si scrive o si modifica un modulo Odoo, allineata alle Coding e Git guidelines di Odoo e alle OCA Guidelines - commenti e test scritti insieme al codice, linter OCA (ruff, pylint-odoo), verifica su un DB di prova, cicli ripetuti di refactoring, revisione del codice e controllo di sicurezza, documentazione, commit nel formato [TAG] modulo, aggiornamento del repo, rapporto finale. Usa questa skill ogni volta che scrivi, correggi, porti o estendi codice di un modulo Odoo, anche se l'utente non la nomina e anche per piccole modifiche (in forma ridotta); richiama le altre skill odoo-* nell'ordine giusto."
---

# Routine per i moduli Odoo

L'obiettivo è un codice semplice da leggere e da mantenere, che resta tale a ogni modifica. La qualità non si aggiunge alla fine: ogni modifica passa dalla stessa routine, proporzionata alla sua dimensione.

Questa skill dice **quando** e **in che ordine**; il **come** è nelle skill richiamate: `odoo-conventions` (regole di Odoo e OCA, con le fonti), `commenti-codice`, `odoo-test`, `odoo-refactor`, `odoo-code-review`, `odoo-security-audit`, `odoo-docs`, `odoo-migrate`.

## Regole che valgono sempre

- Il comportamento cambia solo nei commit `[FIX]`, `[IMP]`, `[ADD]`, `[REM]`, `[MIG]`; `[MOV]`, `[CLN]`, `[REF]`, `[LINT]`, commenti e documentazione non lo cambiano.
- Le correzioni che cambiano **chi può fare cosa** (permessi, gruppi, regole, rotte pubbliche) o un comportamento visibile all'utente si elencano e si fanno confermare, anche quando il resto si fa in autonomia.
- **Diff minimo sul codice esistente** (Odoo): in un modulo già rilasciato non si riformattano né si ristrutturano file solo per applicare le convenzioni; le regole valgono per il codice nuovo o modificato. Una ristrutturazione decisa si fa con un commit `[MOV]` che sposta soltanto, poi le modifiche.
- Nessun dato aziendale nel codice pubblico: nomi dell'azienda o delle persone, host, indirizzi, password, token; niente logo o marchio aziendale (OCA). Nei test solo dati inventati.
- Si lavora su un DB di prova **neutralizzato** (posta in uscita, cron, integrazioni spente); dopo ogni `-i`/`-u` si ricontrolla che cron e server di posta attivi siano a 0, perché i record nuovi nascono attivi.
- Commit a fine ciclo; **push su un repo pubblico solo dopo la conferma** dell'utente.

## Fase 0 - Prima di scrivere

- Versione di Odoo, repo e branch, stile del repo (OCA o interno); leggi il codice padre che estendi.
- Perimetro: cosa cambia e cosa resta fuori; requisiti non chiari → domande prima, non dopo. Serve un *perché* chiaro: finirà nel messaggio di commit (Odoo).
- Nome del modulo nuovo secondo le regole OCA (`odoo-conventions`).
- DB di prova pronto e neutralizzato; checkpoint (`pg_dump -Fc` + filestore) prima di migrazioni o operazioni sui dati.
- Cambia schema o dati esistenti → pianifica la migrazione e il numero di versione `x.y.z` (`odoo-migrate`).

## Fase 1 - Mentre scrivi

- Regole di `odoo-conventions`: nomi dei file e degli XML id, ordine dei membri, import relativi, `_()` solo su stringhe letterali, niente `cr.commit()`, niente SQL se basta l'ORM, metodi piccoli ed estendibili, chiavi di contesto con il prefisso del modulo.
- **Commenti insieme al codice** (`commenti-codice`): intestazione Summary / Parameters / Return a ogni funzione, che spiega lo scopo e non riassume il codice; commenti sulle parti non ovvie e sul *perché* di ogni `sudo()`, lock, eccezione, limite. Nei repo pubblici in inglese.
- **Struttura dei file** (`odoo-refactor`): file entro 500-550 righe, una funzione del software per file, codice condiviso in helper; un modello si estende una sola volta per modulo (i modelli lunghi si dividono in mixin).
- **Test insieme al codice** (`odoo-test`, regole OCA): ogni comportamento nuovo e ogni bug corretto ha un test che fallisce senza la modifica; test con i permessi più bassi possibili (`new_test_user`, `users`); date fisse (`freeze_time`); servizi esterni simulati; dati creati nel test, non presi dai demo.
- **Sicurezza subito** (*Security Pitfalls* di Odoo): metodi pubblici = chiamabili via RPC, quindi controllano i permessi; ACL e regole per azienda; `sudo()` stretto; controller con `auth`/`csrf`/`methods` giusti; `Markup` solo su HTML costruito dal codice; niente `eval`.

## Fase 2 - Prima verifica

- `-i` su un DB nuovo e `-u` sul DB di prova con i dati reali: nessun errore né warning nuovo.
- `--test-tags /my_module`: tutti verdi; annota il numero dei test (è il riferimento per i cicli seguenti).
- **Linter OCA** (comandi in `odoo-conventions`, *Strumenti di qualità*; `pre-commit run -a` se il repo lo ha configurato):
  - `ruff check` e `ruff format --check` con il `.ruff.toml` di OCA della versione;
  - `pylint_odoo` con i controlli di `.pylintrc-mandatory`.
  - Il codice nuovo o modificato non deve avere segnalazioni obbligatorie; quelle nel codice non toccato si riportano nel rapporto, senza correggerle in blocco (diff minimo).
- Per il JS un controllo di sintassi (ESLint se disponibile).

## Fase 3 - Cicli di qualità

Ogni giro lavora sul risultato del giro precedente e si chiude con test verdi (stesso numero o più) e linter puliti sul codice toccato. Anche un giro senza problemi conta: dillo nel rapporto.

| Passo | Giri | Skill | Cosa guarda in più a ogni giro |
|---|---|---|---|
| Refactoring | 3 | `odoo-refactor` | 1° struttura dei file, helper, mixin; 2° duplicazioni, metodi con più responsabilità, logica cablata da rendere estendibile; 3° nomi, codice morto, import |
| Revisione del codice | 3 | `odoo-code-review` + `odoo-conventions` | 1° correttezza ORM e casi limite; 2° multi-azienda, prestazioni, viste ed ereditarietà (XML id, `replace`); 3° migrazioni, versione, traduzioni, test mancanti |
| Controllo di sicurezza | 2 | `odoo-security-audit` | 1° ACL, regole, `sudo`, metodi pubblici chiamabili via RPC, controller; 2° input, escape e `Markup`, SQL, `eval`, segreti, dati personali, log |

- I problemi si correggono con un test che fallisce senza la correzione, salvo quelli da far confermare (vedi *Regole*).
- Una modifica logica per commit: `[MOV]` spostamenti senza modifiche, `[CLN]` pulizia, `[REF]` riscrittura importante, `[FIX]` correzioni, `[IMP]` test o miglioramenti. Una correzione a un commit **non ancora pubblicato** si unisce a quel commit (`git commit --amend` se è l'ultimo) invece di aggiungere commit come "code review" o "fix pep8" (OCA).

### Forma ridotta

Per una modifica piccola (una correzione, poche decine di righe, nessun file nuovo): linter sul codice toccato, 1 giro di refactoring sul codice toccato, 1 di revisione, 1 di sicurezza se tocca permessi, `sudo`, controller, input o dati personali. Se un file supera il limite di righe si applica comunque la struttura dei file, con un commit `[MOV]` separato.

## Fase 4 - Documentazione e commenti

- Rileggi i commenti dei file toccati: corrispondono ancora al codice? Descrizione in cima a ogni file nuovo o diviso.
- README (`odoo-docs`): nei moduli nuovi i frammenti `readme/*.md` (DESCRIPTION, USAGE, CONFIGURE, ...) e il `README.rst` generato da `oca-gen-addon-readme`, che non si modifica a mano (OCA); nei moduli esistenti il formato già in uso. Dipendenze esterne in `INSTALL.md` o nella sezione *Installazione*; limiti noti (`ROADMAP.md`); sicurezza.
- Storia delle modifiche: `readme/HISTORY.md` o `readme/newsfragments/` (OCA), oppure il `CHANGELOG.md` già usato; scritta per utenti e integratori, **senza** voci di solo refactoring (OCA); cambi di comportamento e di permessi in evidenza.
- `.pot` riesportato e `.po` aggiornati se ci sono testi nuovi; traduzioni fatte da te segnalate per la rilettura. Nei repo OCA i `.po` dei moduli esistenti li gestisce Weblate: non modificarli.
- Versione del manifest secondo `x.y.z` (OCA): x modello dati o viste incompatibili (con script di migrazione), y funzionalità, z correzioni.

## Fase 5 - Verifica finale

- [ ] `--test-tags /my_module` verde, con il numero dei test
- [ ] `-u` sul DB di prova senza errori; cron e server di posta attivi a 0
- [ ] `ruff` e `pylint_odoo` (controlli obbligatori) puliti sul codice nuovo o modificato
- [ ] nessun file oltre 500-550 righe; nessun modello esteso più volte nello stesso modulo
- [ ] copia di lavoro del modulo allineata a quella usata dal server di prova (`diff -rq`)
- [ ] nessun dato aziendale né segreto nel diff (`git diff | grep -iE "<azienda>|<host>|password|token"`)
- [ ] nomi dei file `[a-z0-9_]`, permessi 755/644
- [ ] DB di test temporanei eliminati

## Fase 6 - Repo

- `git status` pulito a parte il lavoro fatto; niente `__pycache__`, log, dump, configurazioni con credenziali.
- **Messaggio di commit** (Odoo, OCA; esempi in `odoo-conventions`): `[TAG] modulo: titolo` di circa 50 caratteri, in inglese, all'imperativo, che completa "if applied, this commit will ..."; nel corpo il **perché** della modifica, poi le scelte tecniche; righe entro 80 caratteri; riferimenti (`Fixes #123`). Un commit per modulo quando possibile.
- README del repo aggiornato se il modulo è nuovo o cambia la sua descrizione.
- **Push solo dopo la conferma** dell'utente; prima `git fetch` e controllo che il branch remoto non sia andato avanti.

## Fase 7 - Rapporto

Breve, nella lingua dell'utente:
- cosa è cambiato e perché; file principali e loro lunghezza se la struttura è cambiata;
- risultato dei cicli (anche "nessun problema"), numero dei test, linter, aggiornamento del DB di prova;
- segnalazioni dei linter nel codice non toccato, lasciate com'erano;
- cosa non è stato provato (es. interfaccia in un browser vero) e cosa va fatto dall'utente (riavvio dell'istanza, prova manuale);
- decisioni da confermare, e la domanda sul push in un paragrafo finale a sé.
