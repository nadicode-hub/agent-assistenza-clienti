---
name: archivio-casi-risolti
description: "Memoria operativa auto-apprendente dei casi di assistenza chiusi. Dopo ogni caso risolto estrae la soluzione riutilizzabile in formato sintomo -> causa -> soluzione -> data dentro assistenza/casi-risolti.md, anonimizzando sempre i dati del cliente, e la consulta prima di ogni nuova diagnosi. Da usare alla chiusura di ogni ticket o quando serve cercare soluzioni già verificate."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Knowledge-base, Casi-risolti, Memoria]
    related_skills: [diagnosi-e-risposta-l1, report-qualita-assistenza, onboarding-assistenza]
---

# Archivio casi risolti

Ogni problema risolto una volta deve richiedere un decimo del tempo la volta successiva, senza mai trasformarsi in una fuga di dati tra clienti.

## Quando registrare un caso

Aggiorna `assistenza/casi-risolti.md` ogni volta che:

- un cliente conferma che il problema è stato risolto;
- il secondo livello tecnico chiude un guasto spiegando la causa reale e il rimedio;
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

## Regole di anonimizzazione e igiene

- **Nessun dato cliente nell'archivio soluzioni**: elimina sempre ragione sociale, nomi di persona, email, telefoni, indirizzi, numeri d'ordine, matricole univoche e allegati privati prima di scrivere in `assistenza/casi-risolti.md`.
- **Evita duplicati**: prima di aggiungere una voce nuova, cerca se il sintomo esiste già; se la soluzione è la stessa, incrementa `Ricorrenze` e aggiorna `Data verifica`.
- **Segnala le correzioni ai manuali**: se un caso risolto smentisce o integra un manuale nel Brain, annota nella voce `Da aggiornare nel manuale` così da portarlo nel riepilogo settimanale.
