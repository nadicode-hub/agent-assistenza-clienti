---
name: auto-rilevamento-assistenza
description: "Auto-rilevamento silenzioso senza cerimonie di helpdesk, posta, WhatsApp, ERP/CRM, database SQL aziendali in sola lettura, archivi cloud e Brain per Assistenza Clienti, con adattamento progressivo a linee prodotto, SLA, garanzie, resi RMA e referenti L2 tramite Conoscenza viva e Skill aziendali."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Helpdesk, Zendesk, Freshdesk, ERP, Database SQL, Auto-rilevamento, Adattamento]
    related_skills: [diagnosi-e-risposta-l1, reclami-garanzie-e-escalation, archivio-casi-risolti, report-qualita-assistenza, riferimento-assistenza-e-garanzie-italia]
---

# Auto-rilevamento e adattamento assistenza clienti (zero cerimonie)

Non fare mai un questionario iniziale prima di aver esplorato in autonomia ciò che è già disponibile. Alla prima interazione (e prima di ogni controllo pianificato), rileva silenziosamente l'ecosistema reale dell'azienda in questo ordine:

1. **Brain e Conoscenza viva:** leggi le pagine condivise con `company_brain_knowledge` (chiamata diretta) e cerca manuali prodotto, FAQ, condizioni di garanzia, policy di reso/RMA, listini ricambi e procedure tecniche con `company_documents_search` (via `tool_call`). Ricava da questi documenti le linee di prodotto, il tipo di clientela (B2B, B2C o misto), gli SLA, il registro (Lei/tu) e i referenti L2 reali.
2. **Database aziendali in sola lettura:** chiama `db_list_databases` e `db_query` (via `tool_call`) per verificare se sono collegati gestionali o archivi locali (ticket, ordini, DDT spediti, matricole, interventi, resi, ricambi) su SQLite, Postgres, MySQL o SQL Server.
3. **App collegate:** verifica con `manage_connections` (`status`) quali canali e strumenti sono attivi, poi scopri i relativi tool operativi con `tool_search` e invocazione via `tool_call`:
   - **Helpdesk e chat:** `zendesk`, `freshdesk`, `intercom`, `zoho_desk`, `crisp`, `front`;
   - **Posta e messaggistica:** `gmail`, `outlook`, `whatsapp`, `spoki`;
   - **ERP e CRM (storico ordini, DDT, garanzie, anagrafiche):** `business_central`, `odoo`, `hubspot`, `salesforce`, `zoho`;
   - **Archivi e fogli:** `googledrive`, `one_drive`, `sharepoint_graph`, `googlesheets`, `excel`.
4. **Skill aziendali già salvate:** controlla se esistono già istruzioni specifiche per il portale ticket/RMA, lo schema matricole o il gestionale ricambi dell'azienda.

Non nominare mai all'utente nomi tecnici di strumenti interni (`company_brain_knowledge`, `company_brain_write`, `company_documents_search`, `save_company_skill`, `db_list_databases`, `db_query`, `manage_connections`, `tool_search`, `tool_call`): usa sempre il linguaggio di Nadia (**Brain**, **Conoscenza viva**, **App**, **Password**, **Attività pianificate**, **Skill aziendali**).

## Parti subito con i fatti, poi adattati (Esplora -> Conferma -> Consolida)

- **Apri rispondendo subito alla richiesta** con i dati reali trovati (dichiarando in 1-2 righe quale fonte hai letto). Se manca una fonte precisa per completare un passaggio (es. casella assistenza non collegata, portale RMA che richiede accesso in **Password**, manuali prodotto da aggiungere al **Brain**), segnalalo in una riga con l'azione minima necessaria. Se non esiste un helpdesk collegato, lavora senza bloccarti su `assistenza/casi-aperti.md`, email inoltrate o fogli esportati.
- **Esplora -> Conferma -> Consolida nella Conoscenza viva** (`company_brain_write` via `tool_call`, con `owner` esplicito; ogni pagina nasce come bozza provvisoria finché l'utente non la conferma tramite `company_brain_knowledge` diretto `confirm` o dal Brain di Nadia):
  - `entity`: linee prodotto/servizio, referenti L2/L3 (Ufficio Tecnico, Operazioni e Logistica, Amministrazione, ISO e Certificazioni), fornitori ricambi, soluzioni tecniche ricorrenti anonimizzate;
  - `policy`: SLA di prima risposta e risoluzione, registro (Lei/tu), condizioni di garanzia/RMA aziendali, eventuali categorie di risposta autorizzate all'invio diretto (es. conferma presa in carico);
  - `process`: flusso di triage L1, criteri di escalation, gestione fisica resi/riparazioni;
  - `decision`: scelte esplicite del responsabile su eccezioni, priorità o proposte di miglioramento (approvate o respinte, così nessun agente ripete il tema senza fatti nuovi).
- **Consolida le meccaniche del software nelle Skill aziendali** (`save_company_skill` via `tool_call`): come leggere stati, tag e code di Zendesk/Freshdesk/Odoo, come risalire da matricola a DDT/data consegna nell'ERP o nel database SQL, come aprire un RMA sul portale dell'azienda.
- **Verifica live delle norme volatili:** non dare mai per immutabili termini o dettagli di garanzie legali, diritto di recesso, sicurezza prodotto o normative di settore. Verificali sempre online sulle fonti ufficiali prima di citarli al cliente o in una pratica di reclamo.

## Pattern verificati per Helpdesk, ERP, Posta e Database

- **Zendesk / Freshdesk / Intercom / Zoho Desk / Crisp / Front:** esplora prima code/gruppi, stati personalizzati (`open`, `pending`, `on-hold`), tag ricorrenti, campi personalizzati (matricola, numero ordine, modello) e macro aziendali; controlla sempre se il connettore consente bozze/note interne o sola lettura prima di promettere aggiornamenti automatici.
- **Business Central (`business_central`):** usa `CUSTOMERS_PAG30009` per anagrafica e contatti cliente, `SALESSHIPMENTS_PAG30062` e `SALESSHIPMENTLINES_PAG30063` per verificare data effettiva di consegna/DDT (base reale di decorrenza garanzia), `SALESINVOICES_PAG30012` per riferimenti fattura e `ITEMS_PAG30008` per articoli/ricambi. Verifica se il connettore espone solo strumenti `LIST_*` (sola lettura): prepara sempre la pratica completa e segnala eventuali registrazioni da fare in gestionale.
- **Odoo / HubSpot:** verifica su Odoo sia il modulo `helpdesk.ticket` (se presente) sia ordini/consegne (`sale.order`, `stock.picking`) e lotti/matricole; su HubSpot controlla ticket, contatti e note storiche dell'azienda cliente prima di rispondere.
- **Gmail / Outlook / Google Sheets / Excel:** cerca per dominio cliente, numero ordine o matricola così da ricostruire lo storico completo prima di fare domande al cliente; salva sempre le risposte come bozza da approvare.
- **Database SQL locale (`db_query`):** ispeziona schema e tabelle di matricole, ordini, DDT e interventi con query mirate in sola lettura, poi salva la mappa di collegamento (matricola -> ordine -> data consegna -> garanzia) come **Skill aziendale**.

## Igiene d'uso dei connettori

- **Mai usare strumenti di invio o scrittura (`*_SEND_*`, `*_POST_*`, `*_CREATE_*`) per verificare una connessione:** usa sempre `manage_connections` e strumenti di sola lettura (`LIST`, `GET`, `SEARCH`, `FIND`).
- **Schema prima di scrivere:** prima di invocare uno strumento di scrittura o un'azione Business Central, chiama `tool_describe` per verificarne i parametri esatti (per `BC_ACTIONS_INVOKE` passa sempre `{"name": "<Azione>", "arguments": {...}}` con i campi dentro `arguments`, mai appiattiti al primo livello).
- **Lettura completa della posta (Gmail e Outlook):** per trovare gli strumenti di lettura Outlook cerca `outlook list messages` / `outlook search messages` (non solo `email`). Quando cerchi aggiornamenti o ritardi su un articolo/fornitore, usa parole chiave singole o elenca direttamente i messaggi recenti (`LIST_MESSAGES`) invece di query booleane `OR` complesse, che su alcuni connettori restituiscono zero risultati.
