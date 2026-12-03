---
brain_note_id: "note:73f1e042-668c-4961-8c46-2492f80e7815"
canonical_key: "credential-security-protocol"
brand_id: "trellis_core"
---
# Credential-Security-Protocol

## Canonical Statement

- **rule**: GitHub keys must never be stored in plain text within Claude configuration files or any other local files. They must be rotated if exposed and stored securely in environment variables or a keychain.
- **process**: When a credential leak is identified, the process is: 1) Revoke the compromised keys via the GitHub API, 2) Remove all instances of the keys from local config files and backups, 3) Verify the revocation status, 4) Redact keys from history/transcripts.

## Evidence Log

- 2026-12-03T15:58:19.971Z — `clickup:1dfqjx6wmf0`
  - `e1` (source_body): Remove the keys from all 11 files. Revoke them in GitHub and issue new ones, stored outside the rules (env / keychain). Check that no other file still holds a key.
  - `e2` (source_child): All old GitHub keys are dead and out of the Claude config files... Three were still live: classic tokens on the Cfberrio account with full admin scopes... revoked through the GitHub revocation API

## Provenance

- Source: `clickup` `1dfqjx6wmf0`
- Source hash: `cdcea81b313e02ecf2625c9f31f866e21ae49bcb57e09f12eb43917139acd7af`
- Observed at: 2026-12-03T15:58:19.971Z
- Agent run: `b9eed7b6-d418-4573-862e-4d7ebca0ce1a`
- Validation run: `a87b1cbb-335f-4080-8669-892a3dd061c6`
