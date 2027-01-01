---
name: odoo-security-audit
description: "Controllo di sicurezza di moduli Odoo, basato sulla documentazione ufficiale (Security in Odoo, Security Pitfalls, Multi-company Guidelines, route) e sui controlli obbligatori OCA di pylint-odoo - gruppi, ACL e regole (ir.rule, globali e di gruppo), gruppi sui campi, multi-azienda, sudo, metodi chiamabili via RPC, controller (auth, csrf, input), XSS (escape, Markup, sanitize), SQL injection e ORM aggirato, eval, accesso dinamico ai campi, allegati, portale, segreti e chiavi API, webhook, log. Usa questa skill quando l'utente chiede se un modulo Odoo è sicuro, un audit di sicurezza, vulnerabilità, permessi, accessi, o dice 'controlla la sicurezza', 'chi può vedere questo', 'è esposto'. Versione Odoo di pwp-security-audit."
---

# Controllo di sicurezza Odoo

In Odoo la sicurezza è sul server: ACL, regole e controlli nei metodi. Nascondere un campo o un pulsante nella vista non protegge nulla, perché ogni metodo pubblico e ogni campo leggibile è raggiungibile via RPC (`/web/dataset/call_kw`, XML-RPC, JSON-RPC).

**Regola:** segnala i problemi con gravità e correzione proposta. Correggi da solo solo se l'utente lo chiede; anche allora, le correzioni che cambiano chi può fare cosa vanno elencate all'utente come scelte da confermare.

**Fonti** (Odoo 18, repo `odoo/documentation`): `developer/reference/backend/security.rst` (gruppi, ACL, regole, campi, *Security Pitfalls*), `developer/howtos/company.rst` (multi-azienda), docstring di `odoo.http.route`; OCA: `.pylintrc-mandatory` dei repo OCA della versione. Regole di stile generali in `odoo-conventions`.

## Mentalità

- Ogni input è ostile: parametri dei controller, valori RPC, contesto (`context`), dati importati, payload dei webhook.
- Il chiamante è chiunque abbia un login (anche portale), finché il codice non dimostra il contrario.
- Minimo privilegio: gruppi stretti, `sudo()` stretto, campi sensibili con `groups=`.

## Primo passo: controlli automatici

Prima della lettura del codice, `pylint_odoo` con i controlli obbligatori OCA (comandi in `odoo-conventions`, *Strumenti di qualità*). Quelli legati alla sicurezza: `sql-injection`, `eval-used`, `eval-referenced`, `invalid-commit`, `external-request-timeout`, `create-user-wo-reset-password`, `dangerous-filter-wo-user`, `method-required-super`. Non sostituiscono la lettura: non vedono permessi, regole, `sudo` e controller.

## Checklist

### 1. Gruppi, ACL e regole (Security in Odoo)
- [ ] Ogni modello (anche TransientModel, 15+) ha righe in `ir.model.access.csv` per i gruppi giusti. Senza ACL che corrisponda, l'accesso è negato.
- [ ] Le ACL si **sommano** fra i gruppi di un utente: un gruppo "largo" annulla le restrizioni di uno stretto.
- [ ] Nessuna ACL con `group_id` vuoto, se non voluta: vale per **tutti gli utenti, anche portale e pubblico**.
- [ ] Nessuna ACL a `base.group_portal`/`base.group_public` senza regola che limiti ai record del proprietario; niente `perm_unlink` dato con leggerezza.
- [ ] Regole: in assenza di regole applicabili l'accesso è concesso (default-allow). Le regole **globali** (senza gruppi) si intersecano: ognuna restringe; più regole globali senza sovrapposizione tolgono ogni accesso. Le regole **di gruppo** si uniscono in OR: aggiungerne una può allargare l'accesso, mai oltre le globali.
- [ ] `perm_*` di una regola dicono a quali operazioni si **applica** la regola (non cosa concede): un'operazione non selezionata non è controllata da quella regola.
- [ ] `domain_force` usa `user`, `company_id`, `company_ids`, `time`; niente valori presi dal contesto.
- [ ] Campi sensibili (segreti, costi, dati personali) con `groups="..."`: vengono tolti dalle viste e da `fields_get`, e leggerli o scriverli esplicitamente dà errore di accesso.
- [ ] `implied_ids` dei gruppi: chi riceve un gruppo riceve anche quelli implicati.

### 2. Multi-azienda (Multi-company Guidelines)
- [ ] Regola globale per azienda su ogni modello con `company_id`: `['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]` se il record può essere condiviso, `[('company_id', 'in', company_ids)]` se appartiene a una sola azienda.
- [ ] `_check_company_auto = True` e `check_company=True` sui campi relazionali verso modelli con `company_id`: impediscono di collegare record di aziende diverse.
- [ ] `company_id` obbligatorio con default `lambda self: self.env.company`.
- [ ] Calcoli e creazioni che dipendono dall'azienda eseguiti con `with_company(record.company_id)`; compute che dipendono dall'azienda con `@api.depends_context('company')`.
- [ ] Cron e controller pubblici (che girano senza l'azienda dell'utente) impostano l'azienda esplicitamente.

### 3. sudo e metodi pubblici (Security Pitfalls)
- [ ] Ogni metodo pubblico (senza `_`) è chiamabile via RPC con **record e parametri scelti dal chiamante**; le ACL sono verificate solo nelle operazioni CRUD. Un metodo pubblico che fa cose privilegiate controlla i permessi (`self.env.user.has_group(...)`, `check_access(...)` in 18, `check_access_rights` + `check_access_rule` fino alla 17) e lo stato dei record, poi delega a un metodo `_` che usa `sudo()`.
- [ ] Rendere privato un metodo non basta: va usato bene (chi lo chiama, con quali argomenti).
- [ ] Ogni `sudo()` ha un motivo scritto; il risultato non viene restituito o scritto per conto dell'utente senza controllo.
- [ ] Nessuna fiducia nel `context` per decisioni di sicurezza: è controllabile dal client. `with_context(dict)` sostituisce tutto il contesto (pylint-odoo `context-overridden`).
- [ ] `with_user()` / `with_company()` dove si agisce per conto di altri.
- [ ] Override di `create`/`write`/`unlink` che chiamano `super()` (pylint-odoo `method-required-super`): saltarlo salta i controlli del framework.
- [ ] Utenti creati dal codice senza password fissa (pylint-odoo `create-user-wo-reset-password`).

### 4. Controller (docstring di `route`)
- [ ] `auth`: `user` (sessione, permessi dell'utente), `bearer` (18: token API nell'header `Authorization`, altrimenti sessione), `public` (utente pubblico condiviso se non autenticato), `none` (senza database né utente: solo endpoint tecnici, con verifica propria).
- [ ] CSRF: attivo di default per `type="http"`, spento per `type="json"`. `csrf=False` su `http` solo con un'altra autenticazione forte (firma HMAC, token), mai su endpoint con sessione che modificano dati.
- [ ] `methods=["POST"]` per le operazioni che modificano dati (senza `methods` sono ammessi tutti i verbi); `cors` solo se serve e con origine precisa.
- [ ] Override di una rotta: rimettere `@route()`, altrimenti la rotta sparisce; gli argomenti del nuovo decoratore sostituiscono quelli vecchi (es. `auth`).
- [ ] Input validati (tipo, lunghezza, intervalli); id da URL controllati con `browse(id).exists()` e con l'accesso dell'utente corrente, non con `sudo()`.
- [ ] Dimensione del body limitata dove si ricevono file o payload esterni; limite ai tentativi dove si provano codici o PIN.
- [ ] Nessun open redirect (`redirect=` da parametro senza controllo).

### 5. XSS: escape e sanitize (Security Pitfalls)
- [ ] QWeb: `t-out` (15+) / `t-esc` fanno l'escape; niente `t-raw` (o `t-out` su `Markup`) con contenuto che contiene dati, anche se oggi "è sicuro": al prossimo cambiamento non lo sarà più. Separare testo e struttura nel template.
- [ ] `Markup` solo su stringhe letterali con i dati inseriti dopo: `Markup("<b>%s</b>") % value` o `.format(...)`. Errori da cercare: `Markup(f"...")`, `Markup("..." % value)`, un `Markup` inserito in una `str` (`"Click %s" % link` perde la protezione: usa `escape("Click %s") % link`).
- [ ] Traduzioni con HTML: `Markup("<p>%s</p>") % _("...")` o `_("... %s", Markup(...) % value)`.
- [ ] **Escape** sempre quando si mescolano dati e codice (HTML, espressioni valutate); **sanitize** (`html_sanitize`, `fields.Html(sanitize=True)`) solo per codice HTML non fidato, e dopo l'escape dei dati testuali. `sanitize=False` solo per contenuti di amministratori, motivato.
- [ ] `message_post(body=...)`: il testo semplice viene escapato; `Markup` solo con valori inseriti come sopra.
- [ ] JS/OWL: niente `markup()` su dati non fidati, niente `innerHTML`.

### 6. Injection, ORM aggirato, eval (Security Pitfalls)
- [ ] SQL solo con parametri separati (`cr.execute(query, params)`, 17+ `SQL(...)`): mai `+` o `%` sulla stringa della query; nomi di tabelle o colonne mai da input (liste bianche o `SQL.identifier`).
- [ ] SQL diretto solo dove l'ORM non basta: con il cursore si saltano permessi, regole, `active`, traduzioni e invalidazione della cache.
- [ ] Niente `eval`; `safe_eval` solo su espressioni di utenti privilegiati (rompe la barriera fra dati e codice); per leggere dati `ast.literal_eval`, `json.loads`, `int()`/`float()`.
- [ ] Accesso dinamico ai campi con `record[field_name]`, non `getattr` (che espone anche attributi e metodi privati), e con il nome del campo verificato (lista bianca o `field_name in record._fields`).
- [ ] Domini costruiti da input: liste bianche dei campi e degli operatori.
- [ ] Template di posta e rendering inline: in 15+ riservati al gruppo editor dei template.
- [ ] `subprocess` senza `shell=True` e senza argomenti da input.

### 7. File e allegati
- [ ] `ir.attachment` creati con `res_model`/`res_id` corretti (l'accesso segue il record) e `public=False` salvo pagine pubbliche.
- [ ] Upload: tipo e dimensione controllati sul contenuto, non solo sull'estensione.
- [ ] Nessun percorso di file costruito da input (path traversal).

### 8. Segreti e integrazioni
- [ ] Nessun segreto nel codice, nei dati XML, nei test (valori finti) o nei log.
- [ ] Chiavi API e segreti in campi con `groups="base.group_system"` o in `ir.config_parameter`; mai mostrati di nuovo per intero.
- [ ] Confronto di firme e token con `hmac.compare_digest` (o `odoo.tools.consteq`).
- [ ] Webhook in ingresso: firma HMAC sul body, timestamp con tolleranza, protezione dalle ripetizioni, limite di dimensione.
- [ ] Richieste in uscita: `timeout` sempre (pylint-odoo `external-request-timeout`), verifica TLS, URL validati (niente SSRF verso la rete interna se l'URL arriva dall'utente).

### 9. Autenticazione e sessioni
- [ ] Nessun controllo di password fatto a mano: `_check_credentials`, chiavi API (`res.users.apikeys`, 14+), `auth="bearer"` (18).
- [ ] Limitazione dei tentativi di login attiva (`base.login_cooldown_after`, `base.login_cooldown_duration`).
- [ ] Moduli che toccano le sessioni: invalidazione dopo cambio password o disattivazione.

### 10. Configurazione di esercizio (se in perimetro; vedi `odoo-deploy`)
- [ ] `list_db = False`, `admin_passwd` forte, `dbfilter` impostato, `proxy_mode` solo dietro proxy.
- [ ] Porta di Odoo non esposta direttamente; HTTPS sul proxy.
- [ ] Copie di prova neutralizzate (posta in uscita, cron, pagamenti, integrazioni).

### 11. Dati personali e log
- [ ] Log senza password, token, dati personali non necessari.
- [ ] Dati personali solo dove servono, con accesso limitato; esportazioni e report rispettano le ACL.

## Formato

```
## Problema: <titolo>
**Gravità:** Critica | Alta | Media | Bassa
**Categoria:** ACL/regole | multi-azienda | sudo/RPC | controller | XSS | injection | file | segreti | autenticazione | configurazione | dati personali
**Posizione:** file:riga
**Descrizione:** cosa può fare un attaccante, con quale utente
**Correzione:** codice proposto
**Impatto della correzione:** chi perde o guadagna accesso, cosa può rompersi
```

## Verifica di una correzione

- Test con un utente del gruppo **più basso possibile** (OCA) che prova l'azione vietata e riceve `AccessError` (`new_test_user`, `with_user` o `@users`, `assertRaises`).
- Attenzione ai falsi negativi: un record creato in `setUpClass` conserva utente e `sudo` di quando è stato creato; nel test usa `record.with_env(self.env)` o `record.with_user(user)`, altrimenti il test non prova il permesso (OCA).
- Test che l'utente autorizzato riesce ancora.
- Per i controller: `HttpCase` con `url_open` senza sessione, con la sessione di un altro utente, e con il metodo HTTP sbagliato.
- `pylint_odoo` con i controlli obbligatori pulito sul codice toccato.
