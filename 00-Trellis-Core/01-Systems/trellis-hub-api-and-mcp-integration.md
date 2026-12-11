---
brain_note_id: "note:a679e2a1-a6be-42b1-b77a-940b6133cce3"
canonical_key: "trellis-hub-api-mcp-integration"
brand_id: "trellis_core"
---
# Trellis Hub API and MCP Integration

## Canonical Statement

- **decision**: Trellis Hub tools (e-Sign, Dynamic Forms, Trellis Table) will be exposed via an API and an MCP server to allow Claude (Claude Code and Cursor) to perform actions directly. The project starts with e-Sign (send/status/download) with a 24-hour estimate.
- **rule**: API keys for Trellis Hub must be stored in a secure store, never in git or ClickUp.

## Evidence Log

- 2026-12-11T06:47:46.579Z — `clickup:1dfqjx6yfkr`
  - `e1` (source_body): Luis wants to work the Trellis Hub tools straight from Claude: send an e-Sign, build or send a Dynamic Form, update Trellis Table... exposing each Trellis Hub tool through an API, plus an MCP server on top... API keys for this go in the same secure store, never in git or ClickUp.
  - `e2` (source_child): Cris, approved, with one condition: it has to run on its own once it's built... Move forward with e-Sign only, templates first, as you proposed (~24 h).

## Provenance

- Source: `clickup` `1dfqjx6yfkr`
- Source hash: `96c97d8001631d7630d8131894c04419c5113b8c1ec380cc43a22524aae939f1`
- Observed at: 2026-12-11T06:47:46.579Z
- Agent run: `8dfb6420-c6cb-4be7-8546-3ec9fbb07b26`
- Validation run: `b74ef580-7b37-4e82-84a4-2b40b631bb0c`
