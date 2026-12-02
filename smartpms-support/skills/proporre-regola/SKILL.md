---
name: proporre-regola
description: Proporre una regola nuova o una correzione per il team Support SmartPMS. Usala quando l'utente dice "aggiungi questa regola", "questa regola è sbagliata", "aggiungi al plugin…", oppure vuole registrare un fatto di prodotto (come si comporta il PMS, un caso noto, un bug aperto). Le regole del team diventano bozze nelle guide di Docs (Company Procedures and Policies); i fatti di prodotto vanno nei documenti del prodotto; solo le istruzioni per Claude diventano una pull request sul plugin.
---

# Proporre una regola o un fatto di prodotto

Quando l'agente dice "aggiungi questa regola", "questa regola è sbagliata" o durante un caso emerge qualcosa che vale per tutto il team, prima decidi che cosa è:

| Cosa | Dove va | Chi la approva |
|---|---|---|
| **Regola del team**: come lavora il Support (risposte, stati, chi se ne occupa, passaggi interni, politiche verso il cliente) | Bozza in una guida interna del prodotto Docs **Company Procedures and Policies** | Il responsabile del supporto, che la pubblica |
| **Fatto di prodotto**: come si comporta il PMS, il channel manager o SmartPay, un caso noto, un bug Jira aperto | Documento del prodotto su Docs (SmartPMS, Smartchannel…) | Il responsabile di quella documentazione |
| **Istruzione per Claude**: ID, API, workaround dei tool, uso degli script | Pull request sul plugin `wbgne/smartpms-support-plugin` | Il responsabile del supporto |

Le regole personali (preferenze del singolo agente, liste legate a un solo ticket) non vanno da nessuna parte di queste.

In tutti i casi: mai token, password o dati personali di clienti o ospiti. Negli esempi usa il numero del ticket.

## Regola del team (Docs)

1. `getGuidelines` con `product: "company-procedures-and-policies"` e `type: "guides-internal"`, poi seguile.
2. Cerca se la regola ha già una guida: `searchDocs` con `product: "company-procedures-and-policies"` e `checkDuplicates`. L'indice in `${CLAUDE_SKILL_DIR}/../smartpms-troubleshooting/references/team-rules.md` dice quale guida copre quale tema.
3. Prepara la modifica:
   - guida esistente: correzione con `patchDoc`, passo nuovo con `patchDoc` e `operations` (insert), caso particolare con `addTroubleshooting`;
   - tema nuovo: `createInternalGuides` con `product: 13` e la sezione giusta (es. Comunicazione con il cliente, Passaggi interni e segnalazioni, Ticket Zendesk: stati e campi).
   - Fonte `ticketNotConfirmed` con il numero del ticket da cui nasce, e nella nota della fonte chi ha proposto la regola. Così la modifica resta in bozza finché il responsabile del supporto non la rivede. Non usare mai `confirmAsExpert`.
4. Mostra all'agente il testo, il documento e la sezione, e scrivi solo dopo il suo sì.
5. Dopo la scrittura dai all'agente il link della guida e digli di avvisare il responsabile del supporto (Joseph D'Apuzzo) su Slack: la regola vale per il team solo quando lui la pubblica.

## Fatto di prodotto (Docs)

Leggi la sezione "Aggiornamenti Payload" di `${CLAUDE_SKILL_DIR}/../smartpms-troubleshooting/references/azioni.md`, poi `getGuidelines` del tipo giusto, `searchDocs` / `checkDuplicates`, e proponi all'agente la scrittura (documento, testo, fonte, ticket, certezza e se va online subito). Scrivi solo dopo un sì.

## Istruzione per Claude (pull request sul plugin)

- **Non modificare mai i file installati del plugin** (`~/.claude/plugins/`): vengono sovrascritti al prossimo aggiornamento e non arrivano agli altri.
- Se la cartella di lavoro contiene già `plugins/smartpms-support` con un `CLAUDE.md` che spiega come pubblicare (è la postazione del responsabile), segui quelle istruzioni invece di questa procedura.

1. Scegli il file, in `smartpms-support/skills/smartpms-troubleshooting/`: ID, stati e campi Zendesk → `references/team-rules.md` ("Istruzioni per Claude"); procedure tecniche per agire (side conversation, Jira, script, Payload, HubSpot) → `references/azioni.md`; metodo di indagine e insidie dei tool → `SKILL.md`. Scrivi in italiano, nello stile del testo vicino.
2. Controlla `gh auth status`. Se `gh` non è installato o non è collegato, di' all'agente di eseguire in un terminale `gh auth login` (GitHub.com → HTTPS → login dal browser; il login lo fa lui, non tu). Se non ha o non vuole un account GitHub, prepara invece il testo da mandare al responsabile del supporto su Slack e fermati qui.
3. Lavora in una cartella temporanea, partendo sempre dall'ultima versione del team:
   ```bash
   D=$(mktemp -d) && cd "$D" && gh repo fork wbgne/smartpms-support-plugin --clone --remote && cd smartpms-support-plugin
   git fetch upstream && git checkout -b regola-<breve-descrizione> upstream/main
   ```
4. Applica la modifica e mostra all'agente il diff (`git diff`) e il testo della pull request. **Chiedi conferma prima di aprirla**: è pubblica.
5. Dopo il sì:
   ```bash
   git add -A && git commit -m "<file>: <cosa cambia>" && git push -u origin HEAD
   gh pr create --repo wbgne/smartpms-support-plugin --title "<titolo breve>" --body-file <file>
   ```
   Il corpo segue il modulo del repository: `## Regola o correzione`, `## Ticket di esempio`, `## Perché vale per tutto il team`.
6. Dai all'agente il link della pull request: la modifica arriva a tutti solo dopo l'approvazione, al riavvio dell'app.
