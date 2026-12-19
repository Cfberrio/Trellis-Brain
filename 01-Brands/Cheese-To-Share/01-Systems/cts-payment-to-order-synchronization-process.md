---
brain_note_id: "note:97ab4719-7c5f-4a05-bf33-7fbc49fd6072"
canonical_key: "cts-payment-order-sync-process"
brand_id: "cheese_to_share"
---
# CTS Payment-to-Order Synchronization Process

## Canonical Statement

- **process**: To prevent payment-without-order risks, the system uses a transactional 'create_order_from_deposit' function with a database lock. If a payment is processed but order creation fails, the webhook triggers an admin alert and returns an error to Stripe to force a retry. Notifications (emails, GHL) are reserved with a unique index in 'order_events' to ensure exactly-once delivery, with a 5-minute retry mechanism for failed attempts.

## Evidence Log

- 2026-12-18T02:28:05.066Z — `clickup:1dfqjx70tc8`
  - `e1` (source_child): Una función nueva en la base, create_order_from_deposit, crea el pedido y el pago en una sola transacción con lock... Si se cobra y no se puede crear el pedido, el webhook le manda una alerta al admin y le responde error a Stripe para que reintente. Los avisos... se reservan antes de mandarse, con un índice único en order_events

- 2026-12-19T02:19:38.178Z — `clickup:1dfqjx70tc8` (validation `51ecf3e0-84b3-4a0c-a875-7678ca8e00b3`)
  - `e1` (source_child): Una función nueva en la base, create_order_from_deposit, crea el pedido y el pago en una sola transacción con lock. Si se llama dos veces con la misma sesión, devuelve el mismo pedido y no crea otro... Si se cobra y no se puede crear el pedido, el webhook le manda una alerta al admin y le responde error a Stripe para que reintente. Los avisos... se reservan antes de mandarse, con un índice único en order_events
- **process**: To ensure atomicity in order creation, the system uses a transactional 'create_order_from_deposit' function with a database lock. If order creation fails after payment, the webhook alerts the admin and returns an error to Stripe to trigger a retry. Notifications are reserved via a unique index in 'order_events' to prevent duplicate delivery, with a 5-minute retry mechanism for failed attempts.

## Provenance

- Source: `clickup` `1dfqjx70tc8`
- Source hash: `9e4269d4d1bcf4f9847ee362e986f27cc5121ada2a4ed63a3eedc39080508b7c`
- Observed at: 2026-12-18T02:28:05.066Z
- Agent run: `63cde20e-ebea-40b3-b970-659cd9b4ada2`
- Validation run: `5ffe8395-e661-4652-88d3-909b39ef7a0f`
