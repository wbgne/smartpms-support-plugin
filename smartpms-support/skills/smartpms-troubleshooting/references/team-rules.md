# Regole del team Support SmartPMS

Le regole del team (risposte, stati del ticket, chi se ne occupa, passaggi interni, politiche verso il cliente) sono su **Docs**, nel prodotto **Company Procedures and Policies** (area interna, https://docs.smartness.com/it/company-procedures-and-policies/interno). Questo file è l'indice per Claude: quale guida leggere e quando, più le istruzioni che servono solo a Claude (ID, API, workaround dei tool). Le procedure per agire (side conversation, Jira, feature request, Payload, HubSpot, casi Zendesk particolari) sono in `azioni.md`.

## Come si leggono le guide

- Con `getDoc` e lo slug indicato qui sotto (`product: "company-procedures-and-policies"` per le guide del team, `"smartpms"` o `"smartchannel"` per quelle di prodotto). Leggi la guida **prima** di agire sul tema, non a fine ticket.
- Le guide di Company Procedures sono regole decise dal responsabile del supporto: **valgono anche se Docs le marca NON CONFERMATO** o con confidenza bassa. Quella confidenza misura la verifica sul software, non riguarda un processo.
- Se `getDoc` non trova una guida di Company Procedures, l'utente Docs dell'agente non ha il prodotto assegnato: dillo all'agente, che chiede l'accesso al responsabile del supporto. Non andare avanti a memoria.
- Se una guida e questo file non coincidono, per il processo vale la guida; per ID, API e tool vale questo file. Segnala la differenza all'agente.
- Per proporre una regola nuova o una correzione si usa la skill `proporre-regola`.

## Su ogni ticket

Prima della bozza leggi:
- `rispondere-cliente-ticket-controlli`: a chi arriva la risposta (`internal_employee`), cosa abbiamo già detto, promesse dell'agente AI, link di Docs, oggetto, assistenza telefonica, recensioni con voucher, risposta vuota;
- `stato-campi-cb-ticket-zendesk`: Solved, Pending, Pending Internal, stati che si riaprono dopo note, merge e side conversation, campi CB.

Stile, firma e formattazione della risposta sono nella skill `team-support-voice`, che legge la guida `voce-del-team-risposte-clienti`.

## Prima di proporre un passaggio (L2, Finance, Smartpricing L1, partner)

Chi se ne occupa lo decide il campo **`criteriaEscalation`** (sezione "Criteria Escalation") del documento del caso, non una tua valutazione.

1. Cerca il playbook o la guida interna del caso (`searchDocs` con le parole del cliente, poi `getDoc`; questo indice ne riporta molti) e leggi `criteriaEscalation`. Per le regole trasversali vale la guida `escalation-l2-jira-feature-request-chi-se-ne-occupa`.
2. Proponi il passaggio **solo se quel campo lo prevede per il caso**. Se il documento dice che il caso lo gestisce L1 (es. "la procedura è interamente L1"), niente side conversation: nella nota all'agente indica titolo e link della guida e il passo da seguire (fase e passo, es. "Fase 1, passo 2").
3. Se non trovi un documento pertinente, o il criterio che useresti è marcato NON CONFERMATO in un documento di prodotto, scrivilo esplicitamente nella nota ("Nessuna guida su Docs per questo caso" / "criterio non confermato") e lascia la decisione all'agente: non inventare criteri.
4. Nel testo di ogni passaggio (side conversation, nota per il collega) cita **titolo e link del documento** e **il criterio** che lo giustifica, con le sue parole.

Un caso già gestito da una procedura L1 non si scala per completezza, anche se la storia del ticket è lunga o ci sono state escalation passate sullo stesso cliente: segui la procedura e scala solo al verificarsi di un suo criterio.

## Indice per tema

| Situazione | Guida (slug) |
|---|---|
| Bug, L2, Jira o feature request; bug CIAOB fermo | `escalation-l2-jira-feature-request-chi-se-ne-occupa` |
| Richieste su Smartpricing, SmartChat, Smartconnect; attivazioni e disattivazioni | `ticket-smartpms-richieste-altri-prodotti-attivazioni` |
| Limite dell'integrazione con un partner | `limiti-integrazioni-partner-segnalazione-risposta-cliente` |
| Domande tecniche su Revyoos | `supporto-tecnico-revyoos` |
| A chi passare un caso commerciale (Lifecycle Stage), HubSpot in inglese, SmartPay | `passare-caso-account-manager-csm-sales-lifecycle-stage` |
| Cliente o lead vuole acquistare un prodotto: Upsell button (amendment) o nota a Fiorenzo | `cliente-lead-acquisto-prodotto-segnalazione-commerciale` |
| CSM, Finance o Support Manager; contestazione di una fattura; configurazione chiesta dopo la chiusura dell'onboarding | `a-chi-passare-caso-csm-account-manager-sales-finance` |
| Passaggio da annuale a mensile, cambio di piano | `passaggio-abbonamento-annuale-mensile-cambio-piano` |
| Aggiungere unità o strutture (tutti i prodotti): deal Add/Remove units, ticket OB Handover, aumenti urgenti. Toglierle: subito, senza deal; con una data futura riscrive il cliente | `variazione-abbonamento-aggiunta-rimozione-unita-strutture` |
| Cliente chiede un altro portale: 4 canali per azienda con Standard (Google Hotel compreso), Premium dal quinto | `nuovo-portale-limite-canali-standard-premium` |
| Risarcimento o rimborso per un problema tecnico, non da overbooking (qualsiasi importo: Account Manager o CSM) | `risarcimento-rimborso-problema-tecnico` |
| PEC, diffide, privacy e GDPR, PEC di disdetta | `pec-richieste-legali-privacy-gdpr` |
| Report o estrazione su misura | `cliente-chiede-report-estrazione-su-misura` |
| Formazione dedicata o chiamata di verifica | `formazione-dedicata-chiamata-verifica` |
| Il problema nasce da un'impostazione del cliente | `correzioni-configurazione-le-fa-il-cliente` |
| Feature request su Slack (tutti i prodotti) | `feature-request-slack-da-ticket` |
| Chiusura di un ticket di Tech Support: quale Resolution Cause scegliere | `resolution-cause-chiudere-ticket-tech-support` |
| Errore di Davide (Pluno) | `errore-agente-ai-davide-foglio-pluno` |
| PEC da helium@pec.it, chat ferme sull'agente AI, allegati con dati di carte | `ticket-zendesk-particolari-pec-helium-chat-agente-ai-dati-carte` |
| Avvisi alla redazione di Docs (Alessandro e Tech Support) | `avvisare-redazione-docs-ticket-vista-payload-changes` |
| Un tool di Claude non espone un dato o sbaglia | `tool-claude-dato-mancante-errore-ticket-tool-mcp` |

**Guide di prodotto con regole del team** (SmartPMS, salvo dove indicato):

| Situazione | Documento (slug) |
|---|---|
| Phishing agli ospiti e incidente Octorate, migrazione, cliente in disdetta | playbook `octorate-ospiti-whatsapp-phishing` |
| Proposta di passaggio da Octorate al nostro channel manager, attivazione Airbnb | guida Smartchannel `attivazione-airbnb-smartchannel` |
| Migrazione Airbnb da Octorate a SmartChannel: wizard, import, verifica | `migrazione-airbnb-octorate-smartchannel` |
| Modifiche o cancellazioni OTA mai arrivate a Octorate | playbook `octorate-cancellazione-ota-non-recepita-pms` |
| Attivazione HRS su Octorate | `attivazione-hrs-octorate` |
| Nuova struttura in una nuova sotto-azienda | `nuova-struttura-nuova-sotto-azienda` |
| Spostare una struttura in un'altra azienda | `spostamento-struttura-altra-azienda-property-move` |
| Nuovo annuncio Booking.com | `attivazione-booking-smartchannel` |
| Import dello storico prenotazioni dal file del cliente: lo fa L1 (kit del Gateway + Import Wizard), non va a L2 salvo i criteri della guida; prenotazioni OTA future mai da file, anche se il cliente le chiede o Davide le ha promesse; `created_at` obbligatoria | `import-storico-prenotazioni-procedura` |
| Prima di qualsiasi import storico: `created_at` vuota o mancante nel file → al cliente il template *Richiesta data di prenotazione* della guida (Fase 1, passo 2), non un'escalation; si importa senza solo se il cliente lo accetta per iscritto | `import-storico-prenotazioni-procedura` |
| Import dell'anagrafica clienti (Intool, Clients Import): interamente L1, adattamento del file e rollback compresi, non si scala | `intool-import-anagrafica-clienti` |
| Prenotazioni duplicate o da eliminare definitivamente | playbook `prenotazioni-eliminare-definitivamente-cancellate` |
| Stripe diretto dismesso, SmartPay | playbook `smartpay-migrazione-stripe-nativo` |
| Promozioni del PMS che non arrivano a Booking o Airbnb | `booking-engine-extra-promozioni` |
| Rimborso di un overbooking per causa SmartPMS | `overbooking-rimborso-penale-tremendous` |

## Istruzioni per Claude

### Risposta al cliente

- "L'agente" è la persona che usa questa sessione: ricava il suo ID e la sua email Zendesk con `ZENDESK_GET_ABOUT_ME` (`data.owner_info.user.id` / `.email`). Non usare mai l'ID di un altro agente.
- Prepara **sempre** una bozza di risposta e **chiedi sempre prima di inviarla**. L'approvazione vale per quella singola risposta: non riusare un sì precedente. Quando chiedi conferma, indica anche lo stato e i valori CB che applicherai.
- **La bozza deve essere visibile all'agente**: per intero nel messaggio finale, mai solo nel riquadro di fine turno (`SKILL.md`, passo 7).
- **Bozza in tedesco**: subito sotto mostra anche la traduzione in italiano, così l'agente può controllarla prima di approvare. Al cliente si invia solo il testo in tedesco.
- I link alle guide pubbliche sono il campo `url` di `searchDocs`. Prima dell'invio controlla che si aprano: una guida in bozza risponde 404, e l'agente decide se pubblicarla prima.
- Dopo l'invio, in una sola `ZENDESK_UPDATE_ZENDESK_TICKET`: assegnatario (l'agente), campi CB e stato, come dice la guida sugli stati.

### Stati del ticket: ID e verifica

- `custom_status_id`: Pending Internal `15294614941468`, Pending `13500829714076`, Aperto `13500856142748`.
- Una risposta pubblica, una nota interna (trigger "Private Note Re-open"), un messaggio in una side conversation, una nota di Pluno ("Update from Jira") o un merge riportano il ticket in Aperto. Prima annota il `custom_status_id` attuale, dopo rimetti lo stato che dice la guida e verificalo. Una nota sul figlio L2 riapre anche il padre: rimetti lo stato al padre **dopo** la nota sul figlio e verifica entrambi. Il messaggio in side conversation cambia lo stato qualche secondo dopo l'invio.
- `ZENDESK_MERGE_ZENDESK_TICKETS` è asincrono: aspetta la fine del job, poi rimetti lo stato al ticket di destinazione.
- `ZENDESK_GET_ZENDESK_TICKET_BY_ID` non restituisce `custom_status_id`: rileggi con `ZENDESK_SEARCH_ZENDESK` oppure GET `/api/v2/tickets/{id}.json` via `proxy_execute`.
- `ZENDESK_UPDATE_ZENDESK_TICKET` a volte non applica il `custom_status_id` passato da solo come campo: se rileggendo il ticket lo stato non è cambiato, rimandalo dentro `data` insieme a `status` (es. `data: {status: "pending", custom_status_id: 15294614941468}`).

### Campi CB

- **CB > Ticket Category** (`16744953177756`) e **CB > Topic** (`16745383425820`): campi tagger, si imposta il `value` dell'opzione (es. Category `user_error`, Topic `city_tax`) in `custom_fields`. Le opzioni si leggono con `ZENDESK_GET_ZENDESK_TICKET_FIELDS_OPTIONS` (Topic ha molte opzioni, spesso con prefisso "Area:: Dettaglio").
- Per il **Solved** Zendesk richiede anche **Ticket Type** (`14070976593564`: `request`/`question`/`incident`/`complaint`), **Resolution Cause** (`14092719594524`, es. `provided_information`, `configuration_updated`, `feature_request_dev`) e **Opened by** (`14070435404060`) se vuoto. Senza, risponde 422 RecordInvalid: compilali nella stessa update di stato e assegnatario.
- **Non chiedere conferma** per questi campi: scegli tu le opzioni esistenti più adatte e riporta nel riepilogo i valori scelti. Correggi anche i valori precompilati dall'AI agent (es. "Admin / Finance" su un tema di prodotto).
- Se nessuna opzione ha senso, proponi nome e value di una nuova opzione e creala con `ZENDESK_CREATE_TICKET_FIELD_OPTION` **solo dopo un sì esplicito**: è configurazione condivisa.
- La connessione Composio Zendesk ha già i permessi necessari: non servono credenziali e non vanno mai usate password lette da file.

### Tempo lavorato (su ogni ticket)

- A fine gestione di ogni ticket **somma il tempo che Claude ci ha lavorato** in questa sessione al campo **Total time spent (sec)** (`13890878396828`) e scrivi gli stessi secondi in **Time spent last update (sec)** (`13890878400668`). Mai sovrascrivere il totale esistente.
- È l'ultima scrittura sul ticket, una volta sola per sessione, con una update di **soli campi** (nessun commento né nota interna, che riaprirebbe il ticket). Non serve conferma; oltre i 120 minuti totali fermati e chiedi. Sui ticket chiusi non si scrive: segnalalo.
- Calcolo, lettura e scrittura in `azioni.md` ("Tempo lavorato su Zendesk").

### Tool da non usare

- Prenotazioni duplicate: non usare `smartpms_prepare_cancel_reservation` sui duplicati (se ne occupa L2, playbook `prenotazioni-eliminare-definitivamente-cancellate`).
- Per le modifiche massive di disponibilità usa AUTO, mai il campo vuoto.
