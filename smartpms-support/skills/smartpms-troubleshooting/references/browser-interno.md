# Strumenti interni nel browser

Valgono se l'agente ha una sessione attiva in Claude in Chrome (`mcp__claude-in-chrome__*`, da preferire: di solito le sessioni dell'agente su PMS, SmartChannel e Intool sono lì) o nel browser integrato (`mcp__Claude_Browser__*`). Le tecniche qui sotto valgono uguali nei due browser. Se non c'è nessuna sessione, non aprirla e non chiedere credenziali: usa i tool dell'MCP Gateway. Le verifiche le fai tu senza chiederle all'agente; mai salvare, modificare, rigenerare o inviare senza conferma esplicita; non ripetere in chat i numeri di documento degli ospiti.

Come si usano il PMS con l'utenza superadmin e la console SmartChannel (pagina prenotazione in sola lettura, modifica dalla barra di ricerca, ricerca per codice canale, Pagamenti OTA, JSON grezzo, Diagnostica, Registro attività) è nelle guide interne Payload `prenotazioni-superadmin-consultazione-modifica` e `smartchannel-console-prenotazioni-diagnostica-registro`. Qui restano solo le tecniche per Claude.

## PMS superadmin (https://pms.smartness.com)

- Il pannello è stretto: allargalo a 1440 solo se serve e poi ripristina il preset "desktop".
- **Regole del piano tariffario** (non esposte dai tool dell'MCP Gateway): Impostazioni > Proprietà > struttura > Unità e tariffe > **Tariffe** (`/properties/<id>/room-types`, colonna "Piano Tariffario") e > **Piani tariffari** (`/properties/<id>/rate-plans`: ID, policy, soggiorno minimo e massimo). La pagina `/rate-plans/<id>` diretta non esiste.
- **Prezzi di una connessione SmartChannel** (non esposti dai tool: Traceflow mostra solo che un invio è avvenuto, non i prezzi): Connessione > **Calendario** per i prezzi a sistema e le occupazioni inviate, con la variazione della connessione indicata in alto. Connessione > Catalogo del portale > icona occhio > **Impostazioni Airbnb** > **Prezzi** per ospiti inclusi e prezzo per ospite aggiuntivo, letti da Airbnb. Pulizie e altri costi aggiuntivi non si leggono da qui.
- **Imposta di soggiorno per ospite** (importo, esenzione, `nightly_breakdown`, residenza): non è visibile nella lista UI. Rileggila rieseguendo la GET dell'app `https://pms-api.smartness.com/api/3.0/guests/paginated?...&legal_compliance_request_id=<id>` con `fetch(url,{credentials:'include'})`; l'URL completo è in `performance.getEntriesByType('resource')` dopo aver aperto il tab CHECKIN. Il pivot dell'ospite contiene `city_tax_amount`, `city_tax_exclusion`, `city_tax_exclusions_reductions`. Non aprire i form "Modifica" degli ospiti solo per leggere.
- **Prezzo per ospite**: `fetch('https://pms-api.smartness.com/api/3.0/unit-categories/price-per-guest-config/get?rate_plan_id=X&unit_category_id=Y', {credentials:'include'})`.
- **IoT** (GET con `fetch(url,{credentials:'include'})`): `.../api/3.0/reservation-meta/collected?reservation_id=<id>` (meta `smart_iot_locks`); `.../3.0/iot-marketplace/business-rules/reservation-meta?reservation_id=<id>`; `.../3.0/iot-marketplace/accounts/paginated?iot_integration_id=10` (10 = Nuki; `data.nuki.units` = mappatura `unit_id → lock_ids`; gli account stanno sulla company madre e coprono le figlie).

## Intool (https://pms-intool.smartness.com)

- **Octorate migration** (More > SmartChannel > Octorate Migration; la procedura è nella guida interna Payload `migrazione-booking-octorate-smartchannel`):
  - **Switch this connection** e **Delete migration** chiedono conferma con una finestra nativa del browser (`wire:confirm`): con un clic normale la finestra blocca la scheda e ogni tool successivo va in timeout. Restano azioni da fare solo con l'ok dell'agente: avuto l'ok, nella stessa chiamata JavaScript esegui `window.confirm=()=>true` e poi il clic sul pulsante (`.click()`).
  - Se una scheda resta bloccata, chiudila e aprine una nuova: il gruppo di schede di Claude in Chrome può sparire, riparti con `tabs_context_mcp` e `createIfEmpty`.
  - **Calendar send after switching** è un select Livewire: imposta `value='full'`, lancia gli eventi `input` e `change` e prima dello switch aspetta che il riepilogo di "Switch options" mostri "Full calendar send".
  - Una migrazione si apre dal pulsante con `aria-label` "Open Booking.com migration for hotel <Hotel ID>"; il passo in corso e il suo esito sono nel testo dopo "Current:".
  - Ogni navigazione azzera le funzioni definite nella pagina: ridefiniscile nello stesso script che le usa. Uno script oltre 45 secondi va in timeout per il tool ma continua a girare nella pagina: rileggi lo stato prima di ripetere un'azione.
