---
name: odoo-refactor
description: "Refactoring sicuro di moduli Odoo senza cambiare il comportamento - estrarre metodi hook, dividere file e modelli (file entro 500-550 righe, una funzione del software per file, codice condiviso in helper), togliere duplicazioni, semplificare cicli con le operazioni sui recordset, rispettando ereditarietà, XML id, nomi dei campi e moduli che estendono il codice. Usa questa skill quando l'utente chiede di ripulire, semplificare, ristrutturare, dividere o rendere più leggibile un modulo Odoo, o dice 'troppo lungo', 'duplicato', 'sistemalo'. Versione Odoo di pwp-refactor."
---

# Refactoring in Odoo

Il refactoring cambia la struttura, mai il comportamento. Se cambia il comportamento è una correzione o una funzionalità, e va in un commit a parte.

In Odoo il codice ha un'**interfaccia pubblica nascosta**: altri moduli fanno `_inherit` dei tuoi modelli, sovrascrivono i tuoi metodi, estendono le tue viste per XML id, leggono i tuoi campi. Il refactoring deve conservarla.

**Fonti:** struttura, nomi e commit da `odoo-conventions` (Odoo Coding e Git guidelines, OCA Guidelines, pylint-odoo). Il limite di 500-550 righe e la regola "una funzione del software per file" sono **regole nostre**, non delle guide: Odoo chiede un file per modello principale, OCA un modello esteso una sola volta per modulo.

**Approvazione:** proponi il refactoring con motivazione e perimetro; procedi da solo solo se l'utente lo ha chiesto in autonomia.

## Cosa non cambiare senza migrazione

| Elemento | Perché |
|---|---|
| Nome di un modello (`_name`) | tabelle, ACL, dati, riferimenti da altri moduli |
| Nome o tipo di un campo | colonna nel DB, viste ereditate, filtri salvati, report, export |
| XML id | viste ereditate, `env.ref`, dati `noupdate` |
| Firma di un metodo pubblico o hook (`_prepare_*`) | override in altri moduli (`super()` con argomenti diversi si rompe) |
| Valori di una `Selection` | dati esistenti |

Se serve davvero cambiarli: è una migrazione (`odoo-migrate`), non un refactoring.

## Quando conviene

| Segnale | Intervento |
|---|---|
| Stesso blocco in 3+ metodi | metodo privato comune (`_get_...`, `_prepare_..._vals`) |
| Metodo > 50 righe con più compiti | metodi hook piccoli, ognuno sovrascrivibile |
| `search` dentro un ciclo | una ricerca con `in` + dizionario (stesso risultato) |
| Cicli che costruiscono liste di id | `mapped`, `filtered`, `sorted`, `grouped` (17+) |
| File oltre 500-550 righe, o con più funzioni del software | dividere per funzione (vedi *Struttura dei file*) |
| Codice usato da più funzioni del software dentro il file di una sola | spostarlo in un helper separato |
| Logica di business in controller o wizard | metodo del modello, chiamato da controller/wizard |
| Costanti magiche ripetute | costanti di modulo con nome |
| Codice morto (metodi non chiamati, import inutili) | rimuovere, dopo aver cercato anche nei moduli che dipendono |
| `sudo()` larghi | restringere al punto che ne ha bisogno (solo se il risultato è identico) |

## Struttura dei file

Ogni refactoring controlla la struttura di **tutto il modulo**, non solo del codice toccato. In un modulo già rilasciato una ristrutturazione si fa in due commit: prima `[MOV]`, che sposta soltanto (con `git mv` dove possibile), poi le modifiche (Odoo, *Coding guidelines*). Tre regole:

1. **Lunghezza:** nessun file oltre **500 righe**, tollerate fino a **550**. Vale per Python, JS, XML, CSS e test; sono esclusi i file generati (`.pot`, `.po`) e i dati importati.
2. **Una funzione del software per file:** un file contiene il codice di una sola funzione (es. "entrata e uscita", "visitatori", "stampa"), anche se è sotto il limite. Più modelli nello stesso file vanno bene solo se servono tutti alla stessa funzione (es. questionario, domande e scelte).
3. **Codice condiviso in helper:** una funzione, costante o metodo usato da più funzioni del software va in un helper separato, non nel file di una di esse.

Misura prima di decidere:

```bash
find my_module -type f \( -name "*.py" -o -name "*.js" -o -name "*.xml" -o -name "*.css" \) \
    -not -path "*/i18n/*" | xargs wc -l | sort -n | tail
grep -n "^class \|^def \|^    def \|# ── " my_module/models/<file>.py   # sezioni e metodi
grep -rn "from .<file> import" my_module                              # chi usa cosa
```

### Come dividere

| Cosa | Come | Attenzione |
|---|---|---|
| Un modello lungo | un mixin `models.AbstractModel` per funzione (es. `_name = "my.model.signing.mixin"`, un file ciascuno), ereditati dal modello principale (`_inherit = ["my.model.signing.mixin", ...]`); le funzioni senza `self` in un helper Python | **non** estendere lo stesso modello con `_inherit` in più file dello stesso modulo: viola il controllo obbligatorio OCA `consider-merging-classes-inherited` (pylint-odoo). Il controllo scatta con due o più classi `_inherit` (senza `_name`) sullo stesso modello nello stesso modulo. I mixin non hanno tabella ma compaiono in `ir.model`; i campi restano colonne del modello principale; i metodi restano sovrascrivibili. In `models/__init__.py` importa i mixin **prima** del modello che li eredita, altrimenti Odoo lancia `TypeError: ... inherits from non-existing model` |
| Più modelli di funzioni diverse | un file per modello o per funzione | `_name` invariato |
| Funzioni e costanti Python comuni | `models/<modulo>_tools.py` (o `tools.py`) | aggiorna gli import in tutti i file, controller e test compresi |
| Controller lungo | un file per gruppo di rotte (una classe `http.Controller` ciascuno) e le funzioni comuni in `controllers/<...>_http.py` | rotte, `auth`, `methods`, `csrf` identici: confrontali con `ast` prima e dopo |
| Metodi comuni a più modelli | `models.AbstractModel` (mixin) con `_inherit` nei modelli | ordine dei `super()` |
| JS di una pagina non gestita dagli asset (pagina autonoma, PWA) | più script classici che condividono lo scope globale, caricati in un ordine fisso da un elenco unico (usato dal template, dalla versione per la cache e dalla lista del service worker); un file comune per stato e helper | controlla che i nomi globali non coincidano con proprietà di `window` (`name`, `status`, `open`, `close`, `stop`, `print`...); cambia il nome della cache del service worker |
| JS negli asset di Odoo (OWL, `@odoo-module`) | moduli ES con `import`/`export`, un file per componente o servizio | aggiungi i file al bundle nel manifest |
| Vista XML lunga | un file per modello o per funzione; i template QWeb della stessa pagina nello stesso file | XML id invariati; ordine dei file nel manifest (un `inherit_id` dopo il padre) |
| Test lunghi | un file per funzione, classe base e dati comuni in `tests/common.py` | importa i file nuovi in `tests/__init__.py` |

Ogni file diviso inizia con una descrizione di cosa contiene (docstring del modulo o commento in cima al JS) e il file principale dice dove continua il modello. Se il README scritto a mano ha una sezione *Sviluppo* con la struttura del modulo, aggiornala (skill `odoo-docs`); la storia delle modifiche non cita il refactoring (OCA), che resta nei messaggi di commit.

## Quando non farlo

- Durante una correzione di bug (prima correggi, poi proponi il refactoring).
- Senza test che coprano il codice toccato.
- Su codice che altri moduli estendono senza sapere quali (cerca `_inherit = "<model>"` e i nomi dei metodi nei repo installati).
- Insieme a un cambio di versione di Odoo.

## Procedura

### 1. Motiva e delimita
- Cosa, perché, con un numero: "3 copie → 1", "metodo da 120 a 40 righe".
- File che toccherai; tutto il resto è fuori perimetro.

### 2. Rete di sicurezza
- Esistono test sul comportamento? Se no, **scrivili prima** e falli passare sul codice attuale (commit separato `[IMP] my_module: add tests for ...`, le guide non hanno un tag per i soli test).
- Cerca chi usa ciò che tocchi: `grep -rn "_prepare_invoice_vals\|my.model" addons/ custom/`.

### 3. Esegui
- Prima misura la struttura (*Struttura dei file*) e includi nel perimetro i file fuori regola.
- Un tipo di intervento per commit, con i tag di Odoo (`odoo-conventions`): `[MOV]` per spostare senza cambiare il contenuto, `[CLN]` per la pulizia, `[REF]` per una riscrittura importante, `[REM]` per il codice morto tolto.
- Nuovi metodi privati con `_`; i metodi pubblici esistenti restano e chiamano i nuovi.
- Mantieni l'ordine delle operazioni se ha effetti (scritture, messaggi nel chatter, chiamate esterne, `super()`).
- Mantieni `sudo`, contesto e azienda identici in ogni ramo.
- Intestazioni dei metodi nuovi secondo `commenti-codice`.

### 4. Verifica
```bash
odoo-bin -c test.conf -d test_db -u my_module --test-tags /my_module --stop-after-init
```
- [ ] stessi test verdi di prima (stesso numero)
- [ ] `-u` su una copia del DB reale senza errori né warning nuovi
- [ ] viste ereditate da altri moduli ancora valide (aggiornare anche quei moduli)
- [ ] nessun campo, XML id, firma pubblica cambiati (`git diff` su `fields.` e `id="`)
- [ ] nessun file oltre 500-550 righe, una funzione del software per file, codice condiviso negli helper, nessun modello esteso più volte nello stesso modulo
- [ ] `ruff` e `pylint_odoo` con i controlli obbligatori OCA puliti sul codice toccato (comandi in `odoo-conventions`)
- [ ] dopo uno spostamento di codice: nessun import mancante o inutile (`python -m pyflakes my_module`), stesse righe di codice prima e dopo (confronto del multinsieme delle righe, per JS e file spostati in blocco), stesse rotte e stessi decoratori
- [ ] JS diviso: sintassi di ogni file e dell'insieme nell'ordine di caricamento; la pagina carica tutti i file (un test `HttpCase` sull'ordine e sul codice 200 di ogni file); prova in un browser vero prima della produzione

## Modelli di intervento

- **Estrai hook:** un blocco che calcola valori → `_prepare_<cosa>_vals(self, ...)` che restituisce un dict; il chiamante fa `create(self._prepare_...())`.
- **Ricerca fuori dal ciclo:**
  ```python
  # prima
  for line in lines:
      partner = self.env["res.partner"].search([("ref", "=", line.ref)], limit=1)
  # dopo
  partners = self.env["res.partner"].search([("ref", "in", lines.mapped("ref"))])
  by_ref = {p.ref: p for p in partners}
  ```
  Attenzione: con riferimenti duplicati `limit=1` sceglieva il primo per `_order`; il dizionario deve dare lo stesso record.
- **Mixin:** logica uguale in due modelli → `models.AbstractModel` con `_inherit` in entrambi.
- **Guardie:** `if` annidati → uscite anticipate (`if not records: return`).

## Errori da evitare

| Errore | Invece |
|---|---|
| Rinominare un campo "per chiarezza" | Lasciarlo, o migrazione dichiarata |
| Unire due override di `write` cambiando l'ordine dei `super()` | Mantenere l'ordine |
| Togliere un metodo "non usato" che altri moduli sovrascrivono | Cercare nei moduli dipendenti, deprecare |
| Refactoring + correzione nello stesso commit | Commit separati |
| Spostare un modello in un altro modulo | È una migrazione (dati, XML id, ACL) |
