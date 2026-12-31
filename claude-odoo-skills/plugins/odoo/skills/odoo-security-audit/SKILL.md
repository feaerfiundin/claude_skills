---
name: odoo-security-audit
description: "Controllo di sicurezza di moduli Odoo - ACL e regole (ir.rule), gruppi sui campi, uso di sudo, metodi chiamabili via RPC, controller (auth, csrf, input), XSS in QWeb e campi Html, SQL injection, safe_eval, allegati, portale, segreti e chiavi API, webhook, log. Usa questa skill quando l'utente chiede se un modulo Odoo è sicuro, un audit di sicurezza, vulnerabilità, permessi, accessi, o dice 'controlla la sicurezza', 'chi può vedere questo', 'è esposto'. Versione Odoo di pwp-security-audit."
---

# Controllo di sicurezza Odoo

In Odoo la sicurezza è sul server: ACL, regole e controlli nei metodi. Nascondere un campo o un pulsante nella vista non protegge nulla, perché ogni metodo pubblico e ogni campo leggibile è raggiungibile via RPC (`/web/dataset/call_kw`, XML-RPC, JSON-RPC).

**Regola:** segnala i problemi con gravità e correzione proposta. Correggi da solo solo se l'utente lo chiede; anche allora, le correzioni che cambiano chi può fare cosa vanno elencate all'utente come scelte da confermare.

## Mentalità

- Ogni input è ostile: parametri dei controller, valori RPC, contesto (`context`), dati importati, payload dei webhook.
- Il chiamante è chiunque abbia un login (anche portale), finché il codice non dimostra il contrario.
- Minimo privilegio: gruppi stretti, `sudo()` stretto, campi sensibili con `groups=`.

## Checklist

### 1. Modelli: ACL e regole
- [ ] Ogni modello (anche TransientModel, 15+) ha righe in `ir.model.access.csv` per i gruppi giusti; nessun `perm_unlink` dato con leggerezza.
- [ ] Nessuna ACL a `base.group_portal`/`base.group_public` senza regola che limiti ai record del proprietario.
- [ ] Multi-azienda: regola globale su `company_id` (`['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]`).
- [ ] Le regole di gruppo non allargano per errore una regola globale (le regole di gruppo si sommano in OR tra loro).
- [ ] Campi sensibili (segreti, costi, dati personali) con `groups="..."`.

### 2. sudo e metodi pubblici
- [ ] Ogni `sudo()` ha un motivo; il risultato non viene restituito o scritto per conto dell'utente senza controllo.
- [ ] Metodi pubblici (senza `_`) e pulsanti `type="object"`: chiunque possa leggere il record può chiamarli. Se fanno cose da amministratore → `self.env.user.has_group(...)` o `check_access(...)` (18) / `check_access_rights` + `check_access_rule` (≤17), con `AccessError`.
- [ ] Metodi interni con il prefisso `_` (non chiamabili via RPC).
- [ ] Nessuna fiducia nel `context` per decisioni di sicurezza (`self.env.context.get("skip_check")` è controllabile dal client): usa chiavi interne combinate con `self.env.su` o chiamate solo dal server.
- [ ] `with_user()` / `with_company()` usati dove si agisce per conto di altri.

### 3. Controller
- [ ] `auth="user"` di default; `auth="public"` solo per pagine pubbliche; `auth="none"` solo per endpoint tecnici (webhook) con verifica propria.
- [ ] `csrf=False` solo con un'altra autenticazione forte (firma HMAC, token bearer), mai su endpoint con sessione.
- [ ] `methods=["POST"]` per le operazioni che modificano dati.
- [ ] Input validati (tipo, lunghezza, intervalli); id da URL controllati con `browse(id).exists()` e accesso dell'utente corrente, non con `sudo()`.
- [ ] Dimensione del body limitata dove si ricevono file o payload esterni.
- [ ] Nessun open redirect (`redirect=` da parametro senza controllo).

### 4. XSS e HTML
- [ ] QWeb: `t-out` (15+) fa l'escape; `Markup(...)` solo su HTML costruito dal codice, mai su testo dell'utente. Nelle versioni con `t-raw`, `t-raw` solo su HTML sicuro.
- [ ] `fields.Html` con `sanitize=True` (default); `sanitize=False` solo per contenuti di amministratori e motivato.
- [ ] `message_post(body=...)`: testo semplice viene escapato; `Markup` solo con valori escapati (`Markup("<b>%s</b>") % value`).
- [ ] JS/OWL: niente `markup()`/`t-out` su dati non fidati, niente `innerHTML`.

### 5. Injection
- [ ] SQL: `cr.execute(query, params)` o `SQL(...)` (17+); nomi di tabelle/colonne mai da input dell'utente (usa `SQL.identifier` o liste bianche).
- [ ] Domini costruiti da input: liste bianche dei campi e degli operatori.
- [ ] `safe_eval` solo su espressioni di amministratori, con contesto minimo; mai `eval`/`exec`.
- [ ] Template di posta e rendering inline: in 15+ riservati al gruppo editor dei template; non dare il rendering QWeb libero a utenti comuni.
- [ ] Chiamate a processi esterni (`subprocess`) senza `shell=True` e senza argomenti da input.

### 6. File e allegati
- [ ] `ir.attachment` creati con `res_model`/`res_id` corretti (l'accesso segue il record) e `public=False` salvo pagine pubbliche.
- [ ] Upload: tipo e dimensione controllati sul contenuto, non solo sull'estensione.
- [ ] Nessun percorso di file costruito da input (path traversal).

### 7. Segreti
- [ ] Nessun segreto nel codice, nei dati XML, nei test (usa valori finti) o nei log.
- [ ] Chiavi API/segreti in campi con `groups="base.group_system"` o in `ir.config_parameter` (leggibili solo dagli amministratori); mai mostrati di nuovo per intero.
- [ ] Confronto di firme e token con `hmac.compare_digest`.
- [ ] Webhook in ingresso: firma HMAC sul body, timestamp con tolleranza, protezione dalle ripetizioni (id della consegna), limite di dimensione.
- [ ] Richieste in uscita: `timeout` sempre, verifica TLS attiva, URL di destinazione validati (niente SSRF verso la rete interna se l'URL arriva dall'utente).

### 8. Autenticazione e sessioni
- [ ] Nessun controllo di password fatto a mano: usa `_check_credentials` / chiavi API (`res.users.apikeys`, 14+).
- [ ] Limitazione dei tentativi di login attiva (`base.login_cooldown_after`, `base.login_cooldown_duration`).
- [ ] Moduli che toccano le sessioni: invalidazione dopo cambio password o disattivazione.

### 9. Configurazione di esercizio (se in perimetro)
- [ ] `list_db = False`, `admin_passwd` forte, `dbfilter` impostato, `proxy_mode` solo dietro proxy.
- [ ] Porta di Odoo non esposta direttamente; HTTPS sul proxy.
- [ ] Copie di prova neutralizzate (posta in uscita, cron, pagamenti, integrazioni).

### 10. Dati personali e log
- [ ] Log senza password, token, dati personali non necessari.
- [ ] Dati personali solo dove servono, con accesso limitato; esportazioni e report rispettano le ACL.

## Formato

```
## Problema: <titolo>
**Gravità:** Critica | Alta | Media | Bassa
**Categoria:** ACL/regole | sudo/RPC | controller | XSS | injection | file | segreti | autenticazione | configurazione | dati personali
**Posizione:** file:riga
**Descrizione:** cosa può fare un attaccante, con quale utente
**Correzione:** codice proposto
**Impatto della correzione:** chi perde o guadagna accesso, cosa può rompersi
```

## Verifica di una correzione

- Test con un utente del gruppo più basso che prova l'azione vietata e riceve `AccessError` (`new_test_user`, `with_user`, `assertRaises`).
- Test che l'utente autorizzato riesce ancora.
- Per i controller: `HttpCase` con `url_open` senza sessione / con sessione di un altro utente.
