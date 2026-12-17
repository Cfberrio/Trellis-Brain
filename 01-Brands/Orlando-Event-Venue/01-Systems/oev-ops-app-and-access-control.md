---
brain_note_id: "note:566945ca-6294-45bd-bb2a-3ac015bc076f"
canonical_key: "oev-ops-app-access-control"
brand_id: "orlando_event_venue"
---
# OEV Ops App and Access Control

## Canonical Statement

- **process**: OEV operations are managed via the 'OEV Ops' app (PWA/Capacitor), providing role-based access for staff and admin. Staff access is restricted to reservation details (client, event, services) without financial data. Admin access includes pipeline management, scheduling, and financial actions (invoices, payments).
- **rule**: Access to OEV Ops requires unified OTP-based login via business email. Admin accounts are identified by the business domain; staff accounts are verified via email-based codes. Admin actions are restricted to authorized accounts with 2FA on the business Gmail.

## Evidence Log

- 2026-12-03T15:56:42.190Z — `clickup:1dfqjx6wk8w`
  - `e1` (source_body): Una app (móvil primero) para staff y admin donde: Se vea el pipeline de clientes sencillo... El staff pueda abrir la ficha de cada reserva y saber exactamente qué pidió el cliente.
  - `e2` (source_child): Fase 1 hecha: el staff ya tiene una forma de leer sus reservas sin ver dinero... Ninguna devuelve montos, y cada staff solo ve lo suyo.
  - `e3` (source_child): El staff escribe su email y le llega al Gmail un código de 8 dígitos... El admin entra igual. Escribe el email admin@ y el código llega al Gmail del negocio... Una sola puerta para todos: /app.
  - `e4` (source_child): Riesgo: quien lea el Gmail del negocio puede entrar al dashboard, así que ese Gmail necesita 2FA

- 2026-12-17T18:33:43.338Z — `clickup:1dfqjx6wk8w` (validation `9fb55d4f-b54a-465f-bfb8-ea99b3ca3919`)
  - `e1` (source_body): Una app (móvil primero) para staff y admin donde: Se vea el pipeline de clientes sencillo... El staff pueda abrir la ficha de cada reserva y saber exactamente qué pidió el cliente.
  - `e2` (source_child): Fase 1 hecha: el staff ya tiene una forma de leer sus reservas sin ver dinero... Ninguna devuelve montos, y cada staff solo ve lo suyo.
  - `e3` (source_child): El staff escribe su email y le llega al Gmail un código de 8 dígitos... El admin entra igual. Escribe el email admin@ y el código llega al Gmail del negocio... Una sola puerta para todos: /app.
  - `e4` (source_child): Riesgo: quien lea el Gmail del negocio puede entrar al dashboard, así que ese Gmail necesita 2FA
  - `e5` (source_child): Notificaciones push: probadas en el iPhone y funcionan... La pantalla bloqueada nunca muestra el nombre del cliente, montos, email, teléfono ni número de reserva.
- **process**: OEV operations are managed via the 'OEV Ops' app (iOS/PWA), providing role-based access. Staff access is restricted to reservation details (client, event, services) without financial data. Admin access includes pipeline management, scheduling, and financial actions.
- **rule**: Access to OEV Ops requires unified OTP-based login via business email. Admin accounts are identified by the business domain; staff accounts are verified via email-based codes. Admin actions are restricted to authorized accounts with 2FA on the business Gmail.

## Provenance

- Source: `clickup` `1dfqjx6wk8w`
- Source hash: `4429643c602b22940eb1068aed36d62d9b7b05d24a925c32ee10558073cc38c0`
- Observed at: 2026-12-03T15:56:42.190Z
- Agent run: `609cdee0-5d0c-41c5-983a-4c2a6a7f016a`
- Validation run: `8bd3320e-e762-40d9-9432-6e245c39c9ac`
