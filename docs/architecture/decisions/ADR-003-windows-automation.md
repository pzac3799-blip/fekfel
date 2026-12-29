# ADR-003 — Windows automation adapter boundary

- Status: Accepted (contract boundary; implementation evidence pending T-010)
- Date: T-007 contract pass (repository working tree; see `STATUS.md`)
- Decision owner: Architecture / T-005, T-007

## Context and constraints

T-005 fixed testable Rust-facing contracts for window identity, capture, UI Automation, Background input, privacy filtering and fail-closed frame holds, emergency stop and readiness in `docs/investigations/INV-003-windows-automation.md`. T-002 limits the MVP to Dry-run (default) and Background acting, requires explicit consent, privacy protection, Escape-twice stop and local-only operation. Backends must not bypass policy.

## Options considered

1. Implement Windows capabilities inside the agent/UI or directly in `skyfall-app`.
2. Isolate them behind `skyfall-windows` implementing port traits whose mutating methods require sealed policy permits.
3. Use an external automation service or Python/Swift helper.

## Decision

Option 2. `skyfall-windows` is the sole adapter crate for `INV-003`; it depends on `skyfall-domain`, `skyfall-policy` (sealed `CapturePermit`/`ReadPermit`/`ActionPermit`), `skyfall-ports` and Windows bindings (`windows-rs` candidate). It owns capture/UIA/input/monitor workers and returns owned DTOs/observations/typed `WindowsError`. It must not depend on inference, storage, agent, app or UI and must not make policy decisions.

Read-only window/display/password-manager/monitor operations are invoked only by agent/app on policy's behalf; capture, UIA act and input require policy permits. Policy alone plans capture/frames/privacy holds/confirmation/stop; the backend applies `INV-003` isolation, blackout/mask, focus/stale-target, cancellation and stop semantics. `skyfall-ui` never calls these ports directly.

## Trade-offs and rejected alternatives

- Embedding Win32 calls in agent/UI would make bypass and untestable coupling likely; rejected.
- External automation helpers add runtime dependencies and privacy/process ambiguities; rejected for MVP.
- `skyfall-windows` depending on `skyfall-policy` is accepted so permits are truly sealed and typed; it must not call policy state machines outside the permit contract.

## Evidence and checks

`docs/investigations/INV-003-windows-automation.md` (all `WIN-*` contracts, fixtures and unresolved limitations), `docs/architecture/rust-workspace-contracts.md` sections 3, 5, 9, and T-005 completion record. No Windows implementation or runtime test was added by T-007.

## Consequences

- T-010 implements and verifies the adapter against the `FIX-*` fixture matrices without Python/Swift.
- T-005's unresolved OS limitations (elevation/hooks, lock/DRM, browser/custom privacy surfaces, display binding) remain tracked.

## Follow-up tasks and risks

T-010 (Windows fixture slice), T-011 (integration), T-015 (release evidence). Risks R-006/R-007, L-01–L-14 in `INV-003`.
