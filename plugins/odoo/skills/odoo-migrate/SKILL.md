---
name: odoo-migrate
description: "Migrazioni in Odoo - script pre/post/end-migrate dei moduli, rinomina di campi, modelli e XML id, trasformazione dei dati, version bump, aggiornamento di una versione principale con OpenUpgrade (14 -> 15 -> ... -> 18) e porting del codice dei moduli, con checkpoint, neutralizzazione e verifica. Usa questa skill quando l'utente deve cambiare lo schema o i dati di un modulo Odoo, rinominare un campo o un modello, portare un modulo a una nuova versione, aggiornare un database Odoo di versione, o dice 'migrazione', 'upgrade', 'OpenUpgrade', 'porting', 'passare alla 18'. Versione Odoo di pwp-migrate."
---

# Migrazioni in Odoo

Le migrazioni sono le operazioni più rischiose: toccano dati reali e non sempre si possono annullare. Ogni migrazione ha un piano, un checkpoint, una prova su dati realistici e una verifica.

## Regole fisse

- **Checkpoint prima di ogni passo:** snapshot della macchina, oppure `pg_dump -Fc` + copia del filestore (`<data_dir>/filestore/<db>`). Il ritorno indietro in Odoo è il ripristino del checkpoint.
- **Mai sulla produzione per primi:** copia del DB, **neutralizzata** prima di avviare Odoo (`odoo-bin neutralize -d DB` dalla 16; prima script SQL che disattivano posta in uscita, cron, integrazioni, pagamenti).
- **Ogni correzione negli script o nei moduli**, mai solo a mano nel DB: la migrazione si deve poter ripetere da zero.
- Prova la migrazione su una copia **completa** dei dati reali, non su un DB vuoto.

## Tipi

| Tipo | Esempio | Rischio |
|---|---|---|
| Schema del modulo | campo nuovo, campo stored nuovo, indice | medio |
| Rinomina | campo, modello, XML id, valori di selection | alto |
| Dati | ricalcolo, spostamento di valori, pulizia | alto |
| Porting del codice | modulo dalla 16 alla 17 | medio-alto |
| Versione principale del DB | OpenUpgrade 14 → 18 | molto alto |

## A. Migrazioni di un modulo

### Struttura

```
my_module/migrations/
└── 18.0.1.2.0/
    ├── pre-migrate.py     # prima che l'ORM aggiorni lo schema del modulo
    ├── post-migrate.py    # dopo schema e dati XML del modulo
    └── end-migrate.py     # dopo l'aggiornamento di tutti i moduli
```

```python
def migrate(cr, version):
    """
    Summary: <cosa fa e perché>; nulla da fare su una nuova installazione
    Parameters: cr      - cursore del database
                version - versione installata prima dell'aggiornamento
    """
    if not version:
        return
    ...
```

- Gli script girano con `-u` quando la versione installata è **minore** della cartella; la cartella prende la versione del manifest dopo il bump.
- `pre-migrate`: rinomine di colonne/tabelle/XML id, salvataggio di valori che l'ORM cancellerebbe.
- `post-migrate`: trasformazioni con l'ORM (`env = api.Environment(cr, SUPERUSER_ID, {})`), ricalcoli.
- `end-migrate`: ciò che dipende da altri moduli aggiornati nello stesso giro.
- Idempotenti: rieseguiti non devono rompere nulla (`IF EXISTS`, controlli prima di scrivere).
- SQL con parametri; log di cosa è stato fatto (`_logger.info("... %s righe", cr.rowcount)`).
- Se disponibile, usa `openupgradelib` (`rename_fields`, `rename_models`, `rename_xmlids`, `logged_query`, `map_values`) invece di SQL a mano.

### Modelli sicuri

- **Campo nuovo obbligatorio:** aggiungi con default o calcolalo nel `post-migrate`; `required=True` solo quando tutte le righe hanno un valore.
- **Campo stored nuovo su tabelle grandi:** crea la colonna e riempila in SQL nel `pre-migrate`, così l'ORM non ricalcola milioni di record.
- **Rinomina di un campo:** `pre-migrate` con `ALTER TABLE ... RENAME COLUMN` (o `openupgradelib.rename_fields`), aggiornando anche `ir_model_fields`, viste, filtri, traduzioni.
- **Rinomina di XML id:** `pre-migrate` su `ir_model_data` (`rename_xmlids`), altrimenti Odoo crea un record nuovo e cancella il vecchio.
- **Dati `noupdate`:** `-u` non li aggiorna; se devono cambiare, scrivili nel `post-migrate`.
- **Valori di selection cambiati:** `UPDATE` nel `pre-migrate` prima che l'ORM li rifiuti.
- **Indici:** `index=True`; su tabelle enormi crea l'indice a mano `CONCURRENTLY` fuori dall'aggiornamento.
- **Cancellazioni:** mai definitive in una migrazione; prima archivia o sposta.

### Test della migrazione

- Test che carica lo script (`importlib`) e lo esegue su dati preparati nello stato vecchio (vedi `odoo-test`).
- Prova reale: copia del DB nella versione precedente del modulo → `-u my_module` → controlli.

## B. Porting del codice a una nuova versione

1. Leggi le note di versione e confronta con la tabella di `odoo-conventions`.
2. Strumenti automatici dove esistono: `odoo-bin upgrade_code` (dalla 18, riscrive per esempio `tree` → `list`), `odoo-module-migrate` (OCA).
3. Manifest: `version` alla nuova serie (`18.0.1.0.0`), dipendenze rinominate o unite nel core.
4. Python: API rimosse (`name_get`, `attrs`, firme degli hook, `check_access_rights`...), campi spostati di modulo.
5. XML: sintassi delle viste, XPath verso viste del core cambiate, XML id del core rinominati.
6. JS: versione di OWL, servizi, registri.
7. Installa su DB vuoto con i test, poi `-u` su una copia migrata dei dati reali.
8. Un commit per tipo di modifica; nota di porting nel CHANGELOG.

## C. Versione principale del database con OpenUpgrade

Un salto alla volta (14 → 15 → 16 → 17 → 18), ognuno con il suo checkpoint.

**Prima di iniziare**
- Elenco dei moduli installati, divisi in: core/OCA coperti da OpenUpgrade, custom da portare, da disinstallare. Disinstalla ciò che non si migra **prima**, sulla versione di partenza.
- Verifica nella tabella di copertura di OpenUpgrade che ogni modulo installato abbia gli script per quel salto.
- Versioni di PostgreSQL e Python compatibili con entrambe le versioni.

**Per ogni salto**
1. Checkpoint (`pg_dump -Fc` + filestore).
2. Codice: Odoo della versione di arrivo + OpenUpgrade (`openupgrade_framework` in `--load`, script di OpenUpgrade nel percorso indicato dalla sua documentazione) + moduli custom già portati.
3. `odoo-bin -c upgrade.conf -d DB -u all --stop-after-init` (con `--load=base,web,openupgrade_framework`), log su file.
4. Leggi il log: `ERROR`, `CRITICAL`, moduli non trovati, campi senza colonna, viste rotte.
5. Correggi negli **script** o nei **moduli**, ripristina il checkpoint e ripeti finché il salto è pulito.
6. Neutralizza, avvia senza OpenUpgrade, controlla le schermate principali e i numeri chiave (vedi sotto), checkpoint del risultato.

**Controlli dopo ogni salto**
- Conteggi delle tabelle principali uguali (partner, prodotti, ordini, fatture, movimenti, allegati).
- Totali contabili e di magazzino uguali (saldi, valorizzazione).
- Sequenze e numerazioni che continuano dal punto giusto.
- Utenti, gruppi e permessi; allegati apribili (filestore).
- Moduli custom installati e con i test verdi.

## Rapporto

```
## Migrazione: <cosa>
**Da / a:** versioni
**Checkpoint:** percorso del dump e del filestore
**Passi:** script e comandi, nell'ordine
**Deviazioni:** problemi trovati e dove sono state corrette (script/modulo)
**Verifica:** controlli fatti e risultati
**Ritorno indietro:** come ripristinare
```

## Errori da evitare

| Errore | Invece |
|---|---|
| Correggere il DB a mano durante l'upgrade | Correzione nello script, ripristino, ripetizione |
| Più salti di versione senza checkpoint intermedi | Un checkpoint per salto |
| Avviare un DB copiato senza neutralizzarlo | Neutralizzare prima del primo avvio |
| Rinominare un campo solo nel codice | Script `pre-migrate` |
| Provare solo su DB vuoto | Copia dei dati reali |
| Migrazione + funzionalità nello stesso rilascio | Rilasci separati |
