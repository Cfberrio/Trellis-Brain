---
brain_note_id: "note:8a066984-29c5-4f89-9243-85000d3dd788"
canonical_key: "whatsapp-integration-security-policy"
brand_id: "trellis_core"
---
# WhatsApp-Integration-Security-Policy

## Canonical Statement

- **decision**: Grok Bot must not be connected to personal WhatsApp accounts. The only available integration methods (third-party bridges) violate WhatsApp's terms of service, posing a high risk of permanent number bans, and introduce significant data security risks by exposing client and personal conversations to third-party servers.
- **fact**: WhatsApp's official AI agent feature is limited to a dedicated chat interface and cannot read or reply to existing personal or client conversations.

## Evidence Log

- 2026-12-11T06:40:54.358Z — `clickup:1dfqjx6ypwc`
  - `e1` (source_child): Short answer: no. Grok Bot can't safely read and answer your WhatsApp. The only way to do it is a tool WhatsApp doesn't allow, and WhatsApp can shut down your number for using it. I recommend we don't connect it.

- 2026-12-15T10:55:54.148Z — `clickup:1dfqjx6ypwc` (validation `b29c2990-fa33-4f4b-b8cc-03d60e32a822`)
  - `e1` (source_child): Short answer: no. Grok Bot can't safely read and answer your WhatsApp. The only way to do it is a tool WhatsApp doesn't allow, and WhatsApp can shut down your number for using it. I recommend we don't connect it.
  - `e2` (source_child): Approved. We don't connect Grok Bot to my WhatsApp. Not worth the ban risk.
- **decision**: Grok Bot must not be connected to personal WhatsApp accounts due to the high risk of permanent number bans from WhatsApp's terms of service and significant data security risks.

## Provenance

- Source: `clickup` `1dfqjx6ypwc`
- Source hash: `33c4aa8b951a930bbee7572cb14bfdb0ea0dfe9fe73bad67cf3b2879f514e426`
- Observed at: 2026-12-11T06:40:54.358Z
- Agent run: `272b0834-9fa2-4da4-adde-9a4d70cbcef6`
- Validation run: `a1648586-54a0-4de8-a1fd-0ad8572accd9`
