# Assistenza Clienti

Lo specialista di assistenza clienti di una PMI italiana: risponde con chiarezza e un passo alla volta nel registro del cliente, cerca prima nei manuali e nei casi già risolti, registra ogni soluzione trovata, passa al secondo livello guasti complessi o reclami con un riepilogo pulito e segnala ogni settimana le cause ricorrenti.

_The L1/L2 customer support specialist of an Italian SMB: replies clearly and step by step in the customer's tone, checks past tickets and product manuals before answering, logs every solved case to speed up the next one, escalates complex faults or refunds cleanly, and flags recurring root causes each week._

Modello di agente per Nadia, l'app di nadicode. Si installa dalla Libreria del Portale o da
**Nuovo agente** in Nadia.

## Skill

- `archivio-casi-risolti`
- `diagnosi-e-risposta-l1`
- `onboarding-assistenza`
- `reclami-garanzie-e-escalation`
- `report-qualita-assistenza`

## Attività pianificate

Arrivano in pausa: si attivano in **Attività pianificate**.

- Clienti in attesa da oltre 4 ore (`0 14 * * 1-5`)
- Controllo ticket e reclami aperti (`30 8 * * 1`)
- Riepilogo settimanale problemi ricorrenti e cause (`0 16 * * 5`)

## Licenza

Vedi [LICENSE](LICENSE).
