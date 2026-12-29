# Skyfall Windows/Rust rebuild foundation

This repository is the authoritative planning and implementation record for rebuilding the checked-in voice and screen agent as Skyfall: a free, open-source, Windows-native alternative to OpenAI's Skydive, based on Freefall, with application logic in Rust and a required local model profile.

The current source tree is the original Freefall implementation. It is preserved as reference material while the target is redesigned from first principles. The rebuild does not assume that the Python, Swift or existing Rust code is correct, complete or reusable.

## Start a fresh agent

Read [`START_HERE.md`](START_HERE.md), [`STATUS.md`](STATUS.md), and the assigned task file. Claude implements and exports one small task. DeepSeek integrates, verifies, updates the records and commits.

## Foundation documents

- Requirements: [`docs/requirements/product-requirements.md`](docs/requirements/product-requirements.md)
- Inventory: [`docs/inventory/original-implementations.md`](docs/inventory/original-implementations.md)
- Behaviour reconciliation: [`docs/inventory/functional-reconciliation.md`](docs/inventory/functional-reconciliation.md)
- Target architecture: [`docs/architecture/windows-rust.md`](docs/architecture/windows-rust.md)
- Rust workspace contracts: [`docs/architecture/rust-workspace-contracts.md`](docs/architecture/rust-workspace-contracts.md)
- Architecture decisions: [`docs/architecture/decisions/`](docs/architecture/decisions/README.md)
- Inference engine comparison: [`docs/investigations/INV-002-inference-engine.md`](docs/investigations/INV-002-inference-engine.md)
- Windows capability contracts: [`docs/investigations/INV-003-windows-automation.md`](docs/investigations/INV-003-windows-automation.md)
- UI and packaging selection: [`docs/investigations/INV-004-ui-and-packaging.md`](docs/investigations/INV-004-ui-and-packaging.md)
- Roadmap: [`docs/roadmap.md`](docs/roadmap.md)
- Task index: [`docs/tasks/master-index.md`](docs/tasks/master-index.md)
- Risks: [`docs/risks/risk-register.md`](docs/risks/risk-register.md)
- Testing: [`docs/quality/testing-strategy.md`](docs/quality/testing-strategy.md)
- Workflow: [`docs/workflow/export-protocol.md`](docs/workflow/export-protocol.md)

## Non-negotiable product constraints

1. The finished application runs natively on Windows 11.
2. Skyfall application logic and orchestration are implemented in Rust.
3. Python and Swift are not runtime dependencies.
4. The core workflow must run from a designated local model profile with no paid remote AI requirement; optional hosted providers are post-MVP and consent-gated.
5. Recovery of an original proprietary Skyfall model is not required.
6. A model/provider is not supported until a designated local profile passes the task and local-only acceptance gates; engine operation or a generic model run alone is not acceptance.
7. The source repository is the single source of truth; chat history is not.

## Current state

The foundation milestone is documentation-only. Existing implementation files remain untouched. T-002 accepted the product requirements and the first Windows slice; T-003 recorded that no original proprietary model artifact exists in the repository; T-004 compared local inference engines and candidate model profiles in `INV-002` without selecting an engine or profile; T-005 fixed the Windows capability contracts in `INV-003`; T-006 selected egui/eframe MVP UI and Inno Setup packaging in ADR-004/`INV-004` with T-012/T-014 proof gates; T-007 accepted the Rust workspace boundaries and interfaces in `docs/architecture/rust-workspace-contracts.md` without scaffolding the workspace; T-008 and T-009 now have complete task specifications and are READY (isolated inference proof harness and initial policy core/workspace scaffold). The local model profile and engine remain to be proven and designated; no production workspace or application code exists yet. See [`STATUS.md`](STATUS.md).

## Reference implementation commands

The old implementation's commands and build systems are documented in the inventory. They are reference evidence, not target build instructions. Do not begin a migration by translating files.
