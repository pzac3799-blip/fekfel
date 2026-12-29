# ADR-005 — Rust workspace dependency boundaries and policy gateway

- Status: Accepted
- Date: T-007 contract pass (repository working tree; see `STATUS.md`)
- Decision owner: Architecture / T-007

## Context and constraints

T-007 requires stable interfaces for policy, inference, Windows capabilities, storage and UI while preventing UI, inference or OS backends from bypassing Rust policy. The accepted architecture (`docs/architecture/windows-rust.md`) named domain, policy, agent, inference, windows, storage, UI, CLI and packaging; implementation needs explicit crate graph, ownership and test seams.

## Options considered

1. Keep all target code in a few crates and enforce policy by convention/docs.
2. Split into the architecture components plus a narrow `skyfall-ports` trait crate, a `skyfall-app` composition root and a dev-only `skyfall-testkit`; enforce dependency edges and sealed permits in the type system.
3. Let UI and CLI construct concrete adapters directly for convenience.

## Decision

Option 2, specified in `docs/architecture/rust-workspace-contracts.md`:

- `skyfall-domain` owns pure value/DTO/error/event/cancellation types and has no workspace dependencies.
- `skyfall-policy` depends only on domain; owns all policy state machines and sealed permits.
- `skyfall-ports` contains traits only and depends on domain + policy; Windows capability port methods require `&CapturePermit`/`&ReadPermit`/`&ActionPermit`.
- `skyfall-agent` depends on domain/policy/ports; owns turn orchestration, policy session state, tool dispatch and root cancellation, but no concrete adapters/storage/UI.
- `skyfall-inference`, `skyfall-windows` and `skyfall-storage` are adapters depending only on domain/ports (Windows also policy for permits) and their platform libraries; no adapter depends on another adapter.
- `skyfall-app` is the sole composition root and owns the public façade, event fan-out, persistence/diagnostics and lifecycle; UI/CLI depend only on `skyfall-app` + `skyfall-domain` and never on adapters.
- `skyfall-testkit` is dev-only with deterministic fake ports; no production dependency on it.
- `skyfall/packaging/` is a pipeline directory, not a runtime crate.

The crate graph must remain a DAG and be checked by a `cargo metadata` dependency guard. No `unsafe`/FFI outside adapters; no async-runtime types across domain/policy/ports boundaries. This ADR records the boundary decision, not an implementation; T-007 creates no workspace files.

## Trade-offs and rejected alternatives

- Fewer crates would be simpler initially but makes policy bypass and adapter coupling easier; rejected.
- Direct UI/CLI adapter construction would bypass the façade and complicate policy/local-only guarantees; rejected.
- `skyfall-ports` depending on `skyfall-policy` couples interface definitions to permit types, but is necessary to keep permits sealed while providing object-safe adapter traits.

## Evidence and checks

`docs/architecture/rust-workspace-contracts.md` sections 2–5, 9–11; `docs/investigations/INV-003-windows-automation.md` section 2; T-002 requirements PR-002/PR-005/PR-009/PR-016. Future implementation must add the dependency guard and policy-bypass tests.

## Consequences

- UI/CLI and inference cannot call Windows backends directly; inference cannot act on the desktop.
- Adding a crate or cross-edge requires updating this contract/ADR and the dependency guard.
- More crate boundaries initially; worth it for testability and safety.

## Follow-up tasks and risks

T-008/T-009 scaffold/implement within the contract; T-011 wires the full local workflow; T-012 UI; T-014 packaging. Risks: contract drift R-011, policy-bypass R-007.
