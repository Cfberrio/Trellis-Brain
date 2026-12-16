---
brain_note_id: "note:4a44f44b-7bc8-4062-a4b9-f1eb855540a8"
canonical_key: "02-communication-templates-booking-calendar-sequence-evidencia"
brand_id: "orlando_event_venue"
---
# Booking Calendar Sequence — Evidencia

## Canonical Statement

- **process**: Peerspace bookings are managed via an automated sequence (P-PS01–03) that captures guest email and phone numbers. Once contact info is received, the booking is entered as an External booking in OEV to trigger the standard E01 confirmation and access flow.
- **rule**: Peerspace messages must not contain external links, payment requests, or internal labels. All door access, Wi-Fi, and rule information must be directed to the Event Page (orlandoeventvenue.org/accesscode).

## Evidence Log

- 2026-12-16T21:57:11.817Z — `clickup:1dfqjx6zcmv`
  - `e1` (source_body): Every Peerspace booking should get the same welcome message automatically, asking for the guest's email and cell phone. Once we have those, we enter the booking as an External booking in OEV... Peerspace shows a fraud alert telling guests not to click outside links... No payment talk
  - `e2` (source_child): The three Peerspace messages are live on the new account and they send on their own... When the guest replies with both, it sends the thank-you message. The office gets an email that says 'Enter [guest]'s Peerspace booking'. One of us enters it in OEV as an External booking.

## Provenance

- Source: `clickup` `1dfqjx6zcmv`
- Source hash: `43c939894ef23c9ee00ff7f35fe0821fdb771a7610deb554683e420d0df27db7`
- Observed at: 2026-12-16T21:57:11.817Z
- Decision: `971abef3-e7d8-4750-b4f5-c8d350da5c7c`
- Upstream agent run: `4d4b4a87-f758-4c70-b0ac-c6b3a283ecee`
- Validation run: `ad8620f0-c940-4299-82fd-b75fb4822c96`
