# Proporre modifiche al plugin SmartPMS Support

Chiunque nel team può proporre una regola nuova o una correzione. Il posto dipende da cosa è:

| Cosa | Dove va |
|---|---|
| **Regola del team**: come lavora il Support (risposte, stati, chi se ne occupa, passaggi interni, politiche verso il cliente) | Guide interne di Docs, prodotto **Company Procedures and Policies** (https://docs.smartness.com/it/company-procedures-and-policies/interno). La proposta diventa una bozza; Joseph la rivede e la pubblica. |
| **Fatto di prodotto**: comportamenti del PMS, del channel manager, di SmartPay, casi noti, bug aperti | Documenti del prodotto su Docs (SmartPMS, Smartchannel…), durante il ticket |
| **Istruzione per Claude**: ID, API, workaround dei tool, script | Questo repository, con una **pull request** |

## Il modo più semplice: chiedilo a Claude

In una sessione con il plugin installato scrivi per esempio _"Aggiungi questa regola: …"_ oppure _"La regola su … è sbagliata, va corretta così: …"_. Claude capisce dove va, ti mostra la modifica e, dopo il tuo ok, scrive la bozza su Docs oppure apre la pull request.

Per le pull request, la prima volta serve collegare il tuo account GitHub: Claude ti chiederà di eseguire `gh auth login` in un terminale (login dal browser, una volta sola). Se non hai un account GitHub, Claude ti prepara il testo da mandare a Joseph su Slack.

## Istruzioni per Claude: dove va cosa nel repository

Tutti i file sono in `smartpms-support/skills/smartpms-troubleshooting/`:

| File | Cosa contiene |
|---|---|
| `references/team-rules.md` | Indice delle guide del team su Docs e istruzioni per Claude su ID, stati e campi Zendesk |
| `references/azioni.md` | Procedure tecniche per agire: side conversation, Jira, script delle feature request e del foglio Pluno, Payload, HubSpot, casi Zendesk particolari |
| `SKILL.md` | Il metodo di indagine: passi, tool da usare, insidie dei tool |
| `references/browser-interno.md` | Tecniche di Claude nel browser integrato (PMS superadmin) |

Scrivi in italiano, nello stile del testo che c'è già, nella sezione giusta.

## In alternativa: dal browser, senza installare niente

1. Serve un account GitHub (gratuito).
2. Apri il file su GitHub, per esempio [azioni.md](smartpms-support/skills/smartpms-troubleshooting/references/azioni.md), e clicca la matita ✏️ in alto a destra.
3. GitHub crea una tua copia del repository: modifica il testo.
4. Clicca **Commit changes…**, scrivi un titolo breve (es. "azioni: brand delle side conversation verso Finance") e poi **Propose changes**.
5. Nella pagina successiva clicca **Create pull request** e compila il modulo: la modifica, un ticket di esempio, perché vale per tutto il team.

Joseph riceve la notifica, può commentare, chiedere modifiche, approvarla o chiuderla.

Se preferisci non usare GitHub, scrivi a Joseph su Slack (thread in #quelli-dei-ticket o DM) con le stesse tre informazioni.

## Cosa non mettere mai

Il repository è **pubblico**:

- niente token, password, chiavi API (il token Slack resta in 1Password);
- niente dati personali di clienti o ospiti (nomi, email, telefoni, documenti);
- per gli esempi usa il numero del ticket o l'ID della prenotazione, non il nome del cliente.

## Perché non modificare i file sul tuo Mac

La copia installata del plugin viene sovrascritta a ogni aggiornamento: le modifiche locali si perdono e non arrivano agli altri. Passa sempre da una pull request.
