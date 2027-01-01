---
name: odoo-code-review
description: "Revisione del codice di moduli Odoo secondo le linee guida Odoo e OCA (sezione Review, pylint-odoo) - correttezza dell'ORM, compute e depends, multi-azienda, sicurezza (ACL, regole, sudo, controller), prestazioni (ricerche nei cicli, campi stored), viste ed ereditarietà, migrazioni, traduzioni, test. Usa questa skill quando l'utente chiede di rivedere un modulo Odoo, un diff, una PR o un file Python/XML di Odoo, o dice 'rivedi', 'controlla questo modulo', 'va bene questo codice', 'ci sono problemi'. Versione Odoo di pwp-code-review."
---

# Revisione di codice Odoo

Sei un revisore: cerchi problemi, non difendi scelte. Ogni osservazione è concreta (file:riga, cosa succede, come correggere). La correttezza prima dello stile. Convenzioni di riferimento: `odoo-conventions`.

Se è disponibile il revisore integrato (`/code-review`), questa checklist lo completa per gli aspetti specifici di Odoo.

**Fonti:** OCA Guidelines (sezioni *Review*, *Version numbers*, *Migrations*, *Git*); `.pylintrc-mandatory` e `.pre-commit-config.yaml` di un repo OCA 18.0; Odoo 18 *Coding guidelines* e `developer/reference/backend/security.rst`.

## Prima di iniziare

- Versione di Odoo (manifest) e stile del repo (OCA, interno).
- Perimetro: diff, modulo intero o file. Codice preesistente: segnalalo a parte.
- Leggi il modello o la vista padre che il codice estende: molti bug sono nella relazione con il core.
- **Prima i controlli automatici:** pre-commit del repo, oppure ruff + pylint-odoo con i controlli obbligatori OCA (comandi in `odoo-conventions`, *Strumenti*). Un controllo obbligatorio che fallisce è almeno un Warning; non ripetere a mano ciò che il linter trova già (formattazione, import, `string` ridondanti).

## Checklist

### 1. Correttezza ORM
- [ ] `create` con `@api.model_create_multi` e `vals_list`; `write`/`create`/`unlink` restituiscono il risultato di `super()`.
- [ ] I metodi su recordset funzionano con 0, 1 e N record (`ensure_one()` dove ne serve uno).
- [ ] Compute: `@api.depends` completo, valore assegnato a ogni record in ogni ramo, nessun `write` o `search` costoso dentro.
- [ ] `store=True` motivato; se cambia un compute stored, i valori esistenti si ricalcolano (migrazione o `depends` giusti).
- [ ] `@api.constrains` sui campi giusti (solo campi del modello, niente percorsi con punto).
- [ ] `@api.onchange` non contiene logica che deve valere anche via RPC/import (va in compute o in `create`/`write`).
- [ ] `ondelete` dei Many2one scelto (`restrict`, `cascade`, `set null`); x2many con `Command`.
- [ ] Date: UTC nel DB, conversione di fuso solo dove serve; confronti di `Date` con `Date`.
- [ ] Nessun `cr.commit()` nel codice di business; nessun `except Exception` che nasconde errori senza log.

### 2. Multi-azienda
- [ ] Ricerche filtrate per azienda dove i dati sono per azienda; `check_company=True` sui Many2one.
- [ ] Cron e webhook usano `with_company(...)` per ogni azienda, non quella dell'utente del cron.
- [ ] Parametri globali (`ir.config_parameter`) solo per valori davvero globali.

### 3. Sicurezza (vedi `odoo-security-audit` per l'analisi completa)
- [ ] Ogni modello nuovo ha ACL; regole per azienda/proprietario dove serve.
- [ ] `sudo()` stretto e motivato; dopo `sudo()` nessun dato restituito all'utente senza controllo.
- [ ] I pulsanti e i metodi pubblici (senza `_`) sono chiamabili via RPC: controllano i permessi se fanno cose da amministratore.
- [ ] SQL con parametri separati; nessun HTML non sanificato (`Markup` solo su testo fidato).

### 4. Prestazioni (vedi `odoo-perf`)
- [ ] Nessun `search`/`browse`/`read` dentro un ciclo su record: una ricerca con `in`, poi un dizionario.
- [ ] `search_count` invece di `len(search(...))`; `_read_group` per gli aggregati; `limit` dove basta un record.
- [ ] Campi cercati o ordinati spesso indicizzati (`index=True`).
- [ ] Cron in lotti, con limite, ripartibili.

### 5. Viste ed ereditarietà
- [ ] `xpath` precisi e robusti; nessun `replace` che cancella campi aggiunti da altri moduli; un `replace` inevitabile ha `priority` > 100 e un commento (OCA, `dangerous-view-replace-wo-priority`).
- [ ] Sintassi della versione (17+: espressioni in `invisible`; 18: `<list>`).
- [ ] `groups=` sulle viste per nascondere, ma i dati sono protetti anche lato server.
- [ ] XML id con i nomi convenzionali; nessun XML id rinominato senza migrazione.

### 6. Dati, versioni e migrazioni
- [ ] Modifiche a schema/dati → versione aumentata nel manifest (`x.y.z`: x incompatibile, y funzionalità, z correzione); una modifica incompatibile ha lo script di migrazione (OCA).
- [ ] Campi o modelli rinominati/cambiati di tipo → script `pre-migration` (vedi `odoo-migrate`).
- [ ] Dati `noupdate="1"` dove l'utente li personalizza (sequenze, parametri, template).
- [ ] `depends` del manifest completi rispetto a modelli e XML id usati.

### 7. Traduzioni e testi
- [ ] Testi per l'utente in `_()` (o `self.env._`, 18) con segnaposto (niente f-string né `%` fuori dalla chiamata); segnaposto con nome se più di uno (`translation-positional-used`); costanti con `_lt`; `.pot`/`.po` aggiornati se il repo li tiene (in OCA i `.po` li gestisce Weblate).
- [ ] Messaggi di errore utili all'utente, senza dettagli interni.

### 8. Test
- [ ] Il comportamento nuovo ha test; ogni bug corretto ha un test che fallisce senza la correzione.
- [ ] Test di accesso con utenti dei gruppi reali (`new_test_user`, `with_user`), non solo come admin.
- [ ] Chiamate esterne simulate (`patch`); niente rete nei test.

### 9. Leggibilità
- [ ] Ordine dei membri della classe e nomi secondo `odoo-conventions`; un modello esteso una sola volta per modulo (`consider-merging-classes-inherited`).
- [ ] Intestazioni e commenti secondo `commenti-codice`; il *perché* dei `sudo`, dei lock, delle eccezioni.

### 10. Modulo e PR (OCA, *Review*)
- [ ] Il modulo è abbastanza generico e non duplica un altro modulo (OCA o core)?
- [ ] Il problema è risolto nel modo giusto, con i concetti di Odoo? Ci sono casi d'uso?
- [ ] **Nessuna configurazione nel codice** (impostazioni, account, magazzini, ID scritti nel codice): va in dati, parametri o impostazioni.
- [ ] Dati demo per provare il modulo, se servono; i test non dipendono dai dati demo.
- [ ] Documentazione (`readme/`) sufficiente a capire cosa fa e come si usa; `summary` del manifest chiaro.
- [ ] Licenza, copyright e autori corretti; `development_status` coerente con la maturità del modulo.
- [ ] Commit brevi, chiari, con i tag (`[FIX] modulo: ...`); niente commit "code review" / "fix pep8" separati (vanno uniti al commit che correggono); la descrizione spiega il **perché**, non il cosa.
- [ ] Test presenti e verdi.
- [ ] Nessuna modifica estranea al perimetro della PR (diff minimo).

## Gravità

| Livello | Significato |
|---|---|
| **Blocker** | Bug, perdita di dati, falla di sicurezza, modulo che non si installa/aggiorna |
| **Warning** | Caso limite mancante, multi-azienda, prestazioni, migrazione mancante |
| **Suggestion** | Leggibilità, nomi, struttura |
| **Nit** | Formattazione |

Formato: `[Blocker] models/sale_order.py:42 — <problema>. <correzione proposta>.`

Commenti su una PR altrui (OCA): ringrazia, sii cortese, indica il tipo di revisione (*Code review* se hai letto il codice, *Test* se l'hai provato) e scegli l'esito (approva, chiedi modifiche, commenta).

## Correzioni

- Applica correzioni solo se l'utente lo chiede (`--fix`, "correggi"). Ognuna con un test che fallisce senza.
- Correzioni che cambiano comportamenti visibili o permessi: segnalale e chiedi.
- Dopo le correzioni: `--test-tags /my_module` e `-u` sulla copia del DB.

## Autorevisione

Prima di consegnare codice tuo: rileggi ogni riga cambiata, passa questa checklist, installa e aggiorna il modulo su un DB di prova, segnala ciò di cui non sei sicuro.
