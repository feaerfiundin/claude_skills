---
name: odoo-conventions
description: "Convenzioni di codice e struttura dei moduli Odoo (14-18, riferimento 18), ricavate dalle Coding guidelines e Git guidelines ufficiali di Odoo e dalle OCA Guidelines - nomi dei moduli e dei file, manifest e versioni, XML (formato, XML id, ereditarietà), Python (import, idiomi, nomi, ordine dei membri, SQL, transazioni, traduzioni, contesto, estensibilità), JS e SCSS, test, messaggi di commit, strumenti (pre-commit, ruff, pylint-odoo). Usa questa skill ogni volta che scrivi, modifichi o rivedi codice di un modulo Odoo (Python, XML, CSV, JS/OWL, SCSS), anche se l'utente non la nomina; le altre skill odoo-* la richiamano come riferimento comune."
---

# Convenzioni Odoo

Riferimento comune a tutte le skill `odoo-*`. Ogni modifica a un modulo segue anche la routine di `odoo-workflow`.

**Fonti** (da rileggere quando una regola è in dubbio, invece di andare a memoria):
- Odoo, *Coding guidelines* e *Git guidelines*: `odoo/documentation`, branch della versione, `content/contributing/development/coding_guidelines.rst` e `git_guidelines.rst`; *Security Pitfalls* in `content/developer/reference/backend/security.rst`.
- OCA, *OCA Guidelines*: `OCA/odoo-community.org`, `website/Contribution/CONTRIBUTING.rst`; template del modulo in `OCA/maintainer-tools/template/module`; controlli automatici in `.pre-commit-config.yaml` e `.pylintrc-mandatory` di un repo OCA della versione (es. `OCA/server-tools`, branch `18.0`).

Nel testo: **(O)** = Odoo, **(OCA)** = OCA, **(noi)** = scelta nostra dove le guide tacciono o divergono. Dove Odoo e OCA divergono, per i moduli pubblici seguiamo OCA.

## Prima di applicarle

1. **Versione:** leggi `version` nel manifest e scrivi per quella versione (differenze in fondo).
2. **Codice esistente (O):** in un modulo già rilasciato lo stile del file esistente prevale; **non modificare file esistenti solo per applicare queste regole**, per tenere il diff minimo e la storia delle righe. Applicale al codice nuovo o modificato. Se un file va ristrutturato (es. diviso, vedi `odoo-refactor`), prima un commit che **sposta** soltanto (`[MOV]`), poi le modifiche.
3. **Commenti:** intestazioni e commenti secondo `commenti-codice` (Summary / Parameters / Return). Le docstring spiegano lo scopo, non riassumono il codice; commenti semplici sulle parti non ovvie; troppi commenti indicano codice da rifattorizzare (OCA). Nei repo pubblici nomi e commenti in inglese (OCA); i testi per l'utente passano dalle traduzioni.

## Nome del modulo (OCA)

- Al singolare (o `multi`), salvo nomi di moduli o oggetti Odoo già plurali.
- Prefisso del modulo esteso (`mail_forward`); combinando un modulo Odoo con uno OCA, prima quello Odoo (`crm_partner_firstname`); `base_` per i moduli che servono da base ad altri; `l10n_CC_` per le localizzazioni.
- Odoo consiglia ai moduli della comunità un prefisso con il nome dell'azienda; **(noi)** nei repo pubblici niente nome dell'azienda (regola OCA sul branding).

## Struttura e nomi dei file

```
my_module/
├── __init__.py, __manifest__.py
├── hooks.py                     # pre_init/post_init/uninstall/post_load (OCA)
├── controllers/<my_module>.py   # (O); main.py se è uno solo (OCA); <modulo_ereditato>.py se estende un controller
├── data/<model>_data.xml        demo/<model>_demo.xml
├── i18n/my_module.pot, it.po
├── migrations/18.0.x.y.z/pre-migration.py, post-migration.py
├── models/<main_model>.py, <inherited_model>.py
├── readme/DESCRIPTION.md, USAGE.md, CONFIGURE.md, ...   # README.rst generato (OCA)
├── report/ (O) | reports/ (OCA)  <model>_reports.xml, <model>_templates.xml
├── security/ir.model.access.csv, <module>_groups.xml (O), <model>_security.xml
├── static/description/icon.png, index.html
├── static/src/js|xml|scss/ , static/lib/<libreria>/ , static/tests/
├── tests/__init__.py, test_*.py
├── views/<model>_views.xml, <model>_templates.xml, <module>_menus.xml (O)
└── wizard/ (O) | wizards/ (OCA)  <transient>.py, <transient>_views.xml
```

- **Modelli:** un file per modello principale, con i modelli che gli appartengono (es. `sale.order.line` in `sale_order.py`, OCA/O); **ogni modello ereditato nel suo file** (O). Stessa divisione per `views/`, `data/`, `demo/`.
- Uno stesso modello si estende **una sola volta per modulo**: due o più classi con `_inherit = "x"` senza `_name` nello stesso modulo violano il controllo obbligatorio OCA `consider-merging-classes-inherited` (pylint-odoo). Un modello troppo lungo si divide in mixin (`models.AbstractModel`, uno per funzione) ereditati dal modello, o in funzioni di supporto (vedi `odoo-refactor`).
- **JS/SCSS/XML statici (O):** un file per componente, con nome significativo; template e stili dello stesso componente con lo stesso nome.
- Nomi dei file solo `[a-z0-9_]`; permessi 755 per le cartelle e 644 per i file (O, OCA).
- Niente risorse esterne (immagini, librerie da URL): copiale nel modulo (O, OCA); mai librerie JS minificate (O, OCA).
- **(noi)** File entro 500-550 righe e una funzione del software per file: vedi `odoo-refactor`.

## Manifest e versioni

```python
{
    "name": "My Module",
    "summary": "One line shown in Apps",
    "version": "18.0.1.0.0",
    "category": "Sales",
    "author": "My Name",                       # OCA: "..., Odoo Community Association (OCA)" solo nei repo OCA
    "website": "https://github.com/<org>/<repo>",
    "license": "LGPL-3",
    "development_status": "Beta",              # OCA: Alpha, Beta, Production/Stable, Mature
    "maintainers": ["github-user"],            # OCA
    "depends": ["sale_management"],
    "external_dependencies": {"python": ["requests"]},
    "data": [
        "security/my_module_groups.xml",
        "security/ir.model.access.csv",
        "security/my_model_security.xml",
        "data/my_model_data.xml",
        "views/my_model_views.xml",
        "views/my_module_menus.xml",
    ],
    "assets": {"web.assets_backend": ["my_module/static/src/**/*"]},
    "installable": True,
}
```

- Niente chiavi vuote; `license` e `images` presenti (OCA, sezione *Modules*; pylint-odoo non controlla `images`). `depends` minimi.
- Niente chiave `description`: la descrizione sta in `readme/` (pylint-odoo `manifest-deprecated-key`, obbligatorio in OCA).
- **Versione (OCA):** `<serie>.x.y.z` con x = modifiche importanti a modello dati o viste, che possono richiedere migrazione; y = funzionalità compatibili (serve `-u`); z = correzioni (basta il riavvio). Una modifica incompatibile richiede uno **script di migrazione** (vedi `odoo-migrate`).
- **Dipendenze Python (OCA):** mai versioni esatte; un limite inferiore solo se serve una funzione recente; un limite superiore solo in via eccezionale. Spiegale nella sezione *Installazione* del README.
- Ordine di `data` **(noi)**: gruppi → ACL → regole → dati → viste/azioni → menu; un file riferisce solo XML id già caricati.
- Hook nel file `hooks.py` e importati in `__init__.py` (OCA); dalla 17 `post_init_hook(env)`, fino alla 16 `(cr, registry)`; monkey patch solo in `post_load` (OCA).

## XML

**Formato (O, OCA):**
- Indentazione di 4 spazi; `id` prima di `model`; nei `field` prima `name`, poi il valore (contenuto o `eval`), poi gli altri attributi per importanza.
- Record raggruppati per modello (salvo dipendenze tra azioni, menu e viste).
- `<odoo>` come radice; `<odoo noupdate="1">` se il file contiene solo dati non aggiornabili; `<data noupdate="1">` solo se il file li mescola.
- `<menuitem>` e `<template>` sono preferiti al `<record>` equivalente (O).
- Negli XML id del proprio modulo niente prefisso del modulo (`id="view_id"`, non `id="my_module.view_id"`) (OCA; controllato da pylint-odoo).
- `ir.filters` con `user_id` esplicito (OCA). XML id dei dati demo con il suffisso `_demo` (OCA).

**XML id (O, OCA):**

| Record | Nome |
|---|---|
| Vista | `<model_name>_view_<tipo>` (tipo: `form`, `list`, `kanban`, `search`, ...) |
| Azione | `<model_name>_action`; altre `<model_name>_action_<dettaglio>`; azioni finestra di una vista `<model_name>_action_view_<tipo>` (O) |
| Menu | `<model_name>_menu`; sottomenu `<model_name>_menu_<cosa>` (O) |
| Gruppo | `<module_name>_group_<nome>` (O) — OCA: `<model_name>_group_<nome>` |
| Regola | `<model_name>_rule_<gruppo>` (`user`, `public`, `company`, ...) |
| Dato | `<model_name>_<nome>` (OCA) |
| Cron **(noi)** | `ir_cron_<scopo>` |
| ACL (CSV) **(noi, uso del core)** | `access_<model_name>_<gruppo>` |

- Il campo `name` di una vista è l'XML id con i punti al posto dei `_` (`model.name.view.form`); le azioni hanno un nome vero, perché è mostrato (O).
- **Vista ereditata:** **stesso XML id della vista originale** (il prefisso del modulo evita i conflitti) e `name` con il suffisso `.inherit.<modulo>` (O, OCA). Una nuova vista `mode="primary"` non ha il suffisso `inherit` (O). Un modulo estende una vista una sola volta (OCA).
- `position="replace"` sconsigliato; se indispensabile, commento che spiega perché e `priority` > 100 (OCA; pylint-odoo `dangerous-view-replace-wo-priority`). Per nascondere un elemento usa `invisible="1"`.
- 17+: `invisible`/`readonly`/`required` come espressioni (niente `attrs`/`states`); 18: `<list>` al posto di `<tree>`, `<chatter/>`.
- `groups=` sulle viste nasconde, non protegge: la protezione è ACL + regole + controlli nei metodi.
- Gli XML id sono un'interfaccia pubblica: rinominarli richiede una migrazione.

## Python

**Stile e import:**
- PEP8 e PyFlakes; in `__init__.py` è ammesso F401 (OCA). Odoo tollera E501, E301, E302. Nei repo OCA lo stile è applicato da `ruff` e `ruff-format`.
- Ordine degli import, ognuno in ordine alfabetico (OCA): 1) libreria standard 2) librerie esterne note 3) `odoo` 4) `odoo.addons.*` (di rado) 5) import locali **relativi** (`from . import utils`) 6) librerie esterne facoltative in `try/except ImportError` con log di debug. Odoo usa gli stessi gruppi 1, 3, 4.
- Una chiamata, un dizionario o una lista su più righe vanno a capo dopo il simbolo di apertura, con un elemento per riga e la virgola anche dopo l'ultimo (OCA).
- Argomenti non ovvi passati per nome (OCA).

**Idiomi (O, OCA):**
- Leggibilità prima della concisione. Comprensioni, `map`/`filter`/`sum`; sui recordset `filtered`, `mapped`, `sorted`.
- `dict.get('k')` (non `get('k', None)`); `if collection:` (non `len(...)`); iterare su `dict`/`dict.items()`; `setdefault`; dizionari creati con i valori; più punti di uscita se il codice è più semplice; niente variabili temporanee inutili.
- Niente generatori o decoratori propri: solo quelli dell'API di Odoo (O).
- `%` invece di `.format()`, con `%(nome)s` se i valori sono più d'uno (O, OCA).
- `except: pass` vietato: se l'eccezione è innocua, scrivilo in un log di debug con il perché (OCA; pylint-odoo `except-pass`).
- Eccezioni da `odoo.exceptions` (`UserError`, `ValidationError`, `AccessError`, ...), con testi traducibili e senza dettagli interni.

**Nomi (O, OCA):**
- Classi in PascalCase; costanti e globali in MAIUSCOLO; variabili in snake_case, con nomi significativi (una lettera solo in lambda e indici).
- `_id`/`_ids` solo per id o liste di id: una variabile che contiene un record si chiama `partner`, non `partner_id`. Campi Many2one con `_id`, x2many con `_ids`.
- Variabile di un modello: Odoo usa `Partner = self.env['res.partner']`, OCA sconsiglia il CamelCase (`res_partner = ...`); seguiamo OCA.
- Modelli: nome al singolare con i punti, prefissato dal modulo; wizard `<modello_base>.<azione>` senza la parola *wizard*; modelli di report `<modello_base>.report.<azione>` (O).
- Metodi: `_default_<campo>`, `_compute_<campo>`, `_inverse_<campo>`, `_search_<campo>`, `_selection_<campo>`, `_onchange_<campo>`, `_check_<vincolo>`, `action_<cosa>` con `self.ensure_one()` se lavora su un solo record.
- Chiavi di contesto nuove prefissate con il nome del modulo (es. `mail_notrack`) (O).

**Campi (OCA):**
- Niente `string=` se coincide con quello generato dal nome del campo (pylint-odoo `attribute-string-redundant`).
- Default con una lambda che chiama un metodo (`default=lambda self: self._default_x()`), così il metodo si può ereditare.

**Ordine dei membri della classe:**

| Odoo | OCA |
|---|---|
| 1. attributi privati (`_name`, `_description`, `_inherit`, `_sql_constraints`, ...) | 1. attributi privati |
| 2. metodi di default e `default_get` | 2. campi |
| 3. campi | 3. `_sql_constraints` |
| 4. compute, inverse, search, nell'ordine dei campi | 4. metodi di default |
| 5. metodi di selection | 5. compute e search, nell'ordine dei campi |
| 6. `@api.constrains` e `@api.onchange` | 6. `@api.constrains` e `@api.onchange` |
| 7. override CRUD | 7. override CRUD |
| 8. azioni | 8. azioni |
| 9. altri metodi di business | 9. altri metodi di business |

Con i default in lambda (regola OCA) i metodi di default possono stare dopo i campi: **(noi)** seguiamo l'ordine OCA; in un file esistente si mantiene quello che c'è.

**ORM, SQL, transazioni (O, OCA):**
- Non aggirare l'ORM con il cursore quando l'ORM basta: si perdono traduzioni, invalidazione della cache, `active`, permessi.
- SQL solo con parametri separati (`cr.execute(query, params)`; 17+ `odoo.tools.SQL`), mai `+` o `%` sulla stringa della query. Dopo SQL diretto `flush_model`/`invalidate_model` (16+).
- **Mai `cr.commit()`**, salvo con un cursore aperto da te, gestendo rollback e chiusura; ogni `commit` fuori dal framework ha un commento che spiega perché è necessario e corretto. Non serve in `_auto_init`, nei report, nei TransientModel. Per isolare una parte che può fallire usa `with cr.savepoint():`.
- `create` con `@api.model_create_multi`; i CRUD restituiscono il risultato di `super()`; controlli di cancellazione con `@api.ondelete(at_uninstall=False)` (15+); x2many con `Command` (15+).
- Compute: `@api.depends` completo, valore assegnato a ogni record; `store=True` solo se serve cercare, ordinare o raggruppare.
- Multi-azienda: `_check_company_auto = True` e `check_company=True` sui Many2one; `self.env.company(ies)`.

**Pensa all'estensione (O):**
- Metodi piccoli, una responsabilità ciascuno; dividi un metodo appena ne ha più di una.
- Niente logica di business cablata: esponi dominio e criteri in metodi sovrascrivibili (`self.search(self._get_partner_domain())`), bilanciando con la leggibilità. Vale anche per classi, file e moduli.
- Contesto: `with_context(key=value)` o `with_context(**ctx)`; `with_context(ctx_dict)` sostituisce tutto il contesto (pylint-odoo `context-overridden`). Attenzione alla propagazione delle chiavi `default_*` ai record figli.

**Traduzioni (O):**
- `_()` (18: `self.env._`) solo su stringhe letterali: `_('Record %s cannot be modified!', record)` o con nomi `_('... %(title)s ...', title=value)`. Mai formattare dentro o fuori la chiamata (`_('...' % x)`, `_('...') % x`), mai concatenare.
- Non tradurre valori di campi con `_()`: si usa `translate=True` sul campo. `string`, `help`, viste e dati si traducono da soli.
- Testi semplici per i traduttori, con pochi caratteri speciali.

**Sicurezza (O, *Security Pitfalls*; dettagli in `odoo-security-audit`):**
- Ogni metodo pubblico (senza `_`) è chiamabile via RPC con record e parametri scelti dal chiamante; le ACL sono controllate solo nelle operazioni CRUD: i metodi pubblici controllano i permessi, la logica privilegiata sta in metodi `_`.
- Niente `t-raw`/`Markup` su contenuto non fidato; `Markup("<b>%s</b>") % value`, mai `Markup(f"...")` o `Markup("..." % value)`. Escape sempre quando si mescolano testo e codice; sanitizzare serve solo per codice non fidato e non sostituisce l'escape.
- Niente `eval`; `safe_eval` solo per utenti privilegiati; per leggere dati `ast.literal_eval`, `json.loads`, `int()`.
- Campi dinamici con `record[field_name]`, non `getattr`, e con il nome del campo verificato.

## JavaScript e SCSS

- `'use strict';` raccomandato in tutti i file JS (O, OCA; nei moduli nativi lo aggiunge anche la trasformazione del server); un linter (OCA: ESLint con la loro configurazione; nei repo OCA anche `prettier`); classi in PascalCase; niente librerie minificate.
- Cartelle (O): `static/lib/<lib>/`, `static/src/{js,xml,scss,css}`, `static/src/js/tours/` per i tutorial, `static/tests/` e `static/tests/tours/` per i test.
- 15+: asset nel manifest; 16+: OWL 2 e `registry`; le chiamate al server passano dai servizi `orm`/`rpc`.
- **Moduli JS (O, *JavaScript modules*):** moduli nativi con `import`/`export`; i file in `static/src` e `static/tests` diventano moduli Odoo di nome `@<modulo>/<percorso>` (import da altri moduli: `import { x } from "@web/core/..."`). Fino alla 17 serve `/** @odoo-module **/` in prima riga; nella 18 non serve più (OCA, guida di migrazione 18.0); `/** @odoo-module ignore **/` esclude un file; `alias=` solo per compatibilità con i nomi vecchi.
- **Asset (O, *Assets*):** bundle più usati `web.assets_backend`, `web.assets_frontend`, `web.assets_tests` (tour), `web.assets_unit_tests` (Hoot, 18) o `web.qunit_suite_tests` (QUnit); di solito basta aggiungere i file (`append`, anche con glob `my_module/static/src/**/*`); `prepend`, `before`, `after`, `include`, `remove`, `replace` solo se serve, e il file di riferimento deve essere già nel bundle; i record `ir.asset` solo per asset che cambiano a runtime.
- SCSS/CSS (O): classi prefissate `o_<module_name>` e niente selettori per id (anche OCA); 4 spazi, righe entro 80 caratteri, una dichiarazione per riga; proprietà ordinate "dall'esterno verso l'interno", da `position` alle regole decorative (`font`, `filter`), con le variabili locali e CSS in cima; variabili SCSS `$o-[root]-[elemento]-[proprietà]-[modificatore]`, locali `$-nome`, mixin `o-nome`; variabili CSS solo per adattamenti legati al DOM, non su `:root`. OCA aggiunge: classi in snake_case e classi Bootstrap native dove bastano.

## Test (OCA; dettagli in `odoo-test`)

- Ogni correzione ha un test che fallisce senza la correzione; i moduli nuovi provano tutte le funzioni.
- Test con i **permessi più bassi possibili** (`new_test_user`, `users`); un record salvato nella classe conserva `env`, utente e `sudo` di quando è stato creato: usa `record.with_env(self.env)`.
- `subTest` (e i decoratori che lo usano, come `users`) non azzerano transazione e cache tra un caso e l'altro.
- Date fisse con `freezegun` (`@freeze_time`), non `datetime.now()`.
- Servizi esterni simulati (`patch`, `self.patch`, `classPatch`); i test che li contattano davvero hanno i tag `-standard` ed `external`.
- Dati creati nei test, non presi dai dati demo.

## Messaggi di commit (O, OCA)

```
[TAG] module: short imperative summary (about 50 chars)

Why the change is needed: the purpose, then the technical choices if any.
The what is in the diff. Lines within 80 chars.

Fixes #123
```

- Tag: `[FIX]` correzione, `[IMP]` miglioramento, `[ADD]` modulo nuovo, `[REF]` riscrittura importante, `[REM]` rimozione, `[MOV]` spostamento con `git mv` senza cambiare il contenuto, `[REV]` revert, `[REL]` rilascio, `[I18N]` traduzioni, `[PERF]` prestazioni, `[CLN]` pulizia, `[LINT]` passata di linter, `[MERGE]`; OCA aggiunge `[MIG]` per il porting a una nuova versione.
- Dopo il tag il **nome tecnico** del modulo (più moduli: elencali o `various`); un commit per modulo quando possibile.
- Titolo che completa la frase "if applied, this commit will ..." (O); in inglese, all'imperativo presente (OCA); niente titoli come "bugfix" o "improvements".
- Un commit per modifica logica; niente commit "fix pep8" o "code review" che correggono commit ancora da pubblicare (OCA).
- Il documento OCA contiene ancora una riga più vecchia ("summary without prefixing"), ma la sezione successiva richiede i tag di Odoo, e i repo OCA li usano nei commit (`[FIX] session_db: ...`); i titoli delle PR aggiungono la versione (`[18.0][MIG] modulo`).

## Strumenti di qualità

Configurazione dei repo OCA 18.0 (`.pre-commit-config.yaml`): `oca-checks-odoo-module` e `oca-checks-po` (odoo-pre-commit-hooks), `oca-gen-addon-readme`, `prettier` (XML, JS), `eslint`, `pre-commit-hooks` (spazi finali, fine file, `debug-statements`, `check-xml`, conflitti di merge), `ruff` + `ruff-format`, `pylint_odoo` con i controlli facoltativi (`.pylintrc`, non bloccanti) e quelli obbligatori (`.pylintrc-mandatory`, bloccanti: fra gli altri `sql-injection`, `invalid-commit`, `except-pass`, `translation-required`, `translation-positional-used`, `external-request-timeout`, `dangerous-view-replace-wo-priority`, `manifest-required-author`, `attribute-string-redundant`, `missing-return`, `method-required-super`).

Se il repo non ha `pre-commit`, gli stessi controlli a mano (verificati su Odoo 18 con `pylint-odoo` 9.1.3 e `ruff` 0.6.8, le versioni fissate da OCA 18.0):

```bash
# una volta: strumenti in una cartella a parte e configurazioni di un repo OCA della versione
python -m pip install --target /tmp/lint "pylint-odoo==9.1.3" "ruff==0.6.8"
curl -sfLO https://raw.githubusercontent.com/OCA/server-tools/18.0/.ruff.toml
curl -sfLO https://raw.githubusercontent.com/OCA/server-tools/18.0/.pylintrc-mandatory
CHECKS=$(sed -n '/^enable=/,/^$/p' .pylintrc-mandatory | sed 's/enable=//' | tr -d ' \n' | sed 's/,$//')

/tmp/lint/bin/ruff check --no-fix --config .ruff.toml my_module
/tmp/lint/bin/ruff format --check --config .ruff.toml my_module
PYTHONPATH=/tmp/lint python -m pylint --load-plugins=pylint_odoo --disable=all \
    --enable="$CHECKS" --valid-odoo-versions=18.0 \
    --manifest-required-authors="<autore del manifest>" my_module
```

- Fuori da OCA `--manifest-required-authors` indica l'autore usato nei manifest, altrimenti `manifest-required-author` segnala ogni modulo.
- `ruff format` va applicato ai file nuovi; su un modulo già rilasciato non riformattare tutto in un colpo (regola Odoo sul diff minimo), o fallo in un commit `[LINT]` a parte, concordato.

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
| Traduzioni | `_("...%s", x)` | = | = | = | anche `self.env._` |
| Prodotto stoccabile | `type="product"` | = | = | = | `is_storable=True` |
| Neutralizzare un DB | script | script | `odoo-bin neutralize` | = | = |
| Hook di init | `(cr, registry)` | = | = | `(env)` | = |

Quando non sei sicuro di un'API in una versione, cerca nel sorgente di Odoo installato (`grep -rn "def check_access" odoo/models.py`) invece di andare a memoria.
