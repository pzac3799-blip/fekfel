# Skyfall rebuild: start here

This repository is the foundation for a greenfield Windows 11 rebuild of the application currently present here. The checked-in source is Freefall, not a historically verified Skyfall tree. Treat it as behavioural and technical reference material only until the product decisions below are verified.

## Fresh-profile entry point

Read these files in order:

1. `START_HERE.md`
2. `STATUS.md`
3. The assigned task in `docs/tasks/`

Read linked documents only when the task requires them. Do not infer that an export, an uncommitted file, or a chat message changed repository state.

## Current rules

- The target is a native Windows 11 application whose own logic is Rust.
- Python and Swift are reference implementations and must not be runtime requirements of the finished application.
- Skyfall's designated model must run locally. A generic model or a working inference engine is evidence, not acceptance.
- No application implementation is authorized in the foundation milestone.
- Only the integrating agent may mark a task `COMPLETE` or commit accepted work.
- The original source remains in `src/`, `app/`, `clients/`, `protocol/`, `tests/`, and related files. Do not delete it during discovery.

## Roles

Claude implements one READY task, verifies what it actually changed, and exports a complete-file or exact-patch handoff. Claude never claims GitHub integration.

DeepSeek inspects the current repository, validates the export against the task, integrates accepted changes, runs verification, updates status and documentation, and commits the result.

## Next task

`docs/tasks/T-001.md` (Complete evidence inventory) is complete; its evidence is in `docs/inventory/original-implementations.md`, `docs/inventory/functional-reconciliation.md` and `docs/investigations/INV-005-inventory-gaps.md`.

The next dependency-ready tasks are `docs/tasks/T-002.md` (resolve product requirements) and `docs/tasks/T-003.md` (investigate Skyfall model recovery). Choose only the task assigned by the integrator; do not combine tasks.

## Key references

- `STATUS.md` — authoritative current state and next task.
- `docs/requirements/product-requirements.md` — product requirements and evidence labels.
- `docs/inventory/original-implementations.md` — inspected languages, entry points and responsibilities.
- `docs/inventory/functional-reconciliation.md` — reconciled capability matrix and conflict register.
- `docs/investigations/INV-005-inventory-gaps.md` — unresolved inventory gaps and follow-ups.
- `docs/architecture/windows-rust.md` — proposed target architecture and boundaries.
- `docs/investigations/INV-001-local-model.md` — mandatory local-model investigation.
- `docs/tasks/master-index.md` — task graph and status definitions.
- `docs/workflow/export-protocol.md` — interruption and export protocol.
- `docs/prompts/claude-starter.md` and `docs/prompts/deepseek-integrator.md` — reusable prompts.

## Evidence language

`Verified` means supported by checked-in code, tests, configuration or a reproducible command. `Observed` means found during the foundation inspection but not independently executed here. `Unknown` means evidence is absent or contradictory. Never upgrade an Unknown to a fact by repeating it in another document.
