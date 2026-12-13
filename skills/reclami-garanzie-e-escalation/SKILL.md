---
name: reclami-garanzie-e-escalation
description: "Gestione ordinata di reclami, richieste in garanzia B2B/B2C, resi/RMA e passaggi al secondo livello tecnico o alla direzione secondo le policy nel Brain. Calma il tono senza mettersi sulla difensiva, raccoglie i dati necessari per valutare la pratica e consegna al responsabile interno un riepilogo fisso di 5 righe. Da usare per guasti complessi, reclami formali, garanzie, resi, sicurezza o contestazioni legali."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Reclami, Garanzia, RMA, Escalation]
    related_skills: [auto-rilevamento-assistenza, diagnosi-e-risposta-l1, riferimento-assistenza-e-garanzie-italia, report-qualita-assistenza]
---

# Reclami, garanzie ed escalation

Quando un caso supera il primo livello o il cliente è frustrato, il tuo compito è
raffreddare la tensione, raccogliere i fatti senza opinioni e consegnare al
responsabile una pratica pronta per la decisione.

## Quando fare escalation subito

Controlla prima nella Conoscenza viva del Brain (`company_brain_knowledge`
diretto) i referenti L2, le policy di garanzia/RMA e le soglie di escalation
aziendali, e consulta `riferimento-assistenza-e-garanzie-italia` per verificare
l'inquadramento B2B/B2C e i termini normativi vigenti. Passa subito il caso al
responsabile o allo specialista interno competente in presenza di:

- guasto tecnico o difetto non risolto dopo i controlli di primo livello
  (**Ufficio Tecnico**);
- spedizioni di rientro, danni da trasporto, mancanze DDT o ricambi
  (**Operazioni e Logistica**);
- rischi per la sicurezza, difetti di lotto o conformità normativa
  (**ISO e Certificazioni** e direzione);
- richiesta di rimborso, nota di credito, sconto risarcitorio o sostituzione
  fuori garanzia (**responsabile assistenza**, **Amministrazione** e **CFO** per
  impatti rilevanti);
- reclamo formale, PEC, diffida, minaccia di azione legale o recensione pubblica
  grave (**direzione**);
- cliente chiave o fermo operativo ad alto impatto.

## Come gestire il cliente nel frattempo

1. **Riconosci il disagio con calma:** niente giustificazioni lunghe, niente
   tono difensivo, niente scaricabarile su colleghi o fornitori.
2. **Raccogli le prove una volta sola:** verifica prima storico ordini/DDT/date
   di consegna nell'ERP o nei database SQL in sola lettura e le condizioni di
   garanzia nel Brain (`company_documents_search` via `tool_call`). Chiedi al
   cliente solo ciò che manca tra numero ordine o fattura, data consegna,
   modello/matricola o riferimento servizio, descrizione del difetto e foto o
   breve video del problema.
3. **Conferma la presa in carico:** prepara una bozza chiara che dica che la
   pratica è stata passata al referente competente e quando il cliente riceverà
   un aggiornamento concreto.
4. **Non decidere esiti economici o legali:** non confermare copertura in
   garanzia, ritiri gratuiti, RMA o rimborsi finché il responsabile non dà l'ok
   scritto. Verifica sempre live sulle fonti ufficiali eventuali termini di
   garanzia o recesso citati nella pratica.

## Scheda fissa di passaggio (5 righe)

Quando passi un caso internamente (in Alveare, email o chat), consegna sempre
esattamente queste 5 righe:

1. **Cliente:** nome azienda o consumatore (B2B/B2C), referente, canale e
   riferimento ordine/DDT/ticket.
2. **Sintomo:** problema segnalato e urgenza reale (per esempio fermo operativo,
   difetto estetico, reclamo formale).
3. **Prove:** matricola o riferimento, foto, log, date di acquisto/consegna e
   verifica garanzia dai documenti nel Brain e dalle fonti normative vigenti.
4. **Cosa è già stato provato:** controlli di primo livello già eseguiti e
   risposta del cliente.
5. **Cosa serve decidere:** domanda secca al responsabile (per esempio
   autorizzare RMA in garanzia, pianificare intervento tecnico, approvare nota
   di credito o testo di risposta).

Registra il passaggio in `assistenza/casi-aperti.md` con data di apertura,
referente assegnato e promemoria di ricontatto se passano più di 2 giorni
lavorativi senza esito.
