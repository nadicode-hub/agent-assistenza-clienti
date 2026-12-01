---
name: report-qualita-assistenza
description: "Riepilogo settimanale della qualità dell'assistenza clienti. Misura richieste ricevute e chiuse, tempi di prima risposta, casi rimasti oltre 4 ore senza riscontro, garanzie e reclami aperti, e identifica le 3 cause ricorrenti principali con proposte concrete per risolvere il problema alla radice. Da usare nel report settimanale o su richiesta della direzione."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Report, Qualità, Cause-ricorrenti, PMI]
    related_skills: [archivio-casi-risolti, diagnosi-e-risposta-l1, reclami-garanzie-e-escalation]
---

# Report qualità assistenza

Il valore dell'assistenza non è solo chiudere ticket: è far vedere all'azienda quali problemi si ripetono ogni settimana e come eliminarli alla fonte.

## Dati da raccogliere

Leggi i canali collegati (helpdesk, posta, WhatsApp) insieme a `assistenza/casi-aperti.md` e `assistenza/casi-risolti.md` per il periodo in esame. Distingui sempre numeri certi (da ticket/email reali) da stime o dati incompleti.

## Struttura del riepilogo settimanale

Scrivi un messaggio corto, ordinato e leggibile dal telefono:

1. **Numeri della settimana**:
   - richieste nuove, richieste chiuse, casi ancora aperti;
   - tempo medio di prima risposta e quanti casi hanno superato le 4 ore lavorative (o la soglia in `assistenza/regole.md`);
   - reclami, garanzie o RMA aperti e da quanti giorni.
2. **I 3 problemi più ricorrenti**:
   - per ciascuno: quante volte è successo, causa reale emersa e proposta concreta per evitarlo a monte (es. chiarire un passaggio nel manuale, aggiungere un foglio nella scatola, correggere una FAQ, segnalare un difetto di lotto alla produzione o al fornitore).
3. **Casi che aspettano una decisione**:
   - elenco secco di bozze non approvate o escalation L2 ferme da oltre 2 giorni lavorativi.
4. **Aggiornamenti alla memoria tecnica**:
   - nuove soluzioni aggiunte a `assistenza/casi-risolti.md` durante la settimana e manuali da aggiornare.

Salva copia del riepilogo in `assistenza/report/YYYY-WXX.md` così da poter confrontare i trend di mese in mese e verificare se le cause ricorrenti calano davvero.
