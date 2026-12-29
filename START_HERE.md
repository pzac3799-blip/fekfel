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
- Skyfall is a free, open-source, Windows-native alternative to OpenAI's Skydive, based on Freefall.
- A designated local model profile must run locally and pass task acceptance; an original proprietary Skyfall model does not have to be recovered. A generic model run is engine evidence, not task acceptance.
- No application implementation is authorized in the foundation milestone.
- Only the integrating agent may mark a task `COMPLETE` or commit accepted work.
- The original source remains in `src/`, `app/`, `clients/`, `protocol/`, `tests/`, and related files. Do not delete it during discovery.

## Roles

Claude implements one READY task, verifies what it actually changed, and exports a complete-file or exact-patch handoff. Claude never claims GitHub integration.

DeepSeek inspects the current repository, validates the export against the task, integrates accepted changes, runs verification, updates status and documentation, and commits the result.

## Next task

`docs/tasks/T-001.md` (Complete evidence inventory), `docs/tasks/T-002.md` (Resolve product requirements), `docs/tasks/T-003.md` (Investigate Skyfall model recovery), `docs/tasks/T-004.md` (Compare local inference engines), `docs/tasks/T-005.md` (Specify Windows capability contracts), `docs/tasks/T-006.md` (Select UI and packaging approach) and `docs/tasks/T-007.md` (Define Rust workspace contracts) are complete. `docs/tasks/T-008.md` (Build inference proof harness) and `docs/tasks/T-009.md` (Implement Rust policy core) have complete specifications and are READY. The accepted product baseline is in `docs/requirements/product-requirements.md`; Windows capability contracts are in `docs/investigations/INV-003-windows-automation.md`; the engine/candidate comparison is in `docs/investigations/INV-002-inference-engine.md` (no engine or profile selected); the Rust workspace boundaries and interfaces are in `docs/architecture/rust-workspace-contracts.md` and `docs/architecture/decisions/`; the UI/packaging selection is in `docs/architecture/decisions/ADR-004-ui-and-packaging.md` and `docs/investigations/INV-004-ui-and-packaging.md`.

The next dependency-ready tasks are `docs/tasks/T-008.md` (isolated inference proof harness) and `docs/tasks/T-009.md` (initial Rust policy core and workspace scaffold). Choose only the task assigned by the integrator; do not combine tasks. `T-010` waits for T-009; `T-011` waits for T-008/T-009/T-010; later tasks await their dependencies.

## Key references

- `STATUS.md` — authoritative current state and next task.
- `docs/requirements/product-requirements.md` — product requirements and evidence labels.
- `docs/inventory/original-implementations.md` — inspected languages, entry points and responsibilities.
- `docs/inventory/functional-reconciliation.md` — reconciled capability matrix and conflict register.
- `docs/investigations/INV-005-inventory-gaps.md` — unresolved inventory gaps and follow-ups.
- `docs/architecture/windows-rust.md` — proposed target architecture and boundaries.
- `docs/architecture/rust-workspace-contracts.md` — accepted Rust workspace boundaries, policy gateway, inference/tool/storage/test-seam contracts.
- `docs/architecture/decisions/` — accepted/proposed architecture decision records.
- `docs/investigations/INV-001-local-model.md` — bounded model recovery finding and local model-profile acceptance gates.
- `docs/investigations/INV-002-inference-engine.md` — local inference engine/candidate profile comparison, experiment order and measurements.
- `docs/investigations/INV-003-windows-automation.md` — Windows capability contracts, fixtures and unresolved OS limitations.
- `docs/investigations/INV-004-ui-and-packaging.md` — UI/packaging comparison, deployment inventory, security implications and clean-machine proof gates.
- `docs/tasks/master-index.md` — task graph and status definitions.
- `docs/workflow/export-protocol.md` — interruption and export protocol.
- `docs/prompts/claude-starter.md` and `docs/prompts/deepseek-integrator.md` — reusable prompts.

## Evidence language

`Verified` means supported by checked-in code, tests, configuration or a reproducible command. `Observed` means found during the foundation inspection but not independently executed here. `Unknown` means evidence is absent or contradictory. Never upgrade an Unknown to a fact by repeating it in another document.
