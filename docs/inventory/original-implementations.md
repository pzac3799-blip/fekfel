# Original implementation inventory

Inspection basis: repository tree, manifests, entry points, representative source reads, tests, fixtures, packaging and CI at baseline commit `c6c9dc3` (`Initial build commit`). The backup branch is `backup/freefall-c6c9dc3`. The working tree also contains foundation documentation added after that commit. The original Freefall README remains in the backup branch (`git show c6c9dc3:README.md`); the active `README.md` now describes the Skyfall foundation.

This is an inventory of what is present. It does not assert that every implementation is correct or that every feature is exercised.

## Evidence labels

- **Verified**: directly confirmed in checked-in source, manifest, test, fixture or configuration during this pass.
- **Observed**: indicated by source comments, names, structures or documentation, but not executed here.
- **Unknown**: absent, contradictory or missing evidence.

## Repository map

| Area | Paths | Build / entry | Role |
|---|---|---|---|
| Python brain | `src/freefall/`, `tests/` | `pyproject.toml`, `freefall` console script, `python -m freefall.cli` | Planner orchestration, providers, decisions, safety, capture/auth abstractions, sessions, MCP, voice, updates, CLI |
| Swift macOS app | `app/Sources/FreefallApp/`, `app/Sources/FreefallClient/`, `app/Sources/FreefallCore/` | `app/Package.swift`, `FreefallApp` executable | Menu-bar UI, ScreenCaptureKit capture, Accessibility, input, overlay, voice, Live, onboarding, settings, history, updates |
| Swift headless client | `app/Sources/freefall-client/`, `app/Sources/FixtureApp/` | `freefall-client`, `FixtureApp` executables | Headless macOS client and end-to-end fixture |
| Rust workspace | `clients/protocol/`, `clients/core/`, `clients/windows/`, `clients/linux/`, `clients/brain/` | `clients/Cargo.toml`, `clients/Cargo.lock` | Shared protocol, client core, Windows/Linux backends, partial Rust brain ports |
| Wire contract | `protocol/freefall-protocol.v1.json`, `protocol/README.md` | JSON Schema draft 2020-12 | Single wire contract checked by Python, Swift and Rust tests |
| Fixtures and evidence | `tests/`, `app/Tests/`, `clients/**/tests/`, `benchmarks/`, `BENCHMARKS.md` | pytest, swift test, cargo test | Behavioural and benchmark evidence; not a complete behavioural specification |
| Packaging and automation | `Makefile`, `scripts/`, `app/scripts/`, `packaging/`, `clients/windows/packaging/`, `clients/linux/packaging/`, `.github/workflows/` | make, shell, PowerShell, WiX, GitHub Actions | Build, test, packaging, release and CI |
| Documentation site | `docs/` (excluding foundation docs added later) | HTML/CSS | Public marketing and explanatory pages; not application logic |

## Python implementation

### Packaging and entry points

- `pyproject.toml:5-75` declares Python 3.11+, package name `freefall`, version `0.3.2`, MIT license and exact dependency pins.
- `pyproject.toml:102-103` exposes `freefall = freefall.cli:main`; `src/freefall/__main__.py` invokes `freefall.cli.main`.
- `src/freefall/cli.py:1452-1601` defines subcommands: `run`, `doctor`, `models`, `replay`, `bench`, `serve`, `speech-model`, `mcp`, `notes`, and `update` (registered from `src/freefall/update.py:581-595`).
- Optional dependencies: `voice` adds `sounddevice`; `local-stt` adds `onnx-asr`, `onnxruntime`, `numpy` and support packages, gated to Python 3.12–3.13 (`pyproject.toml:77-97`).
- The Python brain is shipped inside the macOS DMG, the Windows MSI and the Linux AppImage. `clients/windows/packaging/build-msi.ps1:1-18` bundles python.org's embeddable CPython; `clients/linux/packaging/build-appimage.sh:73-79` bundles standalone CPython; `scripts/install.sh:44-90` installs a `.venv` for macOS.

### Subsystem responsibilities

| Path | Responsibility | Evidence state |
|---|---|---|
| `src/freefall/brain/loop.py` | Planner loop: frame/context assembly, streaming model output, line parsing, ordered dispatch, interrupts, takeover, timing | Verified source; 3,306 lines at baseline |
| `src/freefall/brain/prompt.py` | System/context prompts per platform, Guide prompt, element commands, drawing, pointer and language hints | Verified source |
| `src/freefall/providers/` | Thin HTTP/WebSocket adapters: OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, Vercel, OpenAI-compatible/Ollama/LM Studio/vLLM, ChatGPT/Codex, Gemini Computer Use, Realtime, Fake | Verified registry at `src/freefall/providers/__init__.py:15-36` |
| `src/freefall/decide/` | Typed decision questions and backends: offline heuristic, OpenAI Decisions, Gemini Decisions, structured output, Jev, Nemotron, fake | Verified source; `LocalDecider` in `src/freefall/decide/local.py` |
| `src/freefall/commands.py`, `src/freefall/instant.py`, `src/freefall/commands.py` | Line grammar, aliases, limits, element refs, draw verbs, instant-command grammar | Verified source; Python parser is the reference for Rust `freefall-lines` parity |
| `src/freefall/safety/` | Rule/risk gate, mode checks, egress policy, kill switch, permission prompts, system-item checks, terminal confirmation | Verified source; `SafetyGate` in `src/freefall/safety/gate.py:2458+` |
| `src/freefall/act/` | Event planning and OS input backends; macOS Quartz, Windows SendInput, dry-run, focus helpers, input monitor | Verified source; `src/freefall/act/windows.py:1-4` and `src/freefall/act/quartz.py:1-4` |
| `src/freefall/capture/` | Frame capture, change gate, frame ring, display geometry, JPEG/thumbnails | Verified source; macOS ScreenCaptureKit and portable `mss` backends in `src/freefall/capture/backends.py` |
| `src/freefall/elements.py` | Element table parsing, privacy filtering, element store and numbering | Verified source |
| `src/freefall/audio/` | Microphone/WAV sources, VAD, partial/final STT, voice pipeline, local ONNX speech models | Verified source; local model catalog in `src/freefall/audio/local_speech.py:60-180` |
| `src/freefall/live/` | Always-on realtime voice/screen agent, tool definitions, resolvers, provider backends | Verified source; `src/freefall/live/agent.py:1-13` |
| `src/freefall/server/` | WebSocket hub, session lifecycle, wire gate/sink, task dispatch, routines, owner proof, local control server | Verified source; `src/freefall/server/session.py:265+`, `src/freefall/server/dispatch.py:124+` |
| `src/freefall/mcp/` | FastMCP tools over stdio or authenticated HTTP | Verified source; `src/freefall/mcp/__init__.py:1-15,135-204` |
| `src/freefall/tasks/` | SQLite task store and routine recording/replay | Verified source; `src/freefall/tasks/__init__.py:1-35`, `src/freefall/tasks/routines.py` |
| `src/freefall/point/` | Optional Dexter-1 pointer lane and wire format | Verified source; README documents optional external server |
| `src/freefall/config.py`, `catalog.py`, `first_model.py` | Config/env/base URLs, remote model catalogs, default model selection | Verified source; `src/freefall/first_model.py:1-25` |
| `src/freefall/update.py`, `update_keys.json` | Signed-update verification/download primitives and feed | Verified source; `src/freefall/update_keys.json` contains `keys: []` |
| `src/freefall/app_notes.py`, `redact.py`, `typed_text.py`, `telemetry.py` | Per-app notes, secret redaction, typed-text scrubbing, local JSONL timing logs | Verified source |
| `src/freefall/cli.py`, `doctor`, `replay`, `bench`, `speech-model`, `notes`, `mcp` | Operator/developer entry points and diagnostics | Verified source; CLI parser at `src/freefall/cli.py:1452-1601` |

### Python platform support

- `src/freefall/platforms.py:1-6` recognizes `macos`, `windows` and `linux`; it selects shortcut conventions and safety rules.
- Windows capture uses `MSSBackend`; `src/freefall/capture/backends.py:163-181` refuses `--exclude-app` on Windows and cannot exclude password-manager apps in the `mss` path.
- Windows input uses `SendInput` with `dwExtraInfo` tagging (`src/freefall/act/windows.py:1-4,185-220`); the low-level Windows keyboard/mouse hooks are in `src/freefall/act/interrupt_win.py`.
- The Python CLI `run` exposes `--dry-run`/`--live`, not the four session modes (`src/freefall/cli.py:1490-1492`); the server session supports `dry-run`, `background`, `drive` and `guide` for connected clients (`src/freefall/server/session.py:53`).
- Python's macOS Accessibility helper (`src/freefall/act/ax.py:1-100`) uses ApplicationServices; `src/freefall/cli.py:1002` passes no AX chain on Windows. The Windows UI Automation path in this repository is in the Rust client, not the Python CLI.

### Python tests and evidence

- `tests/` contains the brain test suite, including protocol validation (`tests/test_protocol_spec.py`), gate replay fixtures (`tests/fixtures/gate_replay.json`) and voice fixtures.
- Windows test runs skip known failures individually in `tests/conftest.py:1-6,33-69`; CI runs the Python job on macOS, Ubuntu and Windows (`.github/workflows/ci.yml:57-85`).
- Benchmarks in `benchmarks/` and `BENCHMARKS.md` include real-model runs only for selected hosted planners; the offline speed tables are simulator runs with a stub model (`BENCHMARKS.md:3-31`).
- `src/freefall/model_picks.json:41-125` records `ollama` as `not measured` and `best_local: null` for the listed providers.

## Swift implementation

### Package and entry points

`app/Package.swift:39-82` declares macOS 14+, Swift tools 6.0, products `FreefallCore`, `FreefallClient`, `FreefallApp`, `freefall-client` and `FixtureApp`. The `FreefallClient` target links ScreenCaptureKit, AVFoundation, Speech, ApplicationServices, AppKit, Carbon, CoreAudio, AudioToolbox and ServiceManagement; `FreefallApp` also links Carbon and Security.

| Path | Responsibility | Evidence state |
|---|---|---|
| `app/Sources/FreefallApp/main.swift` | Menu-bar app, status item, popover/command panel, windows, hotkeys, onboarding startup, update item | Verified source; `main.swift:8-20` |
| `app/Sources/FreefallApp/AppState.swift` | Central persisted state, settings, modes, provider/model, consent, voice, memory, history, session connection | Verified source; 1,705 lines |
| `app/Sources/FreefallApp/Onboarding*.swift` | First-run flow, permissions, voice setup, practice run, disclosure | Verified source; `OnboardingView.swift:6-17` |
| `app/Sources/FreefallApp/SettingsView.swift` | General, Voice, Models, Safety, Shortcuts, Privacy, About panes | Verified source; `SettingsView.swift:5-20` |
| `app/Sources/FreefallApp/PopoverView.swift`, `HistoryView.swift`, `Components.swift` | Command box, task steps, history and controls | Verified source |
| `app/Sources/FreefallClient/ClientSession.swift` | Session lifecycle, event handling, confirmations, frames, element tables, memory, Live, voice, drawing hooks | Verified source; 1,454 lines |
| `app/Sources/FreefallClient/Capture.swift` | ScreenCaptureKit continuous capture, Private mode, password-manager/secure-field masking, frame metadata | Verified source; `Capture.swift:1-65,474-659` |
| `app/Sources/FreefallClient/AX.swift`, `LiveSupport.swift` | Accessibility tree, element reading, app lookup, focus/container reads | Verified source |
| `app/Sources/FreefallClient/Executor.swift` | Dry-run/Background/Drive execution, AX-first actions, CGEvent posting, held input release, open/copy actions | Verified source; `Executor.swift:47-55` |
| `app/Sources/FreefallClient/EventPoster.swift`, `InputTap.swift`, `KeyboardLayout.swift` | OS event posting, listen-only user-input tap, keyboard layout mapping | Verified source |
| `app/Sources/FreefallClient/SecureFieldMask.swift` | Frame privacy: masks focused/password fields, holds frames when uncertain, scans target windows, browser/Electron handling | Verified source; `SecureFieldMask.swift:7-35` |
| `app/Sources/FreefallClient/Audio.swift`, `Speech.swift`, `OnDeviceSpeech.swift` | 24 kHz PCM capture/chunking, speech output, Apple on-device fallback | Verified source |
| `app/Sources/FreefallClient/UI/` | Companion overlay, draw layer, flight, confirmation pill, theme, demo stage | Verified source |
| `app/Sources/FreefallClient/BrainConnection.swift`, `BrainProcess.swift` | WebSocket connection and brain process startup/ownership | Verified source |
| `app/Sources/FreefallClient/LiveSupport.swift` | Accessibility/container search support for Live and focus | Verified source |
| `app/Sources/FreefallCore/Protocol.swift` | Wire protocol types and events; capabilities include `ax.query`, `ax.elements`, `live`, `voice.out`; session adds `draw` | Verified source; `Protocol.swift:709-718` |
| `app/Sources/FreefallCore/Commands.swift`, `Draw.swift`, `EventPlan.swift`, `Mapping.swift` | Command parser, draw parser, event planning and coordinate mapping | Verified source |
| `app/Sources/FreefallCore/Safety.swift`, `FocusGuard.swift`, `SeenCommands.swift`, `InputReadiness.swift` | Kill switch, input arbiter, pointer tolerance, focus re-check, duplicate-command suppression, permission readiness | Verified source |
| `app/Sources/FreefallCore/CapturePlan.swift`, `PasswordManagers.swift`, `ElementTable.swift`, `ElementContext.swift` | Fail-closed capture planning, privacy masks, element snapshots/context | Verified source |
| `app/Sources/FreefallCore/Disclosure.swift`, `ModelChoice.swift`, `ModelPicks.swift`, `BrainLaunch.swift`, `Memory.swift`, `AppNotes.swift`, `KeyCheck.swift` | Consent/disclosure, provider/model selection, model picks, brain launch, local memory, app notes, key checks | Verified source |
| `app/Sources/FreefallCore/UpdateCheck.swift`, `UpdateInstall.swift`, `Shortcuts.swift`, `DiagnosticReport.swift`, `CompanionNotice.swift` | Updates, global shortcuts, diagnostics, user-facing notices | Verified source |
| `app/Sources/FreefallCore/ChatGPTPlan.swift`, `AgentAccounts.swift`, `SpeechInstall.swift`, `OpenTarget.swift`, `JSONValue.swift`, `Companion.swift` | ChatGPT-plan detection, agent CLI status, speech install state, open-target parsing, JSON helpers | Verified source |
| `app/Sources/freefall-client/` | Headless commands: connect, doctor, act/probe, overlay demo, draw shots, update | Verified source |
| `app/Sources/FixtureApp/` | macOS fixture app for end-to-end tests | Verified source |

### Swift platform and capability notes

- Swift is macOS-only: `Package.swift:41` requires `.macOS(.v14)` and links Apple frameworks. It is not a Windows runtime candidate, but it is the richest behavioural reference for UI, privacy, voice, Live and drawing.
- Swift's app default session mode is Background (`app/Sources/FreefallClient/ClientSession.swift:7-8`); the protocol default is dry-run.
- Swift `SessionConfig` supports `background`, `drive`, `guide` and `dry-run`, confirmation policy, pointer tolerance, spoken replies, on-device speech, capture privacy and drawing visibility (`ClientSession.swift:5-77`).
- Swift's `ClientSession` sends `memory.set` and `answer.insert`, supports `live.start`/`live.stop`, `draw.event`, and advertises `draw`/`draw.visible` when appropriate (`ClientSession.swift:268-276,603-618,643-651,1128-1211`).
- Swift protocol types exist for routines (`Protocol.swift:620-637`), but no client code that sends `routines.set` was found in `app/Sources`; the Python brain is the implementation found in this repository. Mark this **Unknown** until investigated.
- Swift `SecureFieldMask` holds or masks frames; Rust and Python CLI have no equivalent frame-level implementation found (see `functional-reconciliation.md`).

## Rust implementation

### Workspace and entry points

`clients/Cargo.toml:7-16` defines the Rust workspace with members `protocol`, `core`, `windows`, `linux`, `brain/pycompat`, `brain/gate` and `brain/lines`, Rust 2024, Rust 1.85 minimum, MIT, exact dependency pins and `Cargo.lock`.

| Crate / path | Responsibility | Evidence state |
|---|---|---|
| `clients/protocol/` | Wire types, envelope, client-to-brain and brain-to-client payloads; checked against the JSON Schema | Verified source; `protocol/README.md:27-34` |
| `clients/core/` | OS-neutral client session, transport, safety, privacy, consent, disclosure, line parsing, event planning, fakes and runner | Verified source; `clients/core/src/lib.rs:1-25` |
| `clients/windows/` | Windows.Graphics.Capture, UI Automation, window identity, background messages, SendInput drive, low-level hooks, MSI packaging | Verified source; `clients/windows/README.md:46-87` |
| `clients/linux/` | X11/Wayland/AT-SPI/PipeWire Linux client and AppImage packaging | Verified source; `clients/README.md:39-65` |
| `clients/brain/pycompat/` | Python string/regex compatibility tables and pattern translation | Verified source |
| `clients/brain/gate/` | Rust brain phase 1: hard deny rules, always-confirm key combinations and risk-check selection; parity fixtures against Python | Verified source; `clients/brain/gate/src/lib.rs:1-9` |
| `clients/brain/lines/` | Rust brain phase 2a: line grammar, element lines, key names, draw parsing; parity fixtures against Python | Verified source; `clients/brain/lines/src/lib.rs:1-8` |

### Current Rust/Windows behaviour

- `clients/windows/src/main.rs:1-3` and `clients/windows/src/lib.rs:61-82` provide the `freefall-windows` binary.
- `clients/windows/src/lib.rs:84-122` starts a **bundled Python brain** when none is listening; `clients/windows/src/brain.rs:29-58` locates `brain/python/python.exe` and runs `freefall.cli serve`. This is a current-runtime fact, not a target architecture decision.
- The Windows client advertises only `ax.query` and `ax.elements` capabilities (`clients/protocol/src/lib.rs:99-100`); it does not implement `live`, `voice.out`, `draw` or `routines`.
- The Windows client's headless runner refuses `--mode drive` because no consent UI exists (`clients/core/src/runner.rs:72-82`); the low-level drive backend exists and is exercised directly by tests (`clients/windows/tests/e2e_windows.rs:378-434`).
- Windows backends: WGC full-screen/Private capture (`clients/windows/src/win/capture.rs:1-9`), UI Automation cache and patterns (`clients/windows/src/win/ax.rs:1-14`), background window messages and drive SendInput (`clients/windows/src/win/input.rs:1-7`), low-level hooks (`clients/windows/src/hooks.rs`), and privacy masking of password-manager windows (`clients/windows/README.md:54`).
- The Windows end-to-end tests are gated by `FREEFALL_WINDOWS_E2E=1` and require `FREEFALL_PYTHON` for the real brain (`clients/windows/tests/e2e_windows.rs:1-11,71-73`); CI sets the condition on `windows-latest` (`.github/workflows/ci.yml:124-138`).
- Windows MSI packaging bundles Python and the Python brain (`clients/windows/packaging/build-msi.ps1:1-18`), so the current Windows preview does **not** satisfy the target no-Python-runtime constraint.
- Rust client event planning differs from the Python/Swift reference in material details; see the conflict register in `functional-reconciliation.md` (drag interpolation, out-of-frame mapping, scroll rounding, client state fields, command deduplication and focus guard).
- `clients/core/src/lines.rs:18-22` records drawing as TODO on Windows/Linux; `protocol/freefall-protocol.v1.json:61-63` marks the Windows/Linux drawing support TODO. The Rust client does not send `draw`.
- `clients/core/src/lines.rs` has a separate simplified parser from `clients/brain/lines`; it has no `copy` verb and no draw verbs. This is a client parser for the Windows/Linux skeleton, not the full Python-parity grammar.

### Rust tests and evidence

- `clients/core/tests/spec.rs` checks the client side against the protocol schema; `clients/protocol/tests/spec.rs` checks the brain side and payload examples.
- `clients/core/tests/session_fake.rs` covers mode gates, privacy, confirmations, private capture, takeover, held input, escape twice and off-target refusals.
- `clients/brain/gate/tests/parity.rs` runs Python-derived gate cases and accepts only reviewed stricter differences or listed pending ports; `clients/brain/gate/tests/pending_rust.json` is empty at baseline.
- `clients/brain/lines/tests/parity.rs` compares the Rust line parser against Python-derived line/session fixtures; the fixture records 2,670 lines, 332 sessions, 96 key cases and 137 combos (`clients/brain/lines/tests/fixtures/lines_cases.json`).
- `clients/windows/tests/e2e_windows.rs` covers Private background UIA typing/pressing, full-screen capture and low-level hooks on a real Windows desktop; it is conditional on the environment variable noted above.
- `clients/README.md:134-145` records actual Linux run coverage and gaps; Linux is reference evidence, not the Windows target.

## Protocol, data and benchmark evidence

- `protocol/freefall-protocol.v1.json:1-27` defines v1, media kinds, modes, capabilities and client errors. `protocol/README.md:25-34` lists the four implementations checked against it.
- `protocol/README.md:44-61` states cross-client rules: dry-run default, Guide never acts, `session.create.platform`, fail-closed Private capture, accessibility only on the bound target, secure fields never read, Esc twice stops everything, no UI client denies confirmations.
- `protocol/README.md:64-87` documents saved routines; the Python brain and tests implement them, while client support is partial (see gaps).
- `benchmarks/` and `BENCHMARKS.md` contain local evidence, but only selected hosted planners have real-model task results; local Ollama is marked not measured (`src/freefall/model_picks.json:120-125`).

## Reference files to keep available during the rebuild

Keep these files and their tests in the repository until the corresponding target feature has an accepted Rust replacement:

- **Python brain reference**: `src/freefall/brain/`, `src/freefall/commands.py`, `src/freefall/instant.py`, `src/freefall/elements.py`, `src/freefall/safety/`, `src/freefall/server/`, `src/freefall/act/events.py`, `src/freefall/capture/`, `src/freefall/audio/`, `src/freefall/live/`.
- **Python product/runtime reference**: `src/freefall/providers/`, `src/freefall/decide/`, `src/freefall/cli.py`, `src/freefall/config.py`, `src/freefall/mcp/`, `src/freefall/tasks/`, `src/freefall/update.py`.
- **Swift client/UI reference**: `app/Sources/FreefallClient/`, `app/Sources/FreefallCore/`, `app/Sources/FreefallApp/`, `app/Sources/freefall-client/`.
- **Rust Windows reference**: `clients/windows/src/`, `clients/core/src/`, `clients/protocol/src/`.
- **Rust parity and protocol evidence**: `clients/brain/gate/`, `clients/brain/lines/`, `clients/brain/pycompat/`, `protocol/freefall-protocol.v1.json`.
- **Tests and fixtures**: `tests/`, `app/Tests/`, `clients/**/tests/`, `tests/fixtures/`, `benchmarks/`.
- **Build and packaging**: `Makefile`, `pyproject.toml`, `app/Package.swift`, `clients/Cargo.toml`, `clients/Cargo.lock`, `clients/windows/packaging/`, `clients/linux/packaging/`, `scripts/`, `.github/workflows/`.

Do not remove these directories during discovery. Removal or replacement should happen only in a task that names the affected reference and records the evidence used to justify it.

## Missing evidence

- No repository named Skyfall, no original Skyfall model pin, no Skyfall weights or packaged representation, no training/fine-tuning configuration and no T0.2 report were found in the checked-in tree or its single-commit history.
- The current planner providers are hosted APIs or external local servers; no Skyfall-owned planner model is bundled.
- The only pinned local model catalog is for speech-to-text (`src/freefall/audio/local_speech.py`), not planner inference.
- OCR has no implementation found in Python, Swift or Rust source.
- The original model's identity, recoverability and intended behaviour remain **Unknown**. T-002 removed original-model recovery as a product requirement; a designated local model profile remains a release gate. See `docs/investigations/INV-001-local-model.md`, `docs/investigations/INV-005-inventory-gaps.md` and `docs/requirements/product-requirements.md`.
