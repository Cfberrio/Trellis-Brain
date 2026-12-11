---
brain_note_id: "note:78e5d1cf-6391-47ba-9039-ddf994bf8905"
canonical_key: "claude-code-session-setup"
brand_id: "trellis_core"
---
# Claude-Code-Session-Setup

## Canonical Statement

- **process**: Claude Code sessions require a standardized setup including specific hooks, MCPs, and environment variables to ensure consistent performance and token efficiency.
- **rule**: To optimize token usage, sessions should be kept short (new session per task), limited to two concurrent sessions, and use transfer notes instead of long conversation histories.
- **fact**: Headroom is currently disabled on specific machines due to version 0.44 compatibility issues; Composio is classified as an MCP, not a plugin.

## Evidence Log

- 2026-11-18T04:36:21.337Z — `clickup:1dfqjx6v2y9`
  - `e1` (source_body): Buenas prácticas de tokens (del análisis del 12 nov): sesión nueva por tarea, máximo 2 sesiones a la vez, nota de traspaso en vez de retomar conversaciones largas.
  - `e2` (source_child): Headroom en mi Mac está apagado desde el 13 nov porque la versión 0.44 rompe los pedidos de Claude... Composio es un MCP, no un plugin.

- 2026-11-20T04:03:49.991Z — `clickup:1dfqjx6v2y9` (validation `3e6f504b-74f6-4965-95b4-17863deab371`)
  - `e1` (source_body): Buenas prácticas de tokens (del análisis del 12 nov): sesión nueva por tarea, máximo 2 sesiones a la vez, nota de traspaso en vez de retomar conversaciones largas.
  - `e2` (source_child): Headroom en mi Mac está apagado desde el 13 nov porque la versión 0.44 rompe los pedidos de Claude... Composio es un MCP, no un plugin.
  - `e3` (source_child): Sí, St. Joseph es proyecto de la agencia. Agrégale reglas y hooks.
- **process**: Claude Code session setup requires specific hooks, MCPs, and environment variables. Headroom is disabled on specific machines due to version 0.44 compatibility issues. Composio is an MCP. St. Joseph is a project requiring rules and hooks.
- **rule**: To optimize token usage, sessions should be kept short (new session per task), limited to two concurrent sessions, and use transfer notes instead of long conversation histories.

- 2026-11-20T21:12:35.094Z — `clickup:1dfqjx6v2y9` (validation `05cd7a39-ae4b-4216-9a69-5eefdacfd8a4`)
  - `e1` (source_body): Buenas prácticas de tokens (del análisis del 12 nov): sesión nueva por tarea, máximo 2 sesiones a la vez, nota de traspaso en vez de retomar conversaciones largas.
  - `e2` (source_child): Headroom en mi Mac está apagado desde el 13 nov porque la versión 0.44 rompe los pedidos de Claude... Composio es un MCP, no un plugin.
  - `e3` (source_child): Sí, St. Joseph es proyecto de la agencia. Agrégale reglas y hooks.
  - `e4` (source_child): Codex: el tope del proyecto no estaba en 50 sino en 90... Lo subí a 450
- **process**: Claude Code session setup requires specific hooks, MCPs, and environment variables. Headroom is disabled on specific machines due to version 0.44 compatibility issues. Composio is an MCP. St. Joseph is a project requiring rules and hooks.
- **rule**: To optimize token usage, sessions should be kept short (new session per task), limited to two concurrent sessions, and use transfer notes instead of long conversation histories.
- **fact**: Codex project budget limit should be managed to prevent service interruption; current recommended limit is 450 USD.

- 2026-11-24T23:09:24.773Z — `clickup:1dfqjx6v2y9` (validation `48eff338-22ed-443d-9767-6e8dba07c1e6`)
  - `e1` (source_body): Buenas prácticas de tokens (del análisis del 12 nov): sesión nueva por tarea, máximo 2 sesiones a la vez, nota de traspaso en vez de retomar conversaciones largas.
  - `e2` (source_child): Headroom en mi Mac está apagado desde el 13 nov porque la versión 0.44 rompe los pedidos de Claude... Composio es un MCP, no un plugin.
  - `e3` (source_child): Sí, St. Joseph es proyecto de la agencia. Agrégale reglas y hooks.
  - `e4` (source_child): Codex: el tope del proyecto no estaba en 50 sino en 90... Lo subí a 450
  - `e5` (source_child): listo aqui esta
- **process**: Claude Code session setup requires specific hooks, MCPs, and environment variables. Headroom is disabled on specific machines due to version 0.44 compatibility issues. Composio is an MCP. St. Joseph is a project requiring rules and hooks.
- **rule**: To optimize token usage, sessions should be kept short (new session per task), limited to two concurrent sessions, and use transfer notes instead of long conversation histories.
- **fact**: Codex project budget limit is set to 450 USD to prevent service interruption.

- 2026-12-04T21:32:50.715Z — `clickup:1dfqjx6v2y9` (validation `ff403631-1961-4015-90fe-239e3babdff4`)
  - `e1` (source_body): Quité Notion y Lovable repetidos, que pedían login en cada sesión, desinstalé los plugins Figma y Lovable y saqué el hook viejo de Headroom.
  - `e2` (source_body): Lo subí a 450, que es lo gastado más todo el saldo (369.57 dólares, de los que 119.57 vencen el 11 dic y 250 el 18 dic).
- **process**: Claude Code session setup requires specific hooks, MCPs, and environment variables. Headroom is disabled due to compatibility issues. Composio is an MCP. St. Joseph is a project requiring rules and hooks. Notion, Lovable, and Figma plugins have been removed to optimize token usage.
- **fact**: Codex project budget limit is managed to prevent service interruption; the current limit is 450 USD to accommodate active usage and credit expiration.

- 2026-12-11T06:42:12.075Z — `clickup:1dfqjx6v2y9` (validation `f0e6e291-9032-4fba-9435-52d14d544761`)
  - `e1` (source_body): Quité Notion y Lovable repetidos, que pedían login en cada sesión, desinstalé los plugins Figma y Lovable y saqué el hook viejo de Headroom.
  - `e2` (source_body): Lo subí a 450, que es lo gastado más todo el saldo (369.57 dólares, de los que 119.57 vencen el 11 dic y 250 el 18 dic).
  - `e3` (source_child): Headroom está detenido y ya no arranca solo. El programa sigue instalado por si hay que volver. Saqué los 12 hooks de Pixel Agents.
  - `e4` (source_child): Doc: Estructura Claude, setup de cada sesión. Resumen con diagramas y 7 sub-páginas: hallazgos, repos y reglas, hooks, plugins/skills/agentes, conectores, Codex, por computadora.
  - `e5` (note): Claude Code sessions require a standardized setup including specific hooks, MCPs, and environment variables to ensure consistent performance and token efficiency.
- **process**: Claude Code session setup is standardized via a living document ('Estructura Claude, setup de cada sesión') covering hooks, MCPs, skills, and environment variables. Sessions should be kept short, limited to two concurrent instances, and use transfer notes.
- **fact**: Headroom is disabled on specific machines due to compatibility issues. Notion, Lovable, and Figma plugins have been removed to optimize token usage. Codex project budget limit is managed at 450 USD to prevent service interruption.

## Provenance

- Source: `clickup` `1dfqjx6v2y9`
- Source hash: `734b15cdb8112f38cb98a8833fc942da16f6385eae81455afc0a08397a76017d`
- Observed at: 2026-11-18T04:36:21.337Z
- Agent run: `a1f5e3c5-44dc-4977-a53a-7f7604e769bd`
- Validation run: `28bfb167-4998-43fd-80d3-bb55bf0bb072`
