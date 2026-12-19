---
brain_note_id: "note:babf1bac-1828-473b-8279-cc98aad03043"
canonical_key: "dr-social-booking-process"
brand_id: "orlando_event_venue"
---
# D&R Social Booking Process

## Canonical Statement

- **process**: D&R social event requests are handled via a private booking link. Requests remain 'pending' and do not block the calendar until manually approved by management in the Admin panel. Approved socials follow the same confirmation flow as external bookings.
- **rule**: D&R social booking rules: requests must be made at least 14 days in advance, Sundays must start at 7 PM or later, the third Thursday of every month (7–9 PM) is blocked, and events must end by 4 AM.

## Evidence Log

- 2026-12-18T02:29:20.481Z — `clickup:1dfqjx70rt4`
  - `e1` (source_child): When D&R submits a social, it's only a request (pending). It doesn't show on any calendar... I approve or decline it in Admin › Leases › D&R › Socials. Only after I approve does it go on the calendar and block the time.
  - `e2` (source_child): Socials. How they request a social: the link, the rules (14 days ahead, Sundays from 7 PM, 3rd Thursday 7–9 PM blocked, end by 4 AM, no overlaps), and the approval flow
  - `e3` (source_child): A request now stays pending. It is not on any calendar and it blocks nothing. You approve or decline in Admin › Leases › D&R › Socials. Only approval puts it on the calendar and blocks the hours.

- 2026-12-19T02:20:00.271Z — `clickup:1dfqjx70rt4` (validation `3fa5cb4d-ad96-4cc9-aa27-dceb9798629f`)
  - `e1` (source_child): The lessee opens the link, picks who they are, the type of request, the date and the hours, and sends. ... It does NOT show in Bookings. It is a request, not a booking. You see it in Admin › Leases › (lessee) › Requests tab.
  - `e2` (source_child): Approve: it goes on our calendar (an approved social blocks those hours on the website, so nobody else can book them). Decline: nothing changes. The lessee gets an email either way
  - `e3` (source_child): Socials. How they request a social: the link, the rules (14 days ahead, Sundays from 7 PM, 3rd Thursday 7–9 PM blocked, end by 4 AM, no overlaps)
- **process**: Lessee event requests (including D&R socials) are handled via a general request link. Requests are submitted as 'pending' and do not block the calendar or show in Bookings until manually approved by management in the Admin panel. Approval triggers an automated confirmation email to the lessee.
- **rule**: General lessee request rules: requests must be made at least 14 days in advance, Sundays must start at 7 PM or later, the third Thursday of every month (7–9 PM) is blocked, and events must end by 4 AM.

## Provenance

- Source: `clickup` `1dfqjx70rt4`
- Source hash: `c4952e2d8281c0e8406d32a63f0e2cc723760b38cd5bbcc3ed6704ed8c09576d`
- Observed at: 2026-12-18T02:29:20.481Z
- Agent run: `ea53ce62-34b4-4f38-b127-a22a08d12836`
- Validation run: `c133a59b-5bf8-4fb6-b58e-dd5d766ca779`
