---
brain_note_id: "note:bf358808-6c97-48d0-b20b-c6555161564b"
canonical_key: "claude-code-permissions-configuration"
brand_id: "trellis_core"
---
# Claude-Code-Permissions-Configuration

## Canonical Statement

- **process**: To enable 'Bypass permissions' in Claude Code within Cursor, set 'claudeCode.allowDangerouslySkipPermissions' to true in Cursor settings, reload the window, and select 'Bypass permissions' in the Claude panel mode selector.
- **rule**: Use 'Bypass permissions' only for internal repositories and long tasks where frequent approval is inefficient. Do not use it for tasks involving financial transactions, production environments, client-facing shipments, or .env files.

## Evidence Log

- 2026-12-10T04:31:47.327Z — `clickup_doc_page:8cqnrff-27657/8cqnrff-41417`
  - `e1` (source_body): En modo "Bypass permissions" no pregunta nada: ejecuta directo. Usarlo solo en repos nuestros (CLAUDE CODE, DR, OEV, CTS) y en tareas largas donde aprobar 40 veces no aporta. No usarlo cuando la tarea toca dinero, producción, envíos a clientes o .env

## Provenance

- Source: `clickup_doc_page` `8cqnrff-27657/8cqnrff-41417`
- Source hash: `d41cf9d445fb70bfefa33ac67a8e9d327ddce360768234f7f7c9a2371209a7e7`
- Observed at: 2026-12-10T04:31:47.327Z
- Agent run: `a3b0b3f6-9e8e-4d2a-9448-accc05760eb6`
- Validation run: `762b4f3b-ecde-4439-8739-2d8bfd3dbbce`
