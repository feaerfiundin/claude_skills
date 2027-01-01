---
name: odoo-scaffold
description: "Creazione di un nuovo modulo Odoo da zero, fino a un modulo installabile, con sicurezza, viste, test e documentazione minimi. Usa questa skill quando l'utente vuole creare un modulo, un addon o un'estensione Odoo nuova, o dice 'nuovo modulo', 'crea un addon', 'scaffold', 'parti da zero', 'aggiungi un modulo al repo'. Versione Odoo di questa suite: odoo-bootstrap."
---

# Nuovo modulo Odoo

Prima le fondamenta, poi le funzionalità: un modulo si installa, ha i permessi e un test verde prima di contenere logica. Struttura, nomi e manifest sono in `odoo-conventions`.

**Fonti:** Odoo 18 `developer/reference/cli.rst` (*scaffold*), `developer/reference/backend/module.rst` (manifest), Coding guidelines (struttura); OCA `maintainer-tools/template/module` e OCA Guidelines.

## Fase 1: Chiarisci prima di scrivere

- **Versione di Odoo** e **repo** di destinazione (branch `18.0`, ecc.).
- **Dipendenze minime:** quali modelli estende o usa? (`sale_management`, `stock`, `mrp`...). Nessuna dipendenza "per comodità".
- **Nuovo modello o estensione?** Preferisci estendere (`_inherit`) un modello esistente quando il dato appartiene a esso.
- **Chi lo usa:** quali gruppi leggono, scrivono, creano, cancellano. Decidilo ora: definisce ACL e regole.
- **Licenza** e autore (nessun dato aziendale o personale in un repo pubblico).
- Se c'è già un modulo simile nel repo o nell'OCA, proponi di estendere quello (la revisione OCA chiede se il modulo duplica funzioni di altri moduli della comunità; OCA preferisce un ecosistema di moduli piccoli).
- **Nome** secondo `odoo-conventions` (prefisso del modulo principale esteso, es. `sale_...`; al singolare; niente nomi di aziende).

## Fase 2: Scheletro

```bash
odoo-bin scaffold my_module /path/to/addons     # oppure: copia del template OCA, o struttura a mano
```

Il risultato di `scaffold` (template `default`, o uno proprio con `-t`) va ripulito: togli i file vuoti, i demo inutili, i commenti di esempio, la chiave `description` del manifest. Il template OCA (`OCA/maintainer-tools/template/module`) ha già `readme/`, `hooks.py`, `wizards/`, ma parte da una versione vecchia: correggi versione, `data` e file non più usati (es. `qweb`, `templates/assets.xml` → chiave `assets`).

Checklist:
- [ ] `__init__.py` e `__manifest__.py`: versione `<serie>.1.0.0`, `name`, `summary`, `author`, `website`, `license` (Odoo: default `LGPL-3`; OCA: di solito `AGPL-3` o `LGPL-3`, la licenza di un modulo derivato resta quella originale), `category`, `depends`, `data` in ordine, `installable`; nei repo OCA anche `development_status`, `maintainers` e `images` (le guide OCA chiedono `license` e `images`; niente chiavi vuote)
- [ ] Intestazione di licenza nei file Python, se il repo la usa (OCA: `# Copyright <anno> <autore>` + `# License AGPL-3.0 or later (https://www.gnu.org/licenses/agpl).`)
- [ ] `models/` con un file per modello e `_description` su ogni modello nuovo
- [ ] `security/ir.model.access.csv`: **ogni modello nuovo ha almeno una riga** (senza, Odoo avvisa e nessuno può usarlo); TransientModel compresi (15+)
- [ ] `security/<module>_groups.xml` se servono gruppi; `security/<model>_security.xml` per le `ir.rule` (multi-azienda: regola su `company_id`)
- [ ] `views/<model>_views.xml` (form, list, search, azione) e `views/<module>_menus.xml` per ultimo
- [ ] `wizards/` per i TransientModel, `controllers/` solo se servono rotte
- [ ] `static/description/icon.png` (128×128) e, se serve, `index.html` statico
- [ ] `tests/__init__.py` + un primo `test_*.py`
- [ ] `readme/DESCRIPTION.md`, `readme/USAGE.md`, `readme/CONTRIBUTORS.md` (+ `CONFIGURE.md` se serve) e `README.rst` generato (vedi `odoo-docs`)
- [ ] `i18n/` se il modulo ha testi traducibili

## Fase 3: Primo modello minimo

```python
from odoo import api, fields, models


class MyModel(models.Model):
    _name = "my.model"
    _description = "My Model"
    _order = "name"
    _check_company_auto = True

    name = fields.Char(required=True)
    company_id = fields.Many2one("res.company", required=True, default=lambda self: self.env.company)
    partner_id = fields.Many2one("res.partner", check_company=True)
    active = fields.Boolean(default=True)
```

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_my_model_user,my.model user,model_my_model,base.group_user,1,0,0,0
access_my_model_manager,my.model manager,model_my_model,my_module.group_my_model_manager,1,1,1,1
```

## Fase 4: Installazione verificata

Su un **database di prova** (mai di produzione):

```bash
odoo-bin -c test.conf -d test_my_module -i my_module --test-tags /my_module --stop-after-init
```

- [ ] nessun `ERROR` né avviso `The models [...] have no access rules` nel log
- [ ] `0 failed, 0 error(s) of N tests`
- [ ] il menu si apre, form e lista si caricano (`?debug=assets` se qualcosa non compare)
- [ ] `-u my_module` una seconda volta va a buon fine (i dati sono idempotenti)

## Fase 5: Prima consegna

- Commit separato e piccolo: `[ADD] my_module: add module skeleton` (formato in `odoo-conventions`, *Messaggi di commit*).
- Le funzionalità arrivano dopo, una per commit, ognuna con i suoi test (`odoo-test`).
- Se il repo usa pre-commit (OCA), lancialo prima del commit; altrimenti ruff e pylint-odoo come in `odoo-conventions`, *Strumenti*.
- PR verso OCA: titolo `[18.0][ADD] my_module: <riassunto>`.

## Errori da evitare

| Errore | Invece |
|---|---|
| Copiare un modulo esistente e rinominare | Partire dallo scheletro e copiare solo ciò che serve |
| Menu nel primo file di `data` | Menu per ultimi |
| Modello senza ACL | Una riga CSV per ogni modello e gruppo |
| `depends` larghi | Solo i moduli i cui modelli/XML id sono usati |
| Logica nei controller | Logica nei modelli, i controller la chiamano |
| Nessun test perché "è solo lo scheletro" | Almeno un test di installazione e di accesso |
| Chiave `description` o README.rst scritto a mano | frammenti `readme/` e README generato |
| Dati demo usati dai test | i test creano i propri dati |
