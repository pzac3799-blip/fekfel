# Proposed Windows/Rust architecture

This is an architecture proposal, not an implementation. T-007 accepted the workspace boundaries and interface contract in `docs/architecture/rust-workspace-contracts.md` and ADR-001/003/005/006; inference engine, UI technology and packaging choices remain open investigations. Decisions with material uncertainty are tracked in `docs/architecture/decisions/` and the investigation index.

## Principles

- Rust owns product logic, orchestration, safety, persistence, protocol and diagnostics.
- OS, GPU and inference libraries are isolated behind narrow interfaces.
- Local inference is the default core path and is observable as local.
- UI, capture, automation and input are separate capabilities with explicit permissions and policy checks.
- Every model and backend can be replaced through a versioned interface without changing agent policy.

## Target components

The greenfield workspace lives under `skyfall/` (see the accepted contract in `docs/architecture/rust-workspace-contracts.md`); the reference trees under `src/`, `app/`, `clients/`, `protocol/` and `tests/` are not the target workspace.

1. `skyfall-domain`: pure typed requests, plans, commands, sessions, model metadata, tool/event/error types and cancellation primitives.
2. `skyfall-policy`: pure consent, privacy filtering, risk classification, confirmation, emergency stop and sealed capability permits.
3. `skyfall-ports`: port traits only, connecting policy/domain to adapters and the agent without implementations.
4. `skyfall-agent`: turn orchestration, context assembly, streaming parser, policy-gated tool dispatch and verification.
5. `skyfall-inference`: local model catalog, storage/validation, engine adapter, text/vision streaming, cancellation and resource accounting.
6. `skyfall-windows`: Windows Graphics Capture, UI Automation, OCR integration seam, input injection, input monitor, readiness and window identity implementing `INV-003` contracts.
7. `skyfall-storage`: local durable store for sessions/configuration/history/diagnostics and an opaque credential-store boundary.
8. `skyfall-app`: sole composition root, adapter wiring, application façade, event fan-out, storage/diagnostics orchestration and lifecycle.
9. `skyfall-ui`: minimal native Windows shell using egui/eframe with AccessKit (ADR-004); depends only on `skyfall-app` and `skyfall-domain`; tray/overlay/rich onboarding are post-MVP.
10. `skyfall-cli`: safe diagnostics, model management, fixture runs and exportable reports through the app façade.
11. `skyfall-testkit`: dev-only deterministic fakes/fixture builders; never a production dependency.

`skyfall/packaging/` is the installer/update metadata pipeline (`skyfall-packaging` component), not a runtime crate; T-006 selects pinned Inno Setup per-user x64 packaging with T-014 proof gates (ADR-004). T-004 and T-005 are complete; T-006 and T-007 workspace/UI contracts are accepted. Windows capability contracts are fixed in `docs/investigations/INV-003-windows-automation.md`; inference candidate/experiment comparison is in `docs/investigations/INV-002-inference-engine.md` and no engine is selected until T-008 proves a designated profile. Windows adapters accept sealed policy permits and cannot bypass `skyfall-policy`. The workspace is not scaffolded by T-007; implementation/scaffolding begins in later tasks following this contract.

## Boundaries

- Inference returns typed tokens/events; it does not execute OS actions.
- Agent orchestration proposes tool calls; policy approves, transforms or denies them.
- Windows backends accept validated commands and return structured observations.
- UI subscribes to state events; it cannot bypass policy.
- Storage never logs raw typed secrets or model prompts containing protected content.

## Technology evaluation

| Concern | Preferred direction | Alternatives to investigate | Decision status |
|---|---|---|---|
| Windows API | `windows-rs` | C ABI wrappers, Win32 bindings | Existing Rust evidence; verify UIA and capture coverage |
| UI | egui/eframe with AccessKit (selected by T-006/ADR-004) | WinUI 3 interop, WebView2/Tauri, Iced | Selected for MVP; T-012 Accessibility/IME/renderer/WDA proof gates are blocking; fallback Tauri/WinUI requires ADR amendment |
| Screen capture | Windows Graphics Capture | Desktop Duplication, DXGI | Contract fixed in `INV-003` (T-005); benchmark and privacy fixture evidence T-010 |
| UI Automation | Windows UI Automation COM APIs | accessibility fallback, image grounding | Contract fixed in `INV-003`; browser/Electron coverage and app fixture matrix T-010 |
| Input | policy-gated target-window messaging + UI Automation in MVP; `SendInput` deferred to post-MVP Drive | raw HID, PowerShell automation | Background contract fixed in `INV-003`; Drive deferred, security review remains |
| OCR | Windows OCR or local OCR engine | model vision only, Tesseract | Deferred post-MVP seam; no choice in T-005; investigate after T-008 |
| Inference | adapter over a proven local engine, selected and tested against a designated local model profile | llama.cpp, mistral.rs, ONNX Runtime GenAI, Candle, TensorRT-LLM | T-004 comparison in `INV-002` names experiment order; no engine selected until T-008 profile proof |
| Model format | format supported by the designated local model profile and chosen engine | GGUF, ONNX, SafeTensors | T-004 compares candidates; no format selected until T-008 proof |
| GPU | CUDA/TensorRT where verified, CPU fallback | DirectML, Vulkan, CPU only | T-004 records candidate paths; T-008 capability/VRAM matrix on RTX 5080 and CPU required |
| Audio | Windows WASAPI via Rust bindings | CPAL, native media APIs | Investigate latency and packaging |
| Storage | SQLite plus Windows credential APIs | files + DPAPI, sled | Choose with threat model |
| Logging | structured local logs with redaction | tracing + ETW | Rust `tracing` candidate |
| Packaging | pinned Inno Setup x64 per-user installer with static CRT and explicit runtime inventory (T-006/ADR-004) | WiX MSI, MSIX, NSIS | Selected for MVP; T-014 clean-machine/runtime/signing proof gates are blocking |

## Model and inference architecture

The model-profile identity is a first-class artifact with immutable metadata: architecture, tokenizer, files, hashes, licence, expected context, vision inputs, quantisation, engine compatibility and provenance. The model manager validates all files before loading and reports local device, backend, VRAM estimate and fallback reason. T-007 fixes the engine-neutral `InferencePort` contract, local-only observability and cancellation in `docs/architecture/rust-workspace-contracts.md`; no engine is selected until T-008.

The inference adapter exposes `load`, `unload`, `generate_text`, `generate_multimodal`, cancellation, streaming events and resource status. It must not expose provider-specific prompt or tool semantics to the rest of the application.

The 16 GB RTX 5080 target requires measured VRAM budgets, quantisation options, context limits and contention policy. CPU fallback is useful for diagnostics but cannot be assumed adequate for the agent until task accuracy and latency are measured.

## Security boundaries

Treat screen pixels, UI labels, model output and tool arguments as untrusted. Enforce allowlists, confirmation, protected-field redaction, cancellation and local-only mode at the policy boundary. Network access for core inference must be denyable and testable.

## Open architectural questions

See `docs/investigations/INV-001-local-model.md`, `INV-002-inference-engine.md`, `INV-003-windows-automation.md`, `INV-004-ui-and-packaging.md` and the risk register. No unresolved item may be hidden by selecting a convenient default.
