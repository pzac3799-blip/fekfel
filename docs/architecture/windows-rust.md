# Proposed Windows/Rust architecture

This is a proposal, not an implementation. Decisions with material uncertainty are tracked in `docs/architecture/decisions/` and the investigation index.

## Principles

- Rust owns product logic, orchestration, safety, persistence, protocol and diagnostics.
- OS, GPU and inference libraries are isolated behind narrow interfaces.
- Local inference is the default core path and is observable as local.
- UI, capture, automation and input are separate capabilities with explicit permissions and policy checks.
- Every model and backend can be replaced through a versioned interface without changing agent policy.

## Target components

1. `skyfall-domain`: typed requests, plans, commands, sessions, model metadata and outcomes.
2. `skyfall-policy`: consent, privacy filtering, risk classification, confirmation and emergency stop.
3. `skyfall-agent`: turn orchestration, context assembly, streaming parser, tool dispatch and verification.
4. `skyfall-inference`: local model catalog, storage, validation, engine adapter, text/vision streaming and resource accounting.
5. `skyfall-windows`: Windows Graphics Capture, UI Automation, OCR integration, input injection, audio and window identity.
6. `skyfall-storage`: SQLite or an equivalent local store for sessions/configuration, with OS secret storage for credentials.
7. `skyfall-ui`: Windows shell, tray, overlay, onboarding and diagnostics. UI technology remains an investigation choice.
8. `skyfall-cli`: safe diagnostics, model management, fixture runs and exportable reports.
9. `skyfall-packaging`: reproducible installer, signed binaries, runtime redistributables and update metadata.

The first implementation workspace should be created only after the foundation milestone and T-001/T-002 have been accepted.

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
| UI | Native WinUI 3 through Rust interop, or a Rust-native Windows toolkit | WebView2/Tauri, egui, Iced | Unknown; choose after UI prototype investigation |
| Screen capture | Windows Graphics Capture | Desktop Duplication, DXGI | Existing client candidate; benchmark and privacy test |
| UI Automation | Windows UI Automation COM APIs | accessibility fallback, image grounding | Candidate; verify control patterns and threading |
| Input | policy-gated `SendInput` plus target-window messaging where safe | raw HID, PowerShell automation | Candidate; security review required |
| OCR | Windows OCR or local OCR engine | model vision only, Tesseract | Unknown; compare accuracy and redistribution |
| Inference | adapter over a proven local engine, initially tested with a generic model | llama.cpp, ONNX Runtime, TensorRT-LLM, Candle | No choice until model architecture is known |
| Model format | format supported by designated model and chosen engine | GGUF, ONNX, SafeTensors | Unknown |
| GPU | CUDA/TensorRT where verified, CPU fallback | DirectML, Vulkan, CPU only | Capability matrix required; RTX 5080 is a test target |
| Audio | Windows WASAPI via Rust bindings | CPAL, native media APIs | Investigate latency and packaging |
| Storage | SQLite plus Windows credential APIs | files + DPAPI, sled | Choose with threat model |
| Logging | structured local logs with redaction | tracing + ETW | Rust `tracing` candidate |
| Packaging | signed MSI or MSIX with offline runtime inventory | WiX, Inno Setup | Evaluate enterprise and update needs |

## Model and inference architecture

The model identity is a first-class artifact with immutable metadata: architecture, tokenizer, files, hashes, license, expected context, vision inputs, quantisation, engine compatibility and provenance. The model manager validates all files before loading and reports local device, backend, VRAM estimate and fallback reason.

The inference adapter exposes `load`, `unload`, `generate_text`, `generate_multimodal`, cancellation, streaming events and resource status. It must not expose provider-specific prompt or tool semantics to the rest of the application.

The 16 GB RTX 5080 target requires measured VRAM budgets, quantisation options, context limits and contention policy. CPU fallback is useful for diagnostics but cannot be assumed adequate for the agent until task accuracy and latency are measured.

## Security boundaries

Treat screen pixels, UI labels, model output and tool arguments as untrusted. Enforce allowlists, confirmation, protected-field redaction, cancellation and local-only mode at the policy boundary. Network access for core inference must be denyable and testable.

## Open architectural questions

See `docs/investigations/INV-001-local-model.md`, `INV-002-inference-engine.md`, `INV-003-windows-automation.md`, `INV-004-ui-and-packaging.md` and the risk register. No unresolved item may be hidden by selecting a convenient default.
