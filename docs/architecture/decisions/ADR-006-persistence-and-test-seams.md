# ADR-006 — Local persistence, diagnostics and test seams

- Status: Accepted
- Date: T-007 contract pass (repository working tree; see `STATUS.md`)
- Decision owner: Architecture / T-007

## Context and constraints

T-002 requires local sessions, history, configuration and diagnostics with typed-text scrubbing, no telemetry by default and no cloud sync. T-005 requires typed secrets never to cross errors/logs/events. T-007 requires persistence and test seams that prevent policy bypass and keep Python/Swift out of runtime and test dependencies.

## Options considered

1. Let UI/agent crates write directly to files/SQLite or log raw data.
2. Define `LocalStore`, `SecretStore`, `Clock` and `DiagnosticsSink` ports in `skyfall-ports`; implement them in `skyfall-storage`; let `skyfall-app` own all calls and redaction; provide deterministic fakes in `skyfall-testkit`.
3. Use a remote/cloud store for convenience in a later release.

## Decision

Option 2. `skyfall-storage` depends only on `skyfall-domain` and `skyfall-ports`, has no network dependency and implements local durable session/history/config/diagnostics storage plus an opaque local credential store (Windows credential/DPAPI mechanism to be finalized with T-012/T-014). All records crossing the port contain only redacted/approved domain DTOs; raw typed text, password values, secure-field names and raw screenshots are not persisted by default. `skyfall-app` owns transaction/commit calls and surfaces typed `storage.*` errors; UI/CLI cannot access storage directly. SQLite is the expected first local database candidate from the architecture but T-007 binds only the port; the library/engine choice and threat review belong to T-009/T-012.

Test seams: `skyfall-testkit` supplies deterministic in-memory implementations of every port, `FakeClock`/ID injection, fixture builders and scripted inference/Windows adapters. Testkit is dev-only (`publish = false`), depends only on domain/policy/ports, and cannot be a normal dependency of production crates. Contract tests must cover dependency direction, policy permits/no-bypass, local-only/offline inference, cancellation/stop, privacy/redaction, storage migrations/corruption and no-Python/Swift runtime inventory.

## Trade-offs and rejected alternatives

- Direct writes/logging from UI/agent would risk secret leakage and unversioned data; rejected.
- Choosing/configuring SQLite in T-007 would add a dependency before implementation/threat review; deferred while fixing the port.
- Cloud storage is not required for MVP; local-only remains default and no network in storage crate.

## Evidence and checks

`docs/requirements/product-requirements.md` PR-019/PR-021, `docs/investigations/INV-003-windows-automation.md` privacy/stop contracts, `docs/quality/testing-strategy.md`, `docs/architecture/rust-workspace-contracts.md` sections 8 and 10. No implementation or dependency was added by T-007.

## Consequences

- Storage/log implementations can change without touching agent/UI/policy interfaces.
- Tests run deterministically on any OS without GPU/network/Python/Swift.
- Redaction must happen before port calls; storage cannot be relied on to remove secrets.

## Follow-up tasks and risks

T-009 (policy/redaction implementation), T-011/T-012 (runtime/storage integration), T-014/T-015 (clean-machine/no-Python audit). Risks R-013 (local-only) and R-011 (drift).
