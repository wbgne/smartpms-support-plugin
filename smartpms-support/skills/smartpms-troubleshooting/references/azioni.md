# Azioni del team Support SmartPMS

Regole di dettaglio per agire fuori dalla risposta al cliente. **Leggi questo file prima di** creare una side conversation (L2, Finance, Activations, Smartpricing, Octorate), spostare un ticket al team di un altro prodotto, aprire un'issue Jira, pubblicare una feature request o scrivere a un collega su Slack, segnare un errore di Davide (Pluno), scrivere in Payload o su HubSpot, aggiornare il tempo lavorato del ticket, o gestire uno dei casi Zendesk particolari in fondo. Le regole sempre valide sono in `team-rules.md`.

## Escalation L2 = side conversation

- Sempre come **side conversation nello stesso ticket Zendesk**, verso il gruppo **Smartpms L2 Support** (`support_group_id: 16756021180700`), **senza assegnatario**. Non Slack, non nota interna.
- Tool: `ZENDESK_CREATE_SIDE_CONVERSATION` con `to: [{support_group_id: 16756021180700}]` (in Composio si trova solo con `search_strategy: "tool_search"`).
- **Una side conversation per ogni problematica**: mai più bug nella stessa escalation, anche se arrivano dallo stesso ticket.
- Passa **sempre `html_body`** formattato (`<h3>`/`<strong>` per i titoli, `<ul>/<ol>`, `<code>` per ID e batch). Con il solo `body` testuale Zendesk perde a capo ed elenchi. Il messaggio non è modificabile dopo l'invio: mostra il testo all'agente e chiedi conferma prima di crearla.
- Contenuto: ID interni delle prenotazioni, cronologia in UTC, batch, cosa è stato verificato e cosa si chiede di verificare.
- Per rispondere nella stessa side conversation (nessun tool Composio dedicato): `proxy_execute` in COMPOSIO_REMOTE_WORKBENCH, POST `https://smartness.zendesk.com/api/v2/tickets/{ticket}/side_conversations/{id}/reply` con `{"message": {"to": [{"support_group_id": 16756021180700}], "body": ..., "html_body": ...}}` (`to` è obbligatorio). In alternativa, un commento pubblico sul ticket figlio (`ZENDESK_REPLY_ZENDESK_TICKET` con l'ID del figlio) entra nella side conversation come `reply` verso il gruppo L2 (verificato sul ticket 121062), ma Zendesk aggiunge la firma dell'agente: preferisci la POST. In entrambi i casi poi rimetti il padre in Pending Internal e verificalo.
- Dopo l'escalation il ticket va in **Pending Internal** (`custom_status_id: 15294614941468`). Vale anche per le side conversation verso Finance Team e Activations Team. Dopo ogni risposta pubblica su un ticket in escalation, reimposta Pending Internal e verificalo.
- Il ticket figlio che Zendesk crea per la side conversation risulta assegnato al Virtual Agent e al gruppo di supporto standard: va bene così, non riassegnarlo e non segnalarlo.
- **Side conversation aperta per errore** (es. il bug era già su Jira): chiudila con PUT `/api/v2/tickets/{padre}/side_conversations/{id}` `{"side_conversation":{"state":"closed"}}`, poi metti in Solved il figlio (assegnatario + Category/Topic/Ticket Type/Resolution Cause/Opened by) e rimetti il padre in Pending Internal: chiudere la side conversation lo riporta in Aperto.

### Brand della side conversation

- Il brand dell'escalation è **il brand del ticket padre**. Brand Zendesk: Smartpms `16653484213276`, Smartpricing `13500829701020` (default), Smartchat `21097520438172`, Smartconnect `27513874501020`, Smartsite `26399265894428`.
- Leggi `brand_id` del padre prima di creare la side conversation. Dopo la creazione trova il figlio (search `via:side_conversation`, `external_id` = `zen:side_conversation:<uuid>:ticket:<padre>`) e fai una GET. Se il `brand_id` è diverso da quello del padre, correggilo con PUT `/api/v2/tickets/{figlio}.json` `{"ticket":{"brand_id":...}}`. Il figlio eredita il brand alla creazione, ma i trigger "CiaoBooking re-alignment" e "CiaoBooking re-alignment (copia)" possono cambiarlo subito dopo. Il controllo va fatto su ogni side conversation (L2, L1, Finance).
- **Eccezione: le side conversation verso l'Activations Team** (`support_group_id: 21134523231388`) **restano sempre su Smartpricing**, anche se il padre è Smartpms, perché le attivazioni sono di Smartpricing.
- Quando correggi il brand, il trigger "[Brand for HS]" allinea da solo il campo custom `23829217684892`: va bene così.

### Temi di altri prodotti su un ticket Smartpms

- Attivazioni e disattivazioni di Smartpricing, Smartconnect e SmartChat non vanno a Smartpricing L1 ma all'**Activations Team** (`team-rules.md`, "Chi se ne occupa").

**Nessuna richiesta Smartpms nel ticket: si sposta il ticket intero.** Niente side conversation e niente risposta al cliente, chiunque sia il requester (l'account lo controlla il team che lo riceve).

| Il ticket riguarda | `group_id` | `brand_id` |
|---|---|---|
| Smartpricing | Smartpricing L1 `17896873237916` | Smartpricing `13500829701020` |
| SmartChat | Smartpricing L1 `17896873237916` | Smartchat `21097520438172` |
| Smartconnect | Smartpricing L1 `17896873237916` | Smartconnect `27513874501020` |
| Attivazione o disattivazione su uno di questi prodotti | Activations Team `21134523231388` | Smartpricing `13500829701020` |

- Una sola PUT `/api/v2/tickets/{id}.json` con nota interna (`comment` con `public: false`: cosa chiede il cliente, per il team che lo riceve), `assignee_id: null`, `group_id`, `brand_id` e `ticket_form_id: 13500856062620`. Mostra prima la nota all'agente e chiedi conferma. **Brand e gruppo nella stessa update**: se cambi solo il `brand_id` un trigger lo riporta indietro. Il form è quello predefinito, accettato su tutti e tre i brand anche se è riservato a Smartpricing.
- Controlla nella risposta che gruppo e brand siano quelli mandati (verificato sul ticket 132495). Lo stato non si reimposta e niente Pending Internal: la nota lo porta ad Aperto e ora il ticket è di quel team.
- Il passaggio all'Activations Team fa scattare il trigger "Add / Remove Units (Activations tag)", che mette il tag `activations` e il topic CB: va bene così.

**C'è anche una richiesta Smartpms: side conversation solo per l'altra parte.** Il ticket resta su Smartpms e la parte Smartpms si risponde nel ticket.

- Attivazioni e disattivazioni: side conversation all'Activations Team (brand in "Brand della side conversation").
- Un altro tema **Smartpricing, SmartChat o Smartconnect** (es. competitor disattivati) va in **side conversation al gruppo "Smartpricing L1 Support"** (`support_group_id: 17896873237916`), con **il cliente come requester** del ticket figlio, così L1 Smartpricing gli risponde direttamente.
- Brand del figlio = **Smartpricing** (`13500829701020`), eccezione alla regola "brand del padre". Alla creazione i trigger spostano il figlio su brand Smartpms e gruppo Smartpms L1 (`16743124489628`); se cambi solo il `brand_id` un trigger lo riporta indietro. Funziona solo mandando **`brand_id` 13500829701020 e `group_id` 17896873237916 nella stessa update**.
- Requester: `data: {requester_id: <cliente>}` (l'organizzazione si allinea da sola). Il figlio è privato: al cliente non arriva nulla finché L1 non risponde in pubblico. Verifica con GET `/api/v2/tickets/{figlio}/audits.json` (la ricerca Zendesk restituisce dati in ritardo). Il padre va in Pending Internal.

### Attivazione HRS per strutture su Octorate

- Non si fa al telefono: side conversation email a **reseller@octorate.com** dal ticket, con ID Octorate della struttura e HRS hotel ID. Poi il ticket va in Pending Internal.
- Il cliente deve chiedere lui a HRS la connessione al channel manager Octorate: è l'unico punto in cui al cliente si nomina Octorate, oltre all'incidente e al phishing Octorate (`team-rules.md`, "Migrazione da Octorate"), dove Octorate si nomina perché al cliente va la sua comunicazione ufficiale. Per il resto resta vago ("the activation has to be requested through our channel connection, we take care of it"). La mappatura camere/tariffe HRS la fa il Support dopo l'attivazione. Guida Payload: `ota-hrs-octorate-attivazione`.

### Prenotazioni o cancellazioni OTA mai arrivate a Octorate

- Se in Octorate (`read_octorate` → `findReservations` con `refer` = codice OTA) la prenotazione non ha ricevuto la modifica o la cancellazione fatta sul portale (es. cancellata su Expedia a giugno, in Octorate `CONFIRMED` fino a ottobre), il PMS non ha perso nulla: **niente L2**. Si apre una **side conversation email a reseller@octorate.com** dal ticket.
- Contenuto: alloggio Octorate, hotel ID del portale, ID prenotazione Octorate e codice OTA, data della modifica sul portale, `status`/`cancelledBy`/`cancelledTime` letti in Octorate, orario di arrivo nel PMS (UTC). Chiedi se il portale ha inviato la modifica e cosa ha generato lo stato attuale. `html_body` formattato come per L2.
- Il ticket va in **Pending Internal**. Al cliente non si nomina Octorate ("il collegamento con Expedia", "il fornitore del collegamento"); gli si dice se la disponibilità è già riallineata e gli si chiede, se serve, chi ha fatto la modifica sul portale.

### Migrazione Airbnb da Octorate a SmartChannel: import delle prenotazioni

- **Dopo ogni migrazione** di annunci Airbnb da Octorate a SmartChannel si importano le prenotazioni future su **ogni connessione migrata** del cliente, comprese quelle delle altre aziende migrate insieme. Senza l'import, modifiche e cancellazioni delle prenotazioni arrivate prima del passaggio non raggiungono il PMS (caso noto nel playbook Payload `octorate-cancellazione-ota-non-recepita-pms`).
- Vale anche quando un ticket rivela che la migrazione è stata fatta senza import: si importa su tutte le connessioni del cliente, non solo su quella del ticket (#132588).
- **Come**: su SmartChannel (manage.smartness.com) apri la connessione > Azioni > Importa contenuti > seleziona solo **Prenotazioni**, lascia attivo "Importa solo da camere mappate", intervallo check-in da oggi a fine 2028 > Importa. In Operazioni il task `pull-content` deve risultare SUCCESS. È una scrittura in produzione: chiedi conferma all'agente prima di lanciarla, partendo da una connessione e poi le altre.
- **Se le prenotazioni segnalate dal cliente non arrivano** anche se l'annuncio è mappato e il `pull-content` è SUCCESS, rifai l'import con "Importa solo da camere mappate" **disattivato**: con il filtro attivo l'import può saltare prenotazioni di annunci mappati, senza filtro arrivano (#133088, voce di troubleshooting nella guida interna Payload `ota-airbnb-smartchannel-attivazione`). Senza filtro entrano anche prenotazioni di annunci non collegati e soggiorni già passati: nella verifica controllali uno per uno e segnala al cliente quelli da confermare.
- **Verifica** per ogni struttura con `smartpms_list_reservations` (`date_type` `created_at`, data di oggi): prenotazioni nuove = prenotazioni Airbnb mai arrivate al PMS, da confrontare con il cliente; controlla che non ci siano doppioni.
- **Al cliente** non si presenta come un errore: si dice che dopo il passaggio al nuovo channel manager è stata fatta una risincronizzazione completa delle prenotazioni Airbnb e che sono allineate con il gestionale.
- **Prenotazione immediata**: prima della migrazione chiedi al cliente se su Airbnb usa la prenotazione immediata o solo la richiesta di prenotazione, e nel wizard scegli quel valore in "Prenotazione immediata dopo la migrazione": viene scritto su tutti gli annunci. Al collegamento Airbnb attiva comunque la prenotazione immediata, quindi un valore sbagliato fa arrivare prenotazioni che il cliente avrebbe rifiutato (#137043). Si corregge da SmartChannel, impostazioni Airbnb dell'annuncio > Preferenze di prenotazione (caso noto nel playbook Payload `airbnb-instant-book-non-disattivabile`).
- **Annunci Airbnb non mappati** che usano le stesse unità (es. un annuncio "intera struttura"): segnalali al cliente durante la migrazione. Le loro prenotazioni non arrivano al gestionale e non chiudono la disponibilità degli annunci collegati.

## Bug per gli sviluppatori = Jira CIAOB

- La side conversation serve per passare da L1 a L2. Quando un ticket è già in L2 (es. il figlio di una side conversation) e serve la correzione degli sviluppatori, si apre un **Bug** in Jira, progetto **CIAOB** ("Smartpms", issue type Bug id `10004`), con il connettore Atlassian (sito smartpricing-it.atlassian.net, cloudId `75d58419-ef23-4a75-a2ce-72550efcdca4`). Obbligatorio solo il summary; priorità e label (`backend`, `mychannel`…) facoltative.
- Un difetto trovato nel codice senza un problema aperto del cliente può andare direttamente su Jira se l'agente lo chiede.
- Prima cerca duplicati con JQL su CIAOB. Bozza **in inglese**, nello stile dei bug recenti: descrizione, evidenze (payload/ID), Root cause (file:metodo), Expected, Workaround, Real case (con "Zendesk (internal tracking): #id"), Steps to reproduce. **Mostra la bozza e crea solo dopo un sì.** Poi cita il codice CIAOB nella risposta Zendesk e metti il ticket in Pending Internal.
- **Task, non Bug**: per una miglioria chiesta dai colleghi interni, o per un difetto notato durante l'analisi che non è quello del ticket del cliente. Stessa struttura in inglese (Context, Request, Expected, Real case, Related) e collegamento "Relates" al bug correlato (`createJiraIssueLink`).

## Feature request su Slack

- Canale **#sall-feature-requests-zendesk**, **una per richiesta**, con il template:
  ```
  Product: Smartpms
  Ticket:
  Organization:
  Assignee email:
  Customer email:
  Description:
  <descrizione, a capo dopo "Description:">
  ```
  I nomi dei campi sono questi e solo questi (non "Ticket ID", non "Assignee"). Assignee email = email dell'assegnatario del ticket.
- **Non serve la conferma del testo**: pubblica direttamente e riporta il testo nel resoconto finale. Chiedi solo se l'agente non ha ancora deciso se aprire o meno la feature request.
- Si pubblica con il bot Slack del team tramite lo script `scripts/post-feature-requests.sh` della skill:
  ```bash
  bash "${CLAUDE_SKILL_DIR}/scripts/post-feature-requests.sh" \
    --ticket 126140 --org "Organizzazione (struttura)" \
    --assignee <email assegnatario> --customer <email cliente> \
    "Descrizione FR 1" "Descrizione FR 2"
  ```
  - Ogni descrizione diventa un messaggio separato con l'intestazione del template. Nelle descrizioni metti esempi concreti (ID prenotazione, numero documento), senza dati personali degli ospiti.
  - Il token è uguale per tutti ed è in 1Password (vault Shared, voce `support-copilot - Slack`). Lo script lo legge dall'ambiente (`SLACK_BOT_TOKEN`, se l'organizzazione lo distribuisce nelle impostazioni gestite) o dal file `~/.config/smartpms/slack.env` (permessi 600, altrimenti si ferma). **Non stampare mai il token** (niente `env`, `echo $SLACK_BOT_TOKEN` o simili), **non leggere né modificare quel file** e non chiedere il token in chat. Se manca, di' all'agente di copiarlo da 1Password e salvarlo con il comando del README del plugin (passo 4 del setup).
  - Esito: una riga `OK` per messaggio. Lo script si ferma al primo errore e stampa la risposta di Slack (`not_in_channel` = invitare il bot nel canale; `channel_not_found` = mettere l'ID del canale in `SLACK_CHANNEL`; `invalid_auth` = token scaduto o revocato: avvisa il responsabile del supporto, che lo ruota e aggiorna 1Password; poi l'agente risalva il file).
  - **Non rieseguire lo script dopo un successo**: non è idempotente e duplica i messaggi.
  - Dopo la pubblicazione imposta Category `feature_requests`.

## Errori del virtual agent nel foglio Pluno

- Quando Davide (Pluno) ha sbagliato su un ticket (regola in `team-rules.md`), aggiungi una riga al foglio **"Pluno Responses to Fix"**, tab "Pluno Fixes". **Non serve la conferma del testo**: scrivi e riporta la riga nel resoconto finale. Chiedi solo se non è chiaro che Davide abbia sbagliato.
  - È un errore: un'informazione di prodotto sbagliata, una procedura che non funziona, una promessa che il team non può mantenere, un ticket non passato al Support quando doveva.
  - Non è un errore: una risposta giusta ma incompleta, il testo standard con cui Davide passa il ticket al Support, una richiesta che segue la prassi del team (es. credenziali e OTP Airbnb per un cliente su Octorate). In questi casi niente riga.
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

## Messaggi ai colleghi su Slack

- Quando l'agente chiede di scrivere a un collega con il bot del team, il messaggio va **sempre in un DM di gruppo con dentro anche l'agente che lo chiede** (bot + collega + agente), mai in un DM solo tra bot e collega: così l'agente vede la risposta e può continuare lui.
- `conversations.open` con `users` = "IDcollega,IDagente" e `return_im: false`, poi `chat.postMessage` sul canale restituito. Token come per le feature request: mai stamparlo né leggere il file.
- Testo in mrkdwn Slack (`*grassetto*`, `•` per gli elenchi). Mostralo all'agente e invia solo dopo il suo ok. **Non rieseguire dopo un `OK`**: non è idempotente.

## Aggiornamenti Payload

- I fatti di prodotto vanno solo in Payload, mai nel plugin. Decidi tu se aggiornare un documento esistente o crearne uno nuovo (SKILL.md, passo 9).
- **Non sempre resta una bozza.** Dopo ogni scrittura MCP il server ricalcola la certezza del documento: con **8 o più** il documento va **online subito** (sul sito pubblico, se è una guida pubblica); sotto 8 resta in bozza e Alessandro lo rilegge e pubblica. Vale anche per `addFaq` e `addQuestionOpen`.
- Prima di proporre la scrittura leggi la `confidence` del documento in `searchDocs` / `getDoc`. Se è 8 o più, nella proposta scrivi che **va online subito** e non chiamarla "bozza", anche se l'agente la chiama così. Avvisa **prima** della scrittura, non dopo.
- La certezza bassa di una singola FAQ o di un caso noto (es. fonte `ticketNotConfirmed`) non impedisce la pubblicazione: conta la certezza del documento. Chiedi conferma prima di ogni scrittura.
- `ticketConfirmed` solo se il cliente ha confermato esplicitamente che la soluzione ha funzionato; altrimenti `ticketNotConfirmed`. `code` solo se dedotto dal codice. Un elemento nato da un ticket si conferma con lo stesso ticket solo se poi il cliente conferma l'esito.
- Lo stato di pubblicazione affidabile è quello nella risposta della scrittura (`publicationAutomatic`): `searchDocs` può mostrare "bozza" anche su documenti pubblicati.
- Con una chiave Payload su più prodotti passa sempre `product` nelle create (`createPlaybooks`, `createInternalGuides`): l'id numerico del prodotto, SmartPMS = 1. Senza, il server rifiuta i moduli del documento.

### Avvisi ad Alessandro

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

## HubSpot

- Tutto ciò che si scrive su HubSpot (task, note, descrizioni) va **in inglese**, fin dalla prima bozza.
- Le **contestazioni di fattura** dei clienti si gestiscono con un task all'account manager sulla company HubSpot del cliente, non con una side conversation al Finance.
- **A chi va la segnalazione** (task HubSpot, ma anche il DM Slack per una diffida): prima guarda il **Lifecycle Stage** della company. All'**account manager** (campo Account Manager) va solo se lo stadio è **Customer** o **Churning**. Con ogni altro stadio (Lead, Opportunity, **Onboarding**, **Onboarding Failed** cioè onboarding chiusi come persi, Partner, Ex-Customer…) va invece al **sales**, il proprietario della company (Company owner), anche se il campo Account Manager è compilato: l'account manager segue il cliente solo dopo un onboarding andato a buon fine. Va al sales anche un Customer con un ticket di onboarding ("Product (OB)") ancora senza data di chiusura. Se non c'è nessuno da assegnare, il caso va a L1. È la stessa regola che Smarty applica ai task che crea da solo (Support Copilot #377/#383). Vale anche per una disdetta o una richiesta di stop agli addebiti arrivata durante o dopo un onboarding fallito (Claudia Marotta, 16/11 e 01/12/2026).
- **SmartPay**: ogni segnalazione che riguarda SmartPay va anche a **Federico Di Mella**, oltre all'account manager (o al sales): mettilo in copia. Vale anche quando il cliente SmartPay non lo vuole e chiede un altro modo per incassare le carte (es. il POS della sua banca, #135757).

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

## Mancanze dei tool

- Quando durante l'indagine un dato non è esposto dai tool dell'MCP Gateway o di Smarty MCP, oppure un tool ha un errore di descrizione o di logica, apri un ticket in L2 per Alessandro Trezza. **Non serve conferma**: riporta il ticket nel resoconto finale.
- **Prima cerca i doppioni** con `ZENDESK_SEARCH_ZENDESK`, tra i ticket aperti con oggetto che inizia per `[Tool MCP]`. Se la richiesta esiste già non aprirne un'altra.
- **Un ticket per ogni mancanza**, separato dal ticket del cliente, che segue il suo flusso normale e non cambia stato. Non è una side conversation.
- **Creazione**: POST `https://smartness.zendesk.com/api/v2/tickets.json` via `proxy_execute`, senza `status` e senza assegnatario, con brand Smartpms (`16653484213276`), gruppo Smartpms L2 Support (`group_id: 16756021180700`), l'agente come `requester_id`, commento privato e oggetto `[Tool MCP] <dato o tool>`. **Niente tag `l2_payload_change`**: è solo per gli avvisi su Payload e farebbe sparire il ticket dalla vista L2 generica.
- **Testo**: quale tool o dato manca, a cosa serviva, dove l'hai preso nel frattempo e il numero del ticket del cliente, senza dati personali dei clienti.

## Casi Zendesk particolari

- **Ticket "Conversation with …" ancora assegnati all'agente AI** (assignee `25630294871836`, `support_type: ai_agent`, `group_id` null): non si possono chiudere né riassegnare, né via API (risponde successo ma ignora stato, gruppo e assegnatario) né da UI. Se sono duplicati: Category "Other", Topic "Others:: Duplicate", una nota interna che rimanda al ticket principale, poi lasciali aperti senza altri tentativi.
- **PEC inoltrate da `helium@pec.it`** ("Per Conto Di", utente Zendesk `16241165317916`): inoltra PEC di clienti diversi ed è legato per errore all'organizzazione di Hotel Solemare, quindi l'organizzazione del ticket non è affidabile. Scarica l'allegato `postacert.eml` dal `content_url` (requests nel workbench Composio): nel corpo ci sono mittente originale, destinatari (A), CC e firma con P.IVA. Leggilo prima di ogni risposta: la ricevuta nel commento elenca solo l'indirizzo a cui helium ha inoltrato, non quelli a cui il cliente ha scritto. Trova il cliente con `smartpms_identify_customer` (P.IVA) e su Zendesk, proponi all'agente il nuovo requester (email non PEC) e la nuova organizzazione, e con il suo ok aggiornali con `data: {requester_id, organization_id}`.
- **Allegati con dati di carte** inviati dal cliente: vanno oscurati, ma è una cancellazione permanente, quindi la fa l'agente a mano.
