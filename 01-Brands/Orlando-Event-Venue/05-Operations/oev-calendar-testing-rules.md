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

- 2026-12-10T04:24:12.718Z — `clickup:1dfqjx6x053` (validation `361f191b-f0dd-4c9b-b672-01f7656e890b`)
  - `e1` (source_child): The calendar staff look at is a copy. The original lives in GHL, in the "OEV BOOKINGS" calendar, and GHL copies every appointment into Google... Erasing an event in Google alone doesn't fix it; you have to erase it in GHL. So I erased them in GHL, and Google removed its copies within seconds.
- **rule**: When cancelling an event in the source system (GHL), verify that the event is also removed from the synced Google Calendar. If it persists, it must be manually deleted.

- 2026-12-11T06:46:56.310Z — `clickup:1dfqjx6x053` (validation `36c2a448-835c-420f-a1e5-758ea16dd59f`)
  - `e1` (source_child): The calendar staff look at is a copy. The original lives in GHL, in the "OEV BOOKINGS" calendar, and GHL copies every appointment into Google... Erasing an event in Google alone doesn't fix it; you have to erase it in GHL. So I erased them in GHL, and Google removed its copies within seconds.
- **rule**: When cancelling an event in the source system (GHL), verify that the event is also removed from the synced Google Calendar. If it persists, it must be manually deleted.

## Provenance

- Source: `clickup` `1dfqjx6x053`
- Source hash: `4e9690aa14928266a19841bedeb8d3b705dff79c63ab9273484bc5f284dab717`
- Observed at: 2026-12-04T11:35:47.523Z
- Agent run: `99c7ee0d-c218-4906-8c19-49c79b4eda92`
- Validation run: `2fd2cb95-7a12-4e65-b6da-33512d197fbb`
