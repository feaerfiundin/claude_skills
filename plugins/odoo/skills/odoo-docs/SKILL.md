---
name: odoo-docs
description: "Documentazione dei moduli Odoo - README.rst o frammenti readme/ OCA, CHANGELOG, pagina static/description dell'app, icona, file di traduzione .pot/.po, docstring, note di aggiornamento e limiti noti. Usa questa skill quando l'utente chiede di documentare un modulo Odoo, scrivere o aggiornare il README o il changelog, preparare la pagina dell'app, aggiornare le traduzioni, o dice 'documenta', 'aggiorna il changelog', 'scrivi il readme'. Versione Odoo di pwp-docs."
---

# Documentazione dei moduli Odoo

La documentazione sta nel modulo, accanto al codice, e si aggiorna nello stesso commit della modifica che descrive. Documentazione vecchia è peggio di nessuna.

## Fase 1: Quale documento

| Documento | Per chi | Quando si aggiorna |
|---|---|---|
| `README.rst` (o `readme/*.md` OCA) | amministratori e sviluppatori | funzionalità, configurazione, uso, limiti |
| `CHANGELOG.md` (o `readme/HISTORY.md` / `readme/newsfragments/` OCA) | chi aggiorna il modulo | ogni modifica rilevante |
| `static/description/index.html` + `icon.png` | utenti nella schermata App | presentazione del modulo |
| `__manifest__.py` (`summary`, `description` se usato) | App | nome e riassunto |
| `i18n/*.pot`, `*.po` | traduttori, utenti | ogni testo nuovo o cambiato |
| Docstring e commenti | sviluppatori | con il codice (skill `commenti-codice`) |
| Note di migrazione nel README | chi aggiorna da versioni vecchie | ogni migrazione di dati |

Segui il formato già usato nel repo. In un repo OCA il `README.rst` si **genera** dai frammenti (`oca-gen-addon-readme`): modifica i frammenti, non il file generato.

## Fase 2: README

Sezioni, in quest'ordine (ometti quelle vuote):

1. **Titolo e una frase**: cosa fa il modulo e per chi.
2. **Funzionalità**: elenco di ciò che l'utente ottiene, con i nomi dei menu e dei campi come appaiono in Odoo.
3. **Installazione**: dipendenze (moduli, librerie Python, servizi esterni), versioni di Odoo supportate.
4. **Configurazione**: percorso nei menu (*Impostazioni > ...*), gruppi da assegnare, parametri, cron.
5. **Uso**: i flussi principali, passo per passo.
6. **Sicurezza**: chi può fare cosa (gruppi, regole), dati sensibili, eventuali endpoint esposti.
7. **Aggiornamento**: cosa fanno le migrazioni, da quali versioni, cosa controllare dopo.
8. **Limiti noti**: casi non gestiti, comportamenti del core che il modulo non risolve, scelte deliberate.
9. **Sviluppo**: struttura del modulo, come lanciare i test (`--test-tags /my_module`), dipendenze dei test, traceback attesi nel log.
10. **Crediti / licenza**.

Regole:
- Nomi dei menu, campi e pulsanti come li vede l'utente (in grassetto o corsivo, coerente).
- Nessun dato aziendale, nome di persone, host, password o URL interni in un repo pubblico.
- Lingua del repo (di solito inglese per il codice pubblico); le traduzioni dell'interfaccia vanno nei `.po`, non nel README.

## Fase 3: CHANGELOG

Formato [Keep a Changelog](https://keepachangelog.com/), versioni come nel manifest:

```markdown
## [Unreleased]

### Added
- Proposte di costo per prodotto con approvazione (a1b2c3d).

### Changed
- Refactoring senza cambi di comportamento: ... (e4f5a6b).

### Fixed
- Il cron usava l'azienda dell'utente del cron invece di quella del record (c7d8e9f).

### Security
- *Ricalcola tutto* riservato agli amministratori; prima qualsiasi utente lo chiamava via RPC.
  **Cambio di comportamento**: assegnare il gruppo X a chi lo usava.

### Upgrade
- Dalla 18.0.1.2.0: lo script post-migrate sposta i parametri sull'azienda principale.
```

- Gruppi: Added, Changed, Deprecated, Removed, Fixed, Security (+ Upgrade per le note di migrazione).
- Riferimenti a commit o issue; scritto per persone (cosa cambia per chi usa il modulo).
- Ogni cambio di comportamento o di permessi è segnalato esplicitamente.
- Alla release: `[Unreleased]` diventa `[18.0.1.3.0] - AAAA-MM-GG` e la versione del manifest coincide.

## Fase 4: Pagina dell'app e icona

- `static/description/icon.png` 128×128 PNG.
- `static/description/index.html` **statico**: niente `<script>`, `<iframe>`, `<link>`, `<style>` esterni, immagini remote; immagini in `static/description/`.
- Senza `index.html`, la schermata App mostra la `description` del manifest o, se manca, il `README.rst` del modulo.

## Fase 5: Traduzioni

```bash
# esporta il .pot dal DB in cui il modulo è installato
odoo-bin -c test.conf -d test_db --i18n-export=my_module/i18n/my_module.pot \
    --modules=my_module --stop-after-init
# aggiorna i .po esistenti
msgmerge --update --backup=none my_module/i18n/it.po my_module/i18n/my_module.pot
```

- Un `.po` per lingua (`it.po`, `fr.po`, ...); intestazione con `Language:` corretta.
- Le traduzioni fatte da te vanno segnalate all'utente per una rilettura da parte di madrelingua.
- Verifica con `-u my_module` e la lingua attiva che i testi compaiano tradotti.

## Fase 6: Riepilogo a fine lavoro

Dopo una funzionalità importante, un riepilogo per l'utente (o nella PR):

```markdown
## Riepilogo: <funzionalità>
### Cosa cambia
- scelte e motivazioni; file principali
### Verifica
- test aggiunti, risultato di --test-tags, -u su copia del DB reale
### Da sapere
- limiti noti, scelte da confermare, lavoro rimandato
```

## Checklist

- [ ] Documento giusto per la modifica
- [ ] README coerente con il codice (menu, campi, gruppi esistono davvero)
- [ ] CHANGELOG aggiornato, cambi di comportamento e sicurezza evidenti
- [ ] Note di aggiornamento per ogni migrazione
- [ ] Limiti noti scritti
- [ ] `.pot`/`.po` aggiornati se ci sono testi nuovi
- [ ] Nessun dato riservato nel repo
