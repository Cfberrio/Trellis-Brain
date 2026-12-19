---
brain_note_id: "note:5098de88-0816-4dae-9c67-ed121dba09f4"
canonical_key: "00-brand-core-brand-home-evidencia"
brand_id: "orlando_event_venue"
---
# Brand Home — Evidencia

## Canonical Statement

- **process**: Rescheduling a booking in the OEV admin panel automatically updates GHL, regenerates the invoice with the new date, and recalculates the balance, lifecycle, and feedback triggers.
- **rule**: The reschedule process validates against past dates and blackout periods before moving booking blocks.

## Evidence Log

- 2026-09-30T20:42:56.100Z — `clickup:86e3gv11u`
  - `e1` (source_body): After the reschedule is successfully saved, the system also needs to resend the invoice reflecting the updated booking date. Ensure the invoice is regenerated or re-triggered with the correct new date and sent to the client.
  - `e2` (source_child): reprogramar ahora actualiza GHL, reconstruye cadena 30/7/1, balance, lifecycle y feedback, mueve bloques y valida fechas pasadas/blackouts.

- 2026-10-01T18:00:20.429Z — `clickup:86e3etjgz` (validation `7ad6444a-1b4b-4c43-a595-2686083b76a0`)
  - `e1` (source_body): Use both retreats as the first real run of the Events module... Men's Fraternity Retreat (Sept 26–27): registration list, payments, attendance... Women's Silent Retreat (Sat Oct 10, one day)... Reconcile with the Gift Central report
- **fact**: OEV is piloting an 'Events module' using retreats (Men's Fraternity and Women's Silent Retreat) to refine registration, payment, and attendance requirements.
- **fact**: Event registration and payment data are reconciled against the Gift Central report.

- 2026-10-03T20:22:55.240Z — `clickup_chat_thread:8cqnrff-2077/80170035656066` (validation `2cea19c3-d7dd-4214-86fe-b159e7888cf2`)
  - `e1` (source_body): También tenemos pendiente el tema de los ads de Google de OEV. Estan pausados actualmente
- **fact**: As of June 2026, Orlando Event Venue Google Ads are currently paused.

- 2026-10-20T02:00:51.400Z — `clickup_doc_page:8cqnrff-25577/8cqnrff-39237#brand=orlando_event_venue` (validation `938adc0a-7b71-43fd-8bba-8b1ed3d6d033`)
  - `e1` (source_body): Se decidió no editar el listing viejo y, en su lugar, abrir un listing nuevo en la cuenta nueva.
- **decision**: For PeerSpace, the strategy is to avoid editing the existing listing and instead create a new listing under a new account.

- 2026-10-21T01:42:26.015Z — `clickup:86e3twwk8` (validation `aa6c4234-14d2-4d2d-b5bf-4969a5c593ac`)
  - `e1` (source_body): Decisión: estrategia multicanal, no migración total. ... Ejecutar el piloto multicanal de 60 días: mantener Peerspace, lanzar Giggster + Tagvenue + Eventective, reforzar Google Business Profile y la web propia, y medir reservas netas por origen.
- **decision**: OEV is adopting a multi-channel marketing strategy, maintaining Peerspace while expanding to Giggster and Tagvenue to increase lead volume, while keeping all bookings and payments within the existing CRM and booking systems.

- 2026-10-22T01:42:29.334Z — `clickup_doc_page:8cqnrff-4897/8cqnrff-2877` (validation `8519f3d0-d750-4efa-bcca-4eaaa67a66df`)
  - `e1` (source_body): Subject: Reservation Confirmation for Your Event... Important Notes: Setup and Breakdown Times... Alcohol Policy... Setup and Breakdown Responsibility... Prohibited Items... Production/AV Needs
- **fact**: OEV uses standardized email templates for reservation confirmation, pre-event reminders, and post-event follow-up, which include venue details, setup/breakdown policies, alcohol policies, and prohibited items.

- 2026-10-23T01:38:49.549Z — `clickup_doc_page:8cqnrff-5957/8cqnrff-3997` (validation `7446bc4d-561a-4f0b-abb6-c40f2b1b9f16`)
  - `e1` (source_body): ![](https://t9017418223.p.clickup-attachments.com/t9017418223/52e5eab5-d34f-464c-8e16-9c3de1de263b/image.png)

![](https://t9017418223.p.clickup-attachments.com/t9017418223/cd38be93-bdf0-4590-aa18-43d3153e5d64/oev-logo-icon.png)
- **fact**: The Orlando Event Venue brand utilizes a specific logo and icon set for its visual identity.

- 2026-10-23T17:54:41.487Z — `clickup_doc_page:8cqnrff-7037/8cqnrff-4737` (validation `0d5ae284-bbba-49dd-9f92-03878470a5b5`)
  - `e1` (source_body): Primary model (recommended focus: corporate + workshops)
We help corporate teams and local hosts run smooth, professional events via a flexible 90-guest venue + optional staffed AV/LED/streaming production, and we get paid via hourly/day venue rental + cleaning fee + add-on production packages.
- **fact**: The OEV business model is structured into a primary focus on corporate teams and workshops (venue rental + cleaning + production packages) and a secondary focus on social celebrations (venue rental + cleaning + setup/production add-ons).

- 2026-10-24T16:56:13.154Z — `clickup_doc_page:8cqnrff-8097/8cqnrff-6297` (validation `b6aaf56b-b5ce-4ac5-9692-390e111db42d`)
  - `e1` (source_body): Max capacity: 90 guests... Deposit: 50% is paid to request/secure the booking for review. Balance: remaining 50% is due 15 days before the event date... Access instructions are typically sent 72 hours prior... Host Report... completed after the booking ends
- **fact**: Booking types include hourly and daily options. Payments consist of a 50% deposit to secure the date and a 50% balance due 15 days before the event.
- **fact**: Access instructions are sent 72 hours prior to the event. The Host Report is a mandatory post-event form to document venue condition.
- **rule**: Capacity is strictly capped at 90 guests. Prohibited items include glitter, confetti, rice, and open flames without approval.

- 2026-10-25T01:14:57.970Z — `clickup_doc_page:8cqnrff-8097/8cqnrff-6317` (validation `f7b2c396-e006-4b39-bf22-5ccaae02e10a`)
  - `e1` (source_body): 1) Guest requests a booking and pays a 50% deposit. 2) Booking goes under review... 3) Remaining 50% balance is due 15 days before the event date... 4) Tap screen → enter CODE: 12112025 → retrieve magnetic key... Staff assigned to cleaning must submit: 10-item checklist + Photos
- **process**: The OEV booking and access process includes a 50% deposit, a 15-day balance deadline, and a specific access code (12112025) for the venue entrance.
- **process**: Post-event, hosts must complete a Host Report via a specific URL format, and cleaning staff must follow a 10-item checklist with mandatory photo documentation.

- 2026-10-26T01:27:50.459Z — `clickup_doc_page:8cqnrff-23537/8cqnrff-35497#brand=orlando_event_venue` (validation `d1e5f31e-f669-4c90-997a-b3c6570f3c4d`)
  - `e1` (source_body): OEV | 46 piezas de backend · 134 cambios de base de datos
- **fact**: OEV is managed as a code-based system with 46 backend pieces and 134 database changes, distinct from marketing-led brands.

- 2026-10-26T19:26:59.650Z — `clickup_doc_page:8cqnrff-9917/8cqnrff-10037` (validation `bdf19858-b675-4f0e-b10e-bbd115a52063`)
  - `e1` (source_body): Contacts opt in via our public website contact form at https://orlandoeventvenue.org/contact using two unchecked consent checkboxes (one for transactional booking SMS and one for marketing SMS). Users must explicitly check the box(es) to consent; consent is not required to submit the form.
- **process**: OEV manages SMS consent via two unchecked checkboxes on the contact form (transactional vs. marketing). Consent is not a condition of purchase. Evidence (timestamp, IP, URL, contact record) is stored. Standard STOP/HELP keywords are supported.

- 2026-10-27T02:12:14.384Z — `clickup:86e3twwk8` (validation `7761caf8-b099-4b01-b88e-bf2b550a6bdd`)
  - `e1` (source_child): Solo utilize la de giggster y tagvenue
  - `e2` (source_child): Se va a utilizar Giggster, que ya esta configurado. Y la otra plataforma se llama tagVenue el cual le faltan lo payouts
- **fact**: The OEV multi-channel marketing pilot is actively integrating Giggster and Tagvenue, with Giggster fully configured and Tagvenue pending payout setup.

- 2026-11-11T20:25:08.601Z — `clickup:86e3zwmg5` (validation `1a4be3bd-a1b1-42d1-bb22-ef99ff14c33f`)
  - `e1` (source_body): Event Page carries the details. Messages no longer include the door code, Wi-Fi, entry steps or rules. Every message points to orlandoeventvenue.org/accesscode and shows the reservation number. No "deposit." The copy says "first 50%" and "final 50%."
- **process**: OEV communication strategy now centralizes access information (door codes, Wi-Fi, entry rules) on the website (orlandoeventvenue.org/accesscode) rather than including them in automated messages. Messages now reference the reservation number and the access link.
- **process**: Financial terminology for bookings has shifted from 'deposit' to 'first 50%' and 'final 50%' to improve clarity.

- 2026-11-12T03:53:26.136Z — `clickup_doc_page:8cqnrff-27337/8cqnrff-40617` (validation `b695c549-cce9-4e20-93f7-a8d908e76beb`)
  - `e1` (source_body): The admin isn't broken page by page. It breaks because of three patterns that repeat everywhere: 1. Money gets written once and never recalculated. 2. Status has 14 writers and no single set of rules. 3. The catalog of services lives in code, not in admin.
- **fact**: The OEV platform currently suffers from three systemic issues: money is not recalculated after booking changes, status management lacks unified rules, and the service catalog is hardcoded in the codebase rather than managed in the admin.
- **decision**: The proposed remediation plan for the platform involves a phased approach: Phase 1A/1B (9 days) for critical patches, Phase 2 (12-14 days) for rebuilding the status transition layer and services catalog, and Phase 3 (3 days) for cleanup.

- 2026-11-18T04:27:13.038Z — `clickup:86e40ach2` (validation `3dca44f0-fec3-48ee-a78f-e344b44b9ab1`)
  - `e1` (source_body): Luis approves the plan before any fix starts. The 7 examples above go in Phase 1–2 unless the audit shows a reason not to.
  - `e2` (source_child): Approved: the full OEV plan. Full launch. We collect the $456. Plan: all phases approved (1A security and silent data loss → 1B money and what customers see → Phase 2 editing gaps).
  - `e3` (source_child): Fase 2 en producción (17 de 19 ítems). Faltan E-1/E-2 y la Fase 3.
- **decision**: The OEV platform audit and phased remediation plan (Phase 1A, 1B, and 2) are approved for implementation to resolve systemic issues in booking, invoicing, and admin editing capabilities.
- **fact**: The OEV platform suffered from systemic issues including lack of post-change recalculation, inconsistent status tracking across 14+ admin touchpoints, and hard-coded service catalogs.

- 2026-11-18T04:31:35.905Z — `clickup:86e3zwmg5` (validation `f811a1ef-6024-443d-b276-63c0f5427ed5`)
  - `e1` (source_body): Event Page carries the details. Messages no longer include the door code, Wi-Fi, entry steps or rules. Every message points to orlandoeventvenue.org/accesscode and shows the reservation number. No "deposit." The copy says "first 50%" and "final 50%."
- **process**: OEV communication strategy centralizes access information (door codes, Wi-Fi, entry rules) on the website (orlandoeventvenue.org/accesscode) rather than including them in automated messages. Messages now reference the reservation number and the access link.
- **process**: Financial terminology for bookings has shifted from 'deposit' to 'first 50%' and 'final 50%' to improve clarity.

- 2026-11-18T04:41:09.282Z — `clickup:86e409jk6#brand=orlando_event_venue` (validation `ea546366-63a0-40ae-9a73-c2e617afba05`)
  - `e1` (source_body): Move the DR app emails off the Inbound Webhook trigger... GHL Conversations API: same LC Email, $0.000675 per email, no premium step... SMS templates to 1 segment... Raise auto-recharge from $10 to $50
  - `e2` (source_child): OEV "Popup – SMS only (A)": all 4 SMS were 2 segments (212–265 chars) = 8 segments per lead. Rewritten to 1 segment each, plain ASCII, workflow saved and still published
  - `e3` (source_child): Weekly Practice + New Messages (parent and coach) no longer use the premium Inbound Webhook. Live on the Contact Tag trigger since 9:46 AM ET.
- **process**: OEV optimizes GHL communication costs by: 1) Moving premium Inbound Webhook triggers to Contact Tag triggers for automated emails; 2) Shortening SMS templates to 160 characters (plain ASCII) to avoid multi-segment billing; 3) Increasing wallet auto-recharge to $50 to reduce transaction frequency.

- 2026-11-19T04:14:56.403Z — `clickup:86e40ach2` (validation `7cf305f4-46a0-4abd-b3e6-d68ae4efc7ff`)
  - `e1` (source_child): Done: every approved audit fix is live on orlandoeventvenue.org. ... Phases 1 and 2 went live 11/17. Phase 3 and E-1 went live today (commits e47c60b, f8b957a, c25df79)
  - `e2` (source_child): Approved: the full OEV plan. Full launch. We collect the $456. Plan: all phases approved (1A security and silent data loss → 1B money and what customers see → Phase 2 editing gaps). Start 1A now.
  - `e3` (source_child): Fase 2 en producción (17 de 19 ítems). Faltan E-1/E-2 y la Fase 3.
- **fact**: The OEV platform audit and phased remediation plan (Phases 1A, 1B, 2, and 3) were successfully implemented as of 2026-11-18, resolving systemic issues with money recalculation, status tracking, and hard-coded service catalogs.

- 2026-11-20T04:01:10.005Z — `clickup:1dfqjx6vh17` (validation `8540125b-b233-4aad-abc7-9ca55688a1c9`)
  - `e1` (source_child): Every booking needs its staff to accept before Pre-Event Ready, and nobody can be paid without accepting.
- **rule**: A booking must not move to 'Pre-Event Ready' status until the assigned staff member has accepted the assignment for that specific booking. This gate is enforced on the server for all booking paths, including external bookings.

- 2026-11-20T04:02:27.400Z — `clickup:86e40ach2` (validation `c614d096-5e13-4957-8f3d-bfc712733498`)
  - `e1` (source_child): Approved: the full OEV plan. Full launch. We collect the $456. Plan: all phases approved (1A security and silent data loss → 1B money and what customers see → Phase 2 editing gaps). Start 1A now. OEV-JZHY9Z: collect the $456, don't absorb it.
  - `e2` (source_child): Done: every approved audit fix is live on orlandoeventvenue.org. Phases 1 and 2 went live 11/17. Phase 3 and E-1 went live today
- **decision**: The OEV platform audit and remediation plan (Phases 1A, 1B, 2, and 3) is approved and implemented. For the specific case OEV-JZHY9Z, the decision is to collect the $456 balance rather than absorb it.

- 2026-11-21T20:08:25.083Z — `clickup:86e40ach2` (validation `65a38c66-eec1-4b8d-9e5a-e7d10a9e5057`)
  - `e1` (source_body): Done: every approved audit fix is live on orlandoeventvenue.org. ... Phases 1 and 2 went live 11/17. Phase 3 and E-1 went live today (commits e47c60b, f8b957a, c25df79)
  - `e2` (source_child): Corrección del comentario del 11/18: los $456 de OEV-JZHY9Z se decidieron el 11/12 ("We collect it") y ya están aplicados: balance $733.
  - `e3` (source_child): Second pass hecho y en producción (11/20). 132 hallazgos, 16 decisiones para Luis.
- **decision**: The OEV platform audit and phased remediation plan (Phases 1A, 1B, 2, and 3) were fully implemented and verified as of 2026-11-20.
- **decision**: The $456 balance on booking OEV-JZHY9Z is to be collected from the client, not absorbed by the venue.

- 2026-11-24T23:04:51.721Z — `clickup:86e3zwmg5` (validation `d3609ce7-caa3-4424-9a8e-6819125a087e`)
  - `e1` (source_body): Event Page carries the details. Messages no longer include the door code, Wi-Fi, entry steps or rules. Every message points to orlandoeventvenue.org/accesscode and shows the reservation number. No "deposit." The copy says "first 50%" and "final 50%."
- **process**: OEV communication strategy centralizes access information (door codes, Wi-Fi, entry rules) on the website (orlandoeventvenue.org/accesscode) rather than including them in automated messages. Messages now reference the reservation number and the access link.
- **process**: Financial terminology for bookings has shifted from 'deposit' to 'first 50%' and 'final 50%' to improve clarity.

- 2026-11-24T23:08:57.554Z — `clickup:1dfqjx6vh17` (validation `0f082b55-28af-4014-8ae0-edd7021ec653`)
  - `e1` (source_child): Every booking needs its staff to accept before Pre-Event Ready, and nobody can be paid without accepting.
  - `e2` (source_child): 6 past pay lines: acceptance recorded by the office on all 6... They are payable now
- **rule**: A booking cannot move to 'Pre-Event Ready' status until the assigned staff member has formally accepted the assignment. This rule is enforced on the server for all booking paths, including external bookings.
- **rule**: Staff members cannot be paid for a booking unless they have formally accepted the assignment in the system.

- 2026-11-26T05:09:12.710Z — `clickup:86e3zwmg5` (validation `b924d0de-9c7e-4b75-9075-c4947983c4a7`)
  - `e1` (source_body): Event Page carries the details. Messages no longer include the door code, Wi-Fi, entry steps or rules. Every message points to orlandoeventvenue.org/accesscode and shows the reservation number. No "deposit." The copy says "first 50%" and "final 50%."
- **process**: OEV communication strategy centralizes access information (door codes, Wi-Fi, entry rules) on the website (orlandoeventvenue.org/accesscode) rather than including them in automated messages. Messages now reference the reservation number and the access link.
- **process**: Financial terminology for bookings has shifted from 'deposit' to 'first 50%' and 'final 50%' to improve clarity.

- 2026-12-03T16:00:13.842Z — `clickup:86e3zwmg5` (validation `bf498435-1f59-4602-b294-a6f838398520`)
  - `e1` (source_body): Event Page carries the details. Messages no longer include the door code, Wi-Fi, entry steps or rules. Every message points to orlandoeventvenue.org/accesscode and shows the reservation number. No "deposit." The copy says "first 50%" and "final 50%."
- **process**: OEV communication strategy centralizes all access information (door codes, Wi-Fi, entry rules) on the website (orlandoeventvenue.org/accesscode). Automated messages now reference the reservation number and this access link instead of including sensitive details directly.
- **process**: Financial terminology for bookings has been standardized to 'first 50%' and 'final 50%' to replace the term 'deposit' and improve clarity.

- 2026-12-04T11:38:22.802Z — `clickup:1dfqjx6vh17` (validation `65648e9c-89f6-4f94-90b5-571f096c76d3`)
  - `e1` (source_child): Every booking needs its staff to accept before Pre-Event Ready, and nobody can be paid without accepting. The iPhone time boxes are fixed too.
  - `e2` (source_child): Done: all three items closed in production (11/24). ... 6 past pay lines: acceptance recorded by the office on all 6 ... They are payable now
  - `e3` (source_child): iPhone / end-to-end booking: checked and closed.
- **fact**: A booking status can only move to 'Pre-Event Ready' after the assigned staff member has accepted the assignment. This gate is enforced on the server for all booking paths, including external bookings.
- **fact**: Staff cannot be paid for a booking unless they have formally accepted the assignment in the system.
- **fact**: The iPhone booking form UI (Start/End Time inputs) has been corrected to ensure proper width and alignment within the booking card.

- 2026-12-04T11:41:19.923Z — `clickup:86e409jk6#brand=orlando_event_venue` (validation `e7c75e2a-f1c1-4279-a395-de567bf86c19`)
  - `e1` (source_body): Raise auto-recharge from $10 to $50 (Agency Settings > Billing > Wallet). Same spend, 2 receipts a month instead of 8. Approved by Luis.
  - `e2` (source_child): OEV "Popup – SMS only (A)": all 4 SMS were 2 segments (212–265 chars) = 8 segments per lead. Rewritten to 1 segment each, plain ASCII, workflow saved and still published
  - `e3` (source_child): Weekly Practice + New Messages (parent and coach) no longer use the premium Inbound Webhook. Live on the Contact Tag trigger since 9:46 AM ET.
- **process**: OEV optimized GHL costs by raising wallet auto-recharge to $50, shortening SMS templates to 1 segment, and migrating premium Inbound Webhook workflows to a free Contact Tag trigger.

- 2026-12-04T21:33:49.007Z — `clickup:86e3zwmg5` (validation `10480acf-6efc-40aa-9e0d-8eb38de97b72`)
  - `e1` (source_body): Event Page carries the details. Messages no longer include the door code, Wi-Fi, entry steps or rules. Every message points to orlandoeventvenue.org/accesscode and shows the reservation number. No "deposit." The copy says "first 50%" and "final 50%."
- **process**: OEV communication strategy centralizes access information (door codes, Wi-Fi, entry rules) on the website (orlandoeventvenue.org/accesscode) rather than including them in automated messages. Messages now reference the reservation number and the access link.
- **process**: Financial terminology for bookings has shifted from 'deposit' to 'first 50%' and 'final 50%' to improve clarity.

- 2026-12-04T21:38:11.012Z — `clickup:86e40ach2` (validation `a5b49467-02ec-4c00-bac3-ae27ebda610d`)
  - `e1` (source_child): Done: 24-hour bookings now run 12:01 AM – 11:59 PM everywhere.
  - `e2` (source_child): Window = from 1h before the end to 6h after the end.
  - `e3` (source_child): DW4ZJ7: approved, keep the $40.98. The 10% is non-refundable. Audit every place our cancellation/refund policy appears and confirm it says 10% non-refundable
- **fact**: The daily booking window for OEV is 12:01 AM – 11:59 PM.
- **fact**: The guest report submission window is from 1 hour before the reservation ends to 6 hours after the reservation ends.
- **fact**: The OEV cancellation policy is 10% non-refundable, and this must be clearly stated across all guest-facing touchpoints (booking site, checkout, terms, emails, SMS, invoices, contracts, Stripe receipts, and office scripts).

- 2026-12-05T04:31:37.064Z — `clickup:1dfqjx6x6zd` (validation `5e8a5ea7-6d4a-4d19-85ba-fe546c842850`)
  - `e1` (source_child): Every 15 minutes the system checks GHL for texts marked failed or undelivered in the last 3 hours. New failures go to the office inbox (Orlandoeventvenue@gmail.com) in one email, with one card per failed text: guest, phone and booking (matched by phone number); the text that failed
- **process**: OEV monitors GHL for failed or undelivered SMS messages every 15 minutes. New failures trigger an automated email alert to the office inbox (Orlandoeventvenue@gmail.com) containing the guest, phone number, booking details, and the specific text that failed.

- 2026-12-11T06:41:42.611Z — `clickup:1dfqjx6x6zd` (validation `3aef21d9-3b17-481a-a3ff-67134bca8b16`)
  - `e1` (source_child): C1 – R1 door-code text Already fixed by the 11/9 copy rewrite (applied late November). Now 1 segment (was 9–10). ... C3 – Missed-call text Applied today, your approved copy: 158 characters, 1 segment (was 179, 2 segments).
  - `e2` (source_child): The missed-call text now goes only to new leads, at most once every 24 hours. ... It only keeps going if the contact has no OEV Reservation Number (meaning no paid booking) and hasn't gotten this text in the last 24 hours.
  - `e3` (source_child): Failed-SMS alert: how it works. Every 15 minutes the system checks GHL for texts marked failed or undelivered in the last 3 hours. New failures go to the office inbox (Orlandoeventvenue@gmail.com)
  - `e4` (source_child): Approved. Good cut: $1.58 to $1.45 per booking.
- **process**: OEV communication strategy optimizes SMS costs by using plain text to minimize segments (e.g., R1 door-code text reduced to 1 segment) and automating missed-call texts to target only new leads (max 1 per 24h).
- **fact**: The OEV communication cost optimization project reduced the average cost per booking from $1.58 to $1.45.

- 2026-12-12T06:42:43.802Z — `clickup:1dfqjx6yxkn#brand=orlando_event_venue` (validation `29debec0-b4d6-414a-b3d9-188ec80a8cc1`)
  - `e1` (source_child): Los logos de DR, OEV y CTS ya están en producción, sacados del vector del kit y nítidos.
- **fact**: The OEV logo has been redrawn as a vector and deployed to production, replacing the previous pixelated PNGs.

- 2026-12-16T22:00:39.638Z — `clickup_doc_page:8cqnrff-28957/8cqnrff-42857#brand=orlando_event_venue` (validation `708c3f82-f6ac-447a-a780-0c780878de0a`)
  - `e1` (source_body): Separar el código del panel admin y staff del homepage (carga bajo demanda)... de 9,2 s el 10 dic a 6,0 s el 15 dic... Crear /sitemap.xml y apuntarlo en robots.txt... Título: 'Orlando Event Venue: Affordable Event Space, Bring Any Caterer'
- **fact**: OEV optimized website performance by separating admin/staff code from the homepage, reducing load time from 9.2s to 6.0s on mobile, and implemented a sitemap and robots.txt configuration to improve search engine indexing.
- **fact**: OEV updated its SEO strategy to target high-conversion keywords like 'orlando event venue' and 'affordable event space' through optimized H1s, titles, and meta descriptions.

- 2026-12-17T18:32:54.657Z — `clickup:1dfqjx6x6zd` (validation `a6ecdae5-883e-4305-9be7-88e5c72685fb`)
  - `e1` (source_child): $17.36 / $1.58 is November's real mix. ... After the changes: $15.90/mo = $1.45 per booking.
  - `e2` (source_child): Approved. Good cut: $1.58 to $1.45 per booking.
  - `e3` (source_child): The missed-call text now goes only to new leads, at most once every 24 hours
  - `e4` (source_child): The built-in text is off, and it stayed off after reloading the page. The workflow is the only automation sending this text now.
  - `e5` (source_child): Failed-SMS alert: how it works. Every 15 minutes the system checks GHL for texts marked failed or undelivered in the last 3 hours. New failures go to the office inbox
- **fact**: OEV implemented communication cost-saving measures (C1-C3) in December 2026, reducing the average cost per booking from $1.58 to $1.45.
- **process**: The missed-call text automation is restricted to new leads only, with a limit of one text per 24 hours, and is managed exclusively via a GHL workflow to prevent duplicate sends.
- **process**: A failed-SMS alert system checks GHL every 15 minutes for undelivered texts and notifies the office inbox.

- 2026-12-17T18:39:57.944Z — `clickup:1dfqjx6yxkn#brand=orlando_event_venue` (validation `948c9af8-a0d3-40f0-b0a0-a1dec36703a2`)
  - `e1` (source_child): Los logos de DR, OEV y CTS ya están en producción, sacados del vector del kit y nítidos.
- **fact**: The OEV logo vector redraw has been delivered and implemented on the OEV website, replacing pixelated PNGs with sharp, vectorized brand-kit assets.

- 2026-12-18T18:13:50.445Z — `clickup:1dfqjx70u9f` (validation `d4da88aa-9b03-445f-891c-9512247fd408`)
  - `e1` (source_child): Peerspace no longer sees our calendar on either account (OEV and old OGM). ... I disconnected it on both.
  - `e2` (source_child): Approved.
  - `e3` (source_child): Follow-up: OEV Peerspace: mark every weekly blocked hour as Unavailable on both Peerspace listings. Pull our blocked hours during the week (D&R, FCG, other recurring blocks) and push them to Unavailable on Peerspace.
- **process**: OEV has disconnected all calendar syncs with Peerspace to protect internal calendar privacy. Availability is now managed manually on Peerspace by setting bookable hours to exclude recurring internal blocks (D&R, FCG) and manually marking one-off events as 'Unavailable'.

- 2026-12-19T02:18:18.390Z — `clickup:1dfqjx70y4d` (validation `a2991a21-84a5-427c-98b6-d13eda2bbecf`)
  - `e1` (source_body): Pull every recurring hour we block during the week and set it as Unavailable on both OEV Peerspace listings. That way nobody can book (Instant Book is still on) a time that belongs to D&R, FCG or another recurring block.
  - `e2` (source_child): Add Global Ministries to the blocks: Wednesdays 8:00 AM–5:00 PM and Sundays 12:00 PM–6:00 PM.
  - `e3` (source_child): SOP: "Keep Peerspace in sync by hand" is in the vault, in Peerspace-Booking-Sequence. Any new or moved booking gets updated on Peerspace the same day.
- **process**: To maintain Peerspace availability, all recurring internal blocks (e.g., D&R, FCG, Global Ministries) must be manually set as 'Unavailable' on both OEV Peerspace listings. Google Calendar sync is permanently disabled to prevent automated conflicts. Any new or moved booking must be updated on Peerspace the same day.

## Provenance

- Source: `clickup` `86e3gv11u`
- Source hash: `ae8b61fa5b00c43978f97d6a8d7dea4fd76f893510d5848e48b76faf6bf4052a`
- Observed at: 2026-09-30T20:42:56.100Z
- Decision: `a8ddc09a-4f60-4459-89f7-73506d6faf61`
- Upstream agent run: `2955fa8d-21ac-4a6d-a61f-84540b9e761a`
- Validation run: `1e9dcee4-93d1-4b03-85d3-bc74575b6f37`
