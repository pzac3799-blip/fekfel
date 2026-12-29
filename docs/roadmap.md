# Phased roadmap

The sequence prioritizes unknowns that could invalidate later implementation. Each phase produces evidence and small tasks rather than a large translation effort.

## Phase 0 — Foundation (current)

Repository inventory, requirements, behaviour reconciliation, architecture, workflow, task graph, risks and testing strategy. Preserve the baseline in `backup/freefall-c6c9dc3`. No app code.

## Phase 1 — Evidence and product decisions

Product requirements, the bounded model-recovery investigation, the local inference engine comparison, Windows capability contracts, UI/packaging selection, Rust workspace contracts and the T-008/T-009 task specifications are complete (`T-002`–`T-007` complete; `T-008` and `T-009` READY): `docs/requirements/product-requirements.md` defines Skyfall as a free, open-source, Windows-native alternative to OpenAI Skydive based on Freefall with a text-first Windows MVP and no original proprietary model recovery requirement. `INV-001-local-model.md` records the bounded absence, `INV-002-inference-engine.md` compares engines/candidate model profiles and defines the preferred experiment order and measurements without selecting an engine, `INV-003-windows-automation.md` fixes testable Windows capability contracts and fixture/failure plans, `INV-004-ui-and-packaging.md` and `ADR-004` select egui/eframe MVP UI and Inno Setup packaging with proof gates, `docs/architecture/rust-workspace-contracts.md` and ADRs fix the greenfield Rust workspace boundaries, and `INV-005-inventory-gaps.md` tracks remaining gaps. Next: implement T-008 (isolated proof harness) and T-009 (policy core/workspace scaffold); T-008 then provides decision-ready local-inference evidence.

## Phase 2 — Inference proof

Build the smallest isolated inference experiment after the foundation workspace contracts (`T-007`). T-004 has compared engines and candidate profiles in `INV-002`; T-008 proves engine operation separately from designated-model loading, output quality, local-only operation and resource limits on the RTX 5080 and CPU fallback.

## Phase 3 — Rust foundation

Implement the accepted workspace contracts (`T-007`) in the greenfield Rust workspace: domain contracts, policy layer, persistence, structured diagnostics and test fixtures. Keep OS and model adapters behind interfaces. T-009 creates the initial production workspace and policy core; T-010/T-011 add Windows adapters and the production agent/inference loop, while T-008 remains an isolated proof harness.

## Phase 4 — Windows capabilities

Implement the contracts fixed in `docs/investigations/INV-003-windows-automation.md` for screen capture, UI Automation, input, window targeting, privacy masks and holds, emergency stop and fixture application workflows.

## Phase 5 — Local agent core

Integrate the proven local model adapter with context, streaming, structured tools, safety gate, task/session state and post-action verification. Core workflows must work with network disabled.

## Phase 6 — Windows product shell

Implement onboarding, minimal UI, local sessions/history, model management, configuration, permissions, diagnostics and recoverable sessions using the T-006 selection (egui/eframe with AccessKit; tray/overlay and rich onboarding remain post-MVP extensions) and T-012/T-014 proof gates.

## Phase 7 — Voice and extended tools

Add local or explicitly disclosed speech input/output, MCP or developer tools, and optional capabilities only after the core local workflow is stable.

## Phase 8 — Hardening and distribution

Run behavioural regression, security, performance, GPU/CPU matrix, install/update/uninstall and clean-machine tests. Produce signed, reproducible Windows distributions and release evidence.

## Dependency rule

No UI or broad feature implementation can make the local model optional. Generic models may unblock engine experiments, but the designated local model profile and end-to-end local acceptance remain release gates.
