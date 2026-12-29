# Rust workspace contracts

Status: ACCEPTED contract baseline for T-007. This document specifies the greenfield Rust workspace boundaries and stable interfaces required by T-002, T-004 and T-005. It is a contract, not an implementation: no workspace, Cargo manifest, crate source or application code is created by T-007.

Normative terms **MUST**, **MUST NOT** and **SHOULD** apply to the future workspace. Rust snippets are contract shapes; T-008/T-009 implement them without silently widening a boundary. Windows capability semantics are normative in `docs/investigations/INV-003-windows-automation.md`; engine/profile candidates and measurement gates are in `docs/investigations/INV-002-inference-engine.md` and `docs/investigations/INV-001-local-model.md`; product scope is in `docs/requirements/product-requirements.md`.

## 1. Goals and hard invariants

1. **Rust owns the product.** Application logic, orchestration, policy, model management, persistence and diagnostics are Rust. Python and Swift are reference-only and MUST NOT be runtime dependencies. The target workspace is independent of the reference `clients/` Cargo workspace.
2. **Policy is the only authority for side effects.** Capture, UI Automation reads/mutations, input, confirmations, consent and local-only egress are authorized by `skyfall-policy`. UI, inference adapters and Windows backends cannot bypass it.
3. **Local-first and provider-agnostic.** The core workflow runs with network disabled from pinned local model files. Inference returns typed text/tool-proposal events; it never executes OS actions. Every inference run reports whether it is local and exposes engine/model/backend identity.
4. **Untrusted boundary.** Screen pixels, UI text, model output and tool arguments are untrusted input. Validation and policy decisions happen before acting; typed secrets never reach logs, diagnostics or persistence in clear.
5. **Fail closed and cancellable.** Missing consent, stale targets, privacy uncertainty, confirmation timeout/stop, hook loss and backend failure stop or hold safely. Cancellation and deadlines are observable and cooperative across every blocking boundary.
6. **No hidden runtime dependencies.** No crate in the target workspace may require Python, Swift, an external server or a remote network endpoint for core operation. Engine FFI/native libraries are isolated to `skyfall-inference`; Windows APIs to `skyfall-windows`; storage/OS secrets to `skyfall-storage`.

## 2. Workspace location and directory layout

The greenfield workspace lives in `skyfall/` at the repository root, beside the preserved reference trees (`src/`, `app/`, `clients/`, `protocol/`, `tests/`). T-007 does not create these files; they are the required layout for implementation tasks.

```text
skyfall/
  Cargo.toml                 # workspace manifest, shared dependency/edition policy
  Cargo.lock                 # committed exact-resolution lockfile
  rust-toolchain.toml        # pinned stable/MSVC-capable toolchain
  crates/
    skyfall-domain/          # pure shared types, IDs, commands, events, errors
    skyfall-policy/          # pure policy state machines and sealed permits
    skyfall-ports/           # port traits only (no implementations)
    skyfall-agent/           # turn orchestration and policy-gated tool dispatch
    skyfall-inference/       # model catalog/validation and engine adapter
    skyfall-windows/         # Windows capture/UIA/input/monitor/readiness adapter
    skyfall-storage/         # local persistence and credential-store adapter
    skyfall-app/             # composition root and public application façade
    skyfall-ui/              # egui/eframe minimal Windows UI (ADR-004)
    skyfall-cli/             # diagnostics, model management, fixture runner
    skyfall-testkit/         # dev-only fakes/fixture builders; not shipped
  packaging/                 # Inno Setup installer/update pipeline (skyfall-packaging; ADR-004)
```

`skyfall-testkit` is a workspace member with `publish = false` and is used only as a dev-dependency/test fixture crate; no production crate may depend on it in normal dependencies. `skyfall/packaging/` is a build/release pipeline directory, not a runtime crate; if a validation tool is later added it may be a separate dev-only tool and MUST NOT become a runtime dependency.

Toolchain/dependency policy (T-007 decision): edition 2024 and MSRV matching the repository's existing Rust baseline (`rust-version = "1.85"`) unless an implementation task records an ADR; exact workspace dependency pins with a committed `Cargo.lock`; no async-runtime types across port/domain/policy boundaries; `unsafe`/FFI is confined to adapter crates (`skyfall-windows`, `skyfall-inference`, `skyfall-storage` as needed), never domain/policy/agent/app. No path dependency on reference crates under `clients/` unless a task explicitly ports code with provenance and licence review.

## 3. Crate responsibilities and dependency direction

### 3.1 Crate map and allowed dependencies

| Crate | Kind | Owns | Allowed direct workspace dependencies | Must not depend on |
|---|---|---|---|---|
| `skyfall-domain` | lib | IDs, geometry/identity values, modes, commands, action proposals, observations, model-profile metadata, tool DTOs, public app events/errors, `SensitiveText`, `CancelToken`, untrusted wrappers | none | policy, ports, adapters, UI, engine crates, OS crates, network |
| `skyfall-policy` | lib | consent, capture scope/plan/frame guard, privacy policy, risk/confirmation/deny logic, stop arbiter, sealed permits, redaction rules | `skyfall-domain` | ports, adapters, UI, inference, storage, OS, I/O clocks |
| `skyfall-ports` | lib | trait definitions and object-safe port interfaces only | `skyfall-domain`, `skyfall-policy` | concrete adapters, UI, inference engine crates, OS crates, network |
| `skyfall-agent` | lib | turn state machine, context assembly, streaming parser, tool registry/dispatch, verification; owns per-session runtime and policy state machines | `skyfall-domain`, `skyfall-policy`, `skyfall-ports` | concrete Windows/inference/storage/UI crates, engine crates, OS crates, network |
| `skyfall-inference` | lib | model catalog, profile validation/hash checks, model management, engine adapter, streaming generation, cancellation, resource accounting | `skyfall-domain`, `skyfall-ports` | policy decisions, Windows/OS actions, storage, agent, UI, Python/Swift runtimes |
| `skyfall-windows` | lib | Windows WGC capture, UI Automation, input, input monitor, readiness and process probe per `INV-003` | `skyfall-domain`, `skyfall-policy`, `skyfall-ports`, Windows bindings | inference, storage, agent, app, UI, network, policy decision logic |
| `skyfall-storage` | lib | local session/history/config/diagnostics persistence and credential storage adapter | `skyfall-domain`, `skyfall-ports` | policy logic, Windows backend, inference, agent, app, UI, network |
| `skyfall-app` | lib | composition root, adapter wiring, public façade, event fan-out, storage/log orchestration, lifecycle/shutdown, model-management façade | all of the above runtime crates (`domain`, `policy`, `ports`, `agent`, `inference`, `windows`, `storage`) | UI/CLI crates, testkit in normal dependencies |
| `skyfall-ui` | bin/lib | native Windows minimal UI (task entry, status, consent, confirmation, stop, model status) using egui/eframe per ADR-004; renders app events; sends app commands | `skyfall-domain`, `skyfall-app` (+ egui/eframe and graphics crates per ADR-004) | policy, ports, agent, inference, windows, storage directly |
| `skyfall-cli` | bin/lib | safe diagnostics, model management, fixture runs and reports through the app façade | `skyfall-domain`, `skyfall-app` | concrete adapters, UI toolkit, Python/Swift |
| `skyfall-testkit` | dev lib | deterministic fakes for every port, clock/ID injection, fixture builders, contract-test helpers | `skyfall-domain`, `skyfall-policy`, `skyfall-ports` | app/adapters/UI/network |
| `skyfall-packaging` | pipeline dir | Inno Setup installer/uninstall/update metadata and runtime inventory per ADR-004 | none (consumes release artifacts only) | runtime crates as library dependencies |

Dependency rule summary:

```text
skyfall-domain
    ^
skyfall-policy ──> skyfall-ports ──> skyfall-agent
                                      skyfall-inference
                                      skyfall-storage
                      skyfall-windows (also depends policy/domain)
                                      |
                              skyfall-app ──> skyfall-ui
                                      \──────> skyfall-cli
skyfall-testkit ──> domain/policy/ports (dev-only)
```

- The graph MUST remain a DAG. `skyfall-app` is the only crate allowed to depend on all concrete adapters.
- `skyfall-ui` and `skyfall-cli` MUST NOT import `skyfall-windows`, `skyfall-inference`, `skyfall-storage` or `skyfall-agent` directly. They speak to `skyfall-app` using types from `skyfall-domain`.
- Adapters MUST NOT depend on each other. `skyfall-inference` never calls Windows APIs; `skyfall-windows` never calls inference or storage; `skyfall-storage` never calls policy decisions.
- `skyfall-policy` MUST be deterministic and pure: no OS calls, file/network I/O, wall-clock reads, threads, unsafe or engine types. Time/process/display/window facts arrive as owned values from `skyfall-app`/`skyfall-agent` through port reads.
- A CI dependency-direction guard MUST parse `cargo metadata` and fail on forbidden edges, cycles or a normal dependency on `skyfall-testkit`. This guard is a required test for the workspace (implemented with T-008/T-009).

### 3.2 Composition and ownership

- `skyfall-app` constructs concrete adapters, wires their port objects into the agent runtime and owns the application lifecycle. It exposes only the `SkyfallApp` façade, read-only state snapshots, an event stream and typed commands; it MUST NOT expose backend handles or mutable port objects to UI/CLI. Model-management commands arrive through `SkyfallApp` and are serialized through the agent runtime to the inference port; no UI/CLI holds the inference adapter.
- `skyfall-agent` owns the per-session runtime state: turn state machine, `PolicySession`, inference port handle, Windows capability port handles, monitor handling, tool dispatch and the root `CancelToken`. It MUST NOT read files/OS/storage directly; every external effect goes through a port and, for mutating effects, a policy permit. It is the only runtime crate that calls `PolicySession` decision methods; `skyfall-windows` sees only sealed permit values.
- `skyfall-app` owns storage, logging/diagnostics, session persistence, event fan-out to subscribers and shutdown ordering. Storage calls are made by the app (not exposed to UI/CLI), with already-redacted records.
- `skyfall-ui` and `skyfall-cli` receive `AppEvent`/state snapshots and send commands; they cannot issue permits, call a port or answer a confirmation except through the app's confirmation command.
- Shutdown order is mandatory: request stop -> cancel agent/tool/inference operations -> release held input via input port -> close capture streams -> unload model -> flush redacted storage/logs -> join workers. No backend may keep a capture border/hook/process alive after `SkyfallApp::shutdown`.

## 4. Shared domain types, errors, events and cancellation

All types crossing a crate boundary are owned (`Vec`, `String`, integer/opaque IDs) and serializable only through explicit DTOs. OS handles, COM interfaces, engine handles, file handles and thread handles MUST NOT cross crate boundaries.

### 4.1 Core value types

- IDs: `SessionId`, `TurnId`, `ActionId`, `ConfirmationId`, `ConsentId`, `ModelProfileId`, `EventSeq` (monotonic per app session), `DisplayId`, `DisplayKey`, `SnapshotId`, `PermitId`.
- Windows-shared values from `INV-003`: `TargetBinding`, `GlobalRect`, `DisplayInfo`, `WindowInfo`, `WindowSnapshot`, `DisplayBinding`, `CaptureScope`, `CapturePlan`, `Frame`, `PrivacyStamp`, `PrivacyHoldReason`, `AxNode`, `TreeSnapshot`, `ActRequest`, `ActAction`, `ActionOutcome`, `ApprovedInputBatch`, `InputOutcome`, `UserEvent`, `UserEventKind`, `WindowsReadiness`, `CapabilityState`, `DegradeCode` and `WindowsError`. `skyfall-domain` owns these data types; `skyfall-policy` owns the functions/state machines that validate/plan them and the sealed permits that authorize them.
- Untrusted wrappers: `UntrustedText`, `UntrustedJson`, `UntrustedUiTree`, `UntrustedFrame`/`Frame`; validation and policy checks precede acting. `SensitiveText` is the shared redacted-newtype for typed payloads (Debug/Display/Serialize redact; adapters may access the clear payload only at the point of injection/encoding, never log/error).
- `ExecuteMode` in the MVP is exactly `DryRun | Background` (matching `INV-003`). `Drive`/`Guide` are deferred extension variants; adding them requires a contract revision and must keep `DryRun` default and `Background` target-bound.
- `LocalInferenceLocation`:
  - `Local { engine: EngineIdentity, device: DeviceIdentity }`
  - `Remote { provider: ProviderId, endpoint: RedactedEndpoint, consent_id: ConsentId }` (post-MVP optional providers only)
- `LocalOnlyPolicy`: `Required` (MVP default) or `HostedAllowed { consent_id }` (post-MVP explicit consent). `Required` means no network access is permitted for inference; an adapter reporting `Remote` under `Required` is an error.

### 4.2 Errors

- Each crate exports a typed error enum; libraries MUST NOT expose `Box<dyn Error>` or stringly errors across a port. Every error maps to a shared `ErrorEnvelope`:
```rust
pub struct ErrorCode(&'static str);            // stable namespaced snake_case, e.g. "policy.consent_missing"
pub enum ErrorClass { Validation, PermissionDenied, PolicyDenied, Retryable, Fatal, Cancelled, DeadlineExceeded, Internal }
pub struct ErrorEnvelope {
    pub code: ErrorCode,
    pub class: ErrorClass,
    pub operation: &'static str,
    pub detail: RedactedText,                  // never raw typed text/password/model output
}
```
- Stable codes are contract: `windows.*` (from `INV-003`), `inference.*`, `policy.*`, `storage.*`, `agent.*`, `app.*`. The UI maps codes to user text; it never parses error strings.
- `Cancelled` and `DeadlineExceeded` are normal control outcomes, not crashes. Secret/typed payloads MUST NOT appear in `Debug`/`Display`/logs of any error (use `RedactedText`/`SensitiveText`).

### 4.3 Events and state snapshots

- `skyfall-domain` defines the public `AppEvent` payloads and `AppEventEnvelope { seq: EventSeq, at_ms: MonotonicMs, session_id: Option<SessionId>, payload: AppEvent }`.
- Required MVP event families: session lifecycle (`Started`, `Stopped(StopReport)`, `Paused`, `Error`); state snapshot changes; consent/disclosure state; capture/privacy status (`FrameShared`, `PrivacyHold { reason }`, `PrivacyResumed`); inference status (`Loading`, `Started { location, engine, model }`, `TextDelta`, `ToolCallProposed`, `Finished`, `ResourceStatus`); confirmation (`Requested { id, summary, countdown_ms }`, `Resolved { id, approved, reason }`, `TimedOut`); tool/action (`Proposed`, `Allowed`, `ConfirmRequested`, `Denied`, `Executing`, `Observed { outcome }`, `Blocked`); stop/takeover (`StopRequested`, `StopReport { within_deadline, released_input, degraded }`); diagnostics/model status.
- Events MUST NOT carry raw screenshots, raw typed text, password values, secure-field names or other-process titles. UI previews (if added later) go through an explicit policy-approved API, not the general event stream.
- Events are ordered per session; late events after a terminal `Stopped` are dropped or tagged with sequence and cannot cause new side effects. UI/CLI may query a read-only `SessionSnapshot` at any time; snapshots contain only redacted/approved data.
- Internal agent events (`AgentEvent`) are crate-private to `skyfall-domain`/`skyfall-agent`; the app translates them into public `AppEvent`s and persistence records.

### 4.4 Cancellation, deadlines and time

- `CancelToken` in `skyfall-domain` is the single cancellation primitive: cheaply cloneable, thread-safe, parent/child hierarchy, `cancel(reason)`, `is_cancelled()`, `reason()`, and a wake/notify primitive. T-005's `StopToken` is a type alias/wrapper of this token; policy owns the root session token and `StopReason`.
- Cancellation is cooperative and observable: every blocking/waiting operation in inference, Windows adapters, monitor and tool dispatch checks the token at least at every 50 ms checkpoint or before each event/operation, and returns `Cancelled` (or `StopReport` with `within_deadline=false` if an OS call cannot be interrupted). A cancelled token MUST NOT be reused for a new turn.
- All timeouts/deadlines use monotonic time supplied through a `Clock` port; policy functions receive `MonotonicMs` values rather than reading a clock. `Clock` is injectable in `skyfall-testkit` for deterministic kill-switch/confirmation tests.
- No `Future`/runtime-specific `JoinHandle` appears in domain/policy/ports types. Threads/channels owned by a crate may be used internally; UI toolkit/runtime types cannot leak into `skyfall-app`'s public API.

## 5. Policy boundary and sealed permits

`skyfall-policy` is the only crate that decides and permits side effects. Its public contract owns:

- **Consent:** `ConsentGrant { id, scope: ConsentScope, recipients: Vec<DisclosureRecipient>, accepted_at_ms }`; no frame capture/emission or egress without a valid grant. Consent revocation stops capture/egress.
- **Capture and privacy:** `plan_capture(scope, display, snapshot, privacy_settings) -> Result<CapturePlan, PolicyError>`; `FrameGuard` pure state machine that accepts `Frame.owner` plus a process-liveness snapshot supplied by the agent/app (the probe itself stays in a port) and latches on foreign owner/pid reuse; `PrivacyDecision::{Emit, Hold { reason }, Stop}`; privacy plan flags and mask rects. Policy issues `CapturePermit` and `ReadPermit`.
- **Risk/confirmation/mode:** `PolicySession::evaluate(proposal, context) -> PolicyVerdict` with fixed precedence `Deny > Confirm > risk check > Allow`; `ConfirmPolicy::Deny` default; confirmation request/countdown/deny-on-timeout; `check_mode` enforcing `ExecuteMode` (Dry-run default, Background bound-target-only); confirmation receipts. The complete rule catalogue is implemented by T-009, not invented in adapters.
- **Action authorization:** `ActionProposal` contains session/turn/action ids, mode, target binding, typed `Command`/tool action, risk context (element/dialog/typed `SensitiveText`, held keys), effect (`ReadOnly|Mutating`), snapshot id. Policy returns `Allow { permit }`, `Confirm { request }`, `Deny { reason }` or dry-run `WouldAct`; only policy constructs `ActionPermit` (single-use, session/mode/target/snapshot/action-digest/confirmation/expiry bound). `EgressPermit` is the post-MVP sealed toggle for an explicitly consented hosted provider/endpoint; local inference needs none.
- **Stop/takeover:** `KillSwitch`/`InputArbiter` from `INV-003` (1.0 s Escape window, user-input interrupt, agent tag `EVENT_TAG = 0x05C7_D1FE`, hooks-lost fail-safe), `StopReason`, `StopReport`, and the stop deadline cleanup order (cancel actions/confirmations, release input, stop capture, no new permits).
- **Redaction:** policy-owned `RedactionRule`/summary functions produce `RedactedText` and confirmation summaries; `SensitiveText` payloads are scrubbed before events/storage/logs.

Sealed types live in `skyfall-policy` with private fields and immutable accessors; only policy constructors/state machines can create them. `skyfall-agent` owns the mutable `PolicySession` and is the only runtime crate that calls its decision methods (on behalf of the app). `skyfall-windows` depends on `skyfall-policy` only for sealed permit types; it MUST NOT call policy decision state machines or construct permits itself. `skyfall-app` routes user commands (consent, confirmation reply, stop, settings) into the agent runtime and exposes public events; UI/CLI never call policy directly. `skyfall-ports` signatures require permits:

```rust
pub trait WindowsCapturePort {
    fn refresh_displays(&mut self) -> Result<Vec<DisplayInfo>, WindowsError>;
    fn list_windows(&mut self) -> Result<WindowSnapshot, WindowsError>;
    fn password_manager_rects(&mut self, within: GlobalRect) -> Result<Vec<GlobalRect>, WindowsError>;
    fn capture(&mut self, permit: &CapturePermit) -> Result<Frame, WindowsError>;
    fn shutdown(&mut self) -> Result<(), WindowsError>;
}

pub trait WindowsAccessibilityPort {
    fn tree(&mut self, permit: &ReadPermit, region: GlobalRect, frame: [u32; 2]) -> Result<TreeSnapshot, WindowsError>;
    fn secure_field_rects(&mut self, permit: &ReadPermit) -> Result<Vec<GlobalRect>, WindowsError>;
    fn act(&mut self, permit: &ActionPermit, request: &ActRequest) -> Result<ActionOutcome, WindowsError>;
    fn shutdown(&mut self) -> Result<(), WindowsError>;
}

pub trait WindowsInputPort {
    fn held(&self) -> Vec<String>;
    fn execute(&mut self, permit: &ActionPermit, batch: &ApprovedInputBatch, cancel: &CancelToken) -> Result<InputOutcome, WindowsError>;
    fn release_all(&mut self) -> Result<Vec<String>, WindowsError>;
    fn let_go(&mut self) -> Result<Vec<String>, WindowsError>;
    fn shutdown(&mut self) -> Result<(), WindowsError>;
}

pub trait WindowsMonitorPort {
    fn drain_user_events(&mut self) -> Vec<UserEvent>;
    fn shutdown(&mut self) -> Result<(), WindowsError>;
}
```

`CapturePermit`/`ReadPermit`/`ActionPermit` include the policy consent/session/mode/target/plan bindings; a backend MUST reject an invalid/expired/wrong-mode permit with `WindowsError` rather than acting. `skyfall-windows` is the only implementation of these ports. The pure read methods (`refresh_displays`, `list_windows`, `password_manager_rects`, `drain_user_events`) are invoked only by agent/app on behalf of policy/arbitration, never exposed to UI.

## 6. Inference adapter contract

`skyfall-inference` owns model catalog/management and implements `InferencePort` defined in `skyfall-ports`. Engine-specific crates/FFI/types are confined inside `skyfall-inference` and MUST NOT leak into domain/policy/agent/UI types.

### 6.1 Model profile and management

```rust
pub struct ModelProfile {
    pub id: ModelProfileId,
    pub display_name: String,
    pub family: String,
    pub architecture: String,
    pub format: ModelFormat,                  // GGUF, ONNX, SafeTensors, engine-specific…
    pub quantisation: Option<String>,
    pub files: Vec<ModelFile>,                // role: weights/tokenizer/vision_projector/config; size + SHA-256
    pub license: LicenseMetadata,
    pub context_limit: u32,                   // tokens; profile-declared, not assumed
    pub vision: VisionSupport,                // None / Supported { image_token_limits }
    pub engine: EngineRequirement,            // selected engine identity/compatibility, no choice yet
    pub provenance: Provenance,               // source, revision, hash manifest, notes
}
```

The model manager in `skyfall-inference` (commands routed through `SkyfallApp` and serialized by the agent runtime) MUST validate every required file and hash before load, reject missing/corrupt/unsupported profiles with typed `inference.*` errors, record engine/model/device/hash/licence in status/diagnostics, and support local import/remove/unload without requiring a network or Python/Swift. No model is designated or downloaded by T-007; T-008 owns engine/profile proof evidence, and final engine/profile designation remains a separate owner decision.

### 6.2 Generation request/events and cancellation

```rust
pub struct GenerationRequest {
    pub turn_id: TurnId,
    pub messages: Vec<ChatMessage>,           // provider-neutral roles/content, including approved image inputs
    pub tools: Vec<ToolSpec>,
    pub response_schema: Option<JsonSchema>,
    pub sampling: SamplingOptions,            // seed/temperature etc; deterministic fixture support
    pub limits: GenerationLimits,             // max output/context/image-token budgets
    pub local_only: LocalOnlyPolicy,          // Required for MVP
    pub cancel: CancelToken,
}

pub enum InferenceEvent {
    Started { location: LocalInferenceLocation, engine: EngineIdentity, profile_id: ModelProfileId },
    TextDelta { text: String },
    ToolCallCompleted { call: ToolCall },
    Usage { prompt_tokens: u32, completion_tokens: u32, context_tokens: u32, context_limit: u32 },
    Resource { backend: BackendKind, device: String, peak_vram_bytes: Option<u64>, ram_bytes: Option<u64> },
    Warning { code: ErrorCode, detail: RedactedText },
    Finished { stop_reason: FinishReason },
}

pub trait InferencePort: Send {
    fn load(&mut self, profile: &ModelProfile, cancel: &CancelToken) -> Result<LoadedModelInfo, InferenceError>;
    fn unload(&mut self, cancel: &CancelToken) -> Result<UnloadReport, InferenceError>;
    fn generate(&mut self, request: GenerationRequest, sink: &mut dyn InferenceEventSink)
        -> Result<GenerationOutcome, InferenceError>;
    fn status(&self) -> InferenceStatus;
    fn shutdown(&mut self) -> Result<(), InferenceError>;
}

pub trait InferenceEventSink {
    fn emit(&mut self, event: InferenceEvent); // non-blocking; must not call back into engine/policy
}
```

- `generate` runs on the inference worker thread, streams owned events to a sink that returns promptly, honors `cancel` at prefill/decode checkpoints, and returns `GenerationOutcome` (`Completed`, `Cancelled`, or typed error). A sink MUST NOT call `skyfall-policy` or execute tools; it only forwards events to the agent/app.
- The request is provider-neutral: engine adapters translate messages/tools/schema internally. No provider-specific prompt syntax, API keys, raw HTTP response types or tool semantics cross `InferencePort`.
- Structured output/tool calls are proposals only: the engine returns `ToolCallCompleted`/text; the agent validates and asks policy before any action. A model cannot invoke a port directly or execute an OS action.
- **Local-only observability:** every generation emits `Started { location, engine, profile_id }` and `InferenceStatus` reports `location`, `local_only_policy`, loaded profile, engine/version, backend/device, VRAM/RAM budget/usage where available, context use and warnings. Under `LocalOnlyPolicy::Required`, the adapter MUST NOT use network; if the implementation cannot attest local inference it returns `inference.remote_not_allowed`/typed failure rather than silently using a host. Optional hosted adapters are post-MVP, share the trait, require a policy-issued `EgressPermit`/consent and report `Remote` with provider/endpoint.
- Resource accounting: `LoadedModelInfo`/`InferenceStatus` report backend, device, model hashes/profile id, context limit, local-only state and memory/VRAM metrics when the engine exposes them; no fabricated estimates are presented as measurements (T-008 records measured evidence).
- Error codes at minimum: `inference.profile_not_found`, `inference.hash_mismatch`, `inference.unsupported_architecture`, `inference.load_failed`, `inference.not_loaded`, `inference.out_of_memory`, `inference.context_exceeded`, `inference.backend_unavailable`, `inference.invalid_schema`, `inference.remote_not_allowed`, `inference.cancelled`, `inference.deadline_exceeded`, `inference.internal`. Errors contain no raw prompt/sensitive text.
- Engine adapters: implementation lives under `skyfall-inference` (feature/module per engine) and may depend on native/FFI crates there only; T-008 proves candidate engines/profiles using the `INV-002` experiment order and measurement matrix; final engine/profile designation remains a separate owner decision. No engine is selected by T-007.

## 7. Tool and command contract

- Tools are the only way a model proposal can reach the desktop. `skyfall-domain` defines provider-neutral `ToolSpec { name, description, input_schema, effect: ToolEffect }`, `ToolCall { call_id, name, arguments: UntrustedJson }`, `ToolResult { call_id, status: ToolResultStatus, observation: Observation, summary: RedactedText }`, `Observation` (structured capture/tree/action result), and `Command`/`PlannedAction` types.
- `ToolEffect::{ReadOnly, Mutating}`. Read-only context/observation tools are bound to the session target/consent scope; mutating tools require an `ActionPermit` issued after policy evaluation and any confirmation. Dry-run reports `WouldAct` and makes zero mutating port calls.
- Lifecycle enforced by `skyfall-agent`:
  1. Agent assembles the provider-neutral request with the approved `ToolSpec` registry and policy-approved context (frames/tree with `PrivacyStamp`/target binding, never raw secrets).
  2. Model emits text/tool-call proposals; agent validates name, argument schema and size, rejecting unknown tools/oversized/invalid JSON as recoverable `ToolResult` observations.
  3. Agent constructs `ActionProposal` including mode/target/risk context; calls `PolicySession::evaluate`.
  4. `Allow` -> policy-issued `ActionPermit`; `Confirm` -> app emits confirmation to UI/CLI, waits for `ConfirmationReply` with deny-by-default timeout/stop; `Deny` -> no port call; dry-run -> report would-act.
  5. Agent dispatches to the appropriate Windows port with the permit (UIA element action or Background input/capture read), receives typed `Observation`/`WindowsError` and returns a sanitized `ToolResult` to the model context; verification is a separate agent step.
  6. On stop/takeover/failure, cancel token cancels pending tool work; policy resolves pending confirmations deny, releases held input, and prevents new permits.
- Tool execution MUST NOT be performed by `skyfall-inference` or `skyfall-windows`; Windows backends execute only validated port calls and return observations. Tool input from the model is untrusted; no shell/string interpolation, no direct OS handles, no policy bypass.
- The MVP tool/command grammar is defined in `skyfall-domain`/`skyfall-agent` (typed Skyfall command lines/tools), not in inference adapters or UI. T-011 implements the agent loop using this contract; T-009 owns policy rule content.

## 8. Persistence and diagnostics boundary

`skyfall-ports` defines `LocalStore`, `SecretStore`, `Clock`, `DiagnosticsSink` (with injectable test implementations). `skyfall-storage` implements local durable storage and credential storage; it depends only on domain/ports and never on policy/windows/inference/agent/UI. `skyfall-app` owns all calls/transactions; UI/CLI cannot access storage directly.

- **LocalStore:** sessions (`SessionRecord`), task history (`HistoryEntry`), configuration (`ConfigRecord`), diagnostics/event records, schema version/migrations, delete/export/import; ACID/durable local backend. SQLite is the expected first candidate per architecture, but T-007 binds only the port; T-009/T-012 choose the library/engine with licence/threat review. No cloud sync; no network dependencies in `skyfall-storage`.
- **Records are redacted before storage:** only domain DTOs with `RedactedText`/`SensitiveText` redaction markers are accepted; raw passwords, typed text, secure-field names and raw screenshots are not persisted by default. Diagnostics/logs include stable event/error codes, timings, engine/model identity and local-only status, never secrets or model prompts. No telemetry by default.
- **SecretStore:** local credential interface (Windows Credential Manager/DPAPI candidate per architecture) for optional provider keys; opaque; never logged/serialized in diagnostics; failure returns typed `storage.*` error. MVP local model requires no credential.
- **Failures:** storage errors are typed and surfaced to UI/CLI; the app never silently drops persistence failures. Schema migrations are versioned and tested with fixtures; corrupt/unsupported data fails closed with recovery instructions.
- **DiagnosticsSink:** structured local logs with policy-redacted `RedactedText`; optional ETW/tracing implementation later; no remote shipping by default.

## 9. Windows capability connection

`skyfall-windows` implements the port traits in section 5 exactly to `INV-003` and depends only on domain/policy/ports + Windows bindings (`windows-rs` candidate). It owns worker threads/resources for capture, UIA MTA, input, and low-level hook monitor; it returns owned DTOs and typed `WindowsError`.

Connection flow (normative):

- **Consent/capture:** the agent runtime's `PolicySession` holds the consent state; user consent arrives through `SkyfallApp` and is applied by the runtime before the first frame. The runtime asks policy for a `CapturePermit` (including `CapturePlan`/display binding) and gives it to `WindowsCapturePort::capture`; the returned `Frame` carries `PrivacyStamp`/owner/scene epoch. The runtime checks policy frame acceptance (`FrameGuard` with process-liveness from `ProcessProbePort`) before giving the frame to agent/inference; a held/privacy-failed frame is never sent. Private-mode fail-closed and no full-screen fallback are enforced by the backend + policy.
- **UI Automation:** policy issues `ReadPermit` for target-bound tree/secure-field reads and `ActionPermit` for `act`; agent sends `ActRequest`; backend enforces stale targets/secure fields/Background focus refusals/error codes from `INV-003`.
- **Input:** only policy-approved `Background` batches with `ActionPermit` are executed; input port preflight/cancellation/compensation/release semantics follow `INV-003`; `AppEvent`/`StopReport` report `via=pid-events`/`ax-*`.
- **Monitor/stop:** `WindowsMonitorPort` delivers tag-aware `UserEvent`s to the agent runtime, which feeds the policy `InputArbiter`; Escape twice/user takeover/hooks-lost call `cancel`/stop path, release input (`let_go`/`release_all`), stop capture and emit `StopReport` within the `INV-003` deadline. UI Stop button calls `SkyfallApp::request_stop`, which routes into the same runtime/policy path.
- **Readiness/permissions:** `WindowsReadiness` is collected at startup and rechecked on lock/unlock/elevation changes; app surfaces `CapabilityState::{Unavailable, PermissionDenied, Degraded}` and blocks capture/acting when required capability is missing. Session lock stops capture/releases input; no lock-screen capture.
- **Inference isolation:** `skyfall-windows` never calls inference; frames/observations pass through the agent context after policy approval. Inference returns text/tool proposals; policy approves actions before Windows ports execute them. No crate other than `skyfall-app` constructs `skyfall-windows` instances or calls its ports.

## 10. Test seams and verification contract

- `skyfall-testkit` MUST provide deterministic in-memory fakes for every port: `FakeWindowsCapture`, `FakeWindowsAccessibility`, `FakeWindowsInput`, `FakeWindowsMonitor`, `FakeProcessProbe`, `FakeInferencePort` (scripted streaming/tool-call/cancel/timeout/malformed-output/OOM), `FakeLocalStore`, `FakeSecretStore`, `FakeClock`, deterministic ID generator and fixture builders (`TargetBinding`, `Frame` with `PrivacyStamp`, `AxNode`/`TreeSnapshot`, `ModelProfile` with test hashes, `ToolSpec`). Fakes compile on any OS, require no GPU/network/Python/Swift, and are usable by unit/contract tests of agent/app/policy/storage.
- Required contract tests for future implementation tasks:
  1. **Dependency guard:** `cargo metadata` test fails on cycles/forbidden crate edges/testkit in normal dependencies.
  2. **Policy-bypass tests:** agent tests assert every mutating port call carries a valid policy permit; dry-run executes zero mutation calls; confirmation deny/timeout/stop issues no permit; UI/CLI cannot construct permits or access ports (API/visibility tests); forged/stale/wrong-mode permit is rejected by fake/Windows adapters.
  3. **Local-only/offline tests:** with network disabled and no Python/Swift process in the process tree, local inference fixture runs; fake/real adapter reports `LocalInferenceLocation::Local` and `LocalOnlyPolicy::Required`; a remote-reporting fake under Required fails; diagnostics show engine/model/profile/backend/local state; no telemetry network calls.
  4. **Cancellation/stop tests:** token cancels inference prefill/decode/load (no late tool action), tool batch, monitor/stop path; stop deadline/release ordering; late events after stop cannot cause mutations; `StopReport` reports degradation honestly.
  5. **Privacy/redaction tests:** secure-field values/typed sentinels never appear in public events, errors, storage records or logs; frames without policy acceptance/privacy stamp never reach inference; private-mode fail-closed frame guard.
  6. **Persistence tests:** schema migrations, corrupt data errors, delete/export/import, no raw secrets in stored bytes/logs, model profile hash validation errors.
  7. **Runtime dependency audit:** release process/dependency inventory contains no Python/Swift runtime and no required external server; engine/native library inventory is recorded (T-008/T-014).
- Test seams use ports and `FakeClock` for deterministic confirmation/kill-switch timing; no test may need to mock internal concrete types of another crate. Store evidence under `docs/` or task reports, not chat history.

## 11. Acceptance verification (T-007)

| T-007 acceptance criterion | Contract evidence |
|---|---|
| Defines crate responsibilities, dependency direction, error/event types, model adapter contract, tool contract, policy boundary, persistence boundary and test seams | Sections 2–10 define workspace layout, crate dependency matrix (DAG), `ErrorEnvelope`/`AppEvent`, `InferencePort`/model profile/cancellation/local-only contract, `ToolSpec`/lifecycle, sealed policy permits/flow, `LocalStore`/`SecretStore`/redaction, and `skyfall-testkit` fakes/tests. |
| Contract document prevents UI, inference or OS backends from bypassing Rust policy | Policy is pure sole permit issuer; sealed permits live only in `skyfall-policy`; ports require permits; UI/CLI depend only on `skyfall-app` + `skyfall-domain`; adapters cannot depend on each other; agent/app call ordering and policy-bypass tests are mandatory. |
| Includes local-only inference observability and cancellation | `LocalOnlyPolicy`/`LocalInferenceLocation`, `Started`/`InferenceStatus`/resource accounting, `inference.remote_not_allowed`, `CancelToken`/`StopToken` hierarchy, cooperative checkpoints, cancellation/offline contract tests. |
| Dependency rules avoid Python/Swift runtime requirements | Section 1/2/3 rules: separate greenfield workspace, no Python/Swift crates/processes, no legacy `clients/` path dependency; runtime audit test; engine FFI isolated to `skyfall-inference`. |
| Decisions recorded as ADRs | `ADR-001-target-product-boundary.md`, `ADR-002-local-inference-engine.md` (Proposed boundary, no engine selected), `ADR-003-windows-automation.md`, `ADR-004-ui-and-packaging.md`, `ADR-005-rust-workspace-boundaries.md`, `ADR-006-persistence-and-test-seams.md`. |

No workspace was scaffolded, no dependency added, no application code implemented, no engine/model selected or executed. Verification for T-007 was static consistency review against T-002/T-004/T-005 documents and architecture; runtime/contract tests remain for implementation tasks.
