---
name: odoo-debug
description: "Procedura di debug per Odoo - riprodurre, leggere il traceback, isolare (Python, XML, sicurezza, dati, JS, cron, aggiornamento), trovare la causa, correggere con un test di regressione. Usa questa skill quando l'utente segnala un errore, un traceback, un modulo che non si installa o non si aggiorna, una vista che non si apre, un AccessError, un cron che non parte, un comportamento strano in Odoo, o dice 'non funziona', 'si rompe', 'perché fallisce'. Versione Odoo di pwp-debug."
---

# Debug in Odoo

Niente tentativi a caso: riproduci, leggi l'errore intero, isola, capisci la causa, correggi con la modifica più piccola, verifica con un test.

**Fonti:** Odoo 18 `developer/reference/cli.rst` (opzioni `--dev`, log, `shell`), `developer/reference/backend/testing.rst`; per la correzione, le regole di commit di Odoo e OCA (`odoo-conventions`).

**Sicurezza:** riproduci su una copia **neutralizzata** del database (`odoo-bin neutralize -d DB` dalla 16), mai sulla produzione. Prima di operazioni distruttive o di un `-u` rischioso: `pg_dump -Fc` + copia del filestore.

## Passo 1: Riproduci

- Passi esatti, utente (e gruppi), azienda attiva, lingua, record coinvolti.
- Avvia con log utili:

```bash
odoo-bin -c test.conf -d DB --workers=0 --dev=reload,qweb,xml --log-level=info \
    --log-handler=odoo.addons.my_module:DEBUG
```

- `--dev` (solo in sviluppo, mai in produzione): `reload` riavvia quando cambia un file Python; `xml` legge i template QWeb dai file invece che dal DB (non se il template è stato modificato nel DB, e senza traduzioni); `qweb` si ferma sui nodi con `t-debug="debugger"`; `pdb`/`ipdb`/`pudb` apre il debugger sull'errore inatteso; `werkzeug` mostra il traceback completo nella pagina; `all` le attiva tutte.
- `--workers=0` per usare `breakpoint()`; `--log-sql` (uguale a `--log-level=debug_sql` e a `--log-handler=odoo.sql_db:DEBUG`) per vedere le query; `--log-level=debug_rpc` per le richieste.
- Errori all'installazione o all'aggiornamento: `-u my_module --stop-after-init` e leggi il log dall'inizio.
- Prova veloce nel codice: `odoo-bin shell -c test.conf -d DB` (`--shell-interface=ipython` se installato) e chiama il metodo a mano. La shell lavora in una transazione annullata all'uscita: **non** fare `env.cr.commit()` su una copia che vuoi tenere pulita.
- Nel browser: modalità sviluppatore con `?debug=1`; `?debug=assets` per sorgenti non minificati; `?debug=tests` carica gli asset dei tour (`web.assets_tests`) per lanciarli a mano.

## Passo 2: Leggi il traceback intero

Parti dall'**ultima** riga del tuo modulo nello stack, non dalla prima. Errori tipici:

| Errore | Causa probabile |
|---|---|
| `ParseError` ... `Element ... cannot be located in parent view` | `xpath` che non trova il nodo: la vista padre è cambiata, manca un `depends`, versione diversa |
| `Field "x" does not exist in model "y"` (vista) | modulo non aggiornato, campo definito in un modulo non in `depends`, refuso |
| `ValueError: External ID not found` | ordine dei file in `data`, `depends` mancante, XML id rinominato |
| `AccessError` | manca una riga ACL, una `ir.rule` filtra, campo con `groups=`; verifica con `with_user` |
| `MissingError` | record cancellato o di un'altra azienda; `exists()` prima di usarlo |
| `ValidationError` inattesa | un `@api.constrains` scatta su dati vecchi o in un ordine di scrittura diverso |
| `RecursionError` / compute che non finisce | `@api.depends` circolare, `write` dentro un compute |
| `psycopg2.errors.SerializationFailure` / `LockNotAvailable` | concorrenza (cron + utente, due worker); Odoo ritenta le richieste HTTP, non il tuo cron |
| `The models [...] have no access rules` (warning) | modello senza righe in `ir.model.access.csv` |
| `KeyError` in `env[...]` | modulo del modello non installato o non in `depends` |
| Owl/JS `Cannot find key` / `Service not found` | registro sbagliato, asset nel bundle sbagliato, ordine di caricamento |
| Errore solo con `-u`, non con `-i` | dati `noupdate`, migrazione mancante, valori vecchi nel DB |

## Passo 3: Isola

Restringi a metà ogni volta:

1. **Codice o dati?** Riproduci su un DB vuoto con `-i my_module` (+ dati demo o di test). Se lì funziona, la causa è nei dati esistenti.
2. **Modulo tuo o altro?** Disinstalla/escludi i moduli che estendono lo stesso metodo; guarda la catena `super()` (l'ordine dipende dal grafo delle dipendenze).
3. **Permessi?** Ripeti come amministratore (`sudo()` nella shell): se funziona, è sicurezza.
4. **Python, vista o JS?** Chiama il metodo dalla shell: se funziona lì, il problema è nella vista o nel client.
5. **Quando si è rotto?** `git log -p` sul modulo, `git bisect` con un test che riproduce.
6. **Versione?** Un'API cambiata tra le versioni (vedi la tabella in `odoo-conventions`).

## Passo 4: Causa vera

- Non basta sapere *cosa* si rompe: capisci *perché* (dato inatteso, ordine di esecuzione, cache, permesso, versione).
- Cerca lo stesso schema nel resto del modulo: stesso `xpath`, stessa ricerca senza `company_id`, stesso compute senza `depends`.

## Passo 5: Correggi

- La modifica più piccola che elimina la causa. Niente `sudo()` o `try/except Exception: pass` per far sparire l'errore.
- Se serve cambiare dati esistenti: script di migrazione (`odoo-migrate`), non correzioni a mano nel DB.
- Se la correzione cambia un comportamento visibile, dillo all'utente prima.

## Passo 6: Verifica

- Scrivi prima il **test che fallisce** con il bug (`odoo-test`), poi correggi e vedilo passare.
- `--test-tags /my_module` completo, non solo il test nuovo.
- `-u my_module` sulla copia del DB reale va a buon fine.
- Se hai toccato viste o JS: apri la schermata, con `?debug=assets` e la console pulita.

## Passo 7: Documenta

- Messaggio di commit `[FIX] my_module: ...` con la causa (il perché) nel corpo (formato in `odoo-conventions`).
- Commento nel codice se la correzione non è ovvia (perché quel controllo, quel `sudo`).
- Limite non risolvibile (es. un bug del core) nel README, sezione limiti noti.

## Formato del rapporto

```
## Bug: <descrizione breve>
**Sintomo:** cosa vedeva l'utente (messaggio, schermata)
**Causa:** cosa era sbagliato e perché
**Correzione:** file:riga
**Verifica:** test aggiunto, test passati, -u eseguito su
**Rischio:** basso/medio/alto e cosa potrebbe toccare
```

## Errori da evitare

| Errore | Invece |
|---|---|
| Debug sulla produzione | Copia neutralizzata |
| Correggere il DB a mano | Script di migrazione o dati del modulo |
| Aggiungere `sudo()` per un AccessError | Capire quale ACL/regola manca e se l'utente deve davvero accedere |
| Riavviare e sperare | Leggere il log dall'inizio della richiesta |
| Più modifiche insieme | Una alla volta, test dopo ognuna |
| Nessun test di regressione | Test che fallisce senza la correzione |
