---
name: odoo-deploy
description: "Rilascio di moduli e versioni Odoo in produzione, secondo la guida ufficiale System configuration (deploy) di Odoo - ambienti (sviluppo, prova, produzione), configurazione odoo.conf (workers, limiti, proxy_mode, dbfilter, list_db), proxy nginx con websocket, systemd, backup di database e filestore, aggiornamento dei moduli con -u, finestra di manutenzione, ritorno indietro e controlli dopo il rilascio. Usa questa skill quando l'utente deve installare o aggiornare Odoo o un modulo in produzione, preparare un server, configurare nginx o i worker, o dice 'rilascia', 'metti in produzione', 'aggiorna il server', 'deploy'. Versione Odoo di pwp-deploy."
---

# Rilascio di Odoo

Un rilascio è sicuro se è provato prima, osservabile durante e reversibile dopo. In Odoo "reversibile" significa quasi sempre **ripristinare il backup**: un `-u` non si annulla.

**Autorizzazione:** connessioni ai server di produzione, riavvii, aperture di porte e aggiornamenti solo su richiesta esplicita dell'utente, uno alla volta. Non leggere né stampare credenziali dei file di configurazione.

**Fonte:** Odoo 18 `administration/on_premise/deploy.rst` (dbfilter, PostgreSQL, server integrato, worker e memoria, HTTPS, file statici, sicurezza); opzioni in `developer/reference/cli.rst`.

## Fase 1: Ambienti

```
sviluppo → prova (copia neutralizzata della produzione) → produzione
```

| Ambiente | Dati | Regole |
|---|---|---|
| Sviluppo | DB di test, demo | libero |
| Prova | copia recente della produzione, **neutralizzata** | stessa versione di Odoo, Python, PostgreSQL e moduli della produzione |
| Produzione | reali | solo codice già provato; nessuna modifica a mano |

Il codice va solo in avanti (sviluppo → prova → produzione): una correzione urgente segue lo stesso percorso, accorciato, non si scrive sul server.

## Fase 2: Prima del rilascio

- [ ] Test del modulo verdi (`--test-tags /my_module`) e nessun errore all'installazione
- [ ] `-u my_module` provato sulla copia di prova recente, con il tempo misurato
- [ ] Migrazioni provate sulla copia (vedi `odoo-migrate`)
- [ ] Versione nel manifest aumentata; storia delle modifiche (`readme/HISTORY.md` o `CHANGELOG.md`) con le note di aggiornamento
- [ ] Dipendenze Python nuove installate nel virtualenv della produzione (`external_dependencies`)
- [ ] Piano di ritorno scritto (quale backup, quali comandi, quanto tempo)
- [ ] Finestra di manutenzione comunicata agli utenti; cron lunghi non in esecuzione
- [ ] Backup appena fatto: `pg_dump -Fc` del DB **e** copia del filestore, verificati (dimensione, `pg_restore -l`)

## Fase 3: Configurazione del server (`odoo.conf`)

```ini
[options]
addons_path = /opt/odoo/odoo/addons,/opt/odoo/custom
data_dir = /var/lib/odoo
proxy_mode = True            ; solo dietro un proxy che imposta X-Forwarded-*
list_db = False
dbfilter = ^nome_db$
admin_passwd = <hash, non in chiaro, non nel repo>
db_user = odoo               ; non superutente; i database di proprietà di un altro utente
workers = 8                  ; esempio della guida: 4 CPU, 60 utenti contemporanei
max_cron_threads = 1
limit_memory_soft = 629145600    ; valori dell'esempio della guida
limit_memory_hard = 1677721600
limit_request = 8192
limit_time_cpu = 600
limit_time_real = 1200
gevent_port = 8072           ; 16+; fino alla 15: longpolling_port
logfile = /var/log/odoo/odoo.log
```

- **Worker (guida):** al massimo `(CPU * 2) + 1`; circa 1 worker ogni 6 utenti contemporanei; anche i cron usano CPU. Si sceglie il minore dei due numeri e si controlla il carico.
- **RAM (guida):** `worker * (0,8 * 150 MB + 0,2 * 1 GB)`: l'80% delle richieste leggere (~150 MB), il 20% pesanti (~1 GB, con compute e query ben scritti). Con poca RAM meno worker, non limiti più alti.
- `workers = 0` (server multi-thread, predefinito anche in docker) solo in sviluppo; in produzione il server multi-processo (`workers` > 0) con il worker separato per il websocket su `gevent_port` e i limiti che riavviano i worker.
- PostgreSQL su un'altra macchina: connessioni solo dalla rete necessaria (`pg_hba.conf`), `db_sslmode` (`require` o `verify-full`) o tunnel SSH.
- Servizio `systemd` con utente dedicato senza shell, `Restart=on-failure`.

### Proxy (nginx)

Esempio completo nella guida (sezione *HTTPS*); punti essenziali:
- HTTPS sul proxy con redirect da HTTP, Odoo in ascolto solo su `127.0.0.1`; `proxy_mode = True` solo dietro il proxy.
- `/websocket` (16+) o `/longpolling` (≤15) verso `gevent_port`, con `Upgrade`/`Connection` (mappa `$connection_upgrade`).
- `proxy_read_timeout`/`proxy_connect_timeout`/`proxy_send_timeout` (la guida usa 720s) coerenti con `limit_time_real`.
- Intestazioni `X-Forwarded-Host`, `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Real-IP`; `proxy_redirect off`.
- `Strict-Transport-Security` e `proxy_cookie_flags session_id samesite=lax secure` (nginx 1.19.8+).
- `client_max_body_size` per gli allegati e limiti alla dimensione delle richieste; `gzip` per CSS, JS, JSON.
- Facoltativo: file `static/` serviti da nginx (con `Content-Security-Policy: default-src 'none'` sulle immagini) e allegati con X-Accel + `--x-sendfile`.
- Accesso a `/web/database` bloccato sul proxy (o `list_db = False`).

## Fase 4: Esecuzione

Rilascio diretto (piccole installazioni):

```bash
sudo systemctl stop odoo
pg_dump -Fc -f /backup/db_$(date +%F_%H%M).dump nome_db
rsync -a /var/lib/odoo/filestore/nome_db/ /backup/filestore_$(date +%F_%H%M)/
# aggiorna il codice (git pull del tag/commit provato)
sudo -u odoo /opt/odoo/venv/bin/python /opt/odoo/odoo/odoo-bin -c /etc/odoo/odoo.conf \
    -d nome_db -u my_module --stop-after-init --logfile=/var/log/odoo/upgrade.log
grep -E "ERROR|CRITICAL" /var/log/odoo/upgrade.log
sudo systemctl start odoo
```

- Aggiorna **solo** i moduli cambiati (`-u my_module`), non `-u all`, salvo upgrade di versione.
- Rilascia un commit o tag preciso, lo stesso provato, non "l'ultimo del branch".
- Installazioni più grandi: server di prova promosso o due ambienti (blue-green) con cambio sul proxy.

## Fase 5: Funzionalità rischiose

Attivazione controllata invece dei feature flag del codice:
- impostazioni (`res.config.settings`, campi per azienda) con default spento;
- gruppi: la funzionalità visibile solo a un gruppo pilota;
- cron creati attivi=False e accesi dopo la verifica.

## Fase 6: Ritorno indietro

| Caso | Azione |
|---|---|
| `-u` fallito | Odoo fa rollback della transazione: rimetti il codice precedente e riavvia; controlla il log |
| Errore dopo il rilascio senza migrazione di dati | codice precedente + `-u my_module` (se le viste/dati lo richiedono) |
| Dati trasformati male | ripristino di DB e filestore dal backup di Fase 2 |
| Configurazione sbagliata | correggi `odoo.conf`, riavvia |

Prova il ripristino almeno una volta sull'ambiente di prova: un backup mai ripristinato non è un backup.

## Fase 7: Dopo il rilascio

- [ ] Odoo risponde, login ok, nessun `ERROR` nuovo nel log
- [ ] Flusso principale provato (es. ordine → consegna → fattura) con un utente non amministratore
- [ ] Cron eseguiti all'orario successivo senza errori
- [ ] Integrazioni (posta, webhook, API esterne) attive e verificate
- [ ] Tempi di risposta come prima (log con durata delle richieste)
- [ ] Spazio disco, RAM, connessioni PostgreSQL normali

## Fase 8: Monitoraggio

- Log centralizzati e ruotati; allarme su `ERROR`/`CRITICAL` frequenti.
- Controllo di disponibilità esterno su `/web/health` (15+; prima `/web/login`).
- Backup automatici giornalieri di DB **e** filestore, con copia fuori dal server e prova di ripristino periodica.
- Aggiornamenti di sicurezza di sistema operativo, PostgreSQL e Odoo (stessa serie) pianificati.
- Tentativi di login: Odoo scrive `Login failed for db:... login:... from <IP>` nel log; un filtro `fail2ban` su quella riga blocca gli IP (esempio nella guida: 10 tentativi in 1 minuto → 15 minuti di blocco). Limiti di frequenza anche sul proxy o sul firewall.

## Sicurezza dell'installazione (guida, sezione *Security*)

- [ ] `admin_passwd` casuale e forte (es. `python3 -c 'import base64, os; print(base64.b64encode(os.urandom(24)))'`); gestione database disattivata (`list_db = False`) con `db_name`/`dbfilter` che scelgono un solo database per nome host.
- [ ] Amministratori con login unici (non `admin`) e password forti, usati solo per amministrare; mai password predefinite, nemmeno sulle copie di prova.
- [ ] **Niente dati demo** sui server raggiungibili da internet (contengono utenti e password predefiniti).
- [ ] Utente PostgreSQL di Odoo non superutente, database di proprietà di un altro utente.
- [ ] Server multi-processo con limiti di memoria, CPU e tempo adatti all'uso.
- [ ] SSH solo con chiavi; firewall in uscita con DENY predefinito, aperto solo verso le risorse interne che servono.
- [ ] Copie di prova su macchine diverse dalla produzione, con le stesse precauzioni.
- [ ] Backup giornalieri di DB e filestore copiati su un server di archivio **non raggiungibile** dal server Odoo.

## Errori da evitare

| Errore | Invece |
|---|---|
| Correggere codice direttamente sul server | Commit, prova, rilascio |
| Backup solo del DB | DB + filestore |
| `-u all` per un modulo | Solo i moduli cambiati |
| Porta 8069 aperta su internet | Proxy HTTPS, Odoo su localhost |
| `list_db = True` in produzione | `list_db = False` + `db_name`/`dbfilter` |
| Utente PostgreSQL superutente | utente dedicato senza privilegi, DB di proprietà di un altro utente |
| Dati demo su un server esposto | database senza demo |
| Copia di produzione avviata senza neutralizzare | Neutralizzare prima del primo avvio |
