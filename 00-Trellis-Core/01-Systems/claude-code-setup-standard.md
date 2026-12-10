---
brain_note_id: "note:82bf7d76-0796-42b4-aadb-79962677fd66"
canonical_key: "claude-code-setup-standard"
brand_id: "trellis_core"
---
# Claude-Code-Setup-Standard

## Canonical Statement

- **process**: Claude Code setup is managed via a living document that defines global configurations, plugins, hooks, and repository-specific rules to ensure consistent agent behavior and token efficiency.
- **rule**: Claude Code sessions must be managed to minimize token usage by using hooks like RTK, Caveman mode, and proper session management (one session per task).

## Evidence Log

- 2026-11-18T04:40:16.591Z — `clickup_doc_page:8cqnrff-27657/8cqnrff-41157`
  - `e1` (source_body): Documento vivo. Es la fuente oficial de lo que tiene que estar prendido en cada sesión de Claude Code en la agencia. Cada vez que se agregue o se quite algo, se actualiza aquí primero.

- 2026-12-10T04:28:20.755Z — `clickup_doc_page:8cqnrff-27657/8cqnrff-41157` (validation `fb9b88fd-a9d6-4b16-93d0-c8eaa45b5fdf`)
  - `e1` (source_body): Claude arma cada sesión con cuatro capas. Las tres primeras se cargan antes de que escribamos nada. ... Repo (.claude/ dentro del proyecto) viaja por git: CLAUDE.md + AGENTS.md + rules/05-cris-2026.md
- **process**: Claude Code sessions are structured in four layers: Account (claude.ai), Computer (~/.claude), Repository (.claude/), and User Input. Each layer is loaded sequentially before any user interaction.
- **rule**: Repository-specific configurations (CLAUDE.md, AGENTS.md, rules, hooks) must be maintained within the .claude/ folder of each project to ensure correct agent behavior and review gate enforcement.

## Provenance

- Source: `clickup_doc_page` `8cqnrff-27657/8cqnrff-41157`
- Source hash: `de0c9b4297a0002c0517e51a630b5678cedb33373a071a7906ffae46f75d43be`
- Observed at: 2026-11-18T04:40:16.591Z
- Agent run: `2a70a93c-49ac-47f8-9a34-b6f7935d03ff`
- Validation run: `9183fbdc-6da0-4af2-9910-90d065542f5f`
