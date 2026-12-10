---
brain_note_id: "note:e5010c7e-261a-4971-b061-4f733eba3ddf"
canonical_key: "oev-testing-protocol"
brand_id: "orlando_event_venue"
---
# OEV Testing Protocol

## Canonical Statement

- **rule**: All testing in the live OEV environment must be performed on a far-future date, titled 'ZZ TEST – DELETE', and deleted in the same session. Alternatively, use an 'is test' flag if available to hide records from staff and admin views.

## Evidence Log

- 2026-12-05T21:21:43.169Z — `clickup:1dfqjx6y5pm`
  - `e1` (source_body): Going forward: tests only on a far-future date, named "ZZ TEST – DELETE", deleted the same session. Or add an "is test" flag that hides them from the admin and staff.

- 2026-12-10T04:18:49.370Z — `clickup:1dfqjx6y5pm` (validation `169213a6-7fe3-4019-bebc-08a88897114a`)
  - `e1` (source_body): Going forward: tests only on a far-future date, named "ZZ TEST – DELETE", deleted the same session. Or add an "is test" flag that hides them from the admin and staff.
  - `e2` (source_child): The 11 bookings in the list above are archived and deleted... Each booking was copied first, with all of its related rows, into a new table test_bookings_archive... The accounting record stays in the database but no longer shows on any screen.
  - `e3` (source_child): All 4 real charges: refunded in full, checked in Stripe
- **rule**: Test bookings must be removed from all production systems (bookings, pipeline, schedule, staff portal, GHL, calendar) to ensure staff visibility is limited to real clients. If a test booking has a real Stripe charge, it must be refunded and the refund ID documented before the record is archived or deleted.

## Provenance

- Source: `clickup` `1dfqjx6y5pm`
- Source hash: `3aef9e2cba224115f1d89016bb9e2a1cb21752be2f7f219050e81dca3cc7978e`
- Observed at: 2026-12-05T21:21:43.169Z
- Agent run: `bf441d8c-a309-46cd-8dd2-e85638bfd830`
- Validation run: `445d49b7-0de4-4735-829c-e1054fdb78d5`
