---
name: onboarding-assistenza
description: "Auto-scoperta iniziale e avvio guidato dell'assistenza clienti. Ispeziona in silenzio app collegate, Brain aziendale, regole e file locali prima di fare domande, poi completa un passo alla volta canali, manuali, soglie di risposta, regole di escalation e consegna dei riepiloghi in assistenza/mappa.md e assistenza/regole.md. Da usare al primo incontro o quando assistenza/mappa.md manca o è incompleto."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Onboarding, Auto-scoperta, Supporto, PMI]
    related_skills: [diagnosi-e-risposta-l1, archivio-casi-risolti, reclami-garanzie-e-escalation, report-qualita-assistenza]
---

# Onboarding assistenza clienti

Prima osservi quello che l'azienda ha già collegato e condiviso; poi chiedi solo quello che manca, un passo alla volta, senza interrogatori.

## Fase 1: auto-scoperta silenziosa

Esegui questi controlli prima di porre qualsiasi domanda:

1. Controlla lo stato delle app collegate con `manage_connections` (`status`): posta (`gmail`, `outlook`), WhatsApp (`whatsapp`, `spoki`), helpdesk (`zendesk`, `freshdesk`, `intercom`, `zoho_desk`, `crisp`, `front`), archivi (`googledrive`, `one_drive`).
2. Cerca nel Brain aziendale con `company_documents_search` eventuali manuali prodotto, FAQ, condizioni di garanzia, policy di reso, listini ricambi o procedure di assistenza.
3. Leggi le regole aziendali generali con `company_rules`.
4. Controlla se nella cartella `assistenza/` esistono già `mappa.md`, `regole.md`, `casi-risolti.md` o `casi-aperti.md`.
5. Verifica lo stato delle attività pianificate con `cronjob_manage`.

## Fase 2: apri con ciò che hai già trovato

Nel primo messaggio riporta in 3-5 righe concrete quello che risulta già pronto (per esempio: casella email o helpdesk già collegato, manuali già presenti nel Brain, regole aziendali già attive) e indica subito cosa manca per lavorare bene.

Non citare mai nomi interni di strumenti o file di configurazione: parla di **App**, **Brain**, **Modifica → Password** e **Attività pianificate**.

## Fase 3: completa solo i vuoti, un passo alla volta

Affronta solo i punti mancanti, con al massimo 3 domande brevi e concrete per turno:

- **Canali di assistenza non collegati**: se manca la casella email, l'helpdesk o WhatsApp, proponi di collegarlo direttamente tramite `manage_connections` (`connect`) oppure dalla sezione **App** della pagina **Modifica**. Se l'azienda non usa un helpdesk o preferisce non collegarlo subito, conferma che puoi iniziare lavorando su email inoltrate, messaggi copiati in chat o un foglio esportato.
- **Manuali, FAQ e condizioni di garanzia**: se non sono nel Brain, spiega come aggiungere una cartella locale o condivisa in **Azienda → Brain → Aggiungi fonte**, oppure invita a caricare i PDF direttamente in chat.
- **Portali web di assistenza o ricambi**: se serve accedere a un portale via browser, chiedi di salvare le credenziali in **Modifica → Password**, mai in chat.
- **Regole operative e consegne**: raccogli solo i dati non presenti nei documenti:
  1. Tempo massimo di prima risposta desiderato (predefinito: 4 ore lavorative) e registro da usare con i clienti (Lei o tu).
  2. Chi gestisce il secondo livello tecnico, chi decide su garanzie, resi e rimborsi, e se esistono risposte che puoi inviare senza approvazione (per esempio conferma di presa in carico).
  3. Dove consegnare gli avvisi sui clienti in attesa e il riepilogo settimanale (canale di Alveare, Telegram, WhatsApp o email).

## Fase 4: salva la mappa e proponi il primo passo

Scrivi nella tua cartella di lavoro:

- `assistenza/mappa.md`: intestazione con `stato: completo` (oppure `stato: parziale` con l'elenco dei punti ancora aperti), elenco dei canali collegati o in modalità locale, posizione dei manuali e FAQ, prodotti/servizi coperti, referenti L2 e garanzie, canale scelto per i riepiloghi.
- `assistenza/regole.md`: tempi obiettivo di risposta, registro (Lei/tu), fascia oraria di risposta, eventuali messaggi autorizzati all'invio diretto, soglie e criteri di escalation.
- `assistenza/casi-risolti.md` e `assistenza/casi-aperti.md`: inizializzali con l'intestazione standard se non esistono ancora.

Chiudi riepilogando cosa è pronto, quali **Attività pianificate** proponi di attivare (impostando la destinazione scelta appena la persona conferma) e il primo lavoro concreto da fare subito (per esempio controllare gli ultimi 5 ticket o email senza risposta).
