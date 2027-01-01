---
name: odoo-migrate
description: "Migrazioni in Odoo, secondo le pagine ufficiali Upgrade scripts e Upgrade a customized database e le guide OCA Migration to version XX.0 - script pre/post/end dei moduli, rinomina di campi, modelli e XML id, trasformazione dei dati, version bump, aggiornamento di una versione principale con OpenUpgrade (14 -> 15 -> ... -> 18) e porting del codice dei moduli, con checkpoint, neutralizzazione e verifica. Usa questa skill quando l'utente deve cambiare lo schema o i dati di un modulo Odoo, rinominare un campo o un modello, portare un modulo a una nuova versione, aggiornare un database Odoo di versione, o dice 'migrazione', 'upgrade', 'OpenUpgrade', 'porting', 'passare alla 18'. Versione Odoo di pwp-migrate."
---

# Migrazioni in Odoo

Le migrazioni sono le operazioni più rischiose: toccano dati reali e non sempre si possono annullare. Ogni migrazione ha un piano, un checkpoint, una prova su dati realistici e una verifica.

**Fonti:** Odoo 18 `developer/reference/upgrades/upgrade_scripts.rst`, `developer/howtos/upgrade_custom_db.rst`; OCA `maintainer-tools` wiki, pagine *Migration to version XX.0* (una per versione: leggi **tutte** quelle dei salti che fai); OCA Guidelines, sezioni *Version numbers* e *Migrations*; OpenUpgrade (`upgrade_analysis.txt` per le modifiche ai modelli del core).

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
my_module/migrations/          # Odoo accetta anche upgrades/ (13+); OCA usa migrations/
└── 18.0.1.2.0/                 # versione completa del manifest
    ├── pre-migration.py        # prima che il modulo sia caricato (nome più usato nei repo OCA 18.0)
    ├── post-migration.py       # dopo il caricamento e l'aggiornamento del modulo e delle dipendenze
    └── end-migration.py        # dopo l'aggiornamento di tutti i moduli per quella versione
```

- La fase è data dal prefisso del nome (`pre-`, `post-`, `end-`); nella stessa fase i file girano in ordine alfabetico (`pre-10-....py`, `pre-20-....py`) (Odoo). Anche `pre-migrate.py` funziona (template OCA): conta solo il prefisso; segui il nome già usato nel repo.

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

- Gli script girano solo con `-u`, quando la versione della cartella è **maggiore** di quella installata e **minore o uguale** a quella nuova del manifest (Odoo).
- Una modifica incompatibile (x della versione `x.y.z`) richiede uno script di migrazione (OCA); per un salto di versione di Odoo basta, in mancanza dello script, una nota nel README sulle modifiche da migrare (OCA).
- `pre-migration`: rinomine di colonne/tabelle/XML id, salvataggio di valori che l'ORM cancellerebbe.
- `post-migration`: trasformazioni con l'ORM (`env = api.Environment(cr, SUPERUSER_ID, {})`, oppure `openupgrade.migrate()` che passa `env`), ricalcoli.
- `end-migration`: ciò che dipende da altri moduli aggiornati nello stesso giro.
- Idempotenti: rieseguiti non devono rompere nulla (`IF EXISTS`, controlli prima di scrivere).
- SQL con parametri; log di cosa è stato fatto (`_logger.info("... %s righe", cr.rowcount)`).
- Usa una libreria invece di SQL a mano: nei moduli OCA `openupgradelib` (`rename_fields`, `rename_models`, `rename_xmlids`, `update_module_names`, `logged_query`, `map_values`); la documentazione Odoo usa `odoo.upgrade.util` (pacchetto `upgrade-util` di Odoo: `rename_field`, `rename_model`, `rename_xmlid`). Scegline una per modulo.
- **Rinomina di un modulo:** nel DB `openupgrade.update_module_names(cr, [(vecchio, nuovo)])` prima del `-u`. Nel repo, se il modulo verrà poi portato con `git format-patch -- <cartella>` (metodo OCA), la storia con il vecchio nome non viene portata: OCA la riscrive con `git filter-branch` al momento della migrazione.

### Modelli sicuri

- **Campo nuovo obbligatorio:** aggiungi con default o calcolalo nel `post-migration`; `required=True` solo quando tutte le righe hanno un valore.
- **Campo stored nuovo su tabelle grandi:** crea la colonna e riempila in SQL nel `pre-migration`, così l'ORM non ricalcola milioni di record.
- **Rinomina di un campo:** `pre-migration` con `ALTER TABLE ... RENAME COLUMN` (o `openupgradelib.rename_fields`), aggiornando anche `ir_model_fields`, viste, filtri, traduzioni.
- **Rinomina di XML id:** `pre-migration` su `ir_model_data` (`rename_xmlids`), altrimenti Odoo crea un record nuovo e cancella il vecchio.
- **Dati `noupdate`:** `-u` non li aggiorna; se devono cambiare, scrivili nel `post-migration`.
- **Valori di selection cambiati:** `UPDATE` nel `pre-migration` prima che l'ORM li rifiuti.
- **Indici:** `index=True`; su tabelle enormi crea l'indice a mano `CONCURRENTLY` fuori dall'aggiornamento.
- **Cancellazioni:** mai definitive in una migrazione; prima archivia o sposta.

### Test della migrazione

- Test che carica lo script (`importlib`) e lo esegue su dati preparati nello stato vecchio (vedi `odoo-test`).
- Prova reale: copia del DB nella versione precedente del modulo → `-u my_module` → controlli.

## B. Porting del codice a una nuova versione

Procedura (OCA, *Migration to version XX.0*; Odoo, *Upgrade a customized database*):

1. **Blocca gli sviluppi** durante il porting (solo correzioni) e togli ciò che la nuova versione fa già da sola (Odoo).
2. **Porta la storia** sul branch nuovo, invece di copiare i file: `git checkout -b 18.0-mig-<modulo> origin/18.0`, poi `git format-patch --keep-subject --stdout origin/18.0..origin/17.0 -- <modulo> | git am -3 --keep` (OCA).
3. **Formattazione automatica in un commit a parte:** `pre-commit run -a`, poi `[IMP] <modulo>: pre-commit auto fixes` (OCA).
4. **Compiti della guida OCA della versione** (e di tutte le versioni intermedie). Per la 18, fra gli altri:
   - versione `18.0.1.0.0`; via la cartella `migrations` della versione precedente;
   - `tree` → `list` ovunque, ma gli XML id che contengono `tree` restano (`odoo-bin upgrade_code --script 17.5-01-tree-to-list.py`); `tree_view_ref` → `list_view_ref`;
   - `user_has_groups` → `self.env.user.has_group`; `check_access_rights`/`check_access_rule` → `check_access`; `_filter_access_rules` → `_filtered_access`; `_name_search` → `_search_display_name`; `_check_recursion` → `_has_cycle`; `group_operator` → `aggregator`;
   - `copy`/`copy_data` su più record (`copy_data` restituisce una lista); override di `search` per cambiare i risultati → `search_fetch`;
   - `<div class="oe_chatter">` → `<chatter/>`; kanban con `card`; campi invisibili aggiunti da soli alle viste (i `invisible="1"` solo per le espressioni si possono togliere);
   - `from odoo import registry` → `from odoo.modules.registry import Registry`; `/** @odoo-module **/` non più necessario; `path` sulle azioni finestra;
   - campi `company_dependent`: serve uno script di migrazione per il percorso OpenUpgrade;
   - tour: niente `extra_trigger` né `test: true`.
5. **Modulo installabile su un DB vuoto** della nuova versione, uno alla volta, senza traceback né warning; poi prova di viste, template di posta, report, azioni automatiche, compute (Odoo).
6. Test del modulo aggiornati e verdi, più test se la copertura è bassa (OCA); anche i **test standard dei moduli da cui dipende** devono passare (Odoo).
7. Pulizia: codice ridondante o commentato, funzioni ormai standard (Odoo).
8. `-u` su una copia migrata dei dati reali; rinomine tecniche (modelli, campi, XML id) con script di migrazione, altrimenti si perdono dati (Odoo).
9. Commit `[MIG] <modulo>: Migration to 18.0`; PR `[18.0][MIG] <modulo>: Migration to 18.0` (OCA).

Da **non** fare (OCA): cambiare l'anno del copyright (indica "dal") o gli autori originali.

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
| Rinominare un campo solo nel codice | Script `pre-migration` |
| Provare solo su DB vuoto | Copia dei dati reali |
| Migrazione + funzionalità nello stesso rilascio | Rilasci separati |
