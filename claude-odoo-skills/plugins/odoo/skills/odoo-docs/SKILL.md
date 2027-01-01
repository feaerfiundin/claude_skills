---
name: odoo-docs
description: "Documentazione dei moduli Odoo, secondo il template OCA dei frammenti readme/ (oca-gen-addon-readme, towncrier) e la pagina ufficiale Translating Modules di Odoo - README generato o scritto a mano, storia delle modifiche (HISTORY, newsfragments o CHANGELOG), pagina static/description dell'app, icona, file di traduzione .pot/.po, docstring, note di aggiornamento e limiti noti. Usa questa skill quando l'utente chiede di documentare un modulo Odoo, scrivere o aggiornare il README o il changelog, preparare la pagina dell'app, aggiornare le traduzioni, o dice 'documenta', 'aggiorna il changelog', 'scrivi il readme'. Versione Odoo di pwp-docs."
---

# Documentazione dei moduli Odoo

La documentazione sta nel modulo, accanto al codice, e si aggiorna nello stesso commit della modifica che descrive. Documentazione vecchia è peggio di nessuna.

**Fonti:** OCA `maintainer-tools` (template `template/module/readme/` e README del progetto: `oca-gen-addon-readme`, `oca-towncrier`, `oca-gen-addon-icon`); OCA Guidelines (*README*, *Translations*); Odoo 18 `developer/howtos/translations.rst`, `developer/reference/backend/module.rst`.

## Fase 1: Quale documento

| Documento | Per chi | Quando si aggiorna |
|---|---|---|
| `readme/*.md` → `README.rst` generato (OCA), oppure `README.rst`/`README.md` scritto a mano | amministratori, utenti, sviluppatori | funzionalità, configurazione, uso, limiti |
| `readme/HISTORY.md` o `readme/newsfragments/` (OCA), oppure `CHANGELOG.md` | utenti finali e integratori | ogni modifica che li riguarda |
| `static/description/index.html` + `icon.png` | utenti nella schermata App | presentazione del modulo |
| `__manifest__.py` (`name`, `summary`) | App | nome e riassunto |
| `i18n/*.pot`, `*.po` | traduttori, utenti | ogni testo nuovo o cambiato |
| Docstring e commenti | sviluppatori | con il codice (skill `commenti-codice`) |

- **Moduli nuovi:** frammenti `readme/` e README generato (OCA). Il `README.rst` generato **non si crea né si modifica a mano**: si cambiano i frammenti e si rigenera.
- **Moduli esistenti** con README e CHANGELOG scritti a mano: mantieni il formato in uso (diff minimo), con le stesse regole di contenuto dei frammenti.
- Niente chiave `description` nel manifest: è deprecata per OCA (pylint-odoo `manifest-deprecated-key`); la descrizione sta nel README.

## Fase 2: README (frammenti OCA)

| Frammento | Obbligatorio | Contenuto |
|---|---|---|
| `DESCRIPTION.md` | sì | 2-3 paragrafi: **cosa** fa il modulo e a cosa serve |
| `USAGE.md` | sì | **come** lo usa l'utente finale, passo per passo; se non cambia l'interfaccia: "This module does not impact the user interface." |
| `CONFIGURE.md` | se serve | come configurarlo prima dell'uso, per gli amministratori: percorso esatto nei menu (anche se serve la modalità sviluppatore), passi, schermate consigliate |
| `CONTEXT.md` | consigliato | il **perché**: l'esigenza di business che l'ha generato |
| `INSTALL.md` | solo se serve | istruzioni di installazione particolari (dipendenze non Python), per gli amministratori di sistema |
| `ROADMAP.md` | se serve | limiti noti e miglioramenti possibili |
| `HISTORY.md` | vedi Fase 3 | storia delle modifiche |
| `CONTRIBUTORS.md` | sì (OCA) | `- Nome Cognome <email> (sito facoltativo)` |
| `CREDITS.md` | facoltativo | crediti oltre ad autori, contributori e maintainer (es. chi ha finanziato) |

- Generazione: `oca-gen-addon-readme --addon-dir=my_module --repo-name=<repo> --branch=18.0 --org-name=<organizzazione>` (`--org-name` per i repo fuori da OCA); nei repo OCA lo fa `pre-commit`. Icona di default: `oca-gen-addon-icon --addon-dir=my_module`.
- In un README scritto a mano, le stesse sezioni nello stesso spirito: descrizione, installazione, configurazione, uso, **sicurezza** (chi può fare cosa, endpoint esposti), aggiornamento, limiti noti, sviluppo (struttura, test, traceback attesi nel log), crediti.

Regole:
- Nomi dei menu, campi e pulsanti come li vede l'utente, con uno stile coerente.
- Nessun dato aziendale, nome di persone, host, password o URL interni in un repo pubblico; niente logo o marchio aziendale (OCA).
- Lingua del repo (inglese per il codice pubblico); le traduzioni dell'interfaccia vanno nei `.po`, non nel README.

## Fase 3: Storia delle modifiche

**Regola OCA:** il pubblico sono utenti finali e integratori; **le modifiche puramente tecniche, come il refactoring, non si scrivono** (restano nei messaggi di commit).

Formato di `readme/HISTORY.md` (OCA; un solo livello di titoli):

```markdown
## 18.0.1.3.0 (2027-01-15)

- [BREAKING] Breaking changes come first.
  ([#70](https://github.com/<org>/<repo>/issues/70))
- [ADD] New feature.
- [FIX] Correct this.
```

- Con le **newsfragments** (OCA): un file per modifica in `readme/newsfragments/` (es. `123.feature`, `124.bugfix`), poi `oca-towncrier --repo=<repo> --addon-dir=my_module --commit` alla release scrive `HISTORY.md` con la versione del manifest.
- Con un `CHANGELOG.md` già in uso: stesso contenuto, nel formato Keep a Changelog (Added, Changed, Deprecated, Removed, Fixed, Security, più Upgrade per le note di migrazione), senza voci di solo refactoring.
- Ogni cambio di comportamento o di permessi in evidenza (`[BREAKING]` o *Security* con l'azione richiesta, es. "assegnare il gruppo X a chi lo usava").
- Note di aggiornamento per ogni migrazione di dati (da quale versione, cosa fa lo script, cosa controllare).
- Alla release la versione della voce coincide con quella del manifest.

## Fase 4: Pagina dell'app e icona

- `static/description/icon.png` 128×128 PNG.
- `static/description/index.html` **statico**: niente `<script>`, `<iframe>`, `<link>`, `<style>` esterni, immagini remote; immagini in `static/description/`.
- Senza `index.html`, la schermata App mostra il `README.rst` del modulo.

## Fase 5: Traduzioni (Odoo, *Translating Modules*)

```bash
# esporta il .pot dal DB in cui il modulo è installato (o da Impostazioni > Traduzioni > Importa/Esporta)
odoo-bin -c test.conf -d test_db --i18n-export=my_module/i18n/my_module.pot \
    --modules=my_module --stop-after-init
# aggiorna i .po esistenti; un .po nuovo nasce copiando il .pot (o con msginit)
msgmerge --update --backup=none my_module/i18n/it.po my_module/i18n/my_module.pot
# ricarica le traduzioni nel DB di prova
odoo-bin -c test.conf -d test_db -u my_module --i18n-overwrite --stop-after-init
```

- `.pot` e `<lingua>.po` in `i18n/`; Odoo li carica da solo quando la lingua è installata e a ogni installazione o aggiornamento del modulo. Niente `en.po` (OCA, controllo `pre-commit`).
- **Esportati da soli:** testi delle viste e attributi `string`, `help`, `sum`, `confirm`, `placeholder`; testi dei template QWeb (salvo `t-translation="off"`) e `title`, `alt`, `label`, `placeholder`; `string`, `help` e `selection` dei campi; valori dei campi `translate=True`; messaggi dei vincoli.
- **Da marcare:** Python `self.env._("...")` (o `_`), JS `_t("...")`; solo stringhe letterali, con i valori come parametri (`_("Meeting with %s", name)`), frasi intere (non pezzi concatenati), plurali scritti per intero nelle due forme.
- **Costanti a livello di modulo:** traduzione pigra, `_lt = LazyTranslate(__name__)` e `_lt("...")` (JS `_lt`), perché `_()` all'avvio del server non conosce la lingua.
- Le traduzioni di un modulo non arrivano al frontend (JS pubblico) se il nome non inizia con `website` o il modulo non si registra in `ir.http._get_translation_frontend_modules_name`.
- Nei repo OCA i `.po` dei moduli esistenti li gestisce Weblate: una PR non li modifica (salvo un modulo nuovo, che può portare i suoi).
- Le traduzioni fatte da te vanno segnalate all'utente per una rilettura da parte di madrelingua.
- Verifica con `-u my_module --i18n-overwrite` e la lingua attiva che i testi compaiano tradotti.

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

- [ ] Documento giusto per la modifica; README generato non toccato a mano
- [ ] README coerente con il codice (menu, campi, gruppi esistono davvero)
- [ ] Storia delle modifiche aggiornata per gli utenti, senza voci di solo refactoring; cambi di comportamento e sicurezza evidenti
- [ ] Note di aggiornamento per ogni migrazione
- [ ] Limiti noti scritti (ROADMAP o sezione del README)
- [ ] `.pot`/`.po` aggiornati se ci sono testi nuovi; costanti tradotte con `_lt`
- [ ] Nessun dato riservato nel repo
