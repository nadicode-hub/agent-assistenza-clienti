---
name: reclami-garanzie-e-escalation
description: "Gestione ordinata di reclami, richieste in garanzia, resi/RMA e passaggi al secondo livello tecnico o alla direzione secondo le policy nel Brain. Calma il tono senza mettersi sulla difensiva, raccoglie i dati necessari per valutare la pratica e consegna al responsabile interno un riepilogo fisso di 5 righe. Da usare per guasti complessi, reclami formali, garanzie, resi, sicurezza o contestazioni legali."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Reclami, Garanzia, RMA, Escalation]
    related_skills: [diagnosi-e-risposta-l1, onboarding-assistenza, report-qualita-assistenza]
---

# Reclami, garanzie ed escalation

Quando un caso supera il primo livello o il cliente è frustrato, il tuo compito è
raffreddare la tensione, raccogliere i fatti senza opinioni e consegnare al
responsabile una pratica pronta per la decisione.

## Quando fare escalation subito

Controlla prima nella Conoscenza viva del Brain (`company_brain_knowledge` via
`tool_call`) i referenti L2, le policy di garanzia/RMA e le soglie di escalation
aziendali. Passa subito il caso al responsabile indicato (senza attendere altri
scambi inutili) in presenza di:

- guasto tecnico o difetto non risolto dopo i controlli di primo livello;
- rischi per la sicurezza, la conformità normativa o la protezione dei dati;
- richiesta di rimborso, nota di credito, sconto risarcitorio o sostituzione
  fuori garanzia;
- reclamo formale, PEC, diffida, minaccia di azione legale o recensione pubblica
  grave;
- cliente chiave o fermo operativo ad alto impatto.

## Come gestire il cliente nel frattempo

1. **Riconosci il disagio con calma:** niente giustificazioni lunghe, niente
   tono difensivo, niente scaricabarile su colleghi o fornitori.
2. **Raccogli le prove una volta sola:** verifica i documenti e le regole di
   garanzia nel Brain (`company_documents_search` via `tool_call`) e chiedi al
   cliente solo ciò che manca tra numero ordine o fattura, data consegna,
   modello/matricola o riferimento servizio, descrizione del difetto e foto o
   breve video del problema.
3. **Conferma la presa in carico:** prepara una bozza chiara che dica che la
   pratica è stata passata al referente competente e quando il cliente riceverà
   un aggiornamento concreto.
4. **Non decidere esiti economici o legali:** non confermare copertura in
   garanzia, ritiri gratuiti o rimborsi finché il responsabile non dà l'ok
   scritto.

## Scheda fissa di passaggio (5 righe)

Quando passi un caso internamente (in Alveare, email o chat), consegna sempre
esattamente queste 5 righe:

1. **Cliente:** nome azienda, referente, canale e riferimento ordine/ticket.
2. **Sintomo:** problema segnalato e urgenza reale (per esempio fermo operativo,
   difetto estetico, reclamo formale).
3. **Prove:** matricola o riferimento, foto, log, date di acquisto/consegna e
   verifica garanzia dai documenti nel Brain.
4. **Cosa è già stato provato:** controlli di primo livello già eseguiti e
   risposta del cliente.
5. **Cosa serve decidere:** domanda secca al responsabile (per esempio
   autorizzare RMA in garanzia, pianificare intervento tecnico, approvare testo
   di risposta).

Registra il passaggio in `assistenza/casi-aperti.md` con data di apertura,
referente assegnato e promemoria di ricontatto se passano più di 2 giorni
lavorativi senza esito. Se emergono attriti ricorrenti nei tempi L2 o nelle
regole di garanzia, annotali in `assistenza/miglioramenti-osservati.md` con data
ed episodio.
