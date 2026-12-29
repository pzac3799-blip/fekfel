# ADR-001 — Target product and Rust workspace boundary

- Status: Accepted
- Date: T-007 contract pass (repository working tree; see `STATUS.md`)
- Decision owner: Architecture / T-007

## Context and constraints

T-002 accepted Skyfall as a free, open-source, Windows-native alternative to OpenAI Skydive based on Freefall. The repository still contains the reference Freefall Python, Swift and Rust implementations; they are evidence and behavioural reference, not the target runtime. T-002/T-004 require local-first inference from pinned local files, no Python/Swift runtime dependency, a provider-agnostic model boundary, explicit policy authority, and no requirement to recover an original proprietary model.

## Options considered

1. Extend the existing reference `clients/` workspace in place and gradually replace Python/Swift paths.
2. Create a separate greenfield Rust workspace under `skyfall/`, leaving the reference source untouched.
3. Wrap the existing Python brain in a Windows Rust UI.

## Decision

Option 2: create a separate greenfield Rust workspace under `skyfall/` with the crate boundaries defined in `docs/architecture/rust-workspace-contracts.md`. The reference trees (`src/`, `app/`, `clients/`, `protocol/`, `tests/`) remain reference material; the target workspace has no runtime dependency on Python, Swift, an external local server or a remote service for core operation.

The workspace is provider-agnostic at the inference boundary, policy-gated for all side effects, and local-first with observable local/remote inference state. T-007 defines only contracts, not workspace files.

## Trade-offs and rejected alternatives

- Reusing the legacy Rust workspace would blur reference and target, retain old assumptions and risk accidental Python brain coupling; it was rejected.
- Wrapping Python would violate the Rust-owned/Runtime independence requirement; it was rejected.
- The separate workspace adds a transition period but preserves auditable reference behaviour.

## Evidence and checks

`docs/requirements/product-requirements.md` (D-01–D-10, PR-001–PR-026), `docs/investigations/INV-001-local-model.md`, `docs/investigations/INV-002-inference-engine.md`, `docs/investigations/INV-003-windows-automation.md`, and `docs/architecture/rust-workspace-contracts.md`.

## Consequences

- Implementation tasks must follow `skyfall/` crate layout and dependency rules.
- No target runtime process may require Python/Swift or a non-bundled external server.
- Legacy code may be ported only deliberately with provenance/licence review; no accidental path dependencies.

## Follow-up tasks and risks

- T-006 selected egui/eframe MVP UI and Inno Setup packaging in ADR-004 within this boundary; T-012/T-014 proof gates remain.
- T-008/T-009 create the workspace and implement the contracts.
- Risks: accidental reference coupling, unsupported runtime dependency and contract drift; see R-009 and R-011.
