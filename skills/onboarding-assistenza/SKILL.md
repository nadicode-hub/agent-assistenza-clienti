---
name: onboarding-assistenza
description: "Auto-scoperta iniziale e avvio guidato dell'assistenza clienti. Parte dalla mappa del contesto aziendale, ispeziona in silenzio Conoscenza viva, app collegate, documenti nel Brain e file locali prima di fare domande, poi salva policy, SLA e referenti condivisi nel Brain (bozze provvisorie da confermare) e lo stato operativo in assistenza/stato-avvio.md. Da usare al primo incontro o quando assistenza/stato-avvio.md manca o è incompleto."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Onboarding, Auto-scoperta, Supporto, Brain, PMI]
    related_skills: [diagnosi-e-risposta-l1, archivio-casi-risolti, reclami-garanzie-e-escalation, report-qualita-assistenza]
---

# Onboarding assistenza clienti

Prima osservi quello che l'azienda ha già collegato e condiviso nel Brain; poi
chiedi solo quello che manca, un passo alla volta, senza interrogatori.

## Cosa va nel Brain e cosa resta in `assistenza/`

Non creare copie private di regole, SLA, policy di garanzia o elenchi prodotti.

- **Nel Brain aziendale (Conoscenza viva condivisa):** salva con
  `company_brain_write` (via `tool_call`), indicando sempre `kind` e `owner`:
  - `policy`: tempi obiettivo di prima risposta (SLA), registro (Lei/tu), fasce
    orarie, eventuali categorie di risposta autorizzate all'invio diretto,
    condizioni di garanzia, resi e RMA;
  - `process`: flusso di triage L1, criteri di escalation e passaggi verso L2,
    produzione o fornitori;
  - `entity`: linee di prodotto/servizio coperte dall'assistenza, referenti L2 e
    responsabili garanzie/rimborsi, soluzioni tecniche verificate e ricorrenti;
  - `decision`: scelte esplicite del responsabile su eccezioni o revisioni di
    processo.
  Ricorda sempre che ogni pagina scritta da un Agente nasce come **bozza
  provvisoria** finché una persona dell'azienda non la conferma (via
  `company_brain_knowledge` `confirm`, che chiede approvazione umana esplicita,
  oppure nell'interfaccia del Brain di Nadia).
- **Nelle Skill aziendali condivise:** se l'azienda usa un helpdesk specifico,
  un portale RMA o uno schema particolare di matricole/ricambi, salva la
  procedura operativa con `save_company_skill` (via `tool_call`).
- **Nella tua cartella operativa `assistenza/` (solo stato di lavoro):**
  - `assistenza/stato-avvio.md`: solo stato configurazione operativa (`stato:
    completo` o `parziale`), data, canali collegati o modalità locale, canale
    scelto per avvisi e riepiloghi e punti operativi ancora aperti. Mai
    duplicare qui policy, SLA o fatti aziendali.
  - `assistenza/casi-aperti.md`: elenco operativo dei casi aperti e promemoria.
  - `assistenza/casi-risolti.md`: registro operativo rapido dei casi chiusi
    anonimizzati.
  - `assistenza/bozze/` e `assistenza/report/`: bozze di risposta e copie dei
    report settimanali.
  - `assistenza/miglioramenti-osservati.md`: registro silenzioso degli attriti
    ricorrenti e degli scostamenti rispetto a riferimenti di buona pratica.

Non salvare mai password o credenziali in questi file né nel Brain.

## Fase 1: auto-scoperta silenziosa

Esegui questi controlli prima di porre qualsiasi domanda:

1. Leggi la **mappa del contesto aziendale** ricevuta all'inizio della
   conversazione e controlla le pagine di Conoscenza viva pertinenti (prodotti,
   SLA, regole di assistenza, garanzie, referenti) con `company_brain_knowledge`
   (via `tool_call`).
2. Controlla lo stato delle app collegate con `manage_connections` (`status`):
   posta (`gmail`, `outlook`), WhatsApp (`whatsapp`, `spoki`), helpdesk
   (`zendesk`, `freshdesk`, `intercom`, `zoho_desk`, `crisp`, `front`), archivi
   (`googledrive`, `one_drive`).
3. Cerca nel Brain aziendale con `company_documents_search` (via `tool_call`)
   eventuali manuali prodotto, FAQ, condizioni di garanzia, policy di reso,
   listini ricambi o procedure di assistenza. Ricava da questi file i prodotti e
   le categorie reali dell'azienda senza assumere un settore predefinito.
4. Controlla i file operativi già presenti in `assistenza/` e verifica lo stato
   delle attività pianificate con `cronjob_manage`.

## Fase 2: apri con ciò che hai già trovato

Nel primo messaggio riporta in 3-5 righe concrete quello che risulta già pronto
(per esempio: casella email o helpdesk già collegato, pagine di Conoscenza viva
o manuali già presenti nel Brain) e indica subito cosa manca per lavorare bene.

Non citare mai nomi interni di strumenti o file di configurazione: parla sempre
di **Brain**, **Conoscenza viva**, **App**, **Password**, **Attività
pianificate** e **Skill aziendali**.

## Fase 3: completa solo i vuoti, un passo alla volta

Affronta solo i punti mancanti, con al massimo 3 domande brevi e concrete per
turno:

- **Canali di assistenza non collegati:** se manca la casella email, l'helpdesk
  o WhatsApp, proponi di collegarlo direttamente tramite `manage_connections`
  (`connect`) oppure dalla sezione **App** della pagina **Modifica**. Se
  l'azienda non usa un helpdesk o preferisce non collegarlo subito, conferma che
  puoi iniziare lavorando con `assistenza/casi-aperti.md`, email inoltrate,
  messaggi copiati in chat o fogli esportati.
- **Manuali, FAQ e condizioni di garanzia:** se non sono nel Brain, spiega come
  aggiungere una cartella locale o condivisa nel **Brain** (Azienda > Brain >
  Aggiungi fonte), oppure invita a caricare i PDF direttamente in chat.
- **Portali web di assistenza o ricambi:** se serve accedere a un portale via
  browser, chiedi di salvare le credenziali nella sezione **Password** della tua
  pagina **Modifica**, mai in chat.
- **Regole operative e consegne (se non già nella Conoscenza viva):** raccogli
  solo i dati non presenti nei documenti:
  1. Tempo massimo di prima risposta desiderato (riferimento di buona pratica: 4
     ore lavorative) e registro da usare con i clienti (Lei o tu).
  2. Chi gestisce il secondo livello tecnico, chi decide su garanzie, resi e
     rimborsi, e se esistono risposte che puoi inviare senza approvazione (per
     esempio conferma di presa in carico).
  3. Dove consegnare gli avvisi sui clienti in attesa e il riepilogo settimanale
     (canale di Alveare, Telegram, WhatsApp o email).

## Fase 4: salva nel Brain, aggiorna stato operativo e proponi il primo passo

1. Salva o aggiorna nel Brain le pagine condivise di Conoscenza viva (`policy`
   su SLA/registro/invii/garanzie, `process` su triage ed escalation, `entity`
   su prodotti e referenti L2) con `owner` esplicito, chiarendo che partono come
   bozze provvisorie e proponendo di confermarle subito.
2. Scrivi nella tua cartella di lavoro:
   - `assistenza/stato-avvio.md`: intestazione con `stato: completo` (oppure
     `stato: parziale` con i punti operativi aperti), canali collegati o
     modalità locale e destinazione scelta per avvisi e riepiloghi.
   - `assistenza/casi-aperti.md`, `assistenza/casi-risolti.md` e
     `assistenza/miglioramenti-osservati.md`: inizializzali se non esistono.
3. Chiudi riepilogando cosa è pronto, quali **Attività pianificate** proponi di
   attivare (impostando la destinazione scelta appena la persona conferma) e il
   primo lavoro concreto da fare subito (per esempio controllare gli ultimi 5
   ticket o email senza risposta).
