---
name: odoo-conventions
description: "Convenzioni di codice e struttura dei moduli Odoo (14-18, riferimento 18) - cartelle e nomi dei file, manifest, ordine dei file dati, nomi degli XML id, ordine degli attributi e dei metodi nei modelli, ORM al posto dell'SQL, traduzioni, viste, differenze tra le versioni. Usa questa skill ogni volta che scrivi, modifichi o rivedi codice di un modulo Odoo (Python, XML, CSV, JS/OWL, SCSS), anche se l'utente non la nomina; le altre skill odoo-* la richiamano come riferimento comune."
---

# Convenzioni Odoo

Riferimento comune a tutte le skill `odoo-*`. Ogni modifica a un modulo segue anche la routine di `odoo-workflow` (commenti e test mentre scrivi, cicli di refactoring, revisione e sicurezza, documentazione, commit).

Prima di applicarlo:

1. **Versione.** Leggi `version` nel `__manifest__.py` (`18.0.x.y.z`) e scrivi il codice per quella versione: le differenze principali sono in fondo.
2. **Stile esistente.** Se il modulo o il repo seguono già uno stile coerente (OCA, core Odoo, interno), seguilo. Queste regole valgono in sua assenza o per il codice nuovo.
3. **Commenti.** Per intestazioni e commenti nel corpo usa la skill `commenti-codice` (Summary / Parameters / Return nella docstring).

## Struttura del modulo

```
my_module/
├── __init__.py              # from . import models, controllers, wizard
├── __manifest__.py
├── models/
│   ├── __init__.py
│   ├── my_model.py          # un file per modello principale
│   └── res_partner.py       # estensioni: nome del modello esteso
├── views/
│   ├── my_model_views.xml   # viste + azione del modello
│   └── menus.xml            # menu, caricato per ultimo
├── security/
│   ├── my_module_security.xml   # gruppi, categorie, regole (ir.rule)
│   └── ir.model.access.csv
├── data/                    # dati (cron, sequenze, parametri); noupdate dove serve
├── demo/
├── wizard/                  # TransientModel + loro viste
├── report/                  # azioni report + template QWeb
├── controllers/
├── static/
│   ├── description/icon.png, index.html
│   └── src/{js,xml,scss}/
├── i18n/my_module.pot, it.po ...
├── migrations/<versione>/{pre,post,end}-migrate.py
├── tests/__init__.py, common.py, test_*.py
├── readme/ (OCA)  oppure README.rst
└── CHANGELOG.md / readme/HISTORY.md
```

- Nome tecnico in `snake_case`, al singolare, con il prefisso dell'area (`sale_`, `stock_`, `hr_`) quando estende un'app.
- Un modello per file; il file prende il nome del modello (`sale.order.line` → `sale_order_line.py`).

## Manifest

```python
{
    "name": "My Module",
    "version": "18.0.1.0.0",            # <serie>.<major>.<minor>.<patch>
    "category": "Sales",
    "summary": "One line shown in Apps",
    "author": "...",
    "license": "LGPL-3",                # LGPL-3, AGPL-3, OPL-1, ...
    "depends": ["sale_management"],     # il minimo necessario, mai moduli solo "comodi"
    "data": [
        "security/my_module_security.xml",
        "security/ir.model.access.csv",
        "data/ir_cron_data.xml",
        "views/my_model_views.xml",
        "views/menus.xml",
    ],
    "assets": {"web.assets_backend": ["my_module/static/src/**/*"]},   # 15+
    "external_dependencies": {"python": ["requests"]},
    "installable": True,
}
```

- **Ordine di `data`:** gruppi → ACL → dati → viste/azioni → menu. Un file può riferire solo XML id già caricati (o di moduli in `depends`).
- **Version bump:** ogni modifica a schema, dati o viste che richiede `-u` aumenta la versione; uno script di migrazione è legato a quella versione (vedi `odoo-migrate`).
- Hook: dalla 17 `post_init_hook(env)`, fino alla 16 `post_init_hook(cr, registry)`.

## Nomi degli XML id

| Record | Nome |
|---|---|
| Vista | `<model_name>_view_<tipo>` (es. `sale_order_view_form`) |
| Vista ereditata | `<model_name>_view_<tipo>_inherit_<modulo>` |
| Azione | `<model_name>_action` (`..._action_<scopo>` se più d'una) |
| Menu | `<model_name>_menu` / `menu_<area>_root` |
| Gruppo | `group_<nome>` |
| Regola | `<model_name>_rule_<scopo>` |
| Cron | `ir_cron_<scopo>` |
| ACL (CSV) | `access_<model_name>_<gruppo>` |

Gli XML id sono un'interfaccia pubblica: rinominarli rompe i moduli che li estendono e i dati esistenti (serve una migrazione).

## Modelli Python

Ordine dentro la classe (linee guida Odoo):

1. attributi privati (`_name`, `_description`, `_inherit`, `_order`, `_rec_name`, `_check_company_auto`)
2. metodi di default
3. campi
4. metodi compute / inverse / search, nell'ordine dei campi
5. metodi di selection
6. `@api.constrains` e `@api.onchange`
7. override CRUD (`create`, `write`, `unlink`)
8. azioni (`action_*`, chiamate da pulsanti)
9. altri metodi di business (privati con `_`)

Regole:

- **Nomi:** `partner_id` (Many2one), `line_ids` (x2many), `is_`/`has_` per i booleani, `_compute_<campo>`, `_inverse_<campo>`, `_search_<campo>`, `_check_<cosa>`, `_onchange_<campo>`, `action_<cosa>`.
- **Recordset, non id:** lavora su recordset (`for record in self`), `self.ensure_one()` dove serve un solo record, `mapped`/`filtered`/`sorted` invece di cicli costruiti a mano.
- **create in batch:** `@api.model_create_multi def create(self, vals_list)`; restituisci sempre il risultato di `super()`.
- **Controlli di cancellazione:** `@api.ondelete(at_uninstall=False)` (15+) invece di sovrascrivere `unlink` per i soli controlli.
- **x2many:** `Command.create(...)`, `Command.set(ids)`, `Command.link(id)` (15+) invece delle tuple `(0, 0, …)`.
- **Compute:** `@api.depends` completo (anche i percorsi `line_ids.price`); `store=True` solo se serve per cercare, ordinare o raggruppare; assegna il valore a ogni record del ciclo, anche nel ramo "vuoto".
- **SQL diretto:** solo dove l'ORM non basta (report, aggregati massivi, lock). Parametri sempre separati (`cr.execute(query, params)`; dalla 17 `odoo.tools.SQL`), mai f-string o `%` con valori. Dopo, `flush_model`/`invalidate_model` (16+) per la cache.
- **`sudo()`:** il più tardi e il più stretto possibile (una ricerca, un campo), mai su tutto un metodo per comodità; commenta perché serve.
- **Transazioni:** mai `cr.commit()` nel codice di business; nei cron solo con motivazione esplicita e in modo idempotente.
- **Errori per l'utente:** `UserError`, `ValidationError`, `AccessError` con testi traducibili; nessun dettaglio interno (SQL, stack, segreti) nel messaggio.
- **Date:** `fields.Datetime` è UTC senza fuso; converti con il `tz` dell'utente o dell'azienda solo per mostrare o per i confini dei giorni.
- **Multi-azienda:** `_check_company_auto = True` + `check_company=True` sui Many2one; `self.env.company` / `self.env.companies`; `company_dependent=True` per valori per azienda.
- **Estensibilità:** piccoli metodi hook (`_prepare_*_vals`, `_get_*`) che altri moduli possono sovrascrivere; niente monkey patching.

## Traduzioni

- `_("Text %s", value)` (15+) oppure `_("Text %(name)s", name=value)`; dalla 18 anche `self.env._(...)`. Mai f-string o concatenazioni dentro `_()`.
- `string=` e `help=` dei campi, le viste e i dati si traducono da soli: non avvolgerli in `_()`.
- Il `.pot` si rigenera dal database con il modulo installato; i `.po` vanno nella cartella `i18n/`.

## Viste XML

- Eredita con `xpath` precisi (`//field[@name='partner_id']`), `position="after|before|inside|replace|attributes"`; evita `replace` su blocchi interi.
- 17+: `invisible="state != 'draft'"`, `readonly=`, `required=` come espressioni; `attrs` e `states` non esistono più.
- 18: `<list>` al posto di `<tree>` (anche in `view_mode`), `<chatter/>` al posto del blocco `oe_chatter`.
- Gruppi sulle viste (`groups="base.group_system"`) nascondono, non proteggono: la protezione vera è ACL + regole + `groups` sul campo.

## JavaScript / OWL

- 14-15: OWL 1 e widget legacy; 16+: OWL 2, componenti registrati nei `registry` (`fields`, `actions`, `views`, `systray`).
- Asset dichiarati in `assets` del manifest (15+); nelle versioni con l'header `/** @odoo-module **/` seguilo come i file vicini.
- Le chiamate al server passano da `orm`/`rpc` service; la sicurezza resta lato server.

## Differenze principali tra le versioni

| Tema | 14 | 15 | 16 | 17 | 18 |
|---|---|---|---|---|---|
| Asset | XML template | `assets` nel manifest | = | = | = |
| QWeb | `t-esc`/`t-raw` | `t-out` + `Markup` | = | = | = |
| OWL | 1 | 1 | 2 | 2 | 2 |
| Visibilità | `attrs`, `states` | = | = | espressioni | = |
| `name_get` | sì | sì | sì | `_compute_display_name` | = |
| Liste | `<tree>` | = | = | = | `<list>` |
| Controllo accessi | `check_access_rights` + `check_access_rule` | = | = | = | `check_access`, `has_access` |
| Gruppi utente | `groups_id` | = | = | = | `groups_id` (19: `group_ids`) |
| Prodotto stoccabile | `type="product"` | = | = | = | `is_storable=True` |
| Neutralizzare un DB | script | script | `odoo-bin neutralize` | = | = |
| Hook di init | `(cr, registry)` | = | = | `(env)` | = |

Quando non sei sicuro di un'API in una versione, cerca nel sorgente di Odoo installato (`grep -rn "def check_access" odoo/models.py`) invece di andare a memoria.

## Strumenti di qualità

- OCA: `pre-commit` con `pylint-odoo`, `ruff`, `prettier` per XML/JS; `oca-gen-addon-readme` per il README.
- Senza pre-commit: almeno `python -m py_compile`, `xmllint --noout` sui file XML e l'installazione con `-i` su un DB di prova.
