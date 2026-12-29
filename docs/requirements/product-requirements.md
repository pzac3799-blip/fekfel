# Product requirements

Status: ACCEPTED baseline for the Windows rebuild (T-002).

## Product identity

**Skyfall** (working name) is a free, open-source, Windows-native alternative to OpenAI's Skydive, based on the existing open-source Freefall project. It lets a Windows 11 user ask for a task in text, grants explicit permission for the desktop context it shares, and watches the agent plan, act, confirm risky steps and report what actually happened.

The product is not a macOS/Swift port and is not a Python application with a Windows wrapper. Skyfall's own application logic, orchestration, policy, model management, persistence and diagnostics are implemented in Rust. Freefall's Python brain and Swift client remain behavioural reference material.

"Free" means no required subscription or paid remote AI service for the core agent workflow. The application is distributed under an open-source licence (the reference repository is MIT); optional user-supplied model providers may be added later without changing that default.

## Product decisions

| ID | Decision | Status |
|---|---|---|
| D-01 | Product identity is a free, open-source, Windows-native alternative to OpenAI Skydive, based on Freefall. | Accepted |
| D-02 | The application's own logic and orchestration are Rust; Python and Swift are not runtime dependencies. | Accepted |
| D-03 | Recovering an original proprietary Skyfall planner model is **not** a requirement. A provider-agnostic model boundary is required; the Windows release must designate and prove a local model profile that meets the acceptance gates. | Accepted |
| D-04 | The first Windows slice is text-first and local-first: task entry, local text+vision model profile, screen capture, UI Automation, Background acting, Dry-run, confirmation, emergency stop, consent, local sessions/history, model management and a minimal native UI. | Accepted |
| D-05 | MVP modes are **Dry-run (default)** and **Background**. Drive and Guide are post-MVP. | Accepted |
| D-06 | Voice input/output, MCP, OCR, routines/memory, tray/overlay companion, automatic updates and optional hosted providers are post-MVP. | Accepted |
| D-07 | Privacy and safety are product requirements, not model behaviour: explicit consent, password-field protection, typed-text scrubbing, confirmation and an independent policy layer are required even when the selected model behaves differently. | Accepted |
| D-08 | The exact local model profile and inference engine are compared and proven through T-004/T-008; no model or engine is called selected/supported until the designated profile passes the acceptance gates below. | T-004 comparison complete in `INV-002`; T-008 owns proof/evidence; final designation remains a separate owner decision |
| D-09 | The primary development target is Windows 11 x64 with an RTX 5080 16 GB VRAM; CPU fallback and minimum hardware classes must be measured, not assumed. | Accepted target; limits owned by T-008/T-015 (T-005 sets operation deadlines/readiness only) |
| D-10 | The reference Freefall repository is the source of candidate behaviour. Conflicts are resolved in target requirements and tests, not by copying the largest implementation. | Accepted |

## First Windows slice (MVP)

The first usable Windows release must let a user:

1. Install and launch a native Windows 11 application.
2. Read a short onboarding/consent notice and explicitly agree before any screen frame is captured or sent.
3. Select, import or install a supported local model profile, see its local status and receive useful errors when it cannot load.
4. Enter a text task and let the Rust application assemble context, call the local model, stream a plan and execute validated commands.
5. Capture the permitted screen and read the permitted app's UI Automation elements.
6. Run in Dry-run by default, or explicitly choose Background acting on a bound app without moving the user's pointer.
7. Ask before sending, deleting, paying, entering credentials or closing something that may lose work; stop and release held input on Escape twice.
8. Keep sessions, task history, configuration and logs locally, with typed values scrubbed from logs.
9. See status, confirmation and stop controls in a minimal native Windows UI.

The MVP does not claim full Freefall parity. Deferred capabilities are listed below; none may be silently presented as implemented.

## Required outcomes and traceability

| ID | Requirement | Slice | Evidence label | Source evidence / investigation | Acceptance test / owner |
|---|---|---|---|---|---|
| PR-001 | Native Windows 11 x64 distributable application. | MVP | Required product outcome; reference Freefall has Windows preview only | `docs/inventory/functional-reconciliation.md`; `docs/investigations/INV-003-windows-automation.md`; `INV-004-ui-and-packaging.md` | T-005/T-006/T-014/T-015; clean Windows 11 install and launch |
| PR-002 | Skyfall-owned application logic and orchestration implemented in Rust. | MVP | Required product outcome | `docs/inventory/functional-reconciliation.md` C-01; `INV-005-inventory-gaps.md` G-03; `docs/architecture/rust-workspace-contracts.md` | T-007/T-009/T-011; no Python/Swift logic in the shipped runtime |
| PR-003 | Python and Swift are not runtime dependencies. | MVP | Required product outcome; reference currently bundles Python | `clients/windows/src/brain.rs`; `clients/windows/packaging/build-msi.ps1`; `INV-001-local-model.md`; `docs/architecture/rust-workspace-contracts.md` | T-008/T-014/T-015; dependency and clean-machine audit |
| PR-004 | Free, open-source distribution with no required paid remote AI service for the core workflow. | MVP | Required product outcome | `pyproject.toml` MIT; `clients/Cargo.toml` MIT; `INV-001-local-model.md` speech-model provenance | T-004/T-014/T-015; licence inventory and offline core workflow |
| PR-005 | Provider-agnostic model boundary; no requirement to recover an original proprietary model. | MVP | Accepted product decision D-03 | `docs/inventory/original-implementations.md`; `INV-001-local-model.md`; `INV-002-inference-engine.md` | T-004/T-007; adapter contract and designated local profile |
| PR-006 | A designated local model profile is available and proven on the target Windows machine. | MVP | Required release gate; exact profile open | `INV-001-local-model.md`; `INV-002-inference-engine.md`; D-03/D-08 | T-004/T-008; pinned files, hashes, load and task-quality evidence |
| PR-007 | Local model files can be discovered, imported/installed, validated, loaded, unloaded, updated and reported. | MVP | Required; reference has only speech-model management | `src/freefall/audio/local_speech.py`; `docs/inventory/functional-reconciliation.md` model management row | T-008/T-012; model-manager fixtures and error cases |
| PR-008 | Local text and vision inference sufficient for screen understanding and command planning. | MVP | Required; exact model/engine open | `INV-001-local-model.md`; `INV-002-inference-engine.md`; D-08 | T-004/T-008/T-011; text and vision task fixtures |
| PR-009 | Streaming generation, context limits, structured output, tool calls and cancellation. | MVP | Required; reference has provider-side equivalents | `docs/inventory/functional-reconciliation.md` planner/provider rows; `INV-002-inference-engine.md`; `docs/architecture/rust-workspace-contracts.md` | T-007/T-008; contract fixtures, cancellation and malformed-output tests |
| PR-010 | Core agent workflow operates with network disabled and reports whether inference is local. | MVP | Required; reference has policy/visibility but no deny-network proof | `INV-001-local-model.md`; `INV-005-inventory-gaps.md` G-17; `docs/quality/testing-strategy.md` | T-008/T-011/T-015; offline run and diagnostics evidence |
| PR-011 | Windows screen capture with explicit scope, display/window identity and failure reporting. | MVP | Reference has WGC candidate in Rust Windows client | `docs/inventory/functional-reconciliation.md` capture row; `clients/windows/src/win/capture.rs`; `INV-003-windows-automation.md` | T-005/T-010; full-screen and Private-mode fixture tests |
| PR-012 | Windows UI Automation reader limited to the permitted target app, with stale-element and protected-field handling. | MVP | Reference has UIA candidate and privacy tests | `docs/inventory/functional-reconciliation.md` accessibility row; `clients/windows/src/win/ax.rs`; `INV-003-windows-automation.md` | T-005/T-010; UIA fixture matrix and fail-closed tests |
| PR-013 | Background input via UIA/window messages without moving the pointer; held input is released on stop/failure. | MVP | Reference Rust client has UIA/message backend and e2e tests | `docs/inventory/functional-reconciliation.md` background input row; `clients/windows/src/win/input.rs`; `INV-003-windows-automation.md` | T-005/T-009/T-010; fixture app tests and release checks |
| PR-014 | Dry-run default and Background mode in MVP; Drive and Guide are explicitly post-MVP. | MVP | Product decision D-05; reference has four modes | `docs/inventory/functional-reconciliation.md` C-02/C-03; D-05 | T-005/T-009/T-012; mode gate tests |
| PR-015 | Explicit user consent before the first screen frame or egress; disclose local versus remote recipients. | MVP | Reference has consent and disclosure paths | `docs/inventory/functional-reconciliation.md` consent row; `clients/core/src/consent.rs`; `INV-005-inventory-gaps.md` G-17 | T-005/T-012/T-015; no-frame-before-consent tests |
| PR-016 | Independent safety policy: deny rules, risk checks, confirmation with deny-by-default timeout and no model bypass. | MVP | Reference Python gate is the safety reference | `docs/inventory/functional-reconciliation.md` safety row; `clients/brain/gate`; `docs/quality/testing-strategy.md` | T-009/T-010/T-015; adversarial policy fixtures |
| PR-017 | Escape twice stops work within one second, cancels queued actions and releases held input. | MVP | Reference has kill switch and input arbiter; elevated/secure-desktop hook limits recorded in `INV-003` L-01/L-02 | `docs/inventory/functional-reconciliation.md` emergency row; `clients/core/src/safety.rs`; `INV-003-windows-automation.md` | T-005/T-009/T-010; emergency-stop tests on normal-integrity desktop; degradation warning for elevated foreground |
| PR-018 | Password and sensitive fields are never read as values; password-manager windows and sensitive surfaces are masked; typed text is scrubbed from logs. | MVP | Reference Swift has strongest frame masking; Python/Rust gaps recorded | `docs/inventory/functional-reconciliation.md` C-04; `app/Sources/FreefallClient/SecureFieldMask.swift`; `INV-005-inventory-gaps.md` G-05 | T-005/T-010/T-015; privacy fixtures and fail-closed hold tests |
| PR-019 | Sessions, task history, configuration and diagnostics persist locally; no cloud sync is required. | MVP | Reference has local history/config; schema needs design | `docs/inventory/functional-reconciliation.md` sessions row; `src/freefall/tasks/__init__.py`; `app/Sources/FreefallApp/AppState.swift` TaskBook/HistoryStore | T-007/T-012; persistence and recovery tests |
| PR-020 | Minimal native Windows UI for task entry, status, confirmation, stop, consent and model status. | MVP | New Windows shell; T-006 selects egui/eframe with AccessKit (ADR-004) | `docs/inventory/functional-reconciliation.md` C-14; `docs/investigations/INV-004-ui-and-packaging.md`; `docs/architecture/decisions/ADR-004-ui-and-packaging.md` | T-006/T-012; usable window, keyboard/AccessKit and T-012 proof gates |
| PR-021 | Local structured diagnostics with secret/typed-text redaction; no telemetry by default. | MVP | Reference has local logs and redaction | `docs/inventory/functional-reconciliation.md` diagnostics row; `src/freefall/redact.py`; `src/freefall/typed_text.py`; `INV-005-inventory-gaps.md` G-17 | T-007/T-012/T-015; redaction and local-only tests |
| PR-022 | Reproducible Windows installer/uninstaller with an explicit runtime inventory. | MVP | Reference Windows MSI bundles Python; T-006 selects pinned Inno Setup per-user installer (ADR-004) | `docs/inventory/functional-reconciliation.md` packaging row; `clients/windows/packaging/build-msi.ps1`; `docs/investigations/INV-004-ui-and-packaging.md` | T-006/T-014/T-015; clean-machine packaging and T-014 proof gates |
| PR-023 | Optional hosted model providers can be added without changing agent/policy architecture; they require explicit configuration and consent. | Post-MVP | Reference has many provider adapters | `docs/inventory/functional-reconciliation.md` provider row; `src/freefall/providers/__init__.py`; D-06 | T-004/T-007/T-012; adapter and consent tests |
| PR-024 | Voice input/output, including local speech models, is added without changing core agent contracts. | Post-MVP | Reference Python/Swift voice exists | `docs/inventory/functional-reconciliation.md` voice rows; `INV-005-inventory-gaps.md` G-10; D-06 | T-013; voice plan after MVP |
| PR-025 | MCP/developer tool access and routines/memory are added through the same policy and consent boundaries. | Post-MVP | Reference Python has MCP and routines/memory | `docs/inventory/functional-reconciliation.md` MCP/memory rows; `INV-005-inventory-gaps.md` G-11/G-12; D-06 | Backlog; expand before implementation |
| PR-026 | OCR is added only if model vision cannot meet the verified task suite; no OCR engine is assumed. | Post-MVP | No OCR implementation found in reference | `docs/inventory/functional-reconciliation.md` OCR row; `INV-005-inventory-gaps.md` G-15; D-06 | Investigate after T-008; do not add by default |

## Deferred scope and non-goals

- **Drive mode** (real pointer movement) and **Guide/overlay drawing** are post-MVP. MVP Background acting must not be described as Drive.
- **Voice** (push-to-talk, local speech-to-text, spoken replies, Live voice) is post-MVP.
- **Tray/companion overlay and rich onboarding** are post-MVP beyond the minimal native UI needed for consent, model setup and task control.
- **MCP, routines, memory, per-app notes and OCR** are post-MVP.
- **Automatic updates and signed release automation** are post-MVP; the MVP must still be installable and removable.
- **Cross-platform parity** is not an MVP requirement; the product is Windows-native.

## Model strategy and acceptance gates

The product is provider-agnostic but the first Windows release is **local-first**. It does not require recovery of an original proprietary model. The release must designate a local model profile (model files + inference engine + settings) that passes all of the following on a clean Windows machine:

1. The selected engine runs locally and loads the designated model profile from pinned local files.
2. The model supports text and the vision input required by the screen task suite.
3. The model produces useful, repeatable outputs for the verified Skyfall task suite (planning, command lines/tools, structured output, recovery, vision grounding and safety).
4. Rust orchestration invokes it without Python, Swift or a paid remote AI service.
5. The full core agent workflow completes safe fixture tasks with network disabled.
6. Model hashes, provenance, licence, runtime, hardware and resource limits are recorded.
7. A CPU fallback is reported honestly; it is not assumed adequate until measured.

A generic model can be used for engine bring-up and must be labelled as such. Passing engine smoke tests is not model acceptance; model loading is not task quality; task quality is not local-only proof. See `docs/investigations/INV-001-local-model.md` and `docs/quality/testing-strategy.md`.

## Resolved product decisions

- **Product identity:** free, open-source, Windows-native alternative to OpenAI Skydive, based on Freefall. No original model recovery requirement.
- **Modes:** Dry-run default and Background in MVP; Drive and Guide deferred.
- **Privacy:** explicit consent before capture/egress; no password values; password-manager and sensitive-surface masking; typed-text scrubbing; local logs; no telemetry by default.
- **Safety:** independent policy layer; confirmation and deny rules; Escape twice emergency stop; release held input.
- **Windows capabilities:** T-005 fixes sealed policy permits and testable contracts for window/process identity, capture, UI Automation, Background input, privacy filtering and fail-closed frame holds, emergency stop and readiness in `docs/investigations/INV-003-windows-automation.md`. Browser/custom-surface privacy verification, performance/hardware limits and implementation remain T-010/T-008/T-015.
- **Local inference candidates:** T-004 compares llama.cpp, mistral.rs, ONNX Runtime GenAI, Candle, TensorRT-LLM and external reference servers, and records candidate profiles P-01–P-06, preferred experiment order, measurements and unresolved risks in `docs/investigations/INV-002-inference-engine.md`. No engine, model format or model profile is selected; T-008 must execute the proof experiments and produce decision-ready evidence, and final designation remains a separate owner decision.
- **Rust workspace contracts:** T-007 accepts the greenfield workspace boundaries, dependency DAG, sealed policy permits, engine-neutral inference contract with local-only observability/cancellation, tool/action lifecycle, local persistence/redaction boundary and deterministic test seams in `docs/architecture/rust-workspace-contracts.md` and ADRs 001/002/003/005/006. No workspace files or application code are created by T-007.
- **Sessions:** local tasks, history, configuration and diagnostics; no cloud sync required.
- **UI:** minimal native Windows UI is MVP; T-006 selects egui/eframe with AccessKit for the MVP window (ADR-004) and defers tray/overlay/rich onboarding post-MVP. T-012 accessibility/IME/renderer proof gates remain blocking before UI implementation acceptance.
- **Packaging:** T-006 selects a pinned Inno Setup x64 per-user installer with static CRT and explicit runtime inventory (ADR-004); T-014 must add the T-008 engine runtime inventory and prove clean-machine install/uninstall/signing. Automatic updates and signing automation are post-MVP.
- **Voice:** post-MVP.
- **MCP/OCR/routines/memory:** post-MVP.
- **Hardware:** Windows 11 x64; RTX 5080 16 GB development target; CPU fallback to be measured.

## Unresolved decisions

| ID | Decision still open | Owner | Blocking? |
|---|---|---|---|
| U-01 | Exact local model profile and inference engine | T-008 proof/evidence (T-004 comparison complete in INV-002; no engine/profile selected until proof gates pass; final designation remains a separate owner decision) | Blocks inference proof/designation and agent implementation |
| U-02 | Minimum Windows hardware/GPU classes and CPU fallback target | T-008/T-015 (T-005 fixes operation deadlines and readiness reporting only) | Blocks performance acceptance |
| U-04 | Complete confirmation/deny rule catalogue for Windows | T-009 (policy boundary, verdict ordering and deny-by-default fixed by T-005/INV-003) | Blocks policy rule implementation |
| U-05 | Verification of privacy masking on browser/WebView2/Electron/custom surfaces and release wording | T-010/T-015 (focused fail-closed, bounded scan, secure-field masking, password-manager blackout and hold contract fixed by T-005/INV-003) | Blocks privacy parity claim for those surfaces |
| U-06 | Whether hosted providers enter the first public release after MVP | Product decision (T-004 comparison complete; optional hosted providers remain consent-gated) | Does not block MVP |
| U-07 | OCR need after vision task evidence | Post-MVP investigation | Does not block MVP |
| U-08 | Update signing, rollback and distribution channel | T-014/T-015 (T-006 selects Inno Setup MVP installer; signing/updater design remains) | Blocks release distribution, not MVP core |

## Functional references

The candidate inventory is in `docs/inventory/functional-reconciliation.md`. The original implementation inventory, conflicts, investigation records, architecture, testing strategy and risks remain the evidence trail. `docs/investigations/INV-002-inference-engine.md` is the T-004 engine/candidate-profile comparison and measurement plan; `docs/investigations/INV-003-windows-automation.md` is the normative Windows capability/contract record required by T-005; `docs/investigations/INV-004-ui-and-packaging.md` and `docs/architecture/decisions/ADR-004-ui-and-packaging.md` record the T-006 UI/packaging selection and proof gates; `docs/architecture/rust-workspace-contracts.md` and `docs/architecture/decisions/` are the accepted T-007 workspace/interface contracts. Requirements above take precedence where the older Skyfall-specific assumption (mandatory recovery of an original proprietary model) conflicts with them.
