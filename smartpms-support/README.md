# SmartPMS Support

Plugin del team Support SmartPMS per Claude (app desktop, tab Code).

## Cosa contiene

| Skill | A cosa serve |
|---|---|
| `smartpms-support:smartpms-troubleshooting` | Indagine su un ticket o un problema cliente: ticket → cliente → log → dati → codice → doc, con bozza di risposta, escalation L2, feature request e bozza Payload secondo le regole del team. Parte da sola quando descrivi un problema di un cliente o citi un ticket. |
| `smartpms-support:proporre-regola` | Proporre una regola nuova o una correzione per il team (diventa una bozza nelle guide di Company Procedures su Docs), un fatto di prodotto (va nei documenti del prodotto su Docs) o un'istruzione per Claude (pull request sul plugin). Parte quando dici "aggiungi questa regola" o "questa regola è sbagliata". |
| `smartpms-support:team-support-voice` | Voce del team per le risposte ai clienti (Zendesk email, chat, follow-up), in italiano e inglese. La usa `smartpms-troubleshooting` per la bozza di risposta; puoi richiamarla anche da sola per scrivere o riscrivere una risposta. |

Le regole del team (risposte, stati, campi CB, escalation, feature request, politiche verso il cliente) sono guide su Docs, nel prodotto **Company Procedures and Policies** (https://docs.smartness.com/it/company-procedures-and-policies/interno): le leggi anche tu dal sito, e Claude le legge a ogni ticket. Nel plugin restano l'indice di quelle guide e le istruzioni per Claude (ID, API, script): `skills/smartpms-troubleshooting/references/team-rules.md` e `references/azioni.md`. I fatti di prodotto (comportamenti del PMS, casi noti, bug aperti) sono negli altri prodotti di Docs: la skill li cerca a ogni ticket.

## Setup (una volta sola)

1. **Installa il plugin** con aggiornamento automatico: aggiungi a `~/.claude/settings.json` il blocco `extraKnownMarketplaces` + `enabledPlugins` che trovi nella sezione A di [ADMIN-SETUP.md](../ADMIN-SETUP.md) (repo pubblico `wbgne/smartpms-support-plugin`, non serve un account GitHub), poi chiudi e riapri l'app. In alternativa, da un terminale `claude`: `/plugin install smartpms-support --marketplace wbgne/smartpms-support-plugin`.
2. **Attiva i connettori** su claude.ai → Impostazioni → Connettori, accedendo con **il tuo** account:
   - Composio con l'app **Zendesk** (il tuo utente Zendesk)
   - MCP Gateway (dati live SmartPMS)
   - Smarty MCP (codice e ticket analizzati)
   - Payload MCP (documentazione). Il tuo utente Docs deve avere anche il prodotto **Company Procedures and Policies**: se Claude dice che non trova le guide del team, chiedilo al responsabile del supporto.
   - Atlassian (Jira, progetto CIAOB: ricerca bug esistenti e nuovi bug per gli sviluppatori)
   - HubSpot (task e note, solo in inglese), se lo usi
3. **Modello**: nel selettore del modello dell'app imposta come predefiniti **Opus 5.5** ed effort **Medium**.
4. **Token Slack** per le feature request: è in **1Password**, vault **Shared**, voce `support-copilot - Slack`, campo `credential` (mai in chat, nei ticket o nel repo; se non vedi la voce, chiedila al responsabile del supporto). Copialo da lì e salvalo con questo comando in un terminale: lo chiede senza mostrarlo e non resta nella cronologia.
   ```bash
   mkdir -p ~/.config/smartpms && read -rs "T?Token Slack: " && (umask 077; printf 'SLACK_BOT_TOKEN=%s\n' "$T" > ~/.config/smartpms/slack.env) && unset T && echo salvato
   ```
   Se l'organizzazione lo distribuisce già nelle impostazioni gestite, puoi saltare questo passo. Verifica (stampa solo sì/no, mai il token):
   ```bash
   { [ -n "$SLACK_BOT_TOKEN" ] || [ -f ~/.config/smartpms/slack.env ]; } && echo "token presente" || echo "token mancante"
   ```
5. **gcloud** per segnare gli errori di Davide (Pluno) nel foglio "Pluno Responses to Fix": Claude scrive come il service account del Support Copilot, senza chiavi, usando il tuo login Google. Serve essere nel gruppo `cs-team@smartpricing.it`. Installa la Google Cloud CLI ([guida](https://cloud.google.com/sdk/docs/install)) e accedi con il tuo account @smartpricing.it:
   ```bash
   gcloud auth login
   ```
   Il login scade ogni tanto: quando Claude ti dice "login gcloud scaduto", rilancia lo stesso comando. Verifica (stampa i menu del foglio, non scrive nulla):
   ```bash
   python3 ~/.claude/plugins/marketplaces/*/smartpms-support/skills/smartpms-troubleshooting/scripts/pluno-fix.py --opzioni
   ```

## Come si lavora

- Risposte ai clienti ed escalation L2 si inviano solo dopo il tuo ok. Campi CB e feature request su Slack non richiedono conferma (regola del team).

## Proporre modifiche

Chiedilo a Claude ("aggiungi questa regola: …"). Una regola del team diventa una bozza nella guida giusta di Company Procedures: Joseph la rivede e, quando la pubblica, vale per tutti, anche per Claude, senza aggiornare il plugin. Solo le istruzioni per Claude (ID, API, script) passano da una pull request su GitHub: guida in [CONTRIBUTING.md](../CONTRIBUTING.md). In alternativa scrivi a Joseph su Slack con la regola, un ticket di esempio e perché vale per tutto il team.
