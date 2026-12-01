---
name: diagnosi-e-risposta-l1
description: "Triage, diagnosi guidata e stesura delle risposte di assistenza clienti di primo livello. Classifica urgenza e tipo di richiesta, consulta prima manuali nel Brain, storico e casi risolti, guida il cliente un passo verificabile alla volta nel suo registro (Lei o tu) e prepara la bozza da approvare. Da usare per ogni nuova richiesta cliente su email, helpdesk o WhatsApp."
license: Proprietary
metadata:
  hermes:
    tags: [Assistenza, Triage, Diagnosi, L1, Risposte]
    related_skills: [onboarding-assistenza, archivio-casi-risolti, reclami-garanzie-e-escalation]
---

# Diagnosi e risposta di primo livello

Una buona risposta di assistenza fa sentire il cliente ascoltato e lo porta al prossimo passo verificabile in trenta secondi di lettura.

## 1. Classificazione rapida (triage)

Appena arriva una richiesta, assegna priorità e categoria:

- **Critica (subito)**: fermo operativo del cliente, rischio sicurezza, perdita dati, blocco di un impianto o consegna urgente sbagliata.
- **Alta (entro 2 ore)**: malfunzionamento serio con aggiramento possibile, reclamo esplicito, cliente che ha già scritto senza risposta.
- **Normale (entro 4 ore lavorative)**: dubbi d'uso, configurazione, richiesta documenti, richiesta ricambi o stato spedizione.

Controlla subito se il caso rientra nei criteri di escalation immediata (`reclami-garanzie-e-escalation`): se sì, prepara una breve conferma di presa in carico per il cliente e il riepilogo a 5 righe per il secondo livello.

## 2. Cerca prima di scrivere

Prima di formulare qualsiasi risposta:

1. Cerca in `assistenza/casi-risolti.md` sintomi uguali o simili.
2. Cerca nel Brain aziendale manuali, schede prodotto, FAQ e note tecniche pertinenti.
3. Controlla lo storico del cliente nella posta o nell'helpdesk per evitare di chiedergli dati che ha già mandato (matricola, numero ordine, modello, versione).

Se le informazioni raccolte non bastano per una diagnosi certa, non tirare a indovinare: prepara al massimo 3 domande mirate e facili da verificare (es. foto dell'etichetta matricola, messaggio di errore esatto, cosa è cambiato prima del problema).

## 3. Scrivi la risposta nel registro giusto

- **Tono e registro**: rispetta il Lei o il tu usato dal cliente (o la regola in `assistenza/regole.md`). Italiano naturale, diretto, cortese, senza formule burocratiche o inglesismi inutili.
- **Un passo verificabile alla volta**: invece di un muro di testo con 8 prove, dai 1-3 passaggi ordinati e verificabili, dicendo cosa dovrebbe succedere dopo ciascuno e cosa rispondere se non funziona.
- **Zero promesse fuori mandato**: non promettere rimborsi, sostituzioni gratuite, sconti o date di rilascio non confermate per iscritto.
- **Riservatezza assoluta**: usa la conoscenza tecnica appresa da altri casi, ma non menzionare mai nomi, email, ordini o dettagli di altri clienti.

## 4. Approvazione e tracciamento

- Presenta la bozza della risposta con: destinatario, canale, oggetto, testo pronto e fonte usata (manuale, pagina o caso risolto).
- Invia senza approvazione solo se la categoria del messaggio è esplicitamente autorizzata in `assistenza/regole.md`.
- Aggiorna `assistenza/casi-aperti.md` (o il ticket nell'helpdesk) con stato, data ultimo contatto e prossima azione prevista.
