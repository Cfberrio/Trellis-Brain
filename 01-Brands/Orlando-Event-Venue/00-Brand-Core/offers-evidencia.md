---
brain_note_id: "note:b5a42a10-5740-4669-82a9-072c78fb7981"
canonical_key: "00-brand-core-offers-evidencia"
brand_id: "orlando_event_venue"
---
# Offers — Evidencia

## Canonical Statement

- **fact**: In the OEV Admin panel, standard 'Discount Coupons' apply to base rental costs, while cleaning fee discounts are managed via special hardcoded logic ('Applies To: All' with a 'Cleaning fee discount' note).
- **fact**: As of June 2026, there is no visible 100% discount coupon in the production admin panel at orlandoeventvenue.org/admin/discounts.

## Evidence Log

- 2026-10-03T23:42:02.434Z — `clickup_chat_thread:8cqnrff-2077/80170035503796`
  - `e1` (source_child): No hay un nombre decidido ni un cupón de 100% visible en el Admin hoy... el encabezado indica que los “Discount Coupons” administrados allí aplican al base rent; la limpieza se maneja como especial (hardcoded)... Applies To: All y nota Cleaning fee discount (special)

- 2026-10-04T03:26:52.628Z — `clickup_chat_thread:8cqnrff-2077/80170035499061` (validation `8ae2779d-024d-4bf8-9821-c890538a5771`)
  - `e1` (source_body): hermano necesito un codigo que aplique a todo (rent y cleaning) para que nos de 100% off
- **rule**: A 100% off discount code exists or is required that applies to both base rental and cleaning fees.

- 2026-10-04T16:15:56.575Z — `clickup_chat_thread:8cqnrff-2077/80170035387402` (validation `5e9c36db-00e1-413d-9126-5427e071c7a6`)
  - `e1` (source_child): D’Loft Kitchen es el proveedor exclusivo de F&B; al confirmar la reserva, el pedido de catering se envía automáticamente al equipo de D’Loft y los fondos de F&B se enrutan a D’Loft (separados del ingreso del venue). ... no es reservable/pagable online todavía
- **process**: D’Loft Kitchen is the exclusive F&B provider for OEV; catering orders are sent automatically to their team upon booking confirmation, with F&B funds routed separately from venue revenue.
- **fact**: The 'Catering & bar — by D’Loft Kitchen' add-on is selectable during the booking flow but is not yet reservable or payable online; billing is managed directly by D’Loft.

- 2026-10-04T23:49:10.775Z — `clickup_chat_thread:8cqnrff-2077/80170035357654` (validation `1e9f702f-3c08-4da7-b83b-857e87eee830`)
  - `e1` (source_child): los entregables que debes pasar para dejar listo el entrenamiento son: Identidad oficial de la marca... Capacidad y setup (qué incluye: mesas, sillas, AV, baños, parking)... Precios/paquetes y fees (hora, día, limpieza, add‑ons)... Políticas de reserva y pago (depósito, saldo, métodos)
- **process**: Training for OEV communication agents requires specific deliverables: official brand identity, capacity and setup details (tables, chairs, AV, parking), pricing/packages (hourly, cleaning, add-ons), and booking/payment policies.

- 2026-10-04T23:53:29.553Z — `clickup_chat_thread:8cqnrff-2077/80170035306315` (validation `51ffef69-48a1-4f37-8a5b-3bd5f6c25d3e`)
  - `e1` (source_body): Como tal nos faltan el workflow de reminder, el workflow de remaining balance, hacer integración de stripe... ajustar información pequeña tipo cosas del front, precios de cleaning fee, el cobro del 20%
- **fact**: OEV operational requirements include a cleaning fee and a 20% charge as part of the pricing structure.
- **fact**: The OEV booking system requires automated workflows for reminders and remaining balance collection, integrated via Stripe.

- 2026-10-05T03:10:39.606Z — `clickup_chat_thread:8cqnrff-2077/80170035133946` (validation `4e85a4f3-521d-4871-b409-cc5c47866b63`)
  - `e1` (source_child): OEV define 50% depósito y “fully_paid” antes de in_progress... en D’Space los leads no bloquean; solo reservas con dinero (depósito/pagado/facturado) bloquean fechas
- **fact**: OEV requires a 50% deposit to secure a booking, and the status must reach 'fully_paid' before the event is considered 'in_progress'.
- **rule**: In the OEV booking system, leads do not block the calendar; only reservations with confirmed payment (deposit, paid, or invoiced) block dates.

- 2026-10-09T18:30:48.478Z — `clickup:86e32c6h7` (validation `bf9370bb-05b4-46e8-8083-0f3545a44cf6`)
  - `e1` (source_child): estoy pensando en cambiar el flujo a que hagan el booking con $100 non refundable + un step donde escanean su licencia al final (proteccion legal)
  - `e2` (source_child): For $899 you get 24hr access to our venue included with 90 chairs, 10 tables... Hourly rentals are also available for $140/hour... Book online with 50% of total amount and the balance is due 15 days before your event
- **decision**: The booking flow is being updated to include a $100 non-refundable deposit option for leads with budget constraints, followed by a legal protection step requiring a license scan.
- **fact**: Standard booking terms require a 50% deposit of the total amount at the time of booking, with the remaining balance due 15 days before the event.
- **fact**: The 24-hour venue access package is priced at $899 and includes 90 chairs, 10 tables, prep kitchen, and parking. Hourly rentals are available at $140/hour.

- 2026-10-16T16:58:54.664Z — `clickup_doc_page:8cqnrff-18077/8cqnrff-22497` (validation `59a87dd5-dc01-4390-a58a-013dd269db19`)
  - `e1` (source_body): The team decided to enforce venue policies rigorously, including a strict no‐alcohol rule unless managed by approved vendors... requiring use of approved vendors for beer and wine due to nonprofit constraints.
  - `e2` (source_body): Discount code setup was illustrated through the creation of codes (e.g., GRAD20) and adjustments to percentages or fixed amounts to attract and manage customer reservations.
  - `e3` (source_body): demonstrating how bookings are differentiated by type (hourly vs. all-day)... syncing internal events with customer bookings, and ensuring updates appear in both systems.
- **rule**: OEV enforces a strict no-alcohol policy unless managed by approved vendors for beer and wine, primarily due to non-profit constraints.
- **fact**: Discount codes (e.g., GRAD20) are used to manage customer reservations, with adjustments possible for percentages or fixed amounts.
- **process**: Venue bookings are differentiated by type (hourly vs. all-day) and managed via a centralized calendar that syncs internal events with customer bookings.

- 2026-10-16T16:59:31.876Z — `clickup_doc_page:8cqnrff-18077/8cqnrff-22537` (validation `89abfb5e-7a98-4b76-ad8f-3e7216779c06`)
  - `e1` (source_body): Hourly rental: $139/hour. Minimum booking: 4 hours. Full-day special: $899. Included: 90 chairs and tables, prep kitchen, two bathrooms, main venue space.
  - `e2` (source_body): Outside alcohol should not be allowed unless managed through the approved vendor/staff process. The transcript explains that beer/wine must be served through the approved vendor because of venue/nonprofit rules.
  - `e3` (source_body): Basic offer can be around $100 off. Multi-day or larger bookings may receive up to 20% off. Do not exceed 20%.
- **rule**: Standard venue rental pricing is $139/hour with a 4-hour minimum booking requirement.
- **rule**: A full-day venue rental special is available for $899.
- **rule**: Outside alcohol is strictly prohibited; beer and wine must be served through the approved vendor/staff process due to venue and nonprofit compliance rules.
- **rule**: Standard closing incentives are typically $100 off; multi-day or large bookings may receive up to 20% off, but discounts should not exceed 20% without escalation.
- **fact**: Base rental includes 90 chairs and tables, a prep kitchen, two bathrooms, and the main venue space.

- 2026-10-16T17:00:16.747Z — `clickup_doc_page:8cqnrff-18077/8cqnrff-22557` (validation `a861aff9-742d-4111-8bb0-5e39fced1618`)
  - `e1` (source_body): Hourly: $139/hour. Minimum: 4 hours. Full day: $899.
  - `e2` (source_body): Beer/wine can only be served through the approved vendor/staff process. Outside alcohol is not allowed. Non-alcoholic drinks like water and soda are okay.
  - `e3` (source_body): Simple discount: around $100 off. Larger/multi-day bookings: up to 20%. Do not go above 20% without Luis.
- **rule**: Hourly rental is $139/hour with a 4-hour minimum booking requirement.
- **rule**: Outside alcohol is prohibited; beer and wine may only be served through OEV's approved vendor/staff process.
- **rule**: Standard discounts include approximately $100 off as a closing incentive, with larger or multi-day bookings eligible for up to 20% off (management approval required above 20%).

- 2026-10-17T22:37:46.421Z — `clickup_doc_page:8cqnrff-21937/8cqnrff-30177` (validation `dde7c1d8-1774-4ff5-8444-47e7ba9f9d07`)
  - `e1` (source_body): Tamaño: ~1,830 sq ft (espacio principal recién ampliado... Capacidad: hasta 90 invitados.
  - `e2` (source_body): Yes, you have a up until three days before the event to make any changes with guest count. Anything after we cannot provide refunds for as by then, our inventory has been purchased
  - `e3` (source_body): Chara is our Vetted vendor. If you would like to go with somebody else, you would have to pay $250 in admin fees for us to vet them / This is because the venue is owned by a non-profit
  - `e4` (source_body): Essential Bar $25.63 per guest... Signature Bar $32.13/pp... Bespoke Bar $39.63/pp... Beer & wine + draft (vía vendor) $16.86/pp
- **fact**: OEV venue capacity is up to 90 guests with approximately 1,830 sq ft of space.
- **rule**: Guest count changes are permitted up to 3 days before the event; no refunds are provided after this window as inventory is already purchased.
- **rule**: Alcohol must be served by a licensed/vetted vendor (Chara Mobile Bar). External bartenders require a $250 vetting fee due to the venue's non-profit ownership.
- **fact**: Standard bar packages include Essential ($25.63/pp), Signature ($32.13/pp), Bespoke ($39.63/pp), and Beer & Wine ($16.86/pp).

- 2026-10-17T22:44:44.628Z — `clickup_doc_page:8cqnrff-22077/8cqnrff-30397` (validation `dd7d59d8-c3ad-4db4-8385-1a44b2cae5ae`)
  - `e1` (source_body): Total cost would be $700 ($140/hr × 5 hours) + $199 cleaning fee. ... Pricing is $140/hour (4-hour minimum) or $899 for full-day 24-hour access.
  - `e2` (source_body): we can host up to 90 guests with 10 tables, 90 chairs, a prep kitchen, and two bathrooms included.
  - `e3` (source_body): 2,000 sq feet. Since you mentioned 45 people, we definitely have room for you guys.
  - `e4` (source_body): The LED Package includes: ✓ AV System ✓ Microphones ✓ Speakers ✓ Projectors ✓ Tech Assistant ✓ Stage LED Wall Screen. The technician attending the event will essentially be the DJ.
- **fact**: OEV pricing is structured as $140/hour (4-hour minimum) or $899 for full-day access, plus a $199 cleaning fee.
- **fact**: The venue capacity is 2,000 square feet, accommodating up to 90 guests with 10 tables and 90 chairs included.
- **definition**: The LED Package includes a 6-hour block of production featuring an LED wall screen, AV system, microphones, speakers, and a tech assistant who can manage music/playlists.

- 2026-10-18T04:44:23.769Z — `clickup_doc_page:8cqnrff-22077/8cqnrff-30417` (validation `05b38d46-6024-4548-a80a-70b9df0bbf62`)
  - `e1` (source_body): Essential Bar $25.63 per guest — Signature Bar $32.13 per guest — Bespoke Bar $39.63 per guest (incluye 4h de servicio + montaje de bar + 1 bartender)
  - `e2` (source_body): Chara is our Vetted vendor. If you would like to go with somebody else, you would have to pay $250 in admin fees for us to vet them / This is because the venue is owned by a non-profit
  - `e3` (source_body): The code to apply during checkout is SAVE100
- **fact**: OEV offers three tiered bar packages: Essential Bar at $25.63/guest, Signature Bar at $32.13/guest, and Bespoke Bar at $39.63/guest, including 4 hours of service and a bartender.
- **rule**: Clients using an outside mobile bartender instead of the vetted vendor (Chara) must pay a $250 admin fee because the venue is owned by a non-profit.
- **fact**: The standard closing incentive discount code is SAVE100, providing a $100 credit at checkout.

- 2026-10-21T01:40:44.363Z — `clickup:86e3tcb5n` (validation `4efa6538-feb2-4e45-9414-0874b3fb129c`)
  - `e1` (source_child): Precios: $79/h lun–jue, $139/h vie–dom, mínimo 3h. Descuento de 19% desde 8h: 8h de fin de semana = $900 (el daily rate de $899). Cleaning fee $99, Instant Book activado, capacidad 90. ... Decidí: bar solo a través de OEV (igual que la web) y usar las multas del borrador de Luis ($100–$250).
- **fact**: OEV Peerspace listing is active for Events and Meetings with a capacity of 90, featuring dynamic hourly pricing ($79/h weekdays, $139/h weekends), a $99 cleaning fee, and enforced policies including OEV-managed bar service and specific penalty fines ($100–$250).

- 2026-10-21T18:08:54.251Z — `clickup:86e3tcb5n` (validation `fc587679-d9e4-49d0-ba9d-d307bd16fe8d`)
  - `e1` (source_child): Precios: $79/h lun–jue, $139/h vie–dom, mínimo 3h. Descuento de 19% desde 8h: 8h de fin de semana = $900 (el daily rate de $899). Cleaning fee $99, Instant Book activado, capacidad 90. ... Decidí: bar solo a través de OEV (igual que la web) y usar las multas del borrador de Luis ($100–$250).
- **fact**: OEV Peerspace listing pricing is set at $79/h (Mon–Thu) and $139/h (Fri–Sun) with a 3-hour minimum, a $99 cleaning fee, and a 19% discount for 8-hour bookings ($900 daily rate).
- **rule**: OEV enforces a strict alcohol policy on Peerspace: bar service is only available through OEV, and standard penalty fees ($100–$250) apply for policy violations.

- 2026-10-22T01:41:01.925Z — `clickup_doc_page:8cqnrff-4897/8cqnrff-2817` (validation `5716a21c-9e8d-43f2-a763-7e171f08e321`)
  - `e1` (source_body): Rental Rates: Hourly Rate: $140/hour (4-hour minimum); Daily Rate Special: $899/day (24-hour access); Cleaning Fee: $199 per reservation. Production Packages: Basic Package: $79/hour; LED Package: $99/hour; Workshop Package: $149/hour.
- **fact**: OEV offers a standard hourly rate of $140/hour (4-hour minimum) and a daily rate of $899/day (24-hour access), with a $199 cleaning fee per reservation.
- **fact**: Production packages include a Basic Package ($79/hour), LED Package ($99/hour), and Workshop Package ($149/hour), with optional setup/breakdown ($100) and tablecloth rental ($5/tablecloth + $25 cleaning fee).

- 2026-10-22T01:41:32.457Z — `clickup_doc_page:8cqnrff-4897/8cqnrff-2837` (validation `0874263a-1b6b-4205-aefb-9f9c11eb14ef`)
  - `e1` (source_body): Included in Your Reservation
* 90 chairs
* 10 tables
* 1 TV screen
* 2 projectors and LED Screen (production package needed to use any technical equipment)
Available for an Additional Cost
* Screen Projection with Audio... Microphone Use... Setup and Breakdown... Specialized Audio/Visual Needs
- **fact**: The standard venue reservation includes 90 chairs, 10 tables, 1 TV screen, and 2 projectors/LED screen (production package required for technical use).
- **fact**: Additional services available for cost include screen projection with audio, microphone setup, furniture arrangement/breakdown, and specialized AV support (requires 3-hour technician minimum).

- 2026-10-22T01:43:50.427Z — `clickup_doc_page:8cqnrff-4977/8cqnrff-11737` (validation `59cdfc23-4674-4322-b0fa-42063b7185af`)
  - `e1` (source_body): OEV-LM-E01 | Email | Immediately | Deliver the Event Planning Kit and PLAN50
OEV-LM-S01 | SMS | Immediately | Deliver the Event Planning Kit and PLAN50
  - `e2` (source_body): Use PLAN50 for $50 OFF your venue rental
Code: PLAN50
Offer: $50 OFF your venue rental
Use: Enter the code during checkout
- **fact**: The OEV Lead Magnet system delivers an Event Planning Kit and a $50 discount (PLAN50) to leads via email and SMS immediately upon form submission.
- **fact**: The PLAN50 offer is a $50 discount on venue rental, applied during checkout.

- 2026-10-23T01:42:43.856Z — `clickup_doc_page:8cqnrff-7037/8cqnrff-4797` (validation `890bd82d-9bc5-4e74-82a3-b15e9498414d`)
  - `e1` (source_body): Offer A (Core): Corporate Ready Room (4+ Hours)... $140/hr (4-hr min) + $199 cleaning; $899/day + $199 cleaning... Offer D (Downsell / Schedule-Filler): Celebration Lite... Offer E (Barter Downsell): Personal Event Promo... $100 credit in exchange for specific post-event promotion assets.
- **fact**: The OEV offer stack is structured into five distinct tiers: Corporate Ready Room (Core), Presentation Pro (Upsell), Workshop Broadcast Studio (Premium Upsell), Celebration Lite (Downsell/Schedule-Filler), and Personal Event Promo (Barter Downsell).
- **fact**: The Corporate Ready Room is priced at $140/hr (4-hr min) + $199 cleaning fee, or $899/day + $199 cleaning fee, with 50% deposit terms.
- **fact**: The Personal Event Promo offers a $100 credit in exchange for specific marketing assets (Google review, video testimonial, social post/story, optional referral) for personal events like baby showers or birthdays.

- 2026-10-23T01:43:07.983Z — `clickup_doc_page:8cqnrff-7037/8cqnrff-4817` (validation `3e91d475-2c3c-457c-8112-9412c686efe3`)
  - `e1` (source_body): This gives you a planned sequence: Deposit conversion (Entry) → Rental (Core) → Production + execution add-ons (Upsells) → Repeat-booking membership (Continuity) → Controlled downsells (Feature/Celebration/Baby-shower barter)
- **process**: The OEV customer journey follows a structured ladder: Date-Lock Deposit (Entry) → Venue Rental (Core) → Production/Execution Add-ons (Upsells) → Corporate Calendar Membership (Continuity) → Controlled Downsells (Feature/Celebration/Barter).

- 2026-11-11T20:18:33.125Z — `clickup:86e3zfnm0` (validation `df04593b-230e-483e-84a7-9122aed8d00c`)
  - `90170270055618` (source_child): One calculator. The website, the payment server and the invoices use the same calculator. The server recalculates the price before charging and refuses if it doesn't match. Discounts show on invoices.
- **process**: The OEV booking system now uses a unified calculator across the website, payment server, and invoices. All discounts are explicitly displayed on customer invoices, and the system validates price calculations server-side before processing payments to prevent configuration errors.

- 2026-11-24T23:11:27.264Z — `clickup:86e40q3xp#brand=orlando_event_venue` (validation `4b149b4c-aef1-4204-ba95-7bcd165aee87`)
  - `e1` (source_child): Cerrado: GHL confirmó que todo octubre está bien cobrado. No hay cargos duplicados ni ajustes pendientes. ... En nuestro plan de $97 no hay rebilling, así que GHL no cobra por sub-cuenta: todo se factura junto a nivel agencia.
- **fact**: GHL billing for OEV is aggregated at the agency level, not per sub-account. Carrier fees are bundled into grouped charges at the agency level, and activity mix/SMS segment counts are calculated based on standard GHL platform rules.

- 2026-12-02T11:52:29.925Z — `clickup:1dfqjx6wgtn` (validation `7da184fb-fc0e-4f82-b3f4-91270bd369b1`)
  - `e1` (source_body): Each day priced the same as Monday: Base $899 + Cleaning $199 − Discount (DANIEL) $645.50 = $452.50/day.
  - `e2` (source_child): Daniel Wicker: the remaining $1,131.25 is due two weeks before the reservation, which is Mon Feb 22, 2027 (the first day is Mon Mar 8).
  - `e3` (source_child): Stripe confirms the link expired Dec 1 at 10:34 AM ET, because our invoice links only last 24 hours. ... For anything due Feb 22, I'll resend it with a fresh link on Feb 15 and again on Feb 21 unless he pays first.
- **decision**: For multi-day workshops, the 25% base rental discount is applied to each day individually. Remaining balances for multi-day bookings are consolidated into a single invoice due two weeks before the first event date.
- **rule**: Invoice payment links expire after 24 hours. For future-dated payments, invoices should be resent with fresh links closer to the due date.

- 2026-12-04T21:37:10.148Z — `clickup:1dfqjx6x0vx` (validation `6bb2db83-f8e5-4947-84b7-cefd2a099076`)
  - `e1` (source_child): the permanent pay link is approved... Build it before Jan 2 so the Daniela auto-send goes out with a link that doesn't expire.
  - `e2` (source_child): The email's "Pay Now" button goes to orlandoeventvenue.org/pay/INV-xxxx. That link doesn't expire: every click opens a fresh Stripe checkout
  - `e3` (source_child): New subtask for ACH on leases: OEV leases: let payers choose card or ACH. We're onboarding a new lease payer who wants to pay by ACH. Build it into the permanent pay pages
- **process**: Recurring lease invoices are sent automatically on the 2nd of each month. Payment links for these invoices are configured to be permanent and non-expiring, allowing the payer to use the same link for subsequent payments.

- 2026-12-05T04:28:55.013Z — `clickup:1dfqjx6y59h` (validation `d58354d2-a715-4142-9651-3a0a898902c0`)
  - `e1` (source_child): the choice happens one step earlier, on our own page orlandoeventvenue.org/pay/INV-xxxx. The payer sees two buttons, "Pay by bank (ACH)" and "Pay by card", and each opens a Stripe checkout with the right fee.
  - `e2` (source_child): Creating an invoice (OEV Admin → Invoices → New): a new "Payment method" option with 3 choices: Card (default, same as before), ACH only, Payer's choice (card or ACH). ... Card: 3.75%, unchanged. ... ACH: 0.8%, max $5, paid by the payer
- **process**: OEV lease invoices now support both credit card and ACH (US bank transfer) payment methods. The payer can choose the method on the permanent payment page (orlandoeventvenue.org/pay/INV-xxxx), or the admin can set the method per invoice. Card payments incur a 3.75% fee, while ACH payments incur a 0.8% fee (capped at $5), both paid by the customer. Invoices are only marked as 'paid' once Stripe confirms the funds.

- 2026-12-05T04:29:20.501Z — `clickup:1dfqjx6wgtn` (validation `a318a16f-8377-42bf-af62-8b7ef77b620d`)
  - `e1` (source_child): Payment link: https://buy.stripe.com/7sY00j4qL1iW7NXemc93y00. It doesn't expire. It takes one payment and then closes itself. When Daniel pays, the system marks the invoice paid and sends his receipt automatically.
  - `e2` (source_child): The link never expires. It accepts one payment, then closes itself. ... When they pay, OEV Admin marks the invoice paid by itself.
- **process**: OEV invoices should use non-expiring payment links (e.g., via Stripe Payment Links) to prevent payment failures caused by 24-hour link expiration. When a payment is made, the system automatically marks the invoice as paid.

- 2026-12-05T04:31:09.322Z — `clickup:1dfqjx6y5d8` (validation `3a678af7-c9be-4a73-9a2a-beac12662158`)
  - `e1` (source_body): When a client selects the Live Workshop package, they answer a short production questionnaire before paying. The assigned producer (Pablo or Giezer) reads the answers and confirms whether we can do it and what it costs. Only applies to Live Workshop.
- **process**: For 'Live Workshop' bookings, clients must complete a production questionnaire before payment. The assigned producer reviews the answers to confirm feasibility and pricing. Clients must acknowledge that the final production price is confirmed by the producer after this review.

- 2026-12-05T04:32:00.460Z — `clickup:1dfqjx6x6e5` (validation `b8621033-4ded-422a-a3ef-94f43d2e583f`)
  - `e1` (source_body): Ahora: el cliente entra a https://orlandoeventvenue.org/production con su email o su reservation number y llena un formulario guiado.
  - `e2` (source_child): Admin y staff de producción lo ven en el booking. El email sale solo 7 días antes, una vez por reserva, si está fully paid.
  - `e3` (source_child): Equipo, desde ahora el run-of-show de cada evento ya no llega en un Google Doc. El cliente lo llena en la página del venue y ustedes lo ven en su portal.
- **process**: OEV manages event production schedules (run-of-show) through a dedicated client portal (orlandoeventvenue.org/production). Clients submit details (timing, media, audio/lighting notes) via a guided form. The system automatically emails clients 7 days before the event if fully paid. Production staff access the consolidated schedule directly within the booking portal.

- 2026-12-10T04:25:18.289Z — `clickup:1dfqjx6wgtn` (validation `777460fb-c640-45f6-9868-355172ee0ccb`)
  - `e1` (source_child): On any of Daniel's 5 bookings in OEV Admin, the "Week balance" card sends ONE invoice for $1,131.25 with a /pay link that doesn't expire. When he pays, all 5 bookings switch to Fully Paid on their own.
  - `e2` (source_child): Staff-notify fix (193d8ff): reschedule-booking, sync-ghl-calendar and daily-health-check redeployed today. Live.
- **process**: For multi-day bookings, the remaining balance can be collected via a single invoice with a non-expiring payment link, which automatically updates the status of all associated bookings upon payment.
- **fact**: Staff are notified of booking date or hour changes through redeployed system functions (reschedule-booking, sync-ghl-calendar, and daily-health-check).

- 2026-12-10T04:26:21.696Z — `clickup:1dfqjx6y5d8` (validation `97a4d917-5fac-4f28-9a9e-26c087bdca97`)
  - `e1` (source_body): When a client selects the Live Workshop package, they answer a short production questionnaire before paying. The assigned producer (Pablo or Giezer) reads the answers and confirms whether we can do it and what it costs. Only applies to Live Workshop.
- **process**: For 'Live Workshop' bookings, clients must complete a production questionnaire before payment. The assigned producer reviews the answers to confirm feasibility and pricing. Clients must check a confirmation box acknowledging that the final production price is subject to producer review.

- 2026-12-11T06:39:06.097Z — `clickup:1dfqjx6y59h` (validation `282687bf-63f1-4270-971d-2667da013fde`)
  - `e1` (source_child): the choice happens one step earlier, on our own page orlandoeventvenue.org/pay/INV-xxxx. The payer sees two buttons, "Pay by bank (ACH)" and "Pay by card", and each opens a Stripe checkout with the right fee.
  - `e2` (source_child): In admin the invoice shows "ACH processing", not paid. No receipt goes out yet. When Stripe confirms the money (about 4 business days), it turns Paid and you get the receipt.
  - `e3` (source_child): ACH fee is 1% now. It's a flat 1% with no cap. A $1,000 invoice paid by ACH is $1,010 (it was $1,005). Card stays at 3.75% ($1,037.50).
- **process**: OEV lease invoices support both credit card and ACH payment methods. When creating an invoice, admins can toggle ACH on, allowing the payer to choose between card (3.75% fee) or ACH (1% fee) on the payment page. ACH payments are only marked 'paid' once Stripe confirms the funds have arrived, which takes approximately 4 business days.

- 2026-12-11T06:39:56.457Z — `clickup:1dfqjx6x0vx` (validation `f7c8e1d2-9db5-4c67-871f-875b466c04b6`)
  - `e1` (source_child): the permanent pay link is approved... Build it before Jan 2 so the Daniela auto-send goes out with a link that doesn't expire.
  - `e2` (source_child): one automatic invoice to Daniela on the 2nd of every month, with a pay link that never expires. ... That link doesn't expire: every click opens a fresh Stripe checkout
  - `e3` (source_child): Delete all the unpaid invoices except INV-44ADCA... Keep INV-402312 as the auto-invoice for Jan 2.
  - `e4` (source_child): Every other unpaid FCG invoice is voided. ... INV-402312 is the Jan 2 auto-invoice.
- **process**: Recurring lease invoices are managed via an automated schedule sent to the designated billing contact on the 2nd of each month. Payment links for these invoices are configured to be permanent (non-expiring) to allow flexibility for the payer.
- **fact**: Billing records for recurring leases must be kept clean by voiding unpaid invoices that are superseded by new payment records or corrected billing schedules.

- 2026-12-12T06:39:25.553Z — `clickup:1dfqjx6yzpd` (validation `a5bbe041-bd9c-4b29-8e78-6a2acf61e4eb`)
  - `e1` (source_body): Retire every per-guest bar service package... Replace them with one flat-fee bar setup add-on... Guests may bring beer, wine or liquor. If they serve alcohol, they must book an in-house OEV bartender and pay hourly.
  - `e2` (source_child): Bartender: $99/h paid by the guest, 2-hour minimum. Fee for alcohol without our bartender: $500.
  - `e3` (source_child): Alcohol fee: $500.
- **rule**: Bar service is now offered as a flat-fee setup add-on (includes cocktail tables, serving table, cooler, utensils). Per-guest bar packages are retired.
- **rule**: Outside alcohol is permitted if the client books an in-house OEV bartender ($99/h, 2-hour minimum). Alcohol without an OEV bartender incurs a $500 fee.

- 2026-12-17T03:19:58.522Z — `clickup:1dfqjx70amn` (validation `1c733a6d-2f83-4928-90fa-01030863e474`)
  - `e1` (source_body): US credit or debit card 3.75% = $38.63 2.9% + $0.30 = $31.29 Bank transfer (ACH) 1% = $10.30 $5.00
- **fact**: Orlando Event Venue's payment processing costs via Stripe are 2.9% + $0.30 for US credit/debit cards and $5.00 flat for bank transfers (ACH).

- 2026-12-17T18:29:13.654Z — `clickup:1dfqjx6yzpd` (validation `aa5d1c7f-2b26-4067-b891-d6437436ba90`)
  - `e1` (source_body): Retire every per-guest bar service package... Replace them with one flat-fee bar setup add-on... Guests may bring beer, wine or liquor. If they serve alcohol, they must book an in-house OEV bartender and pay hourly.
  - `e2` (source_child): Bartender: $99/h paid by the guest, 2-hour minimum.
- **rule**: OEV has retired per-guest bar service packages. The new policy requires a flat-fee Bar Setup add-on and mandatory hourly bartender service ($99/h, 2-hour minimum) for any event where alcohol is served. Outside alcohol is permitted only with an OEV bartender on-site.

- 2026-12-17T18:31:38.489Z — `clickup:1dfqjx70map` (validation `c9fbb7ff-d8eb-4b9c-a451-37ba37cbb139`)
  - `e1` (source_body): Price set by Luis on Dec 16: $75 per hour. This is the final rate, with no extra 25% off. It replaces the "$140/hr plus a 25% discount" we wrote in the chat. The $99 cleaning fee from the chat stays the same. ... Enter the prices by hand. The website rates are $139/hr and a $199 cleaning fee.
- **fact**: Custom pricing for returning clients is determined by management and applied manually in the booking system, bypassing standard website rates.

- 2026-12-18T02:26:50.277Z — `clickup:1dfqjx70rt5` (validation `c36e0486-d8a9-4dda-9115-80fd27c9fa3b`)
  - `e1` (source_child): LED Package 5 to 9 PM, 4 h x $99 = $396 + 3.75% card fee $14.85 = $410.85.
- **fact**: The LED package is priced at $99 per hour, subject to a 3.75% card processing fee.

- 2026-12-18T02:29:39.706Z — `clickup:1dfqjx70u9f` (validation `56ee7241-228d-4b2b-9247-d12f63debef4`)
  - `e1` (source_body): Remove the calendar connection between OEV and Peerspace. We already handle Peerspace bookings manually as External reservations... This connection also allows Peerspace to figure out what's going on in our internal calendar, and I don't want them to see this.
  - `e2` (source_child): Peerspace no longer sees our calendar on either account... I disconnected it on both... How busy times are blocked now: both methods. Bookable hours on the OEV listings... 13 manual blocks titled "Unavailable" for every one-off event
- **process**: OEV has disconnected all calendar syncs (two-way Google sync) with Peerspace to prevent external visibility into the internal OEV calendar. Peerspace bookings are now handled exclusively via manual entry as External reservations in the OEV Admin system after collecting guest details.
- **process**: To prevent double bookings on Peerspace without calendar sync, OEV uses a combination of restricted bookable hours on listings and manual 'Unavailable' blocks for specific dates.

- 2026-12-18T18:12:24.620Z — `clickup:1dfqjx6yzpd` (validation `f97b5d17-f692-46b7-9756-5f53d72e55df`)
  - `e1` (source_child): Bartender: $99/h paid by the guest, 2-hour minimum. Fee for alcohol without our bartender: $500.
  - `e2` (source_body): Replace them with one flat-fee bar setup add-on, not hourly, added like any other add-on: 2 high-top cocktail tables, 1 tall serving table/bar, a cooler or drink tubs, and serving utensils.
- **rule**: Outside alcohol is permitted if the client books an in-house OEV bartender at $99/hour (2-hour minimum). If a client serves alcohol without an OEV bartender, a $500 fee applies.
- **rule**: The bar setup add-on is a flat fee (not hourly) that includes 2 high-top cocktail tables, 1 tall serving table/bar, a cooler or drink tubs, and serving utensils.

- 2026-12-18T18:17:39.781Z — `clickup:1dfqjx70amn` (validation `e7226b34-9ec0-4beb-8af5-28ef493ccc74`)
  - `e1` (source_child): Card terms stay as they are: 3% on credit cards, nothing on debit cards. Section 6.8 and Exhibit C now add the 1% ACH fee. Please also fix FCG's monthly invoice before it goes out on March 2: it should accept ACH at 1%, credit cards at 3%, and debit cards with no fee.
  - `e2` (source_child): any extra hour is $70/hour, even if they didn't ask or notify us. We list those hours as extra charges under their lease on the dashboard and invoice them. Invoices are due in 10 days.
- **rule**: Recurring lease agreements include a 1% ACH fee, 3% credit card fee, and no fee for debit card payments. Extra hours are charged at $70/hour, and invoices are due within 10 days.

- 2026-12-19T02:20:32.810Z — `clickup:1dfqjx70y2r` (validation `c062d38c-034c-4001-9fa3-ee9c2a277587`)
  - `e1` (source_body): We require notice for any holiday hours, any special hours, thirty days in advance. ... Build a simple way for each licensee to submit holiday and special hours from the OEV dashboard.
  - `e2` (source_child): The 30-day rule is written on the page. If they send something with less than 30 days' notice, it still goes through, but it is marked "Short notice" so you can decide.
- **process**: Licensees must provide 30 days' notice for any holiday or special hours via the OEV dashboard request link. Late requests are flagged for management approval. Approved closures allow the venue to rebook the slot.

- 2026-12-19T17:44:03.151Z — `clickup:1dfqjx70amn` (validation `2b3c74fb-a860-49b6-b503-3fa069e0b39b`)
  - `e1` (source_child): Fees: agreed. Card terms stay as they are: 3% on credit cards, nothing on debit cards. Section 6.8 and Exhibit C now add the 1% ACH fee. Please also fix FCG's monthly invoice before it goes out on March 2: it should accept ACH at 1%, credit cards at 3%, and debit cards with no fee.
  - `e2` (source_child): The only change is the new section 4.7, Holiday and Special Hours: 30 days' notice, we can rebook the hours they release, and released hours don't lower the fee or create a credit.
- **rule**: Recurring lease agreements include a 1% ACH fee, 3% credit card fee, and no fee for debit cards. Extra hours are charged at $70/hour, and invoices are due in 10 days.
- **rule**: Recurring leases include a holiday and special hours clause requiring 30 days' notice for released hours, which do not lower the fee or create a credit.

- 2026-12-19T17:44:44.554Z — `clickup:1dfqjx70map` (validation `4fee3a67-b4ca-4b54-b32f-44ac682565db`)
  - `e1` (source_body): Price set by Luis on Dec 16: $75 per hour. This is the final rate, with no extra 25% off. It replaces the "$140/hr plus a 25% discount" we wrote in the chat. The $99 cleaning fee from the chat stays the same.
- **fact**: For repeat clients, OEV may apply custom hourly rates (e.g., $75/hr) and standard cleaning fees ($99) as a direct booking arrangement, bypassing standard website pricing.

## Provenance

- Source: `clickup_chat_thread` `8cqnrff-2077/80170035503796`
- Source hash: `1329f3ea3b4bb5597388e5730fb6e9e55cafc1a572e9bb121625ce64d9bd69aa`
- Observed at: 2026-10-03T23:42:02.434Z
- Decision: `afaf1902-a668-41bc-adc5-65502ffddd6b`
- Upstream agent run: `a5583da9-3135-4296-8be3-d10756be2cc5`
- Validation run: `b54ed0a9-5e39-481e-b7ce-e1eb27edf774`
