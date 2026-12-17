---
brain_note_id: "note:04ccb26b-bc71-44df-a79d-71e85dc06938"
canonical_key: "legal-entity-duns-management"
brand_id: "trellis_core"
---
# Legal-Entity-DUNS-Management

## Canonical Statement

- **fact**: US operating companies under Luis Torres require a D-U-N-S number for A2P registration and vendor applications. Trellis is excluded as it is currently incorporated in Colombia only.
- **rule**: DBAs do not receive their own DUNS numbers; they attach to the parent LLC. Address mismatches between Sunbiz and D&B should be resolved by matching the Sunbiz/IRS address exactly.

## Evidence Log

- 2026-12-17T18:30:07.541Z — `clickup:1dfqjx6yp42`
  - `e1` (source_body): Get a D-U-N-S number for every US operating company that doesn't have one yet... Trellis is excluded: it is incorporated in Colombia only... A DBA doesn't get its own DUNS; it attaches to its parent LLC.
  - `e2` (source_child): OEV doesn't need its own DUNS. It uses the one from Tovero's LLC.

## Provenance

- Source: `clickup` `1dfqjx6yp42`
- Source hash: `65f6994e10517c789506115917549525084d86f1eb7fdceddd5a5a1972f524e7`
- Observed at: 2026-12-17T18:30:07.541Z
- Agent run: `2125af39-7da5-47db-80bf-9d6e01166d32`
- Validation run: `c5338918-9ac3-40db-8892-51665e25344d`
