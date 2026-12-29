# Testing and QA strategy

## Evidence levels

A feature is complete only when its unit, integration and relevant Windows or hardware evidence meet the task acceptance criteria. A translated implementation is not behavioural proof.

## Test layers

1. **Pure Rust unit tests**: domain types, parsers, policy, redaction, persistence and resource calculations.
2. **Contract tests**: versioned protocol and adapter schemas; malformed and adversarial inputs.
3. **Windows integration tests**: capture, UI Automation, window identity, input, permissions and emergency stop against controlled fixture apps.
4. **Inference tests**: engine smoke test, designated-model load, deterministic prompt fixtures, streaming/cancellation, structured tools and failure reporting.
5. **Behavioural regression**: equivalent fixture tasks compared with reference behaviour, with intentional differences documented.
6. **End-to-end local tests**: network disabled; local model, Rust agent, policy, Windows backend and verification all operate together.
7. **Security tests**: prompt/tool injection, protected fields, egress consent, cross-window targeting, cancellation, secret redaction and unsafe confirmation bypass.
8. **Performance tests**: capture latency, first token, action dispatch, VRAM, RAM, context sizes and CPU fallback on representative hardware.
9. **Packaging tests**: clean Windows 11 VM install, upgrade, rollback, uninstall, missing GPU/runtime, offline operation and signature verification.

## Model acceptance gates

- Engine works with a known generic model.
- Designated Skyfall model loads from pinned local files.
- Designated model passes task-quality and safety fixtures.
- Full core workflow succeeds with network disabled.
- Model hashes, provenance, license and runtime are recorded.

These are separate gates and must never be collapsed into “model loaded”.

## Reference comparison

For each retained feature, record the original source path, input fixture, expected outcome, intentional differences and new Rust result. Use deterministic fake backends before real desktop tests. Store evidence under `docs/investigations/` or a task-specific test report, not in chat history.
