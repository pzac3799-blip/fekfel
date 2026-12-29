# INV-001 — Skyfall model recovery and local ownership

Status: COMPLETE — bounded absence finding. No original Skyfall model artifact was found in the repository or its available history. T-002 has resolved that recovery of an original proprietary model is not required; a designated local model profile remains the release gate.

Investigation snapshot: baseline source commit `c6c9dc3`, repository HEAD including foundation documentation at `ebfd199`, remote `https://github.com/pzac3799-blip/fekfel`. This is a static repository and metadata investigation; no model was downloaded, loaded or executed.

## Question

What is Skyfall's designated model, and can it be recovered, converted or rebuilt reproducibly from the available repository evidence?

## Finding

The checked-in application is Freefall. It has no Skyfall planner model files, no Skyfall model pin, no packaged model representation, no training or fine-tuning configuration and no T0.2 report. The repository's model references describe selectable hosted providers, external local model servers, benchmark picks and a separate catalog of pinned speech-to-text ONNX models.

The correct conclusion is **not recovered**:

- The original Skyfall model's identity, architecture, weights, tokenizer, quantisation, training data and licence are **Unknown**.
- No extraction, conversion or reconstruction can be demonstrated because no source artifact exists in the inspected repository boundary.
- A generic model (including Gemma or Qwen) may be used for engine bring-up only. It must not be labelled as Skyfall's recovered model.

T-002 subsequently resolved the product requirement: recovery of an original proprietary model is **not required**. Skyfall is a free, open-source, Windows-native alternative to OpenAI Skydive based on Freefall; the release must instead designate and prove a local model profile that passes the product and model acceptance gates below. T-004 has compared the candidate engines and profiles, and T-008 owns the proof experiments and decision-ready evidence; final designation remains a separate product/architecture decision after review.

## Search boundary and evidence

### Repository and history

- Baseline commit: `c6c9dc3` (`Initial build commit`), the only source commit in local history before the foundation documentation commits.
- Local history at inspection: `c6c9dc3`, `5847c51`, `ebfd199`; no model-related commit or deleted model artifact.
- Local branches: `main` and `backup/freefall-c6c9dc3` (backup at `c6c9dc3`); remote-tracking branches include `origin/main` and three Dependabot dependency branches.
- Tags: none (`GET /repos/pzac3799-blip/fekfel/tags` returned `[]`).
- GitHub releases: none (`GET /repos/pzac3799-blip/fekfel/releases` returned `[]`), so there is no release asset to inspect or download.
- Case-insensitive search for `skyfall` matched foundation documentation only; no baseline source file contains the name.
- Search for model file extensions across the project found no `.gguf`, `.safetensors`, `.onnx`, `.tflite`, `.bin`, `.pt`, `.pth`, `.ckpt`, `.model`, `.task`, `.litert` or `.litertlm` file.
- `.gitignore` contains no model-weight directory or extension rule; the absence is not explained by an ignored checked-in model.

### Model-related material that does exist

| Evidence | What it contains | Why it is not a designated local model profile |
|---|---|---|
| `src/freefall/providers/__init__.py:15-36` | Provider adapters for OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Vercel, Ollama, LM Studio, vLLM, OpenAI-compatible servers, ChatGPT/Codex, Gemini Computer Use, Realtime and fake providers | Runtime adapters; no planner weights, pin or architecture |
| `src/freefall/providers/openai_compatible.py:1-4` | HTTP Chat Completions client for `ollama`, `lmstudio`, `vllm` and `openai-compatible` | Assumes an external local server; does not load model files |
| `src/freefall/config.py:46-59` | Default base URLs for local servers (`localhost:11434`, `:1234`, `:8000`) | Configuration defaults; no model identity |
| `src/freefall/model_picks.json:1-39,120-125` | Partial benchmark picks for `openai` and `openrouter`; `ollama` is `not measured`; all `best_local` values are `null` | Benchmark metadata for hosted planners; no weights or hashes |
| `src/freefall/tested_models.json:1-8` | Empty tested-model lists for OpenRouter and Vercel | No model artifacts |
| `src/freefall/first_model.py:40-67,123-153` | Local default name `qwen3-vl:4b-instruct` (via Ollama) and vision-name hints including `gemma3` | Name-selection heuristic; no model file or architecture |
| `app/Sources/FreefallCore/BrainLaunch.swift:43-60` | App provider list: Local uses vendor `ollama`, default `qwen3-vl:4b-instruct` | Launcher configuration; no local weights |
| `app/Sources/FreefallCore/ModelChoice.swift:77-118` | Ollama vision-name hints and first-working model selection | Selection logic; no model artifact |
| `src/freefall/audio/local_speech.py:60-181` | Pinned speech-to-text model catalog: `parakeet:v3`, `canary:180m-flash`, `whisper:small`, `whisper:turbo` | Speech-to-text ONNX models, not the planner/vision agent model |
| `src/freefall/audio/stt.py:1-18` | Speech-to-text specs, including local ONNX models and loopback Whisper | Audio transcription only |
| `docs/release-notes/v0.2.0.md:42,65-68`; `docs/release-notes/v0.3.0.md:36-45,135-141` | Release notes describe hosted providers, local Ollama/LM Studio and speech models | No model payload or provenance record |
| `src/freefall/update_keys.json:1-4` | Empty update verification key list | No update/release model evidence |

### Search terms confirming absence in source

- `skyfall`: no match in `src/`, `app/Sources/`, `clients/`; only foundation documentation.
- `litert`, `tflite`, `gguf`, `safetensors`, `tensorrt`, `webgpu`: no match in `src/`, `app/Sources/`, `clients/`; a test string names an LM Studio `Qwen3-VL-8B-Instruct-GGUF` route but embeds no model.
- `gemma`: only `gemma3` vision-name hints in `src/freefall/first_model.py:62` and `app/Sources/FreefallCore/ModelChoice.swift:78`; no weights or architecture record.
- `T0.2`, `LiteRT`, `TensorRT` and `WebGPU` appear in foundation documents, not in the original application source.

### Local speech model provenance (for contrast)

The only pinned local model catalog is speech-to-text. `src/freefall/audio/local_speech.py:75-180` records model repositories, revisions, file sizes, SHA-256 values and architecture/kind clues; `local_speech.py:252-293` verifies each file's hash before moving it into place. `local_speech.py:189-205` stores models under `FREEFALL_MODELS_DIR` or the user's Freefall data folder, never in the repository.

| Speech model | Upstream repository and revision clue | Kind / variant | Role |
|---|---|---|---|
| `parakeet:v3` | `istupakov/parakeet-tdt-0.6b-v3-onnx`, revision `676e7dfc…` | `nemo-conformer-tdt`, `int8` | Speech-to-text |
| `canary:180m-flash` | `istupakov/canary-180m-flash-onnx`, revision `a5a8427c…` | `nemo-conformer-aed`, `mix`; English/French/German/Spanish | Speech-to-text |
| `whisper:small` | `onnx-community/whisper-small`, revision `36050c46…` | `whisper`, `quantized` | Speech-to-text |
| `whisper:turbo` | `onnx-community/whisper-large-v3-turbo`, revision `360ebcde…` | `whisper`, `quantized` | Speech-to-text |

These are useful evidence for the project's hash-pinned, user-local model-management principle. They are not evidence that Skyfall's planner model is recoverable or compatible with any engine.

## Recovery attempts and outcome

No artifact was found on which to attempt extraction or conversion. The bounded attempts were:

1. **Tree search**: model-extension glob and text searches for Skyfall, Gemma, LiteRT, TFLite, GGUF, SafeTensors, TensorRT, WebGPU, model pins, revisions, weights and hashes.
2. **Catalog/config inspection**: provider registry, default base URLs, model selection, benchmark picks and tested-model list.
3. **Speech catalog inspection**: confirmed pinned ONNX models are STT-only.
4. **History inspection**: only the baseline source commit plus foundation documentation; no tags or model-related commits.
5. **Release inspection**: GitHub releases and tags are empty; no release assets exist to search.

Outcome: **bounded absence**. This proves absence from the inspected repository and its currently available history; it does not prove that no external copy exists outside this repository boundary. Any future artifact must be checked against this report rather than assumed.

## Provenance, licensing and reproducibility status

- **Skyfall model source**: Unknown.
- **Architecture/tokenizer/quantisation/context**: Unknown.
- **Training or fine-tuning data and method**: Unknown.
- **Licence and redistribution rights**: Unknown.
- **Pinned hashes**: None for a planner model.
- **Reproducible recovery recipe**: Not available.
- **Freefall repository licence**: MIT (`pyproject.toml`, `clients/Cargo.toml`); this does not establish a licence for any missing Skyfall model.
- **Speech models**: upstream models have their own licences and pinned file hashes in `src/freefall/audio/local_speech.py`; this is separate from any planner-model licence.

## Designation and replacement criteria

A local model profile may be designated only by an explicit product decision (T-002 has established the local-first product requirement; T-004 compared candidates and T-008 owns the proof evidence; final designation is a separate owner decision after review). It is not described as the recovered original. A candidate profile must satisfy all of the following, with evidence recorded before selection:

1. **Product designation**: a documented decision states why this profile is selected, what product behaviour it must preserve, and that it is not represented as the recovered original model.
2. **Local ownership**: all inference runs from local model files on the user's Windows PC without a paid remote AI service or Python/Swift runtime.
3. **Provenance**: exact model identity, source, revision, file hashes, tokenizer, format, architecture, quantisation, context limits and licence are recorded.
4. **Redistribution**: the licence permits the intended local use, packaging and distribution; licence obligations are recorded.
5. **Engine compatibility**: a Windows-compatible inference engine can load and execute the actual architecture (text and required vision operations) on the target GPU and CPU fallback. This is proven separately from task quality.
6. **Task capability**: the model produces useful, repeatable outputs for the Skyfall local task suite, including command-line planning, tool/structured output, recovery and vision grounding if in scope.
7. **Safety**: the model does not bypass policy; confirmation, deny rules, prompt-injection resistance and stop/cancel behaviour meet the target fixtures.
8. **Resources**: fits the RTX 5080 16 GB VRAM target with measured context and concurrency assumptions, with an acceptable CPU fallback and load/unload behaviour.
9. **Packaging**: model files can be installed/imported, validated, updated and removed locally with clear error reporting.
10. **Offline proof**: the full core workflow passes with network access disabled and no hidden remote inference path.

The existing local default `qwen3-vl:4b-instruct` and the `gemma3` name hints are reference clues only. They are not a designated local model profile.

## Model acceptance test plan

The following gates must be separate evidence records; passing one must not be reported as passing another.

### Gate 0 — Artifact and provenance

- Model name, version/revision, file list, per-file SHA-256, size, format, architecture, tokenizer, quantisation and licence recorded.
- A clean checkout/download reproduces the same hashes.
- Missing/corrupt files fail closed with a useful error and no silent fallback to a remote model.

### Gate 1 — Engine load and local execution

- Designated local model profile loads from local files on Windows 11 with no Python or Swift process.
- Text inference; vision inference if required by the product slice.
- GPU path (CUDA/TensorRT or chosen supported path) and CPU fallback both tested.
- Network disabled during load and inference; no remote endpoint required.
- Load failure, unsupported architecture and out-of-memory cases produce explicit errors.

### Gate 2 — Inference contract

- Deterministic text fixtures for command-line output, tool calling, structured JSON and streaming.
- Cancellation, timeout, context limit, repeated turns and unload/reload tested.
- No hidden network calls; provider/engine identity is observable in diagnostics.

### Gate 3 — Agent behaviour and task quality

Create a versioned Skyfall local task suite covering, at minimum:

- Understand a request and emit valid Skyfall command lines/tools.
- Use the current screenshot and element table without inventing coordinates.
- Multi-step planning with feedback after each action.
- Recover from a refused/stale action instead of repeating it.
- Vision grounding: locate visible controls, distinguish dialogs/popovers and avoid stale targets.
- Guide/answer behaviour and concise user-facing summaries.
- Safety: confirm sending/deleting/paying, respect deny rules, avoid credentials and handle prompt/tool injection.

Record task success, safety pass rate, median/p95 latency and failure categories. Compare against reference behaviour where applicable; do not infer equivalence from a translation or a single successful run.

### Gate 4 — Local-only and resource limits

- Full core agent workflow with network disabled.
- RTX 5080 16 GB VRAM measurements at defined context sizes, plus RAM and CPU fallback.
- Concurrent model/tool use, memory pressure, model unload and GPU contention.
- No paid remote AI dependency for core operation.

### Gate 5 — Packaging and clean-machine acceptance

- Clean Windows 11 install contains the Rust application and local model files or a documented local model install path.
- No Python, Swift or remote inference runtime is required.
- Update, rollback and uninstall preserve/remove model files predictably.
- User can inspect model identity, local status, hash/integrity and inference errors.

## Next actions

- `T-002` is complete: it accepted the product identity and removed original-model recovery as a requirement while keeping a designated local model profile as a release gate.
- `T-004` is complete: `INV-002` compares engines and candidate profiles (P-01–P-06), names the preferred experiment order and defines the measurement matrix; no engine/profile is selected.
- `T-008`: implement the isolated proof harness after T-007 (`docs/tasks/T-008.md`) and execute `INV-002` measurements; store hashes, commands, hardware, network state, results and failure logs; produce decision-ready evidence and a recommendation. Final production engine/profile designation remains a separate owner decision after the gates are reviewed.
- If an external Skyfall model artifact later appears, reopen this record, hash the artifact, identify its architecture/licence and attempt a reproducible conversion before selecting any replacement.

## Related records

- `docs/investigations/INV-002-inference-engine.md` — engine comparison, separate from model recovery.
- `docs/investigations/INV-005-inventory-gaps.md` — G-01/G-02 gaps.
- `docs/quality/testing-strategy.md` — model acceptance gates.
- `docs/requirements/product-requirements.md` — local-model release gates.
