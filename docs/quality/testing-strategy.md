# Testing and QA strategy

## Evidence levels

A feature is complete only when its unit, integration and relevant Windows or hardware evidence meet the task acceptance criteria. A translated implementation is not behavioural proof.

## Test layers

1. **Pure Rust unit tests**: domain types, parsers, policy, redaction, persistence and resource calculations.
2. **Contract tests**: versioned protocol and adapter schemas; malformed and adversarial inputs. Architecture contract tests enforce the `docs/architecture/rust-workspace-contracts.md` dependency DAG via `cargo metadata`, sealed-permit/policy-bypass invariants, local-only inference observability and the absence of Python/Swift runtime dependencies.
3. **Windows integration tests**: capture, UI Automation, window identity, input, permissions, privacy holds and emergency stop against controlled fixture apps. Follow the `FIX-WIN/CAP/UIA/INP/STOP/PRIV/READY` matrices in `docs/investigations/INV-003-windows-automation.md`; automated fixture tests must run without Python or Swift at runtime, and manual checks must record their evidence.
4. **Inference tests**: engine smoke test, designated-model load, deterministic prompt fixtures, streaming/cancellation, structured tools and failure reporting; T-008 executes the `INV-002` M-01–M-13 matrix in its isolated proof harness (standalone under `skyfall/proofs/inference/`), matching the T-007 `InferencePort` semantics; production `skyfall-inference` adapter tests follow in T-011/T-015.
5. **Behavioural regression**: equivalent fixture tasks compared with reference behaviour, with intentional differences documented.
6. **End-to-end local tests**: network disabled; local model, Rust agent, policy, Windows backend and verification all operate together; assert local-only inference location and no hidden remote path.
7. **Security tests**: prompt/tool injection, protected fields, egress consent, cross-window targeting, cancellation, secret redaction and unsafe confirmation bypass.
8. **Performance tests**: capture latency, first token, action dispatch, VRAM, RAM, context sizes and CPU fallback on representative hardware.
9. **Packaging tests**: clean Windows 11 VM install, upgrade, rollback, uninstall, missing GPU/runtime, offline operation, signature verification and runtime-inventory audit. Follow the T-006/ADR-004 clean-machine verification plan and T-014 proof gates; prove no Python, Swift, WebView2, Windows App SDK, .NET or VC++ redistributable dependency.
10. **Architecture contract tests**: dependency-direction/cycle guard, UI/CLI import restrictions, testkit dev-only rule, sealed permit and policy-bypass fixtures, shutdown-order and cancellation tests using deterministic testkit fakes.
11. **UI and accessibility tests**: keyboard-only consent/task/confirmation/stop/model flow, AccessKit/Narrator/UIA labels and focus, Unicode/CJK/IME with bundled font, high-DPI/multi-monitor scaling, egui/wgpu DX12/WARP rendering, `WDA_EXCLUDEFROMCAPTURE` self-exclusion and clean-machine startup in T-012.

## Model acceptance gates

- Engine works with a known generic model.
- The designated local model profile loads from pinned local files.
- The designated local model profile passes task-quality and safety fixtures.
- Full core workflow succeeds with network disabled.
- Model-profile hashes, provenance, licence and runtime are recorded.
- Original proprietary model recovery is not a gate; a generic model must not be mislabelled as the designated local profile.

T-004's comparison in `docs/investigations/INV-002-inference-engine.md` defines the candidate/engine experiment order and measurement matrix (M-01–M-13); T-008 owns proof-harness execution and evidence records; final engine/profile designation remains a separate owner decision after review. Engine smoke, profile load, task quality and local-only proof remain separate gates.

These are separate gates and must never be collapsed into “model loaded”.

## Reference comparison

For each retained feature, record the original source path, input fixture, expected outcome, intentional differences and new Rust result. Use deterministic fake backends before real desktop tests. Store evidence under `docs/investigations/` or a task-specific test report, not in chat history.
