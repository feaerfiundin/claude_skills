---
name: odoo-refactor
description: "Refactoring sicuro di moduli Odoo senza cambiare il comportamento - estrarre metodi hook, dividere file e modelli, togliere duplicazioni, semplificare cicli con le operazioni sui recordset, rispettando ereditarietà, XML id, nomi dei campi e moduli che estendono il codice. Usa questa skill quando l'utente chiede di ripulire, semplificare, ristrutturare, dividere o rendere più leggibile un modulo Odoo, o dice 'troppo lungo', 'duplicato', 'sistemalo'. Versione Odoo di pwp-refactor."
---

# Refactoring in Odoo

Il refactoring cambia la struttura, mai il comportamento. Se cambia il comportamento è una correzione o una funzionalità, e va in un commit a parte.

In Odoo il codice ha un'**interfaccia pubblica nascosta**: altri moduli fanno `_inherit` dei tuoi modelli, sovrascrivono i tuoi metodi, estendono le tue viste per XML id, leggono i tuoi campi. Il refactoring deve conservarla.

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
| File con più modelli o > 500 righe | un file per modello; mixin per la logica comune |
| Logica di business in controller o wizard | metodo del modello, chiamato da controller/wizard |
| Costanti magiche ripetute | costanti di modulo con nome |
| Codice morto (metodi non chiamati, import inutili) | rimuovere, dopo aver cercato anche nei moduli che dipendono |
| `sudo()` larghi | restringere al punto che ne ha bisogno (solo se il risultato è identico) |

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
- Esistono test sul comportamento? Se no, **scrivili prima** e falli passare sul codice attuale (commit separato `test(...)`).
- Cerca chi usa ciò che tocchi: `grep -rn "_prepare_invoice_vals\|my.model" addons/ custom/`.

### 3. Esegui
- Un tipo di intervento per commit (`refactor(my_module): ...`).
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
