# ADR-002 — Local inference engine and adapter boundary

- Status: Proposed (adapter boundary accepted by T-007; no engine or model profile selected)
- Date: T-007 contract pass (repository working tree; see `STATUS.md`)
- Decision owner: Architecture / T-004, T-007, T-008

## Context and constraints

T-004 (`docs/investigations/INV-002-inference-engine.md`) compared llama.cpp, mistral.rs, ONNX Runtime GenAI, Candle, TensorRT-LLM and external reference servers, and named an experiment order without selecting an engine. T-002 requires a local-first, provider-agnostic model boundary, text+vision execution, streaming, structured output/tool calls, cancellation, local-only work with network disabled, 16 GB RTX 5080 fit and a measured CPU fallback. Python/Swift are not runtime dependencies.

## Options considered

1. Select an engine now from documentation and bake its types into the workspace.
2. Define an engine-neutral `InferencePort` boundary now; defer engine/profile selection to the isolated T-008 proof against `INV-002` measurements.
3. Keep inference behind the existing local HTTP server baseline (Ollama/vLLM).

## Decision

Option 2 for T-007. `skyfall-inference` implements an engine-neutral `InferencePort` (load/unload/generate/status/shutdown) with:

- pinned `ModelProfile` metadata, file/hash validation and local model management;
- and provider-neutral generation request/events with streaming, structured output/tool proposals and `CancelToken` checkpoints;
- explicit `LocalOnlyPolicy` / `LocalInferenceLocation` observability and engine/model/backend/resource reporting;
- engine-specific crates/FFI/types confined to `skyfall-inference`, never leaking into domain/policy/agent/UI;
- inference returns proposals only and never executes OS actions.

Engine and designated profile selection remain **unselected** until T-008 executes the `INV-002` experiment order/measurement matrix and proves a profile through the `INV-001` acceptance gates. Update this ADR to Accepted (or create a successor) with the chosen engine/profile only after that evidence exists.

## Trade-offs and rejected alternatives

- Selecting an engine now would violate the T-004 gate and risk compatibility assumptions; rejected.
- An external local server as the production engine would add runtime dependency and complicate cancellation/local-only proof; retained only as a reference baseline.
- A pure Rust engine (for example mistral.rs) is not chosen here even though it has a short integration path; its Windows/CUDA proof and task quality remain T-008 work.

## Evidence and checks

`docs/investigations/INV-002-inference-engine.md` (engine comparison, candidate profiles P-01–P-06, experiment order, M-01–M-13, unresolved risks), `docs/investigations/INV-001-local-model.md` (acceptance gates), and `docs/architecture/rust-workspace-contracts.md` section 6.

## Consequences

- T-007/T-009 can define interfaces without engine lock-in.
- T-008 owns engine smoke, profile compatibility, task quality, VRAM/CPU and offline evidence; no model/profile may be labelled supported before its gates pass.
- Risk: engine-specific features may expose a needed contract addition; changes must go through a contract revision and ADR update rather than leaking engine types.

## Follow-up tasks and risks

T-008 (proof harness/measurements), T-011 (agent loop), T-014 (packaging/licence audit). Risks T004-R01–T004-R12 and R-003/R-005/R-012/R-013 remain until measured.
