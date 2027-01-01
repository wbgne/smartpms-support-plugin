# Azioni del team Support SmartPMS

Regole di dettaglio per agire fuori dalla risposta al cliente. **Leggi questo file prima di** creare una side conversation (L2, Finance, Smartpricing, Octorate), spostare un ticket al team di un altro prodotto, aprire un'issue Jira, pubblicare una feature request o scrivere a un collega su Slack, segnare un errore di Davide (Pluno), scrivere in Payload o su HubSpot, aggiornare il tempo lavorato del ticket, scrivere per L1 un passo che si fa dal browser, o gestire uno dei casi Zendesk particolari in fondo. **Quando** fare ognuna di queste cose lo dicono le guide del team su Docs (indice in `team-rules.md`); qui ci sono solo gruppi, ID, API e script per farle.

## Escalation L2 = side conversation

Quando scalare: guida `escalation-l2-jira-feature-request-chi-se-ne-occupa`.

- Sempre come **side conversation nello stesso ticket Zendesk**, verso il gruppo **Smartpms L2 Support** (`support_group_id: 16756021180700`), **senza assegnatario**. Non Slack, non nota interna.
- Tool: `ZENDESK_CREATE_SIDE_CONVERSATION` con `to: [{support_group_id: 16756021180700}]` (in Composio si trova solo con `search_strategy: "tool_search"`).
- **Sempre nel formato della macro «PMS | L2 Escalation»** (id `29991944443420`). Le macro con azione side conversation non si applicano via API, quindi se ne riproducono contenuto ed effetti:
  - oggetto `[TOPIC] - Breve riepilogo` (es. `[Preventivi] - Pagina ospite in italiano con lingua del destinatario tedesco`); con ⚠️ prima del topic se è urgente;
  - corpo con le sezioni della macro, nell'ordine: 🆔 Azienda · Proprietà (ID) · ID interno (prenotazione / configurazione / unità); 🔗 ID esterno con il channel usato (Octorate / MyChannel / SmartChannel), da togliere se non serve; **Descrizione** (cosa succede, cosa dovrebbe succedere, cosa hai già controllato, cosa serve da L2); 📄 Doc usata (link, "non trovata" o "non esiste");
  - sul padre: tag `escalation_form` con PUT `/api/v2/tickets/{padre}/tags.json` `{"tags":["escalation_form"]}` (aggiunge senza togliere gli altri; `additional_tags` nella update del ticket viene ignorato, #151673), poi Pending Internal.
  
  Il testo della macro si rilegge con GET `/api/v2/macros/29991944443420.json`: se cambia, segui la versione nuova.
- **Una side conversation per ogni problematica**: mai più bug nella stessa escalation, anche se arrivano dallo stesso ticket.
- Passa **sempre `html_body`** formattato (`<h3>`/`<strong>` per i titoli, `<ul>/<ol>`, `<code>` per ID e batch). Con il solo `body` testuale Zendesk perde a capo ed elenchi. Il messaggio non è modificabile dopo l'invio: mostra il testo all'agente e chiedi conferma prima di crearla.
- Contenuto: ID interni delle prenotazioni, cronologia in UTC, batch, cosa è stato verificato e cosa si chiede di verificare, più titolo e link del documento Docs e il suo criterio di escalation che giustifica il passaggio (`team-rules.md`, "Prima di proporre un passaggio"). Senza un criterio del documento la side conversation non si propone.
- Per rispondere nella stessa side conversation (nessun tool Composio dedicato): `proxy_execute` in COMPOSIO_REMOTE_WORKBENCH, POST `https://smartness.zendesk.com/api/v2/tickets/{ticket}/side_conversations/{id}/reply` con `{"message": {"to": [{"support_group_id": 16756021180700}], "body": ..., "html_body": ...}}` (`to` è obbligatorio). In alternativa, un commento pubblico sul ticket figlio (`ZENDESK_REPLY_ZENDESK_TICKET` con l'ID del figlio) entra nella side conversation come `reply` verso il gruppo L2 (verificato sul ticket 121062), ma Zendesk aggiunge la firma dell'agente: preferisci la POST. In entrambi i casi poi rimetti il padre in Pending Internal e verificalo.
- Dopo l'escalation il ticket va in **Pending Internal** (`custom_status_id: 15294614941468`). Vale anche per le side conversation verso Finance Team e Smartpricing L1. Dopo ogni risposta pubblica su un ticket in escalation, reimposta Pending Internal e verificalo.
- Il ticket figlio che Zendesk crea per la side conversation risulta assegnato al Virtual Agent e al gruppo di supporto standard: va bene così, non riassegnarlo e non segnalarlo.
- **Side conversation aperta per errore** (es. il bug era già su Jira): chiudila con PUT `/api/v2/tickets/{padre}/side_conversations/{id}` `{"side_conversation":{"state":"closed"}}`, poi metti in Solved il figlio (assegnatario + Category/Topic/Ticket Type/Resolution Cause/Opened by) e rimetti il padre in Pending Internal: chiudere la side conversation lo riporta in Aperto.
- **Allegati: da Composio non si allegano file alle side conversation.** L'upload multipart su `/api/v2/tickets/{id}/side_conversations/attachments` via `proxy_execute` risponde 500, e `attachment_ids` con l'ID di un allegato del ticket o di un upload (`ZENDESK_CREATE_ZENDESK_ATTACHMENTS`) risponde 422 "Attachment … was not found" (in entrambi i casi la side conversation non viene creata; verificato su #130777 il 17/12/2026). Metti nel corpo il `content_url` dell'allegato del ticket (`https://smartness.zendesk.com/attachments/token/…/?name=…`, preso da `ZENDESK_GET_TICKET_COMMENTS`): si scarica senza login, quindi usalo solo verso destinatari interni, e dillo all'agente se nel testo approvato c'era «in allegato».

### Brand della side conversation

- Il brand dell'escalation è **il brand del ticket padre**. Brand Zendesk: Smartpms `16653484213276`, Smartpricing `13500829701020` (default), Smartchat `21097520438172`, Smartconnect `27513874501020`, Smartsite `26399265894428`.
- Leggi `brand_id` del padre prima di creare la side conversation. Dopo la creazione trova il figlio (search `via:side_conversation`, `external_id` = `zen:side_conversation:<uuid>:ticket:<padre>`) e fai una GET. Se il `brand_id` è diverso da quello del padre, correggilo con PUT `/api/v2/tickets/{figlio}.json` `{"ticket":{"brand_id":...}}`. Il figlio eredita il brand alla creazione, ma i trigger "CiaoBooking re-alignment" e "CiaoBooking re-alignment (copia)" possono cambiarlo subito dopo. Il controllo va fatto su ogni side conversation (L2, L1, Finance).
- **Eccezione: le side conversation verso Smartpricing L1** (`support_group_id: 17896873237916`) vanno sul brand **Smartpricing**, anche se il padre è Smartpms (sotto, "Temi di altri prodotti su un ticket Smartpms").
- Quando correggi il brand, il trigger "[Brand for HS]" allinea da solo il campo custom `23829217684892`: va bene così.

### Temi di altri prodotti su un ticket Smartpms

- Chi gestisce cosa (ticket intero o side conversation): guida `ticket-smartpms-richieste-altri-prodotti-attivazioni`. Qui sotto gruppi, brand e API. Dal 15/12/2026 l'Activations Team non prende più nulla: attivazioni e disattivazioni di Smartpricing, SmartChat e Smartconnect vanno a Smartpricing L1.

**Nessuna richiesta Smartpms nel ticket: si sposta il ticket intero.** Niente side conversation e niente risposta al cliente, chiunque sia il requester (l'account lo controlla il team che lo riceve).

| Il ticket riguarda | `group_id` | `brand_id` |
|---|---|---|
| Smartpricing | Smartpricing L1 `17896873237916` | Smartpricing `13500829701020` |
| SmartChat | Smartpricing L1 `17896873237916` | Smartchat `21097520438172` |
| Smartconnect | Smartpricing L1 `17896873237916` | Smartconnect `27513874501020` |
| Attivazione o disattivazione su uno di questi prodotti | Smartpricing L1 `17896873237916` | quello del prodotto, come sopra |

- **L'agente AI di SmartChat è di SmartChat** (#153740): quello che l'agente dice o fa (i preventivi e le risposte agli ospiti, le "Azioni PMS" che esegue, es. Disponibilità e preventivi) è un tema SmartChat anche quando i numeri vengono dalle tariffe Smartpms, e il ticket va intero a Smartpricing L1 brand Smartchat, anche se il cliente chiede un operatore. Resta su Smartpms solo se lo stesso ticket chiede anche qualcosa in Smartpms. Prima di spostarlo controlla la parte Smartpms (`smartpms_check_rate_setup` sui piani della struttura, `smartpms_quote_stay` per 2 adulti contro 4 sulle stesse date) e scrivi nella nota cosa hai trovato: se il gestionale calcola giusto, a SmartChat resta da vedere con che occupazione l'agente ha chiesto il preventivo (senza adulti il calcolo è per 1 adulto, i bambini senza età non si pagano), e per questo serve una conversazione reale (struttura e data della chat o nome dell'ospite).

- Una sola PUT `/api/v2/tickets/{id}.json` con nota interna (`comment` con `public: false`: cosa chiede il cliente, per il team che lo riceve), `assignee_id: null`, `group_id`, `brand_id` e `ticket_form_id: 13500856062620`. Mostra prima la nota all'agente e chiedi conferma. **Brand e gruppo nella stessa update**: se cambi solo il `brand_id` un trigger lo riporta indietro. Il form è quello predefinito, accettato su tutti e tre i brand anche se è riservato a Smartpricing.
- Controlla nella risposta che gruppo e brand siano quelli mandati (verificato sul ticket 132495). Lo stato non si reimposta e niente Pending Internal: la nota lo porta ad Aperto e ora il ticket è di quel team.

**C'è anche una richiesta Smartpms: side conversation solo per l'altra parte.** Il ticket resta su Smartpms e la parte Smartpms si risponde nel ticket.

- Attivazioni e disattivazioni di Smartpricing, SmartChat o Smartconnect: side conversation a **Smartpricing L1 Support**, come gli altri temi di quei prodotti (punto sotto).
- Un altro tema **Smartpricing, SmartChat o Smartconnect** (es. competitor disattivati) va in **side conversation al gruppo "Smartpricing L1 Support"** (`support_group_id: 17896873237916`), con **il cliente come requester** del ticket figlio, così L1 Smartpricing gli risponde direttamente.
- Brand del figlio = **Smartpricing** (`13500829701020`), eccezione alla regola "brand del padre". Alla creazione i trigger spostano il figlio su brand Smartpms e gruppo Smartpms L1 (`16743124489628`); se cambi solo il `brand_id` un trigger lo riporta indietro. Funziona solo mandando **`brand_id` 13500829701020 e `group_id` 17896873237916 nella stessa update**.
- Requester: `data: {requester_id: <cliente>}` (l'organizzazione si allinea da sola). Il figlio è privato: al cliente non arriva nulla finché L1 non risponde in pubblico. Verifica con GET `/api/v2/tickets/{figlio}/audits.json` (la ricerca Zendesk restituisce dati in ritardo). Il padre va in Pending Internal.
- **Smartsite** (sito web del cliente, es. widget del Booking Engine configurato male nel sito): side conversation al gruppo **"Smartsite Support"** (`support_group_id: 27513571463964`), senza cambiare requester. Dal 24/12/2026 il trigger "CB > Chat - Default Form Assignment" non sposta più su Smartpms L1 i figli per Smartsite Support e Tech Support (prima sì: #147461, #154611, #152819). Il figlio nasce però con il brand del padre e le viste Smartsite filtrano per brand: subito dopo la creazione manda **`brand_id` Smartsite 26399265894428 e `group_id` 27513571463964 nella stessa update** e verifica con una GET dopo qualche secondo (verificato sul figlio 149157). Non usare l'indirizzo `support.smartsite@smartpricing.it`: in Zendesk è un utente finale e la side parte come email esterna senza risposta. Il padre va in Pending Internal.

## Bug per gli sviluppatori = Jira CIAOB

- La side conversation serve per passare da L1 a L2. Quando un ticket è già in L2 (es. il figlio di una side conversation) e serve la correzione degli sviluppatori, si apre un **Bug** in Jira, progetto **CIAOB** ("Smartpms", issue type Bug id `10004`), con il connettore Atlassian (sito smartpricing-it.atlassian.net, cloudId `75d58419-ef23-4a75-a2ce-72550efcdca4`). Obbligatorio solo il summary; priorità e label (`backend`, `mychannel`…) facoltative.
- Un difetto trovato nel codice senza un problema aperto del cliente può andare direttamente su Jira se l'agente lo chiede.
- Prima cerca duplicati con JQL su CIAOB. Bozza **in inglese**, nello stile dei bug recenti: descrizione, evidenze (payload/ID), Root cause (file:metodo), Expected, Workaround, Real case (con "Zendesk (internal tracking): #id"), Steps to reproduce. **Mostra la bozza e crea solo dopo un sì.** Poi cita il codice CIAOB nella risposta Zendesk e metti il ticket in Pending Internal.
- **Task, non Bug**: per una miglioria chiesta dai colleghi interni, o per un difetto notato durante l'analisi che non è quello del ticket del cliente. Stessa struttura in inglese (Context, Request, Expected, Real case, Related) e collegamento "Relates" al bug correlato (`createJiraIssueLink`).

### Collegare un bug CIAOB al ticket (Pluno)

- Il collegamento si fa dall'app **Pluno** nella barra laterale del ticket Zendesk: nei tool di Composio e di Pluno MCP non c'è un'azione per farlo. Serve Claude in Chrome con la sessione Zendesk dell'agente; se compare la pagina di accesso, l'accesso lo fa l'agente.
- Passi: apri il ticket, chiudi il benvenuto di Pluno se compare, clicca l'icona di Pluno nella barra a destra, nella card **Escalation** clicca l'icona del link accanto a "Escalate to Jira", lascia l'istanza `smartpricing-it`, cerca la chiave (es. CIAOB-3537), selezionala e clicca **Link**. La card "Linked Jira Issues" mostra il bug collegato.
- Pluno scrive una nota interna ("Jira issue #… linked via Pluno") e aggiunge il tag `jira_escalated`: la nota riporta il ticket in Aperto. Subito dopo rimetti lo stato (di solito Pending Internal) via API e verificalo. Poi chiudi la scheda Zendesk: mostra ancora "Submit as Aperto" e un clic riaprirebbe il ticket (verificato sul ticket 126140).

## Feature request su Slack

Quando aprirla e cosa scrivere: guida `feature-request-slack-da-ticket`.

- Canale **#sall-feature-requests-zendesk**, **una per richiesta**, con il template:
  ```
  Product: <Smartpms, Smartpricing, SmartChat o Smartconnect>
  Ticket:
  Organization:
  Assignee email:
  Customer email:
  Description:
  <descrizione, a capo dopo "Description:">
  ```
  I nomi dei campi sono questi e solo questi (non "Ticket ID", non "Assignee"). Assignee email = email dell'assegnatario del ticket. Product = il prodotto a cui manca la funzione, anche se il ticket è arrivato da un altro brand.
- **I limiti di un partner non vanno in questo canale** (il gestionale non ci manda un dato o le sue API non lo permettono): segui la guida `limiti-integrazioni-partner-segnalazione-risposta-cliente` (Smartpms → L2; Smartpricing, SmartChat e Smartconnect → #integration-feature-requests). Lo script non pubblica in quel canale.
- **Non serve la conferma del testo**: pubblica direttamente e riporta il testo nel resoconto finale. Chiedi solo se l'agente non ha ancora deciso se aprire o meno la feature request.
- Si pubblica con il bot Slack del team tramite lo script `scripts/post-feature-requests.sh` della skill:
  ```bash
  bash "${CLAUDE_SKILL_DIR}/scripts/post-feature-requests.sh" \
    --ticket 126140 --org "Organizzazione (struttura)" \
    --assignee <email assegnatario> --customer <email cliente> \
    --product Smartpms \
    "Descrizione FR 1" "Descrizione FR 2"
  ```
  - `--product` accetta `Smartpms` (predefinito), `Smartpricing`, `SmartChat` o `Smartconnect`: passalo sempre se la richiesta non riguarda Smartpms.
  - Ogni descrizione diventa un messaggio separato con l'intestazione del template. Nelle descrizioni metti esempi concreti (ID prenotazione, numero documento), senza dati personali degli ospiti.
  - Il token è uguale per tutti ed è in 1Password (vault Shared, voce `support-copilot - Slack`). Lo script lo legge dall'ambiente (`SLACK_BOT_TOKEN`, se l'organizzazione lo distribuisce nelle impostazioni gestite) o dal file `~/.config/smartpms/slack.env` (permessi 600, altrimenti si ferma). **Non stampare mai il token** (niente `env`, `echo $SLACK_BOT_TOKEN` o simili), **non leggere né modificare quel file** e non chiedere il token in chat. Se manca, di' all'agente di copiarlo da 1Password e salvarlo con il comando del README del plugin (passo 4 del setup).
  - Esito: una riga `OK` per messaggio. Lo script si ferma al primo errore e stampa la risposta di Slack (`not_in_channel` = invitare il bot nel canale; `channel_not_found` = mettere l'ID del canale in `SLACK_CHANNEL`; `invalid_auth` = token scaduto o revocato: avvisa il responsabile del supporto, che lo ruota e aggiorna 1Password; poi l'agente risalva il file).
  - **Non rieseguire lo script dopo un successo**: non è idempotente e duplica i messaggi.
  - Dopo la pubblicazione imposta Category `feature_requests` sui ticket Smartpms; su quelli degli altri prodotti, alla chiusura, Resolution Cause `feature_request_dev`.

## Errori del virtual agent nel foglio Pluno

- Quando Davide (Pluno) ha sbagliato su un ticket, aggiungi una riga al foglio **"Pluno Responses to Fix"** (https://docs.google.com/spreadsheets/d/1xAFFNCZ0IbpBQ30gey31BMYrTjW-v1aGS0jqsW7jBxY/edit), tab "Pluno Fixes". Cosa è un errore e cosa no: guida `errore-agente-ai-davide-foglio-pluno`. **Non serve la conferma del testo**: scrivi e riporta la riga nel resoconto finale. Chiedi solo se non è chiaro che Davide abbia sbagliato.
- Si scrive come il service account `copilot-sheets@smartness-prod.iam.gserviceaccount.com`, impersonato con gcloud (nessuna chiave), con lo script della skill:
  ```bash
  python3 "${CLAUDE_SKILL_DIR}/scripts/pluno-fix.py" --opzioni
  python3 "${CLAUDE_SKILL_DIR}/scripts/pluno-fix.py" --ticket 129686 --reporter "<nome nel menu Reporter>" \
    "Davide ha detto al cliente di … Doveva …"
  ```
  - `--opzioni` stampa i valori dei menu Brand e Reporter: usa per **Reporter** il nome dell'agente così come compare lì. **Brand** è `Smartpms` di default (`--brand` per cambiarlo).
  - Il testo è l'**Expected Outcome**: cosa ha detto o fatto Davide, perché è sbagliato e cosa doveva fare (es. passare il ticket al Support), senza dati personali del cliente. In italiano.
  - Lo script mette il link del ticket, il mese in colonna A solo sulla prima riga del mese e lascia **Status** vuoto. Se il ticket è già nel foglio si ferma senza scrivere: non duplicare. `--dry-run` mostra la riga senza scriverla.
  - Esito: `OK riga N` con i valori riletti dal foglio. **Non rieseguire dopo un OK.**
- Errori: "login gcloud scaduto" → l'agente esegue `gcloud auth login` in un terminale (non puoi farlo tu: è interattivo); "non può impersonare" → l'agente non è nel gruppo `cs-team@smartpricing.it`, avvisa il responsabile del supporto; "gcloud non è installato" → passo 5 del setup nel README del plugin. In questi casi mostra la riga (Brand, Reporter, Link, Expected Outcome) nel messaggio finale e l'agente la incolla a mano.
- Errore `exceeds grid limits` sul `copyPaste`: la scheda "Pluno Fixes" è piena. Lo script non aggiunge righe: aggiungile tu con lo stesso service account (`gcloud auth print-access-token --impersonate-service-account=copilot-sheets@smartness-prod.iam.gserviceaccount.com --scopes=https://www.googleapis.com/auth/spreadsheets`), POST `spreadsheets/{id}:batchUpdate` con `{"requests":[{"appendDimension":{"sheetId":<id della scheda>,"dimension":"ROWS","length":200}}]}`, poi rilancia lo script una volta sola (13/12, #150982: da 854 a 1054 righe).

## Messaggi ai colleghi su Slack

- Quando l'agente chiede di scrivere a un collega con il bot del team, il messaggio va **sempre in un DM di gruppo con dentro anche l'agente che lo chiede** (bot + collega + agente), mai in un DM solo tra bot e collega: così l'agente vede la risposta e può continuare lui.
- `conversations.open` con `users` = "IDcollega,IDagente" e `return_im: false`, poi `chat.postMessage` sul canale restituito. Token come per le feature request: mai stamparlo né leggere il file.
- Testo in mrkdwn Slack (`*grassetto*`, `•` per gli elenchi). Mostralo all'agente e invia solo dopo il suo ok. **Non rieseguire dopo un `OK`**: non è idempotente.

## Aggiornamenti Payload

- I fatti di prodotto vanno solo in Payload, mai nel plugin. Le regole del team vanno nelle guide di Company Procedures (skill `proporre-regola`). Decidi tu se aggiornare un documento esistente o crearne uno nuovo (SKILL.md, passo 9).
- **Non sempre resta una bozza.** Dopo ogni scrittura MCP il server ricalcola la certezza del documento: con **8 o più** il documento va **online subito** (sul sito pubblico, se è una guida pubblica); sotto 8 resta in bozza e Alessandro lo rilegge e pubblica. Vale anche per `addFaq` e `addQuestionOpen`.
- Prima di proporre la scrittura leggi la `confidence` del documento in `searchDocs` / `getDoc`. Se è 8 o più, nella proposta scrivi che **va online subito** e non chiamarla "bozza", anche se l'agente la chiama così. Avvisa **prima** della scrittura, non dopo.
- La certezza bassa di una singola FAQ o di un caso noto (es. fonte `ticketNotConfirmed`) non impedisce la pubblicazione: conta la certezza del documento. Chiedi conferma prima di ogni scrittura.
- `ticketConfirmed` solo se il cliente ha confermato esplicitamente che la soluzione ha funzionato; altrimenti `ticketNotConfirmed`. `code` solo se dedotto dal codice. Un elemento nato da un ticket si conferma con lo stesso ticket solo se poi il cliente conferma l'esito.
- Lo stato di pubblicazione affidabile è quello nella risposta della scrittura (`publicationAutomatic`): `searchDocs` può mostrare "bozza" anche su documenti pubblicati.
- Con una chiave Payload su più prodotti passa sempre `product` nelle create (`createPlaybooks`, `createInternalGuides`): l'id numerico del prodotto, SmartPMS = 1. Senza, il server rifiuta i moduli del documento.

### Avvisi ad Alessandro

Quando serve un avviso e a chi arriva: guida `avvisare-redazione-docs-ticket-vista-payload-changes`. Qui la procedura per Claude.

- **Ogni avviso ad Alessandro su Payload è un ticket Zendesk** nella vista **"Customer Support⛑️::Smartpms L2 Payload Changes"** (view ID `31287553259676`), separato dal ticket del cliente: non un messaggio Slack, non una nota nel ticket del cliente.
- **Bozze e domande aperte non richiedono un avviso**: una scrittura rimasta in bozza (certezza sotto 8) o un `addQuestionOpen` non aprono ticket, perché Payload li ripropone ad Alessandro quando modifica il documento.
- **Richieste di correzione o di nuova guida** (`requestCorrectionGuide`, `requestNewGuide`, segnalazioni dal sito): il ticket lo apre **Payload da solo**, già con brand, gruppo e tag (oggetto `[Docs SmartPMS] Correction: …` o `[Docs SmartPMS] New guide: …`, nei ticket più vecchi `Correzione:` o `Nuova guida:`, `external_id` `smartpms-docs:…:richiesta-N`). Non aprirne un altro e non modificarlo: la risposta su Zendesk torna nella richiesta Payload come nota del team.
- **Prodotti della vista**: oltre a `[Docs SmartPMS]` sono di Alessandro anche le richieste `[Docs Smartchannel]`, `[Docs Admin Platform]` e `[Docs Myguestcare]` (`external_id` `smartchannel-docs:…`, `admin-platform-docs:…`, `myguestcare-docs:…`): Payload le apre come quelle SmartPMS (brand Smartpms, gruppo Smartpms L2 Support). Restano nella vista: non spostarle in altri gruppi e, se manca il tag `l2_payload_change`, aggiungilo (procedura sotto).
  - Le richieste `[Docs Myguestcare]` arrivate finora erano guide SmartPMS segnate sul prodotto sbagliato (su Payload Myguestcare non ha ancora guide, es. #146786 e #146789 sulla contabilità): leggi cosa chiedono e cerca la guida tra quelle SmartPMS.
- **Il ticket lo apri tu** in questi casi:
  - **La scrittura va online subito ma il contenuto non è confermato.** Su un documento con certezza 8 o più la modifica viene pubblicata anche se il testo nuovo non lo è: conta la certezza del documento, non quella del testo. Il contenuto non è confermato quando la fonte non è `ticketConfirmed` né `code`, oppure quando cambia o contraddice una frase già verificata usando come base ipotesi, documentazione esterna (es. Stripe) o ticket non confermati. Nel commento scrivi in apertura che la modifica **è già online** e riporta il testo di prima, così Alessandro può farla annullare.
  - **Qualsiasi altra cosa su Payload che Alessandro deve sapere o decidere**, quando l'agente chiede di avvisarlo o l'indagine lo richiede.
  - Nella proposta Payload scrivi anche che aprirai il ticket: il sì dell'agente vale per entrambe le scritture. Per le scritture, aprilo dopo aver letto la risposta: solo se è pubblicata e il contenuto non è confermato.
- La vista mostra solo i ticket con **tutte** queste condizioni: brand Smartpms (`16653484213276`), gruppo **Smartpms L2 Support** (`group_id: 16756021180700`), stato Nuovo o Aperto, tag **`l2_payload_change`**. **Servono sia il tag sia il gruppo**: se ne manca uno il ticket non compare. La vista generica "Customer Support⛑️::Smartpms Level 2" (`16756026723228`) esclude quel tag, quindi questi ticket si vedono solo nella vista nuova.
- **Il tag `l2_payload_change` si usa solo per gli avvisi ad Alessandro su Payload**: mai sui ticket dei clienti, sui figli delle side conversation o su altre escalation, che sparirebbero dalla vista L2 generica. Il ticket del cliente segue il suo flusso normale, senza tag e senza cambio di gruppo.
- **Creazione**: POST `https://smartness.zendesk.com/api/v2/tickets.json` via `proxy_execute`, senza `status` e senza assegnatario (il ticket resta Nuovo):
  ```json
  {"ticket": {
    "subject": "[Docs SmartPMS] Avviso: <titolo del documento>",
    "brand_id": 16653484213276,
    "group_id": 16756021180700,
    "tags": ["l2_payload_change"],
    "requester_id": <agente>,
    "comment": {"html_body": "...", "public": false}
  }}
  ```
  Nel commento (`html_body` formattato come per L2): tipo e chiave del documento, cosa è stato scritto o cosa è successo (elemento, testo di prima e di dopo), certezza, `source`, ticket del cliente da cui nasce, cosa deve fare Alessandro.
- **Un ticket per documento.** Prima di crearlo leggi la vista (GET `/api/v2/views/31287553259676/tickets.json`; la ricerca Zendesk restituisce dati in ritardo): se c'è già un ticket "Avviso" per lo stesso documento, aggiornalo con una nota interna sulla nuova modifica invece di aprirne un altro. I ticket aperti da Payload per le richieste non si usano per questo. La nota porta il ticket ad Aperto ("Private Note Re-open"): qui va bene, non rimettere lo stato precedente.
- **Aggiungere il tag a un ticket che non ce l'ha** (es. un ticket Payload aperto prima del tag): PUT `/api/v2/tickets/{id}/tags.json` con `{"tags": ["l2_payload_change"]}`, che lo aggiunge lasciando gli altri. Non usare `additional_tags` nella PUT del ticket: via `proxy_execute` risponde con successo ma non cambia nulla (verificato il 24/10/2026). Mai `tags` nella PUT del ticket: sostituisce tutti i tag.
- **Stato**: solo Nuovo o Aperto, mai Pending, Pending Internal o On-hold. Se il ticket passa poi a In attesa o In sospeso esce dalla vista: è voluto, non correggerlo.
- **Verifica**: dopo creazione o aggiornamento rileggi il ticket e controlla brand, gruppo, tag e stato. Se un trigger (es. "CiaoBooking re-alignment") ha cambiato brand o gruppo, correggili con PUT mandando `brand_id` e `group_id` nella stessa update. Riporta il numero del ticket nel resoconto finale.

## Rimborsi nel Typeform RevOps

Quando si rimborsa e chi approva: guida SmartPMS `overbooking-rimborso-penale-tremendous`. Qui come si registra.

- La richiesta si registra **solo dal Typeform** `https://trysmartness.typeform.com/to/yQ7i5r3h`, da Claude in Chrome, una domanda alla volta. Mostra all'agente tutte le risposte e premi Submit solo dopo il suo ok.
- **Mai scrivere a mano nel foglio dei risultati** (`1jg3lhn-Lvd0bHxuxdKkvjhkxBbNWT58FgBt5_FCXJzw`). Le schede **Below 500** e **Above 500** sono generate da una `QUERY` in A2 sulla scheda `RevOps_OverbookingRefundRequest` (le risposte del form, con un token per riga); solo la colonna Mese (J) la compila RevOps a mano. Una riga scritta sotto i risultati manda la formula in `#REF!` e svuota la scheda (successo il 03/12/2026, ripristinato subito cancellando la riga).
- **Importo intero**: il campo Amount accetta solo numeri interi e toglie il separatore dei decimali senza avvisare (272.42 diventa 27242). Scrivi l'intero, poi torna indietro con la freccia su e rileggi il valore prima dell'invio. Non ci sono campi per valuta o note: l'importo esatto va a RevOps nel Jira RR o ad Ana su Slack.
- Campi: Company name con il prefisso `[CU]` come su HubSpot; Company ID = link della company HubSpot (`https://app-eu1.hubspot.com/contacts/25674234/record/0-2/<id>`); Market dal menu. Name of the requester è a testo lungo: Invio va a capo, si invia con Cmd+Invio o Submit.
- **Verifica** dopo l'invio: Composio non ha una connessione Google Sheets, quindi apri il foglio in Chrome e leggi la scheda con `fetch('/spreadsheets/d/<id>/gviz/tq?tqx=out:csv&headers=0&sheet=<scheda>')` dalla pagina del foglio. La riga deve comparire sia nelle risposte sia in Below/Above 500.

## HubSpot

- A chi va la segnalazione (Lifecycle Stage, Account Manager, CSM o Sales, SmartPay in copia) e lingua: guida `passare-caso-account-manager-csm-sales-lifecycle-stage`. Contestazioni di fattura: guida `a-chi-passare-caso-csm-account-manager-sales-finance`.
- Tutto ciò che si scrive su HubSpot (task, note, descrizioni) va **in inglese**, fin dalla prima bozza.

### Deal Add/Remove units (aggiunta di unità o strutture)

- Quando aprirlo e cosa rispondere al cliente: guida `variazione-abbonamento-aggiunta-rimozione-unita-strutture`. Qui i campi.
- **Solo per le aggiunte.** Dal 21/12/2026 togliere unità o strutture non apre il deal, su nessun prodotto: si fa subito e al cliente non si parla di prezzi, riduzioni dell'abbonamento o CSM (fase 6 della guida). Se il cliente indica una data futura, la risposta gli chiede di riscriverci a ridosso di quella data: niente promemoria né task (#148985). Se toglie tutto quello che ha, o tutte le strutture di un abbonamento, è una disdetta: task all'Account Manager.
- Si apre sulla **company**, non da Deals > Create deal, con due aggiornamenti separati e in quest'ordine: prima `addremove_units` (Yes), `addremove_units_number_of_units` (le unità da aggiungere, numero positivo) e `addremove_units_zendesk_ticket_link`; poi `upsell_button__multi_select_` con tutti i prodotti del deal in un'unica scrittura, separati da `;` (es. `Ciaobooking;Smartpricing`). È l'Upsell button a creare il deal: con l'ordine invertito il deal nasce senza unità né link. `upselling__referring_agent` non si compila.
- Un deal per ogni gruppo di prodotti che aumentano dello stesso numero, e nel campo quel numero, mai la somma tra i prodotti: 2 unità nuove su Smartpms e Smartpricing = un deal con `2` (#151691). Numeri diversi = più deal, uno alla volta. Se nella stessa richiesta un prodotto diminuisce, quella parte non entra nel deal.
- Il deal compare dopo uno o due minuti, con owner il CSM della company; il workflow svuota `addremove_units` e `upsell_button__multi_select_` sulla company. Per il deal successivo aspetta che il primo compaia (ricerca dei deal associati alla company con `createdate` di oggi), poi ricompila i tre campi e l'Upsell button. Nelle note dei deal collegati scrivi l'ID dell'altro deal.
- Valori interni (verificati il 04/12/2026): `addremove_units` è un'enumerazione con il solo valore `Yes`; `addremove_units_number_of_units` è un numero; il link è testo. Nell'Upsell button SmartPMS si scrive **`Ciaobooking`** (l'etichetta mostra "SmartPMS"); Smartpricing, Smartchat e Smartconnect hanno valore uguale all'etichetta (`Smartpricing`, `Smartchat`, `Smartconnect`). Le varianti Premium/Ultra sono valori a parte: per le unità si usa il prodotto base.
- Mostra all'agente i valori prima di scrivere. Dopo, verifica che tra i deal della company ci sia il deal di amendment del prodotto con i tre campi compilati, e aggiungi la nota in inglese (strutture, unità, data voluta, link al ticket).
- Per le variazioni di unità non si usano più la side conversation a Finance né la macro «PMS | MRR Change Escalation», e non si passa il ticket a un altro team.
- Il ticket **OB Handover** che arriva a deal vinto (oggetto con `[OB Handover]`) è la configurazione da fare (Smartpms L1 per SmartPMS, Smartpricing L1 per gli altri prodotti): su quel ticket non si apre un altro deal.
- **Quale company** (#153610): quella dell'organizzazione Intool del cliente (`hubspot_object_id`), o quella del deal indicato dal `hubspot_deal_id` dell'abbonamento in Intool. Mai cercarla per nome della legal entity: su #153610 la società che pagava non aveva una company HubSpot sua, e i suoi abbonamenti stavano sotto la company del titolare.
- **Nota per l'OB Handover**: se la struttura nuova sta in un'azienda PMS senza madre mentre le altre aziende del cliente sono figlie di una (su #153610 la nuova azienda era senza madre, le altre del cliente figlie della stessa), scrivilo: chi configura decide se collegarla.
- **Risposta al cliente**: se chiede dove o quando sarà avvisato, la risposta glielo dice (il collega che segue l'account lo ricontatta per confermare variazione e importo; il collegamento ai portali si fa dopo la conferma), senza date. Per un annuncio Airbnb nomina il CIN: senza CIN Airbnb limita l'annuncio ai soggiorni da 31 notti e rifiuta gli invii di prezzi e disponibilità (`airbnb-smartchannel-cin-mancante-long-term-invio-sospeso`), quindi chiedi di controllare che sia sull'annuncio.

## Tempo lavorato su Zendesk

- A fine gestione di ogni ticket il tempo che Claude ci ha lavorato in questa sessione **si somma** al tempo lavorato del ticket. **Non serve conferma** (salvo oltre i 120 minuti, sotto): riporta i valori nel resoconto finale.
- **Quando**: è l'ultima scrittura sul ticket, dopo risposta, stato, campi CB, escalation e Payload. **Una volta sola per ticket e per sessione**: se la sessione torna più volte sullo stesso ticket il tempo si accumula e si scrive alla fine. Se dopo la scrittura l'agente chiede altro lavoro sullo stesso ticket, alla fine aggiungi solo il tempo successivo (`--since` = il valore `a=` del calcolo precedente), mai di nuovo quello già scritto.
- **Calcolo** con lo script della skill (legge il transcript della sessione, non scrive nulla):
  ```bash
  python3 "${CLAUDE_SKILL_DIR}/scripts/tempo-sessione.py" --ticket 126140
  ```
  Conta solo il tempo attivo (ragionamento, tool, risposte) dal turno in cui il ticket compare per la prima volta fino ad ora: esclude l'attesa dei messaggi dell'agente e le pause oltre i 5 minuti (permessi, domande in attesa). Usa `secondi=`. Se nella stessa sessione hai lavorato anche ad altri ticket, delimita con `--since` / `--until` (`--list` mostra i turni con orario e messaggio).
- **Lettura**: GET `/api/v2/tickets/{id}.json` via `proxy_execute`, poi `status` e, in `custom_fields`, **Total time spent (sec)** (id `13890878396828`). Il valore arriva come stringa e può essere vuoto o null (= 0).
  - Ticket `closed`: è immutabile, **non scrivere nulla** e di' all'agente quanti minuti non sono stati registrati. I ticket `solved` si aggiornano normalmente.
- **Nuovo totale = valore attuale + secondi della sessione.** Mai sovrascrivere il totale con i soli secondi della sessione. L'ordine di grandezza è di minuti, non di ore: se il totale da scrivere supera **7200 secondi (120 minuti)** fermati e chiedi conferma, perché oltre quella soglia il ticket esce dalla media dell'OKR e finisce nella card "Time to fix".
- **Scrittura**: PUT `/api/v2/tickets/{id}.json` via `proxy_execute` con **soli campi**:
  ```json
  {"ticket": {"custom_fields": [
    {"id": 13890878396828, "value": <nuovo totale>},
    {"id": 13890878400668, "value": <secondi della sessione>}
  ]}}
  ```
  **Time spent last update (sec)** (`13890878400668`) contiene solo i secondi di questa sessione, come fanno l'app Time Tracking e il composer del Support Copilot.
- **Niente commento** nella update e nessuna nota interna per segnalare il tempo: su un ticket dei gruppi L1/L2 una nota fa scattare "Private Note Re-open" e riapre il ticket, una update di soli campi no.
- **Verifica**: rileggi il ticket e controlla i due campi e che `status` / `custom_status_id` siano rimasti quelli di prima.
- **Test** solo su ticket di prova con il tag `copilot_test` e l'agente come requester, mai su ticket di clienti. Il sandbox #126257 è chiuso dal 18/10/2026; procedura verificata il 20/10/2026 sul #129863 (Pending, due scritture sommate, stato invariato, nessun commento). Quando si chiude anche quello, crea un ticket nuovo con quel tag.

## Nota per L1: i passi che restano al browser

Quando il passo successivo si fa solo dal browser o con un tool che il Copilot non ha (PMS vs Octorate Live Check, Intool Email > Events, Booking Connect, OAuth Airbnb, Sincronizza, cancellazioni nel PMS), la nota per L1 lo scrive come checklist nell'ordine della guida, con ID e date, e la bozza proposta dice solo ciò che resta vero finché L1 non l'ha fatto (sweep del 20/12/2026).

- **MyChannel, mapping fatto** (#152605): Sincronizza Tariffe per 12 mesi, poi un invio Success in Dispatches (`attivazione-expedia-mychannel`, fase 3, passi 1 e 3). La bozza "collegato" si propone solo a quella condizione, scritta nella nota: su #152605 il mapping c'era ma la sincronizzazione no, e la cliente ha visto il piano chiuso e senza prezzi per un giorno e mezzo.
- **Octorate, Sincronizza** (#153708): spunta solo la connessione interessata in Connessioni Portali e sceglila anche nel selettore "Portale" della finestra Sincronizza, così le altre connessioni non ricevono invii.
- **Onboarding su SmartChannel** (#153635): Booking Connect e OAuth Airbnb vanno in checklist nell'ordine delle guide: `attivazione-booking-smartchannel` fase 3 (smartness-production e Confirm Connection, poi via i machine account CiaBooking, poi Pubblica) e `attivazione-airbnb-smartchannel` fase 2. L'OAuth Airbnb lo fa **sempre il cliente**, con l'account titolare degli annunci (non un co-host), dal link della connessione creata da noi (`https://manage.smartness.com/connections/<ID>#settings`, **Connetti con OAuth**): mai chiedere OTP o password, mai digitarli. Se ha un 401, segui la guida `attivazione-airbnb-smartchannel`, fase 2. Eccezione: se l'account Airbnb è collegato a Octorate, proponi la migrazione a SmartChannel; l'OTP resta solo per i casi in cui la migrazione non si può fare (guida `ota-airbnb-octorate-attivazione`). Prima controlla che quell'account Airbnb non sia lo stesso già collegato a Octorate per le altre strutture del cliente (su #153635 16 strutture su Octorate): se lo è, la nota lo dice e su quell'account niente SmartChannel.
- **Overbooking via Octorate** (#153694): PMS vs Octorate Live Check sulla struttura (12 mesi, tutti i campi, mai senza filtri) e Fix, come nella fase 3 di `octorate-percorso-escalation-l2`. Una tariffa derivata aperta su Octorate con la madre chiusa è il caso noto 10 di `octorate-overbooking-disponibilita-non-riallineata`: Fix sulle date future. Se il Fix non sposta la derivata (invio PROCESSED, Octorate resta a 1) non si ripete: stop sell sulla sola derivata se la notte è vendibile (min stay, notti vicine), e la correzione si chiede a Octorate.
- **Liberare una prenotazione rimasta attiva su Octorate** (#153674, caso noto 3 di `octorate-data-chiusa-ota-prenotazione-bloccata-non-visibile-pms`): prima controlla se sulle stesse notti ci sono prenotazioni mai inviate a Octorate (`octorate_reservation_id` vuoto in `smartpms_get_reservation`): liberando l'inventario su Octorate quelle notti si riaprono sui portali (su #153674 Airbnb si è riaperto per 5 minuti con una Booking via MyChannel sulla notte). Nel PMS si cancella con l'icona rossa "Cancella prenotazione" e "Non inviare messaggi al cliente": il menu Status del riquadro risponde "Errore del channel manager" e la lascia Confermata. Subito dopo Live Check e Fix.
- **`smartpms_prepare_clear_stale_octorate`** (#153745): con tutte le strutture READY non serve un ID prenotazione (serve solo se l'errore resta dopo la rimozione). Se il Copilot ha preparato le azioni per L1, la nota dice di rifare il prepare prima di confermare: i token scadono dopo 15 minuti.
- **Dopo il caso noto 13** di `octorate-overbooking-disponibilita-non-riallineata` (#153587: un import Octorate ha spostato prenotazioni): non basta che le prenotazioni siano tornate sulla struttura, controlla anche `room_type_id` e ripristina la tariffa originale dal log (la riga con causer l'import, `old.room_type_id`). La nota elenca tutte le prenotazioni coinvolte: `smartpms_list_reservations` su ogni struttura dell'azienda, quelle con la tariffa vuota, poi il log di ciascuna (su #153587 31 + 2).
- **L'ospite ha ricevuto un'email per una prenotazione cancellata** (#153553): guarda prima se la prenotazione è stata cancellata e ricreata o spostata (`template-cancellazione-seguito-conferma-spostamento-airbnb`, controlli 1 e 2), poi `smartpms_diagnose_guest_messages` (messaggi creati, template `expected_but_missing`). L'invio vero si legge in Intool Email > Events, che il Copilot non legge: nella nota destinatario e periodo da cercare. Se nessun invio risulta, prima di qualsiasi escalation chiedi al cliente l'email che l'ospite ha ricevuto (mittente, data, oggetto) e aspetta la sua risposta.

## Mancanze dei tool

Regola: guida `tool-claude-dato-mancante-errore-ticket-tool-mcp`.

- Quando durante l'indagine un dato non è esposto dai tool dell'MCP Gateway o di Smarty MCP, oppure un tool ha un errore di descrizione o di logica, apri un ticket in L2 per Alessandro Trezza. **Non serve conferma**: riporta il ticket nel resoconto finale.
- Vale anche per le **scritture senza tool**: se una modifica decisa con l'agente si può fare solo dal browser (PMS superadmin, SmartChannel o Intool in Claude in Chrome) perché nessun tool `prepare_*` la copre, apri il ticket per il tool che manca (es. creare tipologie e unità, #150595).
- **Prima cerca i doppioni** con `ZENDESK_SEARCH_ZENDESK`, tra i ticket aperti con oggetto che inizia per `[Tool MCP]`. Se la stessa mancanza è già segnalata non aprirne un altro: aggiungi il nuovo caso come **nota interna** su quel ticket (numero del ticket del cliente e cosa hai dovuto fare a mano), così le richieste si sommano e la mancanza prende priorità. Dopo la nota rimetti lo stato che il ticket aveva prima e verificalo.
- **Un ticket per ogni mancanza**, separato dal ticket del cliente, che segue il suo flusso normale e non cambia stato. Non è una side conversation.
- **Creazione**: POST `https://smartness.zendesk.com/api/v2/tickets.json` via `proxy_execute`, senza `status` e senza assegnatario, con brand Smartpms (`16653484213276`), gruppo Smartpms L2 Support (`group_id: 16756021180700`), l'agente come `requester_id`, commento privato e oggetto `[Tool MCP] <dato o tool>`. **Niente tag `l2_payload_change`**: è solo per gli avvisi su Payload e farebbe sparire il ticket dalla vista L2 generica.
- **Dopo la creazione rileggi gruppo e assegnatario**: un trigger può spostare il ticket in Smartpms L1 Support e assegnarlo a Pluno o Smarty (#150595, 09/12/2026). In quel caso rimetti `group_id: 16756021180700` e `assignee_id: null` in una update di soli campi, senza `status` (con `status: "new"` risponde 422), e rileggi.
- **Testo**: quale tool o dato manca, a cosa serviva, dove l'hai preso nel frattempo e il numero del ticket del cliente, senza dati personali dei clienti.
- **MCP di Intool**: errori, dati mancanti o dati che non dovrebbe esporre non vanno ad Alessandro Trezza. Si segnalano a Giovanni Lorenzini con una task nella board Jira dell'A-Team. Mostra il testo all'agente e creala solo con il suo ok.

## Casi Zendesk particolari

Cosa fare: guida `ticket-zendesk-particolari-pec-helium-chat-agente-ai-dati-carte`. Qui gli ID e le API.

- **Ticket "Conversation with …" ancora assegnati all'agente AI** (assignee `25630294871836`, `support_type: ai_agent`, `group_id` null): non si possono chiudere né riassegnare, né via API (risponde successo ma ignora stato, gruppo e assegnatario) né da UI. Se sono duplicati: Category "Other", Topic "Others:: Duplicate", una nota interna che rimanda al ticket principale, poi lasciali aperti senza altri tentativi.
- **Ticket di chat (`native_messaging`) con requester senza email**: la risposta pubblica via API non arriva al cliente, va scritta nella chat da Zendesk (#153638).
- **PEC inoltrate da `helium@pec.it`** ("Per Conto Di", utente Zendesk `16241165317916`): inoltra PEC di clienti diversi, quindi non deve avere un'organizzazione su Zendesk. Fino al 29/12/2026 era legato per errore a quella di Hotel Solemare: sui ticket precedenti l'organizzazione non è affidabile, e nemmeno i task HubSpot che il Copilot ha aperto su quella company a partire da quelle PEC. Se risulta di nuovo legato a un'organizzazione, segnalalo all'agente. Scarica l'allegato `postacert.eml` dal `content_url` (requests nel workbench Composio): nel corpo ci sono mittente originale, destinatari (A), CC e firma con P.IVA. Leggilo prima di ogni risposta: la ricevuta nel commento elenca solo l'indirizzo a cui helium ha inoltrato, non quelli a cui il cliente ha scritto. Trova il cliente con `smartpms_identify_customer` (P.IVA) e su Zendesk, proponi all'agente il nuovo requester (email non PEC) e la nuova organizzazione, e con il suo ok aggiornali con `data: {requester_id, organization_id}`.
- **Firma nelle risposte pubbliche via API** (`comment.public: true` con `author_id` dell'agente): Zendesk aggiunge da solo la firma dell'agente. Nel `body`/`html_body` metti solo il testo fino ai saluti, senza firma, altrimenti la firma compare due volte (#151730, 14/12).
- **Allegati con dati di carte** inviati dal cliente: vanno oscurati, ma è una cancellazione permanente, quindi la fa l'agente a mano.
- **Ticket aperto da noi verso un cliente che non ci ha scritto** (es. segnalazione di un collega su Slack): se la risposta è già il primo commento del POST `/api/v2/tickets.json`, al cliente non parte nessuna email. Un trigger mette anche **Channel Source** (`14070370475420`) su `chat` e un altro cambia l'assegnatario. Quindi, in tre passi via `proxy_execute`:
  - POST con un commento privato che spiega da dove arriva la segnalazione (Zendesk vuole un commento alla creazione), oggetto, `requester_id` = cliente, brand Smartpms, gruppo e campi CB; poi rimetti l'agente come assegnatario;
  - PUT con soli campi: Channel Source `email` e `ticket_form_id: 13500856062620` (il trigger "CB > Chat - Default Form Assignment" mette il form chat `16744532897436`);
  - PUT con la risposta (`comment: {body, public: true, author_id: <agente>}`), stato e assegnatario.
  
  Verifica negli audit che ci sia un evento `Notification` con il requester tra i `recipients` (#150666: nessuna email al primo invio, partita dopo Channel Source `email` e la risposta in update). Rileggi anche i campi CB: un'automazione può cambiare Category dopo la creazione.
