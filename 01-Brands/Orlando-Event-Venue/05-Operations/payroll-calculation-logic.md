---
brain_note_id: "note:2ac8fe91-e728-44fe-8ff0-3dae86bea9b4"
canonical_key: "payroll-calculation-logic"
brand_id: "orlando_event_venue"
---
# Payroll Calculation Logic

## Canonical Statement

- **process**: Payroll for production staff is calculated at $50/hour based on the event duration defined in the booking. Custodial staff are paid per cleaning type: $40 for Touch-Up, $80 for Regular, and $150 for Deep Cleaning, with an additional $20–$70 for celebration surcharges. Payroll is triggered when a booking reaches 'In Progress' status or when a cleaning report is completed.

## Evidence Log

- 2026-12-02T12:00:40.014Z — `clickup:86dzpj78j`
  - `e1` (source_child): El sistema calcula automáticamente lo que se le debe a cada contratista en el momento en que un evento comienza (cuando el booking pasa al estado "In Progress"): Para Production (técnicos de audio/video): Se pagan a $50 por hora... Para Custodial (personal de limpieza): Se pagan por tipo de limpieza asignada: Touch-Up Cleaning: $40, Regular Cleaning: $80, Deep Cleaning: $150

## Provenance

- Source: `clickup` `86dzpj78j`
- Source hash: `274ff041e8c7de31c7e96f7ab86b0d49d4bdee6d87a0e022fd5d3105bf998123`
- Observed at: 2026-12-02T12:00:40.014Z
- Agent run: `eb92c3a7-c66b-448d-8d5e-79c1553c19d3`
- Validation run: `58e08ee1-74c0-4add-9655-1bee378a6eea`
