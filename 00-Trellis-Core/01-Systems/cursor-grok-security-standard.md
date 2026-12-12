---
brain_note_id: "note:4a55d36c-fd34-4ac0-bcce-db4333682604"
canonical_key: "cursor-grok-security-standard"
brand_id: "trellis_core"
---
# Cursor-Grok-Security-Standard

## Canonical Statement

- **rule**: Cursor/Grok security configuration: Privacy Mode must be active (no training on code/chats), .cursorignore must be configured in all projects to exclude sensitive files (.env, keys, passwords), and session management requires signing out of all unauthorized devices.

## Evidence Log

- 2026-12-12T06:37:23.909Z — `clickup:1dfqjx6wguw`
  - `e1` (source_child): Privacy Mode: DONE... Now: it says "Privacy Mode (no training), Active". They can't train on our stuff anymore. It covers Cursor and Grok Bot.
  - `e2` (source_child): The "do not read" list (.cursorignore): DONE in all 5 projects In CLAUDE CODE, OEV, DR, CTS and St. Joseph there are files that hold our passwords and keys (they're called .env)
  - `e3` (source_child): Sign out all devices Before: 67 sessions. Cris clicked "Sign out everywhere" and it dropped to 8. Then we signed back in only on the two machines we use.

## Provenance

- Source: `clickup` `1dfqjx6wguw`
- Source hash: `075656387ed62b91b775c9d9554a4615edef6acc3cc2f946eb7c8bdd510b6662`
- Observed at: 2026-12-12T06:37:23.909Z
- Agent run: `f9c5e86c-8575-44f0-ae40-7a81d4c49481`
- Validation run: `d4278e9d-8785-4860-a96a-45954bfb97d6`
