# INV-002 — Local inference engine comparison

Status: COMPLETE — T-004 decision-ready comparison. No inference engine, model format or local model profile is selected by this record; T-008 owns the proof-harness experiments and evidence against the acceptance gates in `INV-001-local-model.md` and `docs/quality/testing-strategy.md`, and final designation remains a separate owner decision after that evidence is reviewed.

This investigation is static. Repository facts are **Verified** from checked-in source/config; official engine and model documentation read during T-004 is **Observed (external documentation, not executed)**; runtime behavior on Windows 11 with an RTX 5080 is **Unknown** until T-008 runs the proof harness. No dependency was added, no production inference layer was implemented, no model was downloaded, loaded or executed, and no latency/VRAM figure below is a measurement.

## 1. Scope and authoritative constraints

Inputs: `docs/requirements/product-requirements.md` (T-002), `docs/investigations/INV-001-local-model.md` (T-003), `docs/architecture/windows-rust.md`, `docs/quality/testing-strategy.md` and repository evidence at baseline `c6c9dc3`.

The selected engine and designated local model profile must satisfy the accepted product gates:

- Native Windows 11 x64 application; application logic and orchestration in Rust; Python and Swift are not runtime dependencies.
- Local inference from pinned local files on the development target (RTX 5080, 16 GB VRAM) with a measured CPU fallback; no paid remote AI service and no required remote endpoint for the core workflow.
- Text and screen-vision input, streaming generation, context limits, structured output/tool calls, recovery from malformed/refused actions, cancellation, unload/reload and explicit errors.
- Offline core workflow, honest local/remote reporting, local-only diagnostics, model file validation, licence/provenance recording and clean-machine packaging.
- No requirement to recover an original proprietary Skyfall model. Existing local references are clues, not a designated profile.

T-004 separates these questions:

1. **Engine proof** — can an engine run locally in Rust on Windows/NVIDIA/CPU with the required inference contract? (T-008 Gate 1/2)
2. **Profile compatibility** — does a specific pinned model profile (files + format/quantisation + engine settings) load and support text+vision? (T-008 Gate 0/1)
3. **Task quality and safety** — does that profile meet the Skyfall task suite? (T-008 Gate 3)
4. **Local-only, resources and packaging** — offline, 16 GB VRAM/CPU fallback and clean-machine distribution? (T-008/T-015 Gate 4/5)
5. **Designation** — only after all relevant gates pass is an engine/profile called selected. A generic model run is engine evidence only.

## 2. Evaluation criteria

Hard feasibility gates (any failure disqualifies an engine as the MVP primary unless explicitly resolved):

1. Loads local text+vision model files on Windows 11 x64 from Rust orchestration without a Python or Swift process at runtime.
2. Supports NVIDIA CUDA acceleration on the target RTX 5080 and a CPU path; no OOM or missing-runtime failure is hidden.
3. Supports streaming output, cancellation and unload/reload through an interface Rust can own and observe.
4. Operates with networking disabled and does not require a remote service or hidden telemetry path.
5. Licence and redistribution terms permit the intended free/open-source distribution; all native libraries, model licences and notices are recorded.
6. Model formats and architectures for the candidate profiles are supported with evidence, not assumed from an OpenAI-compatible API.

Comparative criteria:

- Text+vision quality and tool/structured-output support on the Skyfall task suite.
- 16 GB VRAM behaviour: weights, vision projector, KV cache at defined context/image sizes, compute buffers and remaining headroom; CPU fallback quality/latency.
- Rust integration cost: official Rust API, C API/FFI, server protocol, build system, static/dynamic library packaging, CUDA runtime/DLL inventory and maintenance burden.
- Startup/load/unload latency, first-token latency, decode throughput, cancellation latency and diagnostic observability.
- Project maturity, Windows-specific coverage, release cadence, binary size and long-term maintenance risk.

## 3. Engine comparison

Evidence labels: **Verified (repo)** = checked-in source/config here; **Observed (docs)** = official external documentation read for T-004 but not executed here; **Unknown** = no tested evidence. Every entry still needs Windows/RTX 5080 execution proof in T-008.

| Engine | Integration and Rust path | Windows / NVIDIA / CPU | Formats, vision and inference features | Licence (preliminary) | T-004 disposition and order |
|---|---|---|---|---|---|
| **llama.cpp** (`ggml-org/llama.cpp`) | C/C++ `llama` library with C-style `llama.h`; `libmtmd` multimodal subsystem; optional `llama-server`. Rust uses FFI/community bindings or a bundled local server. No dependency or binding exists in the repo yet. | **Observed (docs):** Windows x86/x64/arm64 builds documented with MSVC or Clang; CUDA build via `GGML_CUDA`; CPU backend built alongside CUDA; GPU layers/device selection, Flash Attention and KV cache options. Runtime on RTX 5080 is **Unknown**. | **Observed (docs):** GGUF; multimodal image/audio/video through `libmtmd` is documented as experimental; pre-quantised vision list includes Gemma 3 4B/12B/27B, Qwen2.5-VL 3B/7B/32B/72B, SmolVLM2 and others. **Qwen3-VL is not listed in the fetched multimodal doc** (must verify in T-008). Server documents schema-constrained JSON, function calling/tool use for ~any model, OpenAI-compatible chat/responses, offline flag, continuous batching, multimodal API. Streaming over server is standard; cancellation semantics are **Unknown** until tested. | MIT (engine); bundled third-party components have their own licences recorded in the README. Model licences are separate. | **Order 1 (primary engine proof).** Mature MIT C/C++ engine with documented Windows/CUDA build and broad GGUF VLM list. Risks: FFI/binary packaging, experimental multimodal, Qwen3-VL support Unknown. |
| **mistral.rs** | Rust-native inference engine built on Candle; high-level `mistralrs` Rust SDK and optional server binary. This avoids writing a separate FFI layer and is the shortest pure-Rust integration path. | **Observed (docs):** Windows installer documented; CUDA source builds documented; CPU/CUDA backends; continuous batching, paged attention, prefix caching (including multimodal); exact RTX 5080 behaviour **Unknown**. | **Observed (docs):** text, image, video and audio models; explicit supported-model list includes `Qwen/Qwen3-VL-4B-Instruct` (`Qwen3VLForConditionalGeneration`), `Qwen/Qwen2.5-VL-7B-Instruct`, Gemma 3 12B and Gemma 4; GGUF loading and ISQ/UQFF quantisation; tool calling with grammar enforcement/strict schema; OpenAI-compatible and Anthropic-compatible endpoints. Some runtime features (agent loop, code execution, MCP) are outside Skyfall's needs and must not bypass Skyfall policy. Cancellation/unload/error semantics **Unknown** until tested. | MIT (repository `LICENSE`). | **Order 2 (Rust-native alternative).** Explicit Qwen3-VL-4B family support and a Rust SDK without a separate FFI layer, but younger project, fast-moving API/feature surface and unproven Windows/CUDA packaging on the target. |
| **ONNX Runtime GenAI** (`microsoft/onnxruntime-genai`) | C/C++ library; official API list is Python, C#, C/C++, Java (to be built from source for Java); no official Rust API is listed. Rust would call the C API/FFI or pair with raw ONNX Runtime. API is marked **preview**. | **Observed (docs):** Linux/Windows/macOS x64/arm64 supported; hardware acceleration CPU/CUDA/DirectML/NvTensorRtRtx/OpenVINO/QNN/WebGPU; install docs list CPU/CUDA/DirectML packages (Python/NuGet) and require separate ONNX Runtime binaries from v0.4.0. RTX 5080/CUDA and Rust FFI linkage are **Unknown**. | **Observed (docs):** ONNX models; support matrix lists language+vision for Qwen, Phi, LLaVA-style and Gemma families, with general "Multi-modal models" under development; generated loop includes KV cache, search/sampling, chat templates and structured output/tool calling; README warns usage telemetry may be collected and must be disabled/verified for offline/local-only claims. Model conversion to ONNX requires an offline toolchain (Python tooling is acceptable only if not needed at runtime). | MIT (repository `LICENSE`); ONNX Runtime and execution-provider binaries have their own notices; TensorRT-RTX path adds NVIDIA terms. | **Order 3 (Windows/DirectML alternative).** Strong Windows vendor support and multiple execution providers, but heavier Rust/binding integration, ONNX conversion dependency, preview API and telemetry/offline verification. |
| **Candle** (`huggingface/candle`) | Pure-Rust ML framework (`candle-core`, `candle-transformers`); model implementations live in examples/crates rather than a turnkey chat engine. Rust-native, no Python runtime. | **Observed (docs):** CPU backend; CUDA backend with feature flags; Windows MSVC linking notes in README (including CUDA DLL discovery on Windows); RTX 5080 **Unknown**. | **Observed (docs):** loads safetensors, GGUF/ggml, npz and PyTorch files; supports quantised models; README examples cover text architectures and some vision models (Moondream, BLIP), but not turnkey Qwen3-VL/Qwen2.5-VL/Gemma 3 VLM implementations at the snapshot. Direct use would require owning/maintaining VLM model code; mistral.rs uses Candle as its foundation. Cancellation/streaming/tooling not provided as a complete contract. | MIT OR Apache-2.0 (repository). | **Order 4 (fallback/conditional).** Valuable if a custom or Rust-only implementation is required or if mistral.rs needs a lower-level fallback; not first choice for a turnkey VLM agent because model coverage/integration work is larger. |
| **TensorRT-LLM** (`NVIDIA/TensorRT-LLM`) | Python/PyTorch-native high-level LLM API with optimized NVIDIA kernels and C++ runtime; integrating from Rust without Python runtime means packaging/prebuilt engines or a C++ runtime wrapper plus a Python build toolchain. | **Observed (docs):** current support matrix states **TensorRT-LLM requires Linux x86_64 or Linux aarch64**; supported architectures listed include Ampere/Ada/Hopper/Blackwell families; Windows is not the documented native platform (Windows use would be WSL/legacy/non-target). No CPU inference fallback (NVIDIA GPU product). RTX 5080 native Windows support is **Unknown**. | **Observed (docs):** supported models include Gemma3 conditionals, Qwen2.5-VL, Qwen2-VL, Llama 4 and others; no Qwen3-VL entry in the fetched support matrix. Strong throughput/optimisation focus; engine build/quantisation requires Python/PyTorch tooling. Multimodal inference and structured/tool APIs would need verification through its runtime interface. Cancellation/unload and local-only telemetry (README notes telemetry is collected by default and can be disabled) must be verified. | Mixed: portions under NVIDIA Software License Agreement/Product Specific Terms, portions Apache 2.0; TensorRT itself is NVIDIA-licensed; redistribution requires review. | **Order 5 (deferred optimisation).** Not an MVP primary while native Windows is not documented and Linux/Python tooling conflicts with a simple Rust-owned Windows distribution. Revisit only if measured performance of Orders 1–3 is insufficient and a Windows packaging path is verified. |
| **External local servers (vLLM, Ollama, LM Studio)** | Separate Python/C++/Go servers exposed over HTTP. They are reference/bring-up tools, not Rust-owned engines unless bundled/maintained as a sidecar; Ollama is the existing Freefall baseline and requires the user to install/pull models. | vLLM is Python/Linux-oriented with CUDA; Ollama/LM Studio are external Windows-capable servers. Their own runtime dependencies are not part of the Skyfall Rust application. | vLLM documents broad model coverage, multimodal models, streaming, structured output, tool parsers and OpenAI-compatible API; Ollama currently provides the reference `qwen3-vl:4b-instruct`/`qwen2.5vl:7b` behaviour in Freefall. Server features do not prove an in-process Rust contract or offline packaging. | vLLM/Ollama/LM Studio have their own licences and runtime dependencies; model licences separate. | **Reference baseline only.** Use existing Ollama or a short vLLM reference to compare task outputs/behaviour if useful; do not select an external server as the MVP engine or make it a required runtime. |

### 3.1 Preliminary conclusions

- No engine can be called selected from documentation: **no Windows/RTX 5080 execution, Rust binding test, licence audit, cancellation test or model-quality measurement has run yet.**
- Order 1 and Order 2 are the realistic MVP primary candidates: llama.cpp offers the most mature Windows/CUDA/GGUF ecosystem; mistral.rs offers the cleanest Rust-native SDK and explicitly lists Qwen3-VL-4B as a supported multimodal architecture.
- ONNX Runtime GenAI is a credible third path because Windows/CUDA/DirectML are documented, but its preview API, missing listed Rust binding, ONNX conversion toolchain and telemetry note add proof work.
- Candle direct is a fallback/framework option; TensorRT-LLM is deferred until native Windows support and packaging are demonstrated.
- External servers remain behavioural references, not the production runtime.

## 4. Candidate local model profiles

These are **candidate profiles** for T-008 experiments, not designated models. A profile is the complete combination of pinned model files/hashes, tokenizer/processor files, vision projector, format/quantisation, engine version and settings; the same model in GGUF, ONNX or UQFF is a different profile.

| ID | Candidate upstream | Licence and modality evidence | Engine evidence at T-004 snapshot | Size / VRAM class | Experiment role |
|---|---|---|---|---|---|
| **P-01** | `Qwen/Qwen3-VL-4B-Instruct` | **Observed (model card):** Apache-2.0; image-text-to-text; native 256K context expandable to 1M; documents visual agent/GUI use, grounding and OCR capabilities (claims, not Skyfall task proof). **Verified (repo):** Freefall local default hint `qwen3-vl:4b-instruct` and local pull hint states a 3.3 GB download; this is a reference clue only. | **Observed (docs):** mistral.rs supported-model list explicitly includes `Qwen3-VL-4B-Instruct` (`Qwen3VLForConditionalGeneration`). llama.cpp multimodal docs fetched for T-004 list Gemma 3, Qwen2.5-VL, SmolVLM2 etc. but **do not list Qwen3-VL**; llama.cpp compatibility is **Unknown** until checked. ONNX GenAI lists Qwen language+vision broadly; exact model conversion is **Unknown**. | Small 4B class: approximate Q4 weights around 2.5–3.5 GB (repo hint bundle 3.3 GB); headroom for KV/vision on 16 GB is expected but must be measured. | Primary small candidate; llama.cpp compatibility must be checked first if a GGUF path exists, while mistral.rs explicitly lists it as a supported architecture. |
| **P-02** | `Qwen/Qwen3-VL-8B-Instruct` | **Observed (model card):** Apache-2.0; same Qwen3-VL family, 256K context; 8B model card parallels 4B feature claims. | **Observed (docs):** mistral.rs supports the `Qwen3VLForConditionalGeneration` architecture; exact 8B revision and llama.cpp/GGUF availability **Unknown**. | 8B class: approximate Q4 weights around 4.5–5.5 GB; more KV/vision pressure and slower than P-01. | Quality-escalation candidate only if P-01 fails task quality and memory/latency remain acceptable. |
| **P-03** | `Qwen/Qwen2.5-VL-7B-Instruct` | **Observed (model card):** Apache-2.0; image-text-to-text; default 32K context (YaRN not recommended by card for spatial/localization tasks); documents visual agent, bounding-box/point grounding and structured output. **Verified (repo):** `qwen2.5vl:7b` appears in Freefall tests and disclosure fixtures; not a designated profile. | **Observed (docs):** llama.cpp multimodal docs list pre-quantised `Qwen2.5-VL-7B-Instruct-GGUF`; mistral.rs supported list includes `Qwen2_5_VLForConditionalGeneration`; ONNX GenAI lists Qwen language+vision broadly. | 7B class: approximate Q4 weights around 4.2–5.5 GB; fit at moderate context must be measured. | Mature backup/fallback candidate; likely llama.cpp path if P-01 is unsupported there. |
| **P-04** | Gemma 3 4B IT (`google/gemma-3-4b-it`) | **Observed (official Gemma 3 model card):** multimodal text+image input, text output; 128K context for 4B/12B/27B; images normalized to 896×896 and encoded as 256 tokens each; model card is gated on Hugging Face. **Licence:** Gemma Terms of Use (custom open-weights terms; redistribution obligations require review). **Verified (repo):** `gemma3` is a Freefall vision-name hint, not a designated profile. | **Observed (docs):** llama.cpp multimodal docs list `gemma-3-4b-it-GGUF`; mistral.rs supports Gemma 3 (`Gemma3ForConditionalGeneration`, example 12B). | 4B class: approximate Q4 weights around 2.5–3.5 GB. | Alternative family/small-profile candidate; tests licence and architecture diversity. |
| **P-05** | Gemma 3 12B IT (`google/gemma-3-12b-it`) | **Observed (official model card):** same multimodal/128K/256-token-image properties; gated repo; Gemma Terms of Use. | **Observed (docs):** llama.cpp list includes `gemma-3-12b-it-GGUF`; mistral.rs example explicitly uses `google/gemma-3-12b-it`. | 12B class: approximate Q4 weights around 6.5–8.5 GB; moderate context/vision may fit 16 GB with reduced headroom; CPU fallback likely slow. | Secondary quality candidate if P-01/P-04 are insufficient and measured memory permits. |
| **P-06** | `HuggingFaceTB/SmolVLM2-2.2B-Instruct` | **Observed (model card):** Apache-2.0; image/multi-image/video/text, English; compact model card states 5.2 GB GPU RAM for video inference; modest benchmark results compared with larger VLMs. | **Observed (docs):** llama.cpp multimodal list includes `SmolVLM2-2.2B-Instruct-GGUF`; mistral.rs lists Idefics3/SmolVLM family (SmolVLM2 exact support **Unknown**). | 2.2B class: small weights; intended low-resource/CPU fallback/smoke candidate, not assumed capable of complex GUI planning. | Low-resource/CPU smoke/fallback candidate; must pass task quality to be designated. |

Watchlist (not expanded into the T-004 matrix to keep the first proof bounded): newer families named in current engine docs such as Gemma 4 E4B/26B-A4B, Qwen3.5/Qwen3.6, InternVL3, MiniCPM-V/o and LFM3-VL. Re-evaluate only after the core matrix produces measurements; do not swap in a newer model silently.

### 4.1 VRAM and context budget model

The RTX 5080 has 16 GB VRAM. Do not infer fit from parameter count alone. T-008 must measure and record:

```
peak_vram ≈ weights + vision_projector + KV_cache + compute/workspace + runtime_overhead
KV_cache_bytes ≈ 2 (K,V) × layers × kv_heads × head_dim × context_tokens × kv_element_bytes
```

Arithmetic weight-class estimates (binary/GB units are approximate; exact file sizes and bytes will be recorded in T-008):

| Class | Examples | Approx quantised weights | 16 GB expectation to verify |
|---|---|---:|---|
| 2–4B | P-01, P-04, P-06 | ~1.5–3.5 GB | Comfortable weight headroom; still measure vision tokens, KV, compute buffers and desktop/UI VRAM headroom |
| 7–8B | P-02, P-03 | ~4.2–5.5 GB (Q4) | Expected to fit at moderate context; long context and high-resolution screenshots can consume multiple GB; measure at 8K/16K/32K |
| 12B | P-05 | ~6.5–8.5 GB (Q4) | May fit with reduced headroom; measure carefully and compare CPU fallback |
| 27B+ | watchlist only (e.g. Gemma 3 27B) | ~14–17 GB (Q4) | Likely tight/exceeding 16 GB with KV/vision/desktop headroom; not a primary MVP candidate |

No hard VRAM threshold is declared here; T-008 must report peak VRAM, free/headroom after load and after unload, and any OOM/fallback behavior at each defined context and screenshot profile. A profile that only fits by degrading quality or silently spilling to CPU/RAM is not assumed acceptable.

## 5. Preferred experiment order and experiment matrix

The preferred order is a risk-retirement order, not a selection. Run cheap compatibility spikes first; do not implement a production adapter before a candidate passes engine and profile gates.

1. **llama.cpp** — establish the mature Windows/CUDA/GGUF baseline and verify whether a candidate VLM (P-03/P-04/P-05; P-01 if GGUF/llama.cpp support is confirmed) loads and runs with text+vision.
2. **mistral.rs** — prove the Rust-native SDK path with P-01 (explicitly listed) and P-03/P-04; compare build/package size, cancellation and resource behavior.
3. **ONNX Runtime GenAI** — only if Orders 1–2 fail a required gate or DirectML/NvTensorRtRtx becomes strategically necessary; test C API/FFI integration, ONNX conversion of one candidate, telemetry/offline behavior.
4. **Candle direct** — conditional fallback if mistral.rs needs a lower-level fix or an unsupported architecture must be implemented; estimate model-code ownership before starting.
5. **TensorRT-LLM** — deferred NVIDIA optimization experiment only after a native Windows path and packaging story are verified.

External servers (existing Ollama/LM Studio/vLLM) may be used in a separate reference column to compare prompts/model outputs, but cannot satisfy the Rust-owned engine gate by themselves.

| Experiment | Purpose | Required measurements / exit condition |
|---|---|---|
| **EXP-00 Harness prerequisites** | Make evidence comparable and prove the offline boundary before engine work | Pin Windows build, GPU/driver, CUDA/cuDNN/toolkit, CPU/RAM; record engine source/commit or release and build flags; define fixture prompts/frames; disable network and verify no outbound connections; confirm no Python/Swift process is required for the engine run; define evidence-record schema. |
| **EXP-01 llama.cpp generic smoke** | Prove the engine builds/links and runs a **generic** small text model on the target | Engine version/pin, Windows build toolchain, CUDA and CPU backends seen; load from local file; deterministic text generation; streaming; cancellation; unload/reload; no Python/Swift process; record that this is generic engine evidence only. |
| **EXP-02 llama.cpp candidate compatibility** | Test actual candidate profiles in GGUF (P-03, P-04, P-05; P-01 only if its Qwen3-VL GGUF path is verified) | Hashes/sizes, mmproj vision files, text+image prompt, image token behavior, structured JSON schema/tool call, cancellation, context/VRAM matrix, CPU fallback; record P-01 unsupported/unknown if no valid path exists. |
| **EXP-03 mistral.rs proof** | Test pure-Rust SDK integration with candidate profiles (P-01, P-03, P-04; P-02 if needed) | Cargo/Windows/CUDA build result, SDK in-process text+vision, streaming/cancel, grammar/tool calling, load/unload/VRAM/RAM, offline/telemetry behavior, dependency/DLL inventory, comparison with llama.cpp result. |
| **EXP-04 ONNX Runtime GenAI proof** | Test Windows/CUDA/DirectML path and Rust FFI/binding cost | C API headers/libs/packaging, ONNX model conversion reproducibility (offline tooling acceptable), text+vision support for one candidate, streaming/cancel, structured output, telemetry disablement/offline proof, VRAM/CPU result; stop if conversion or missing binding blocks. |
| **EXP-05 Candle direct (conditional)** | Estimate model implementation/maintenance cost for a VLM on pure Candle if needed | Working minimal model or explicit gap list; CUDA Windows build; performance comparison; only start if Orders 1–2 do not yield an acceptable engine or a specific blocker requires it. |
| **EXP-06 TensorRT-LLM (conditional/deferred)** | Measure whether NVIDIA-optimized path justifies non-native-Windows/Python build tooling | Native Windows vs WSL decision; engine build pipeline, Rust invocation/runtime packaging, supported candidate model, offline/telemetry, VRAM/latency vs Orders 1–3; do not start in the MVP critical path unless a performance gap is measured. |
| **EXP-07 external server reference (optional)** | Reference model behavior independent of target engine | Same pinned prompt/frame fixtures through existing Ollama/vLLM if available; record that external runtime is not target acceptance and do not use its output to claim engine/profile quality. |

### 5.1 Required measurement matrix (applies to each engine/profile experiment)

T-008 must capture every applicable row with commands, logs, hardware, hashes and results in a written evidence record, not in chat history.

| ID | Measurement | Protocol / fields |
|---|---|---|
| **M-01** | Provenance and offline boundary | Engine source/version/commit/hash; model files revision + SHA-256 + sizes; tokenizer/processor/mmproj hashes; licence files; network disabled and verified; no Python/Swift process in the runtime process tree. |
| **M-02** | Backend and hardware | Windows build, CPU/RAM, GPU name, driver, CUDA/cuDNN/toolkit versions, engine backend flags, device selection; CPU-only run separately. |
| **M-03** | Load/unload | Cold and warm load time from local files; unload time; VRAM/RAM before, peak and after unload; explicit errors for missing/corrupt files, unsupported architecture and OOM. |
| **M-04** | Text inference | Deterministic text fixtures (seed/temperature recorded); first-token latency, decode tokens/s, total latency; repeated turns; context limit behavior. |
| **M-05** | Vision inference | One 1920×1080 screenshot fixture and multi-turn screenshot context; image token count/resolution settings; time to first token after image prefill; grounding output on a known element-coordinate fixture; no invented coordinates check; no OCR engine assumed. |
| **M-06** | Streaming and structured output | Incremental token/event stream observed from Rust; invalid/truncated JSON handling; JSON-schema constrained generation; tool-call emission/validation where supported; schema/tool failures surfaced explicitly. |
| **M-07** | Cancellation and timeouts | Cancel during text prefill, image prefill and decoding; measure cancellation latency, whether worker/GPU becomes idle, memory released, and whether late tokens arrive; verify cancel is callable without blocking the Rust UI/agent loop. |
| **M-08** | Context and VRAM matrix | Context sizes at least 8K, 16K and 32K (or native maximum if lower; record when YaRN/rope scaling is enabled); record peak VRAM, headroom, RAM and OOM at each; include at least one 1920×1080 image per turn in the multimodal profile. |
| **M-09** | CPU fallback | Same text+vision fixture on CPU; threads/ISA recorded; latency/tokens/s/RAM; report honestly whether usable for the agent or diagnostic-only. |
| **M-10** | Reliability and errors | Malformed model path, missing projector, unsupported quant, GPU OOM, driver/device loss, repeated load/unload, process exit cleanup; no silent fallback to a remote/other engine. |
| **M-11** | Observability | Rust-visible engine identity, model identity, backend/device, local-only state, token usage/context, timing and error code; no hidden/telemetry network traffic. |
| **M-12** | Packaging inventory | Native DLLs/runtime redistributables, CUDA/cuDNN dependencies, binary/library sizes, licences/notices, static vs dynamic linking; clean-machine dependency list without Python/Swift or external server. |
| **M-13** | Task-quality separation | After engine/profile compatibility, run the versioned Skyfall task suite from T-008/INV-001 Gate 3; record success/safety/failure categories separately from engine smoke; do not promote a generic smoke run to designated-profile quality. |

### 5.2 Decision protocol

- A candidate engine passes the engine gate only when M-01–M-12 complete on the target machine with no unresolved hard-gate failure.
- A candidate model profile passes only when its exact pinned artifacts load and execute text+vision on the engine, its resource envelope is measured, and it passes the separate task-quality/safety suite.
- If the leading candidate fails, move to the next experiment in the order and record the failure reason; do not silently switch model format, quantisation, engine or prompt settings without a new profile record.
- No engine/profile is selected until the designated-profile gates pass; record the eventual selection as a separate decision/ADR (do not create ADR-002 in T-004).

## 6. Unresolved risks and gaps

| ID | Risk / unknown | Why it matters | Follow-up / owner |
|---|---|---|---|
| **T004-R01** | Qwen3-VL compatibility with llama.cpp is unconfirmed at the T-004 doc snapshot; mistral.rs explicitly lists Qwen3-VL-4B, but runtime is unproven | The repo's local default hint `qwen3-vl:4b-instruct` might not run on the preferred C/C++ engine or in GGUF form | T-008 EXP-01/02/03: verify current pinned llama.cpp/mistral.rs support, exact architecture, conversion and hashes |
| **T004-R02** | No engine/profile has run on Windows 11 + RTX 5080; CUDA/Blackwell driver/kit compatibility, unsupported ops, OOM and CPU fallback are unknown | Documentation does not prove target execution; R-003/R-005 remain open | T-008 EXP-01–04 + M-02..M-10 on target hardware |
| **T004-R03** | 16 GB VRAM headroom is unmeasured; KV cache and screenshot/vision tokens can dominate memory at long context | A model that fits weights may fail on real multi-turn screen context or starve desktop/capture | T-008 M-08 with pinned 1920×1080 screenshot and 8K/16K/32K context; record headroom |
| **T004-R04** | Model licences and redistribution obligations are not audited: Qwen Apache-2.0 evidence, Gemma custom Terms of Use (gated model cards), SmolVLM2 Apache-2.0 evidence; weights/source revisions and notices still need pinning | R-012: cannot ship a profile or third-party runtime without licence/provenance clearance | T-008 model provenance record; T-014 packaging/licence gate; legal review if needed |
| **T004-R05** | Engine/native-library licences and redistribution: llama.cpp MIT with bundled third-party components; mistral.rs MIT; ONNX Runtime GenAI MIT with ONNX Runtime/execution-provider notices; TensorRT-LLM mixed NVIDIA SLA/Apache 2.0 and TensorRT terms | Native libraries, CUDA/cuDNN redistributables and model licences can block a free/open-source distribution | T-008 M-12 inventory; T-014 release audit; revisit TensorRT only after licence review |
| **T004-R06** | Rust integration cost: llama.cpp has no official Rust crate in repo; mistral.rs is Rust-native but young/fast-moving; ONNX Runtime GenAI lists no official Rust API; Candle requires owning model implementations | Build/FFI maintenance, blocking calls and binary packaging could outweigh model quality | T-008 EXP-01/03/04 spikes; T-007 contract (`docs/architecture/rust-workspace-contracts.md`) isolates engine details and cancellation behind `InferencePort` |
| **T004-R07** | Structured output/tool-calling/streaming/cancellation semantics differ across server/library APIs and are not proven by an OpenAI-compatible facade | PR-009 requires typed streaming/tools/cancellation from Rust, not a remote API clone | T-007 defines `InferencePort`/event/cancellation contracts; T-008 tests M-06/M-07 against the adapter contract |
| **T004-R08** | Model card benchmark claims (visual-agent/grounding/OCR) are not Skyfall task results; small models may fail multi-step GUI planning | Selecting by vendor benchmark or beating a smoke test would overclaim quality | T-008 M-13 task suite with fixed fixtures and scored failure categories; OCR deferred per PR-026 |
| **T004-R09** | Local-only/telemetry: ONNX Runtime GenAI README notes usage telemetry; TensorRT-LLM collects telemetry by default; engine packages may attempt network calls or default remote downloads | R-013 requires offline proof, not just a config flag | T-008 M-01/M-11 with network disabled and dependency/telemetry audit; set documented opt-outs or build flags |
| **T004-R10** | Native or runtime packaging: CUDA/cuDNN DLLs, MSVC runtime, engine shared libraries, model download/install and clean-machine absence of Python/Swift | A working dev build is not a Windows-native application; engine choice affects installer size and update/rollback plan | T-006/T-008/T-014; record runtime inventory and test on clean Windows 11 |
| **T004-R11** | Performance/latency of CPU fallback and small GPU profiles is unknown; llama.cpp/mistral.rs/ORT may differ substantially on RTX 5080 | CPU fallback is a required honest report; latency affects user experience and policy timeouts | T-008 M-04/M-09; T-015 release qualification; do not assume CPU adequacy |
| **T004-R12** | Engines and docs change quickly (llama.cpp multimodal support list, mistral.rs model registry, ORT GenAI preview, TensorRT-LLM support matrix); T-004 web evidence is not version-pinned | A later build can support or drop an architecture or change a licence | T-008 must pin exact releases/commits, snapshot relevant docs/notices and re-verify compatibility before designating a profile |

## 7. T-004 acceptance verification

| T-004 acceptance criterion | Evidence in this document |
|---|---|
| `INV-002-inference-engine.md` compares alternatives | Section 3 compares llama.cpp, mistral.rs, ONNX Runtime GenAI, Candle, TensorRT-LLM and external local servers across Rust integration, Windows/CUDA/CPU, formats/vision, inference features, licence and disposition, with evidence labels. |
| Names a preferred experiment order | Section 5 names the risk-retirement order 1 llama.cpp → 2 mistral.rs → 3 ONNX Runtime GenAI → 4 Candle (conditional) → 5 TensorRT-LLM (deferred), with external servers as reference only. |
| Defines measurements | Sections 4–5 define candidate profiles, VRAM budget model, EXP-00–EXP-07 and required measurement matrix M-01–M-13 including hardware, hashes, offline, streaming/cancel, structured tools, CPU fallback, packaging and task-quality separation. |
| Records unresolved risks | Section 6 records T004-R01–T004-R12 covering compatibility, target execution, VRAM, licences, Rust integration, cancellation/tools, quality, telemetry/offline, packaging, CPU performance and doc drift. |
| No engine is called selected until a designated local model profile passes compatibility and acceptance tests | Status and sections 1–3 state no engine, format or profile is selected; T-008 gates remain; candidate profiles are explicitly not designated. |

No dependencies were added, no production inference layer was implemented, no application code was modified and no model was downloaded, loaded or executed. Verification for T-004 was static document/source review and official documentation inspection; Windows/RTX 5080 evidence remains T-008/T-015 work.

## 8. Sources consulted for T-004

Repository evidence (Verified):

- `docs/investigations/INV-001-local-model.md`; `docs/requirements/product-requirements.md`; `docs/quality/testing-strategy.md`; `docs/inventory/functional-reconciliation.md`.
- `src/freefall/first_model.py:40,53-67` (`LOCAL_DEFAULT = "qwen3-vl:4b-instruct"`, `VISION_HINTS` including `qwen2.5vl`, `gemma3`); `app/Tests/FreefallCoreTests/LocalModelDefaultTests.swift` (3.3 GB pull hint); `src/freefall/model_picks.json` and `BENCHMARKS.md` (local/Ollama not measured; real-model benchmark rows hosted only); `clients/Cargo.toml` (no inference engine dependency at baseline).

Official external documentation consulted during T-004 (Observed; not executed; live pages may change):

- llama.cpp: repository README, `docs/build.md`, `docs/multimodal.md`, `tools/server/README.md` — `https://github.com/ggml-org/llama.cpp`.
- mistral.rs: repository README, `LICENSE`, supported-models reference — `https://github.com/EricLBuehler/mistral.rs` and `https://docs.mistralrs.dev/reference/supported-models/`.
- ONNX Runtime GenAI: repository README, `LICENSE`, installation and GenAI docs — `https://github.com/microsoft/onnxruntime-genai` and `https://onnxruntime.ai/docs/genai/`.
- Candle: repository README — `https://github.com/huggingface/candle`.
- TensorRT-LLM: repository README, support matrix — `https://github.com/NVIDIA/TensorRT-LLM` and `https://nvidia.github.io/TensorRT-LLM/reference/support-matrix.html`.
- vLLM: repository README — `https://github.com/vllm-project/vllm`.
- Qwen model cards: `Qwen/Qwen3-VL-4B-Instruct`, `Qwen/Qwen3-VL-8B-Instruct`, `Qwen/Qwen2.5-VL-7B-Instruct` on Hugging Face.
- Gemma 3 official model card: `https://gemma.ai/models/gemma-3/` (Google DeepMind); Hugging Face Gemma cards gated.
- SmolVLM2 model card: `HuggingFaceTB/SmolVLM2-2.2B-Instruct` on Hugging Face.
