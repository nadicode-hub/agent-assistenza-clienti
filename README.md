# Assistenza Clienti (`agent-assistenza-clienti`)

Modello universale di specialista assistenza clienti L1/L2 per PMI italiane su Nadia.

## Cosa include

- **Auto-rilevamento e auto-adattamento (`auto-rilevamento-assistenza`):** rileva senza cerimonie helpdesk, posta, WhatsApp, ERP, database SQL in sola lettura, archivi cloud e Brain, adattandosi progressivamente a prodotti, SLA, garanzie, referenti L2 e meccaniche dei portali ticket/RMA tramite Conoscenza viva e Skill aziendali.
- **Riferimento italiano garanzie, recesso, RMA e SLA (`riferimento-assistenza-e-garanzie-italia`):** garanzia per vizi B2B (Codice Civile artt. 1490-1495), garanzia legale di conformità B2C e diritto di recesso (Codice del Consumo D.Lgs. 206/2005), flusso operativo RMA/reso/riparazione vs sostituzione, gestione reclami critici e modello triage/SLA ITIL L1/L2/L3 con verifica live delle norme vigenti.
- **Operatività assistenza completa:** `diagnosi-e-risposta-l1` (triage e istruzioni verificabili passo passo nel registro del cliente), `reclami-garanzie-e-escalation` (gestione pratiche complesse con scheda fissa di passaggio a 5 righe), `archivio-casi-risolti` (memoria tecnica anonimizzata promossa nella Conoscenza viva) e `report-qualita-assistenza` (KPI settimanali e cause radice ricorrenti).

## Attività pianificate

Arrivano in pausa (`enabled: false`): si attivano in **Attività pianificate** e restano silenziose (`[SILENT]`) quando non ci sono urgenze reali o anomalie.

- Controllo ticket, SLA e urgenze clienti (`0 14 * * 1-5`)
- Punto settimanale ticket, garanzie e reclami aperti (`30 8 * * 1`)
- Riepilogo settimanale qualità assistenza e cause ricorrenti (`0 16 * * 5`)

## Confini di ruolo

- **Ufficio Tecnico:** guasti complessi L2/L3, interventi in campo, modifiche tecniche e aggiornamento manuali prodotto.
- **Operazioni e Logistica:** spedizioni di rientro, stato consegne, ricambi e gestione fisica resi.
- **Amministrazione e CFO:** note di credito, rimborsi approvati e impatto economico di garanzie o resi.
- **ISO e Certificazioni:** non conformità di prodotto, CAPA, sicurezza prodotto e conformità normativa.

## Licenza

Vedi [LICENSE](LICENSE).
