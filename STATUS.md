# Project status

## Milestone

Foundation: discovery, requirements, architecture, investigations and workflow. Application implementation has not started.

## Repository identity

- Remote: `https://github.com/pzac3799-blip/fekfel`
- Current branch: `main`
- Baseline commit: `c6c9dc3` (`Initial build commit`)
- Backup branch: `backup/freefall-c6c9dc3`
- Tags at inspection: none
- Working tree at foundation start: clean
- Foundation task documentation: T-002 through T-007 and the T-008/T-009 specifications were prepared locally on `main` after foundation commit `ebfd199` for publication together
- Original Skyfall model pin and T0.2 reports: unavailable; no substitute evidence is claimed

## Inspected source families

- Python brain and CLI: `src/freefall/`
- Swift macOS app, client and core: `app/`
- Rust protocol, shared client, Windows/Linux clients and partial brain crates: `clients/`
- JSON protocol and benchmark evidence: `protocol/`, `benchmarks/`, `BENCHMARKS.md`
- Python tests and fixtures: `tests/`
- Swift tests: `app/Tests/`
- Rust tests: `clients/**/tests/`
- Packaging and CI: `Makefile`, `packaging/`, `scripts/`, `.github/`

## Status authority

`docs/tasks/master-index.md` is the human-readable task authority. `docs/tasks/manifest.json` mirrors the same task IDs, dependencies and statuses for tooling; it is not independently authoritative. A status change must update both in one integrated commit.

## Task state

The evidence inventory, product requirements, bounded model-recovery investigation, Windows capability contracts, local inference engine comparison, Rust workspace contracts, UI/packaging selection and task specifications for T-008/T-009 are complete (T-001 through T-007 complete; T-008 and T-009 READY). T-002 accepted the product identity as a free, Windows-native alternative to OpenAI Skydive based on Freefall, the first text-first Windows slice, and the local-model gate without requiring recovery of an original proprietary model. T-003 recorded no original model artifact in the repository, history or release metadata. T-004 compared candidate engines and open local model profiles in `docs/investigations/INV-002-inference-engine.md`, named a preferred experiment order and defined measurements without selecting an engine or designating a profile. T-005 fixed Windows window-identity, capture, UI Automation, Background input, privacy/hold, emergency-stop, readiness and policy-boundary contracts in `docs/investigations/INV-003-windows-automation.md`. T-006 selected egui/eframe (with AccessKit) for the minimal MVP UI and a pinned Inno Setup x64 per-user installer in ADR-004/`INV-004-ui-and-packaging.md`, with T-012/T-014 proof gates recorded as blocking conditions. T-007 accepted the greenfield Rust workspace boundaries, dependency DAG, sealed policy permits, inference/local-only/cancellation contract, tool/persistence boundaries and test seams in `docs/architecture/rust-workspace-contracts.md` and ADRs 001/002/003/005/006. T-008 and T-009 now have complete independently actionable specifications and are READY (T-008 isolated inference proof harness; T-009 initial Rust policy core/workspace scaffold). No application implementation, workspace scaffold, engine selection, model designation or inference proof has started, and no production Rust workspace exists yet.

## Known limitations

The repository name and code describe Freefall, while the target product is Skyfall, a free Windows-native alternative to OpenAI Skydive based on Freefall. Product identity and first-slice scope are defined by T-002; Windows capability contracts and unresolved OS limitations are defined by T-005 in `docs/investigations/INV-003-windows-automation.md`; T-007 accepted the target Rust workspace boundaries and interface contracts in `docs/architecture/rust-workspace-contracts.md`; T-006 selected egui/eframe MVP UI and Inno Setup packaging in ADR-004 with runtime proof gates still blocked for T-012/T-014; T-004's engine/candidate comparison and unresolved inference risks are in `docs/investigations/INV-002-inference-engine.md`. No engine or local model profile is selected; T-008 must prove candidate profiles and produce decision-ready evidence (final designation remains a separate owner decision after the gates), and T-009 must implement the policy core/rule catalogue. Hardware/performance classes and browser/custom-surface privacy verification remain open owner decisions or later task evidence. See `docs/requirements/product-requirements.md`, `docs/inventory/functional-reconciliation.md`, `docs/investigations/INV-005-inventory-gaps.md`, `docs/investigations/INV-002-inference-engine.md`, `docs/investigations/INV-004-ui-and-packaging.md`, `docs/architecture/rust-workspace-contracts.md` and `docs/investigations/INV-003-windows-automation.md`.
