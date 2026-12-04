---
brain_note_id: "note:91725a4b-6908-460a-a888-347c7f7d9498"
canonical_key: "oev-calendar-testing-rules"
brand_id: "orlando_event_venue"
---
# OEV Calendar Testing Rules

## Canonical Statement

- **rule**: Never test on the live production calendar. Use a separate test calendar or a sandbox sub-account. If testing on the live calendar is unavoidable, mark events clearly (e.g., 'ZZ TEST – DELETE'), use a distinct test color, and delete them immediately in the same session. Always verify deletion in both the source system (GHL) and the synced calendar (Google).

## Evidence Log

- 2026-12-04T11:35:47.523Z — `clickup:1dfqjx6x053`
  - `e1` (source_body): Rule going forward Never test on the live production calendar. Use a separate test calendar or a sandbox sub‑account. If you have no choice, delete every test event in the same session. Don't leave them for later. Use test dates far outside the booking window, mark them clearly ("ZZ TEST – DELETE") and use an obvious test color.

## Provenance

- Source: `clickup` `1dfqjx6x053`
- Source hash: `4e9690aa14928266a19841bedeb8d3b705dff79c63ab9273484bc5f284dab717`
- Observed at: 2026-12-04T11:35:47.523Z
- Agent run: `99c7ee0d-c218-4906-8c19-49c79b4eda92`
- Validation run: `2fd2cb95-7a12-4e65-b6da-33512d197fbb`
