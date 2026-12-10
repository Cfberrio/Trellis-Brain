---
brain_note_id: "note:5b65b384-b403-4eaf-8892-202c783ce8e9"
canonical_key: "claude-code-operational-standard"
brand_id: "trellis_core"
---
# Claude-Code-Operational-Standard

## Canonical Statement

- **process**: Claude Code configuration must be standardized to prevent security risks (e.g., plain-text keys in permissions), reduce token waste (e.g., redundant skills, long sessions), and ensure proper review gate operation.
- **rule**: The review gate must be enabled via '/codex:setup --enable-review-gate' within the Claude environment to ensure state persistence in the correct directory.
- **rule**: Claude Code sessions should be opened directly in the project repository folder to ensure hooks and rules are correctly loaded.

## Evidence Log

- 2026-12-10T04:28:47.387Z — `clickup_doc_page:8cqnrff-27657/8cqnrff-42097`
  - `e1` (source_body): El review gate se 'apagaba solo' por dónde se guardaba el estado... La frase para prenderlo de ahora en adelante es 'corre /codex:setup --enable-review-gate' dentro de Claude... DR se abre en la carpeta equivocada... Abrir en Cursor DISCIPLINERIFT/disciplinerift como carpeta del proyecto.

## Provenance

- Source: `clickup_doc_page` `8cqnrff-27657/8cqnrff-42097`
- Source hash: `ee79f252c8713c19bb96d32cdf5d34f188c2f4f9f6bc966b685d4a88b7412690`
- Observed at: 2026-12-10T04:28:47.387Z
- Agent run: `7be08551-41e3-403b-89e5-55e84649c9e1`
- Validation run: `b8304fbd-30f1-42b3-91a5-1902e1f5a9b7`
