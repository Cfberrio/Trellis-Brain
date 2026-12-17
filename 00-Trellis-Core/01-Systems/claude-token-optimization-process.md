---
brain_note_id: "note:8d3df325-6b9b-45b3-96eb-4799e310609c"
canonical_key: "claude-token-optimization-process"
brand_id: "trellis_core"
---
# Claude-Token-Optimization-Process

## Canonical Statement

- **process**: To maximize Claude token usage windows, a scheduled 'ping' task runs daily at 6:00 AM (Bogotá time) to initiate the first 5-hour usage window of the day. This ensures the usage clock resets at 11:00 AM and 4:00 PM, providing three windows instead of one or two during standard work hours.

## Evidence Log

- 2026-12-17T18:36:03.814Z — `clickup:1dfqjx6yp45`
  - `e1` (source_child): Starting tomorrow (12/15), Claude sends its first message by itself every day at 6:00 AM, so the usage limit refills at 11:00 AM and 4:00 PM instead of 1:00 PM.
  - `e2` (source_child): Recomiendo dejarlo así porque con el mensaje a las 6:00 la primera ventana va de 6 a 11 (la uso de 9 a 11), a las 11 entra una completa hasta las 16 y otra de 16 a 21. En horas de trabajo pasamos de 1 ventana a 2.
  - `e3` (source_child): Cómo quedó: tarea en la nube "Ping ventana 5h", modelo Haiku (el más barato), sin repo, sin conectores, sin herramientas. Corre en la nube de Anthropic, no depende de que el Mac esté prendido.

## Provenance

- Source: `clickup` `1dfqjx6yp45`
- Source hash: `565530c84f758d471b47a220fba2911dfcb9dac0266e3e4716953971560e8b8c`
- Observed at: 2026-12-17T18:36:03.814Z
- Agent run: `eeba74f4-fd40-4b04-8ca3-000c0f070cc3`
- Validation run: `c6eaf77d-a614-41a6-9321-7c091fcbe0b5`
