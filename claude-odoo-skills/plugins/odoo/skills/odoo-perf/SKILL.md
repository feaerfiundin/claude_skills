---
name: odoo-perf
description: "Prestazioni in Odoo, secondo la pagina ufficiale Performance (profiler, collector, buone pratiche) - misurare (log SQL, profiler ir.profile, EXPLAIN, pg_stat_statements, assertQueryCount), trovare il collo di bottiglia (query N+1, ricerche nei cicli, compute non stored o troppo stored, indici mancanti, cron lenti, viste pesanti, asset) e verificare il miglioramento con i numeri. Usa questa skill quando l'utente dice che Odoo o una schermata, un report, un cron, un import o una vista sono lenti, chiede di ottimizzare un modulo Odoo, o parla di timeout, memoria dei worker, CPU del database. Versione Odoo di pwp-perf."
---

# Prestazioni in Odoo

Mai ottimizzare a sensazione: misura, trova il collo di bottiglia, correggi quello, misura di nuovo. In Odoo il costo è quasi sempre nel **numero di query** e nel **numero di record toccati**, non nel Python.

**Fonti:** Odoo 18 `developer/reference/backend/performance.rst` (profiler e buone pratiche), `testing.rst` (*Performance Testing*), `cli.rst` (opzioni di log).

## Passo 1: Definisci il problema

- Cosa è lento: apertura di una vista, salvataggio, pulsante, report, cron, import, API.
- Quanto: secondi misurati, numero di record, utente e azienda.
- Obiettivo: "sotto 2 secondi con 10.000 righe".
- Dove: su una copia dei dati reali (le prestazioni su un DB di test vuoto non dicono nulla).

## Passo 2: Misura

| Cosa | Come |
|---|---|
| Query di una richiesta | `--log-sql` (uguale a `--log-level=debug_sql` e `--log-handler=odoo.sql_db:DEBUG`); conta e cerca le ripetizioni |
| Tempo per funzione | profiler integrato (15+): prima abilitato sul database (strumenti della modalità sviluppatore → *Enable profiling*, o *Impostazioni > Generali > Prestazioni*, con una scadenza), poi sulla sessione; ogni richiesta finisce in un record `ir.profile`, aperto con speedscope (viste *Combined*, *sql (no gap)*, *sql (density)*, *frames*) |
| Codice Python mirato | `from odoo.tools.profiler import Profiler` → `with Profiler(): ...` (collector di default `sql` e `traces_async`; `qweb` per le viste; `traces_sync` solo per seguire un flusso, costa molto); nei test `with self.profile():`; `ExecutionContext(...)` per separare le chiamate ripetute |
| Processo in esecuzione | `py-spy dump --pid <pid>` / `py-spy top` sul worker |
| Query del DB | `EXPLAIN (ANALYZE, BUFFERS)`; `pg_stat_statements` per le query più costose nel tempo; `pg_stat_activity` per quelle in corso e i lock |
| Durata delle richieste | log di Odoo (tempo e numero di query per richiesta), log del proxy |
| Regressioni nei test | `with self.assertQueryCount(N):`; con il profiler, `self.profile()` **fuori** da `assertQueryCount`, così conta anche le query del flush in uscita |
| Frontend | DevTools del browser, `?debug=assets` per capire quale asset pesa |

## Passo 3: Trova il collo di bottiglia

Cause più frequenti, in ordine:

1. **N+1:** `search`/`search_count`/`browse`/`read` o accesso a un campo non prefetchato dentro un ciclo (es. `browse(id)` di un record alla volta: niente prefetch del gruppo).
2. **Compute non stored** mostrati in liste lunghe o usati nei domini (calcolati per ogni record a ogni lettura).
3. **Compute stored con `depends` troppo larghi:** una modifica ricalcola migliaia di record.
4. **Indici mancanti** su campi cercati, ordinati o usati nei join (`state`, `date`, Many2one usati nelle ricerche).
5. **Regole di accesso** (`ir.rule`) con domini costosi applicate a ogni ricerca.
6. **Cron** che elaborano tutto in una transazione, senza limiti.
7. **Viste:** liste con molti campi calcolati, `widget` pesanti, x2many enormi nella form.
8. **Chiamate esterne** sincrone dentro richieste utente o dentro cicli.
9. **Asset** e immagini troppo grandi (frontend).

## Passo 4: Correggi

| Problema | Correzione |
|---|---|
| Ricerca in un ciclo | una ricerca con `in`, poi dizionario; conteggi per record con `_read_group(domain, ['related_id'], ['__count'])` e `dict(...)` (esempio della documentazione) |
| `browse` in un ciclo | `browse(ids)` una volta, poi il ciclo sul recordset (prefetch di gruppo); se serve il record singolo, `.with_prefetch(self.ids)` |
| Confronti O(n²) | dizionario per id invece di due cicli annidati; `set` invece di liste per `in`; operazioni sui recordset (`self - invalid`) |
| Conteggi | `search_count(domain)` invece di `len(search(domain))`; `limit=1` per sapere se esiste |
| Aggregati | `_read_group(domain, groupby, aggregates)` (17+, restituisce tuple) / `read_group` (≤16) invece di sommare in Python |
| Solo alcuni campi | `search_fetch(domain, fields)` (17+) o `read(fields)` |
| Creazioni ripetute | `create(vals_list)` una volta; `write` una volta sul recordset |
| Compute letto spesso | `store=True` con `depends` precisi (+ migrazione che riempie la colonna) |
| Compute stored ricalcolato troppo | `depends` più stretti; spezzare il campo |
| Campo cercato spesso | `index=True` (16+: anche `index="btree_not_null"`, `index="trigram"` per `ilike`); non indicizzare tutto: gli indici occupano spazio e rallentano `INSERT`, `UPDATE`, `DELETE` |
| Regola costosa | dominio su campi indicizzati; evitare `child_of` profondi |
| Cron lento | lotti (`limit`), ordine stabile, ripartenza dal punto raggiunto, `_trigger()` per continuare; niente transazione unica su tutto |
| Chiamata esterna | coda + cron, `timeout` sempre, nessuna chiamata dentro un ciclo di record |
| Prefetch inutile di campi pesanti | `with_context(prefetch_fields=False)` sui recordset enormi; non leggere `Binary`/`Html` se non servono |
| SQL inevitabile | query unica parametrizzata, poi `invalidate_model()`; solo con misure che la giustificano |
| Vista lista pesante | togli campi calcolati non necessari, `optional="hide"`, limite di righe |

Mantieni il comportamento identico (stessi record, stesso ordine, stessi permessi): ogni ottimizzazione è anche un refactoring (vedi `odoo-refactor`) e va coperta da test.

## Passo 5: Verifica

```markdown
**Prima:** apertura della lista ordini = 6,2 s, 4.312 query
**Dopo:** 0,9 s, 38 query
**Miglioramento:** -85%
**Obiettivo raggiunto:** sì
**Metodo:** copia del DB del 2026-12-01, utente commerciale, 10.000 ordini, worker caldo, 3 misure
```

- Stesse condizioni prima e dopo (dati, utente, cache calda o fredda: viste e asset non ancora in cache danno tempi diversi); più misure, perché i risultati variano (es. garbage collector).
- Il profiler ha un costo proprio (soprattutto il collector SQL con molte query piccole): per misurare l'effetto reale di una modifica, misura anche **senza** profiler. Su richieste lunghe il profiler può esaurire la memoria (`--limit-memory-hard` più alto solo per la misura).
- Aggiungi un `assertQueryCount` sul caso corretto, così la regressione si vede nei test.
- Test del modulo tutti verdi.

## Riferimenti di massima

| Misura | Buono | Da guardare |
|---|---|---|
| Apertura vista lista/form | < 1 s | > 3 s |
| Query per richiesta | decine | centinaia+ |
| Durata di un lotto di cron | < 1 min | vicino a `limit_time_real_cron` |
| Memoria per worker | sotto `limit_memory_soft` | riavvii frequenti dei worker nel log |

## Errori da evitare

| Errore | Invece |
|---|---|
| `store=True` ovunque | solo dove si cerca, ordina, raggruppa o si legge in massa |
| SQL a mano per "fare prima" | ORM ben usato; SQL solo con misure |
| Cache senza invalidazione | `ormcache` solo su dati quasi statici, con `clear_cache` dove cambiano |
| Aumentare `limit_time_real` | trovare la causa della lentezza |
| Ottimizzare senza dati reali | copia della produzione |
