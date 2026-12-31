---
name: odoo-test
description: "Strategia e scrittura dei test per moduli Odoo - TransactionCase, HttpCase, tour, Form, utenti di prova e permessi, tag at_install/post_install, mock delle chiamate esterne, date fisse, test JS, comando --test-tags e lettura del risultato. Usa questa skill quando l'utente chiede di scrivere o aggiungere test a un modulo Odoo, di coprire un bug con un test, di capire perché un test fallisce, o dice 'aggiungi i test', 'testa questo', 'copertura'. Versione Odoo di pwp-test."
---

# Test in Odoo

I test documentano cosa fa il modulo e permettono di cambiarlo senza paura. Si testa il **comportamento** (cosa vede l'utente, cosa c'è nel DB), non i dettagli interni.

**Database:** i test girano su un DB dedicato, creato apposta (mai una copia di produzione, mai la produzione).

## Fase 1: Cosa testare

| Sempre | Con giudizio | Raramente |
|---|---|---|
| Logica di business, calcoli, compute | Onchange (con `Form`) | Getter banali |
| Vincoli (`@api.constrains`) e messaggi d'errore | Viste che si caricano (`HttpCase`) | Comportamento del core non toccato |
| Permessi: chi può e chi no | Tour dell'interfaccia | Stile, layout |
| Multi-azienda | Prestazioni (`assertQueryCount`) | |
| Cron e chiamate esterne (simulate) | | |
| Ogni bug corretto (test di regressione) | | |
| Migrazioni dei dati (con lo script caricato a mano) | | |

## Fase 2: Struttura

```
tests/
├── __init__.py          # from . import test_sale_flow, test_access
├── common.py            # classe base con dati comuni e helper
├── test_sale_flow.py
└── test_access.py
```

`tests/__init__.py` deve importare ogni file: un file non importato non gira.

```python
from odoo.exceptions import AccessError, ValidationError
from odoo.tests import Form, TransactionCase, new_test_user, tagged


@tagged("post_install", "-at_install")
class TestSaleFlow(TransactionCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.env = cls.env(context=dict(cls.env.context, tracking_disable=True))
        cls.user = new_test_user(cls.env, "sale_user", groups="sales_team.group_sale_salesman")
        cls.partner = cls.env["res.partner"].create({"name": "Test Customer"})

    def test_confirm_creates_work_order(self):
        order = self.env["sale.order"].with_user(self.user).create({...})
        order.action_confirm()
        self.assertEqual(len(order.my_work_order_ids), 1)

    def test_salesman_cannot_recompute_all(self):
        with self.assertRaises(AccessError):
            self.env["my.model"].with_user(self.user).action_recompute_all()
```

- **TransactionCase:** ogni test in un savepoint, `setUpClass` condiviso (dalla 15; prima `SavepointCase`).
- **HttpCase:** richieste HTTP vere (`self.url_open`, `self.authenticate(login, password)`), tour (`self.start_tour("/odoo", "my_tour", login="admin")`; fino alla 16 `/web`).
- **Tag:** `post_install` + `-at_install` quando il test ha bisogno di moduli installati dopo il tuo o di tutto il registro; `at_install` (default) per test isolati.
- **Form:** `with Form(self.env["sale.order"]) as f: f.partner_id = ...` simula la vista con gli onchange.
- **Utenti:** `new_test_user(env, login, groups="a.b,c.d")`; il decoratore `@users("login", ...)` (`odoo.tests.common`) ripete un test con più utenti.
- **Log attesi:** `with mute_logger("odoo.addons.my_module.models.x"):` per errori voluti; nel README segnala i traceback attesi che restano nel log.
- **Date:** `freezegun.freeze_time("2026-03-29 01:30:00")` (disponibile in Odoo) per cambi d'ora, scadenze, cron.
- **Rete:** sempre simulata (`unittest.mock.patch("odoo.addons.my_module.models.client.requests.request")`); un test non deve mai uscire su internet.
- **Commit:** vietati nei test; se il codice fa commit, rendilo sostituibile (metodo `_commit()` disattivato nei test).
- **Query:** `with self.assertQueryCount(__system__=N):` per bloccare regressioni di prestazioni.

## Fase 3: Nomi e dati

- Metodo: `test_<cosa>_<condizione>` (`test_confirm_without_line_raises`); docstring secondo `commenti-codice`.
- Dati sintetici con nomi chiari (`self.expired_contract`, `self.other_company`), creati nei test o in `common.py`; mai dati reali o personali.
- Ogni test indipendente dagli altri; niente dipendenza dall'ordine.
- Asserzioni precise (`assertEqual(order.state, "sale")`), messaggi quando il perché non è ovvio.

## Fase 4: Quando scriverli

| Caso | Come |
|---|---|
| Funzionalità nuova | insieme al codice |
| Bug | **prima** il test che fallisce, poi la correzione |
| Refactoring | prima, sul codice attuale, poi refactoring a test verdi |
| Correzione di sicurezza | test con l'utente non autorizzato (`AccessError`) e con quello autorizzato |
| Migrazione | test che carica lo script e lo esegue su dati preparati |

Per una regressione, verifica davvero che il test **fallisca senza la correzione** (stash della correzione, lancio, ripristino).

## Fase 5: Eseguire

```bash
# installa e testa il modulo su un DB nuovo
odoo-bin -c test.conf -d test_my_module -i my_module --test-tags /my_module --stop-after-init

# solo una classe o un metodo
--test-tags /my_module:TestSaleFlow.test_confirm_creates_work_order

# su un DB esistente dopo una modifica
odoo-bin -c test.conf -d test_my_module -u my_module --test-tags /my_module --stop-after-init
```

- Sintassi dei tag: `[-][tag][/modulo][:Classe][.metodo]`, separati da virgola.
- Il risultato è nella riga `odoo.tests.result: 0 failed, 0 error(s) of N tests`; cerca anche `ERROR` e `FAIL` nel log.
- Dipendenze dei test (moduli, librerie Python) installate nel DB e nell'addons path.
- Alla fine, cancella il DB di test.

## Test JavaScript

- Fino alla 17 QUnit (`static/tests/`, bundle `web.qunit_suite_tests`); dalla 18 Hoot (`web.assets_unit_tests`). Segui il framework già usato nel modulo.
- Lanciali con un `HttpCase` che apre la suite, o dal browser (`/web/tests`).

## Copertura

Indicativa, non un obiettivo: logica e calcoli 90%+, controller e integrazioni 80%+, interfaccia per comportamenti chiave. `coverage run odoo-bin ... --test-tags /my_module` se serve misurarla.

## Checklist finale

- [ ] Ogni logica nuova ha test; ogni bug ha un test di regressione che falliva
- [ ] Permessi testati con utenti dei gruppi reali
- [ ] Nessuna chiamata di rete, nessun commit, nessun dato reale
- [ ] Tutto il modulo verde (`0 failed, 0 error(s)`), non solo i test nuovi
- [ ] Test instabili corretti o rimossi
