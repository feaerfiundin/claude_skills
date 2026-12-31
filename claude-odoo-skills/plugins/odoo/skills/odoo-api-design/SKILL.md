---
name: odoo-api-design
description: "Progettazione di API e integrazioni Odoo - controller HTTP (type, auth, csrf, metodi, risposte JSON ed errori), API esterne XML-RPC/JSON-RPC con chiavi API, webhook in ingresso (firma, ripetizioni, coda), client verso servizi esterni (timeout, errori, segreti, multi-azienda), versionamento e validazione. Usa questa skill quando l'utente costruisce o rivede un endpoint, un controller, un webhook o un'integrazione tra Odoo e un altro sistema, o dice 'esponi un'API', 'collega Odoo a', 'ricevi dati da', 'chiama un servizio esterno'. Versione Odoo di pwp-api-design."
---

# API e integrazioni in Odoo

Coerenza e prevedibilità prima di tutto. La logica resta nei **modelli**; controller e client sono sottili: validano, chiamano un metodo del modello, traducono il risultato.

## Scegli il canale

| Esigenza | Canale |
|---|---|
| Un sistema esterno legge/scrive record Odoo | API esterna esistente (XML-RPC `/xmlrpc/2/object`, JSON-RPC `/jsonrpc`; nelle versioni più recenti anche l'API JSON con chiavi API) con un **utente tecnico** e una **chiave API** (`res.users.apikeys`, 14+) e gruppi minimi |
| Un'operazione di business con regole proprie | controller dedicato che chiama un metodo del modello |
| Un sistema esterno notifica eventi | webhook in ingresso: controller + firma + coda |
| Odoo chiama un servizio esterno | modello client (`AbstractModel`) + cron/code per gli invii |

Preferisci l'API esistente quando basta: un controller in più è codice da mantenere e proteggere.

## Controller

```python
from odoo import http
from odoo.http import request


class MyApi(http.Controller):

    @http.route("/my_module/v1/orders", type="http", auth="bearer", methods=["POST"], csrf=False)
    def create_order(self, **kwargs):
        """
        Summary: Create an order from the JSON body; 400 on invalid input
        Return: JSON response with the id of the new order
        """
        payload = request.get_json_data()
        errors = request.env["my.order"]._api_validate(payload)
        if errors:
            return request.make_json_response({"error": {"code": "VALIDATION_ERROR", "details": errors}}, status=400)
        order = request.env["my.order"]._api_create(payload)
        return request.make_json_response({"data": {"id": order.id}}, status=201)
```

- **URL:** `/<modulo>/v<n>/<risorse>` al plurale, niente verbi; versione nel percorso.
- **`type`:** `"http"` per API REST-like e webhook (controlli tu body e risposta); `"json"` per chiamate dal client web Odoo (JSON-RPC, risposta incapsulata).
- **`auth`:** `"user"` (sessione), `"bearer"` (chiave API nell'header, versioni recenti; verifica che esista nella tua), `"public"` (utente pubblico), `"none"` (nessun ambiente utente: solo endpoint tecnici con verifica propria, es. firma HMAC).
- **`csrf=False`** solo con autenticazione non basata sulla sessione; **`methods=`** sempre esplicito.
- **Accesso:** lavora con `request.env` dell'utente autenticato; `sudo()` solo dopo aver verificato chi chiama e su quali record.
- **Input:** valida tipo, presenza, lunghezza, intervalli; rifiuta o ignora campi sconosciuti; mai passare il payload direttamente a `create`/`write`.
- **Risposte:** forma unica (`{"data": ...}` / `{"error": {"code", "message", "details"}}`), codici HTTP corretti, nessun traceback o dettaglio interno.
- **Liste:** paginazione (`limit`, `offset` o cursore) con un massimo.

### Codici di stato

| Codice | Quando |
|---|---|
| 200 / 201 / 204 | lettura o modifica riuscita / creato / nessun contenuto |
| 400 / 422 | input non valido / regola di business violata |
| 401 / 403 | non autenticato / non autorizzato (`AccessError`) |
| 404 | record inesistente o non visibile (non rivelare quale dei due) |
| 409 | conflitto di stato o duplicato |
| 413 | body troppo grande |
| 429 | troppe richieste |
| 500 | errore inatteso (loggato, messaggio generico) |

## Webhook in ingresso

1. Endpoint `auth="none"` (o `"public"`), `csrf=False`, `methods=["POST"]`, limite di dimensione del body.
2. **Firma** HMAC-SHA256 sul body grezzo con un segreto per mittente (e per azienda), confronto con `hmac.compare_digest`.
3. **Timestamp** nella firma con tolleranza (es. 5 minuti); **id della consegna** salvato per rifiutare le ripetizioni (rispondi 200 ai duplicati autentici).
4. Risposta 401 vuota se la verifica fallisce, senza dire perché (il motivo va nel log del server).
5. **Coda:** salva l'evento in un modello e rispondi subito; un cron lo applica in ordine, ognuno nella sua transazione, con tentativi limitati e stato di errore visibile.
6. Eventi idempotenti: applicare due volte lo stesso evento non cambia il risultato.

## Client verso servizi esterni

- Un `AbstractModel` client con un solo punto di uscita (`_request`) che gestisce URL, intestazioni, `timeout`, errori.
- `requests` con `timeout` sempre; TLS verificato; nessun segreto nei log; `User-Agent` generico.
- Errori trasformati in eccezioni del modulo con messaggi per l'utente; distingui errori temporanei (rete, 5xx, 429 → riprova) da definitivi (4xx → errore sul record).
- Configurazione per azienda (campi su `res.company` con `groups="base.group_system"`) se più aziende usano istanze diverse; `with_company()` in cron e code.
- Invii fuori dalla transazione dell'utente: coda + `_trigger()` del cron dopo il commit, così una conferma non attende la rete e un rollback non lascia dati a metà.
- Chiavi di idempotenza (numero d'ordine deterministico, `update_or_create`) così un nuovo tentativo non duplica.
- Paginazione completa prima di decidere cosa manca (non cancellare ciò che non hai letto).

## Versionamento

- `v1` nel percorso; campi nuovi opzionali sono compatibili, rinomine e cambi di tipo no.
- Una versione vecchia resta per un periodo dichiarato nel README dopo la deprecazione.

## Checklist

- [ ] Canale scelto (API esistente se basta)
- [ ] URL, metodi, codici e forma delle risposte coerenti
- [ ] Autenticazione forte, `csrf` coerente, accessi dell'utente reale, `sudo` motivato
- [ ] Input validato al confine, body limitato, paginazione con massimo
- [ ] Webhook: firma, timestamp, ripetizioni, coda, idempotenza
- [ ] Client: timeout, errori distinti, segreti protetti, multi-azienda, coda
- [ ] Test con chiamate simulate (`HttpCase`, `patch` di `requests`)
- [ ] Documentato nel README (endpoint, autenticazione, esempi, limiti)
