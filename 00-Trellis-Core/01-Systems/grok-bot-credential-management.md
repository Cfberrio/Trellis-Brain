---
brain_note_id: "note:07832d41-6b77-427f-a951-2f0868525f4a"
canonical_key: "grok-bot-credential-management"
brand_id: "trellis_core"
---
# Grok-Bot-Credential-Management

## Canonical Statement

- **process**: All bot credentials (logins, cards, contact info) must be stored in the Grok Vault (Settings > Bots > Vault) rather than in chat messages or external documents. Credentials must be named using the format '<Bot> — <System>'.
- **rule**: Passwords must never be pasted into ClickUp, Slack, or reports. Only the Grok Vault is authorized for credential storage.
- **process**: When a bot is blocked due to missing credentials, the required login must be added to the Grok Vault, and the task must be updated with a comment confirming the action (without revealing credentials) to allow the bot to retry.

## Evidence Log

- 2026-12-03T15:57:11.937Z — `clickup:1dfqjx6wgu8`
  - `e1` (source_body): Every login used to work on each Grok bot is saved in Grok → Settings → Bots → Vault... Name each item <Bot> — <System>... Don't paste passwords into ClickUp, Slack or reports. Only the Vault.
  - `e2` (source_child): the Laila bot is blocked on this... her Oscar login still isn't saved for me to use... Do today: save Laila's Oscar credentials in the Grok Vault... Post here when each one is saved, with bot names only and never the credentials

- 2026-12-10T04:15:06.447Z — `clickup:1dfqjx6wgu8` (validation `85ef7872-e9c4-472d-9430-ec0c44bc1930`)
  - `e1` (source_body): Goal: Every login used to work on each Grok bot is saved in Grok → Settings → Bots → Vault.
  - `e2` (source_child): the Laila bot is blocked on this... her Oscar login still isn't saved for me to use.
  - `e3` (source_child): Done
  - `e4` (source_child): Approved.
- **process**: When a bot is blocked due to missing credentials, the required login must be added to the Grok Vault, and the task must be updated with a comment confirming the action (without revealing credentials) to allow the bot to retry.

## Provenance

- Source: `clickup` `1dfqjx6wgu8`
- Source hash: `88d27c658e2b431d23dd39a3fe0cdfbffc22257e0fc97b18f3954a90d9cab012`
- Observed at: 2026-12-03T15:57:11.937Z
- Agent run: `9813a851-34d4-4b4b-9af0-d1083d24592c`
- Validation run: `1eefb015-a423-4c77-9f44-9e6bfaa5bd22`
