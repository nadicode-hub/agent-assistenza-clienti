---
name: archivio-casi-risolti
description: "Memoria operativa dei casi di assistenza chiusi collegata al Brain condiviso. Dopo ogni caso risolto estrae la soluzione riutilizzabile anonimizzata (sintomo, causa, soluzione, data) in assistenza/casi-risolti.md e promuove le soluzioni ricorrenti o le integrazioni ai manuali nella Conoscenza viva del Brain. Da usare alla chiusura di ogni ticket o quando serve cercare soluzioni già verificate."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Knowledge-base, Casi-risolti, Memoria, Brain]
    related_skills: [auto-rilevamento-assistenza, diagnosi-e-risposta-l1, report-qualita-assistenza]
---

# Archivio casi risolti e conoscenza tecnica condivisa

Ogni problema risolto una volta deve richiedere un decimo del tempo la volta
successiva, senza mai trasformarsi in una fuga di dati tra clienti.

## Quando registrare un caso

Aggiorna `assistenza/casi-risolti.md` ogni volta che:

- un cliente conferma che il problema è stato risolto;
- il secondo livello tecnico (Ufficio Tecnico) chiude un guasto spiegando la
  causa reale e il rimedio;
- scopri una causa ricorrente o un chiarimento mancante nei manuali ufficiali.

Non registrare casi ancora aperti o ipotesi non verificate.

## Formato della scheda in `assistenza/casi-risolti.md`

Aggiungi o aggiorna una voce compatta con questa struttura fissa:

```markdown
### [Prodotto o area] Titolo breve del sintomo
- **Data verifica**: YYYY-MM-DD
- **Prodotto / modello / versione**: ...
- **Sintomo**: cosa vede o segnala il cliente, con eventuale codice errore.
- **Causa**: perché succede davvero.
- **Soluzione**: passi verificabili in ordine, esattamente come vanno spiegati al cliente.
- **Fonte**: manuale (nome file e pagina) oppure conferma tecnica L2 del YYYY-MM-DD.
- **Ricorrenze**: conteggio aggiornato (es. 3 casi).
```

## Promozione nella Conoscenza viva del Brain

Quando una soluzione è confermata dal secondo livello, ricorre almeno 2 volte, o
integra/corregge un manuale prodotto, non tenerla chiusa nella tua cartella:

1. Salva o aggiorna una pagina condivisa anonimizzata nella Conoscenza viva del
   Brain con `company_brain_write` (via `tool_call`, `kind: entity` o `process`,
   con `owner` esplicito del responsabile assistenza o tecnico), così anche
   Ufficio Tecnico, Commerciale e ISO e Certificazioni la vedono.
2. Ricorda che nasce come **bozza provvisoria** finché il responsabile non la
   conferma (via `company_brain_knowledge` diretto `confirm` o nel Brain di
   Nadia).

## Regole di anonimizzazione e igiene

- **Nessun dato cliente nell'archivio soluzioni né nel Brain:** elimina sempre
  ragione sociale, nomi di persona, email, telefoni, indirizzi, numeri d'ordine,
  matricole univoche e allegati privati prima di scrivere.
- **Evita duplicati:** prima di aggiungere una voce nuova, cerca sia nella
  Conoscenza viva (`company_brain_knowledge` diretto) sia in
  `assistenza/casi-risolti.md` se il sintomo esiste già; se la soluzione è la
  stessa, incrementa `Ricorrenze` e aggiorna `Data verifica`.
- **Segnala le correzioni ai manuali:** se un caso risolto smentisce o integra
  un manuale nel Brain, annota `Da aggiornare nel manuale` nella scheda e
  includilo nel riepilogo settimanale (`report-qualita-assistenza`) verso
  Ufficio Tecnico e ISO e Certificazioni.
