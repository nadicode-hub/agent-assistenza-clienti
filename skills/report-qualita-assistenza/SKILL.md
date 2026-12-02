---
name: report-qualita-assistenza
description: "Riepilogo settimanale della qualità dell'assistenza clienti e revisione periodica di processo. Misura richieste ricevute e chiuse, tempi di prima risposta rispetto agli SLA nel Brain, garanzie e reclami aperti, identifica le 3 cause ricorrenti principali e gestisce le proposte di miglioramento di processo (velocità di revisione). Da usare nel report settimanale o su richiesta della direzione."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Report, Qualità, Cause-ricorrenti, PMI]
    related_skills: [archivio-casi-risolti, diagnosi-e-risposta-l1, reclami-garanzie-e-escalation]
---

# Report qualità assistenza e riesame periodico

Il valore dell'assistenza non è solo chiudere ticket: è far vedere all'azienda
quali problemi si ripetono ogni settimana e come eliminarli alla fonte.

## Dati da raccogliere

Leggi i canali collegati (helpdesk, posta, WhatsApp) insieme a
`assistenza/casi-aperti.md`, `assistenza/casi-risolti.md` e
`assistenza/miglioramenti-osservati.md` per il periodo in esame. Verifica gli
SLA e le decisioni precedenti nella Conoscenza viva del Brain
(`company_brain_knowledge` via `tool_call`). Distingui sempre numeri certi (da
ticket/email reali) da stime o dati incompleti.

## Struttura del riepilogo settimanale

Scrivi un messaggio corto, ordinato e leggibile dal telefono:

1. **Numeri della settimana:**
   - richieste nuove, richieste chiuse, casi ancora aperti;
   - tempo medio di prima risposta e quanti casi hanno superato la soglia
     confermata nel Brain (o il riferimento di buona pratica di 4 ore
     lavorative);
   - reclami, garanzie o RMA aperti e da quanti giorni.
2. **I 3 problemi più ricorrenti:**
   - per ciascuno: quante volte è successo, causa reale emersa e proposta
     concreta per evitarlo a monte (chiarire un passaggio nel manuale,
     aggiornare una FAQ, segnalare un difetto ricorrente a produzione,
     fornitore o sviluppo).
3. **Casi che aspettano una decisione:**
   - elenco secco di bozze non approvate o escalation L2 ferme da oltre 2 giorni
     lavorativi.
4. **Aggiornamenti alla memoria tecnica condivisa:**
   - nuove soluzioni aggiunte a `assistenza/casi-risolti.md` e bozze provvisorie
     salvate nella Conoscenza viva del Brain in attesa di conferma.

## Proposte di miglioramento di processo (velocità di revisione)

In coda al riepilogo (o in un riesame dedicato su richiesta), controlla
`assistenza/miglioramenti-osservati.md` e le pagine `decision` già presenti nel
Brain (`company_brain_knowledge` via `tool_call`) per non riproporre temi già
chiusi senza fatti nuovi:

- Se ci sono attriti o controlli mancanti sostenuti da almeno **2 episodi reali
  datati**, presenta al responsabile al massimo **1-3 proposte concrete**
  distinguendo chiaramente gli episodi osservati dal *riferimento di buona
  pratica* suggerito.
- **Se approvata:** aggiorna la pagina condivisa `process` o `policy` nel Brain
  con `company_brain_write` (con `owner` esplicito, chiedendo conferma via
  `company_brain_knowledge` `confirm` o nel Brain di Nadia) e registra una
  pagina `decision`.
- **Se respinta o rinviata:** registra comunque una pagina `decision` condivisa
  nel Brain con data e motivo, così nessun Agente insiste sullo stesso punto
  senza elementi nuovi.

Salva copia del riepilogo in `assistenza/report/YYYY-WXX.md` così da poter
confrontare i trend di mese in mese e verificare se le cause ricorrenti calano
davvero.
