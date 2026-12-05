---
brain_note_id: "note:24384ea8-7e30-47af-b7f0-6b83e30bec6c"
canonical_key: "drive-reorg-automation-policy"
brand_id: "trellis_core"
---
# Drive-Reorganization-Automation-Policy

## Canonical Statement

- **decision**: Cursor agents are not recommended for unattended Google Drive reorganization. While they can run on a schedule, they lack the necessary Drive access and authentication persistence to operate reliably without human intervention, and the current Claude-based setup is more efficient with fewer risks.

## Evidence Log

- 2026-12-03T15:59:40.803Z — `clickup:1dfqjx6wtk7`
  - `e1` (source_child): Partly. Cursor can run jobs at night on its own servers, but for this job I don't recommend it. Running the Claude setup you already have on a nightly schedule gets you the same result, with fewer risks and nothing new to build.

- 2026-12-05T04:27:15.372Z — `clickup:1dfqjx6wtk7` (validation `01a90581-d158-4327-9f90-78010f358e89`)
  - `e1` (source_child): Running the Claude setup you already have on a nightly schedule gets you the same result, with fewer risks and nothing new to build.
  - `e2` (source_child): Approved. I'll run the overnight Drive reorg myself with Claude on bypass permissions, not Cursor.
  - `e3` (source_child): To be clear: we're going with your recommendation, the scheduled Claude run at night, not Cursor.
- **decision**: The team will use a scheduled Claude run for the overnight Google Drive reorganization, rejecting the use of Cursor agents for this task.

## Provenance

- Source: `clickup` `1dfqjx6wtk7`
- Source hash: `2b2a57ee7d5a844e8b665df6e5f51b6d722924fbd44b5fda39a8219d4552ceaa`
- Observed at: 2026-12-03T15:59:40.803Z
- Agent run: `0c5050b4-1cf9-4825-b548-3c9968ef4cdb`
- Validation run: `32cfe648-e71c-4c8f-9ba6-f75f7e30b678`
