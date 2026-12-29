# INV-003 — Windows automation capability contracts

Status: COMPLETE — T-005 contract baseline. This document specifies testable Rust-facing contracts for Windows window identity, capture, UI Automation, input, privacy filtering, emergency stop, readiness and policy boundaries. It is a specification, not an implementation: no Windows backend was changed, no Rust workspace was created and no runtime or Windows desktop test was executed for T-005.

Evidence labels follow `START_HERE.md`:

- **Verified**: read directly in the checked-in Python, Swift or Rust source and manifests at baseline `c6c9dc3`.
- **Observed**: indicated by source comments, tests or documentation but not executed here.
- **Unknown**: no reliable evidence; remains visible as an unresolved limitation below.

Primary Verified evidence used:

- `clients/core/src/backend.rs` — capture/accessibility/input/probe traits.
- `clients/core/src/privacy.rs` — `TargetBinding`, fail-closed `CaptureScope`/`CapturePlan`, `FrameGuard`, password-manager rules, `element_table`, `types_into_secure`.
- `clients/core/src/safety.rs` — `KillSwitch` (1 s window), `InputArbiter`, `ConfirmPolicy::Deny`, `check_mode`, `EVENT_TAG`.
- `clients/windows/src/win/{capture,ax,input,monitor,probe}.rs`, `clients/windows/src/{winlist,uia,frame,background,hooks,keys}.rs` and `clients/windows/README.md` — Windows WGC/D3D11/WIC, UIA COM, `PostMessageW` Background input, low-level hooks, Store-app attribution, privacy windows and known limits.
- `clients/windows/tests/e2e_windows.rs` — existing desktop fixture expectations.
- `app/Sources/FreefallClient/SecureFieldMask.swift` — stronger macOS privacy reference (focused-field fail-closed holds, bounded scan, web page holds).
- `src/freefall/safety/gate.py` — Python safety gate reference.
- `docs/requirements/product-requirements.md` — accepted MVP scope and decisions D-01 to D-10.

## 1. Contract conventions

Normative words **MUST**, **MUST NOT**, **SHOULD** and **MAY** describe required contract behaviour. The Rust snippets are contract shapes; T-007 fixed final crate placement and naming in `docs/architecture/rust-workspace-contracts.md` without changing these semantics.

### 1.1 Coordinates, time and units

- All geometry is in **global physical desktop pixels**, origin `(0, 0)` at the primary monitor's top-left. Secondary monitors to the left or above the primary have negative coordinates. The process MUST be per-monitor DPI aware (v2); displays report `scale = 1.0`. Logical DIPs MUST NOT cross the contract.
- A rect is `[x, y, w, h]` with `w > 0` and `h > 0`; the covered area is `x..x+w` by `y..y+h`. Intersection requires positive width and height.
- Frame geometry is mapped with the core mapping rule: `sx = frame_w / region_w`, `sy = frame_h / region_h`, screen point `p` maps to `round((p - region_origin) * s)`. Privacy masking rounds **outward** (`floor` left/top, `ceil` right/bottom) so no edge of a hidden surface survives downscaling. Frame-pixel coordinates never become global coordinates without the policy's `Mapping`.
- Timeouts use a monotonic clock. Durations are milliseconds; only the compatibility `KillSwitch`/`InputArbiter` API uses seconds (`f64`). Wall-clock time is not part of any contract decision.

### 1.2 Ownership, snapshots and threading

- Data crossing a capability boundary is owned (`Vec`, `String`, integers). `HWND`, `HMONITOR`, COM interfaces, D3D resources, WGC items and hook handles MUST NOT leave the Windows adapter. Opaque session IDs (`TargetBinding`, `DisplayId`, `SnapshotId`, `PermitId`) may cross.
- Each capability runs on a backend-owned worker thread and accepts serialized commands with a response channel and deadline:
  - Capture worker owns D3D11 device/context, WGC frame pools, streams and WIC encoder.
  - UI Automation worker initializes COM as **MTA** (`COINIT_MULTITHREADED`) and owns `IUIAutomation`, cache requests, live elements and snapshots.
  - Input worker serializes all posting and release operations; no mutation is attempted from a UI thread.
  - Input monitor owns `WH_KEYBOARD_LL`/`WH_MOUSE_LL` and its `GetMessageW` loop on a dedicated thread. Hook callbacks only copy event fields, timestamp them and enqueue them without blocking; they MUST always call `CallNextHookEx` and never swallow input.
- A cross-process call that does not return cannot be cancelled reliably. When a worker exceeds its deadline, it returns `DeadlineExceeded` and is marked unhealthy; no second operation is queued to that worker until it recovers or restarts. A timed-out **mutating** action MUST NOT be retried automatically because its side effect may have happened.
- `shutdown()` is explicit and bounded (default 2 s): release held input (through the stop path first), close capture sessions/pools so the Windows capture border ends, unhook low-level hooks, release COM objects on the owning thread and join workers. `Drop` only signals shutdown and MUST NOT block indefinitely.

### 1.3 Deadlines and retry classes

| Constant | Default | Applies to |
|---|---:|---|
| `WINDOW_LIST_TIMEOUT` | 1,000 ms | Window/process enumeration and target selection snapshot |
| `CAPTURE_FIRST_FRAME_TIMEOUT` | 2,000 ms | First WGC frame after a stream opens |
| `CAPTURE_FRAME_TIMEOUT` | 2,000 ms | One capture cycle: drain, readback, mask and encode |
| `PRIVACY_FOCUS_TIMEOUT` | 500 ms | Focused-element privacy probe used to decide mask or hold |
| `PRIVACY_SCAN_BUDGET` | 1,500 nodes / 500 ms | Best-effort secure-field scan of the selected app/window tree |
| `PRIVACY_HOLD_DEADLINE` | 5,000 ms | Maximum time a session may stay paused in a privacy hold before pausing the run and reporting the reason |
| `UIA_TREE_TIMEOUT` | 5,000 ms | One target UI Automation tree read |
| `UIA_ACT_TIMEOUT` | 3,000 ms | One UI Automation element action |
| `INPUT_BATCH_DEADLINE` | 10,000 ms | One Background input batch, excluding planned sleeps, cancellable |
| `INPUT_RELEASE_TIMEOUT` | 500 ms | `release_all` / `let_go` |
| `STOP_DEADLINE` | 1,000 ms | Esc-twice stop acknowledgement, cancellation and release |
| `HOOK_INSTALL_TIMEOUT` | 5,000 ms | Installing both low-level hooks |
| `SHUTDOWN_TIMEOUT` | 2,000 ms | Explicit backend shutdown |

Tests may override timeouts through a `BackendConfig` supplied by the session; production defaults are the values above. A caller may only make deadlines shorter, not remove them.

Every backend error has a stable `ErrorCode`, a retry class (`Retryable`, `FatalForSession`, `PolicyDecision`) and a `detail` that never contains typed text, password values, secure-field names or another process's window titles.

```rust
pub struct ErrorCode(&'static str);
pub enum RetryClass { Retryable, FatalForSession, PolicyDecision }
pub struct WindowsError {
    pub code: ErrorCode,
    pub operation: Operation,
    pub retry: RetryClass,
    pub detail: String,
}
```

### 1.4 Canonical shared types

```rust
pub struct TargetBinding {
    pub pid: u32,
    /// Windows process creation FILETIME as one u64. Zero is invalid.
    pub start_time: u64,
}

pub struct DisplayId(pub u32);     // session-local 1-based display index
pub struct DisplayKey([u8; 32]);   // opaque monitor/topology identity
pub struct SnapshotId(pub u64);    // monotonic tree/scene generation
pub struct PermitId(pub u64);

pub enum Operation {
    WindowEnumerate, Capture, PrivacyProbe, UiaTree, UiaAct, InputPost, InputRelease, MonitorInstall,
}

pub struct GlobalRect { pub x: f64, pub y: f64, pub w: f64, pub h: f64 }

pub struct DisplayInfo {
    pub id: DisplayId,        // 1-based index in current enumeration; primary is 1
    pub key: DisplayKey,      // opaque backend key: monitor handle/device name/topology identity
    pub origin: [f64; 2],
    pub width_pt: f64,
    pub height_pt: f64,
    pub scale: f64,           // always 1.0 (physical pixels)
    pub primary: bool,
}

pub struct WindowInfo {
    pub owner: TargetBinding,
    pub rect: GlobalRect,
    pub on_screen: bool,      // visible, not cloaked, not minimized, positive bounds
}
```

`TargetBinding` equality is exact `(pid, start_time)`. `start_time` MUST be read with process-query rights plus a zero-timeout liveness check: a process object that exists but has exited returns no start time (`None`), never an old creation time. A pid without a readable creation time is never bindable.

## 2. Policy boundary and no-bypass contract

### 2.1 Authority map

The policy layer (`skyfall-policy`) exclusively owns:

- explicit consent before the first frame and before egress; consent identity and scope;
- session mode (`DryRun` default, `Background`; Drive and Guide deferred) and `check_mode` enforcement;
- capture scope (`FullScreen` or `Private { binding, name }`), display binding, `CapturePlan` and frame acceptance (`FrameGuard`);
- privacy decisions: whether password-manager hiding and secure-field masking are required, the mask/hold verdict, and frame hold/release;
- action risk, deny rules, confirmation requests, confirmation timeout (**deny by default**) and action permits;
- emergency stop arbitration (`KillSwitch`, `InputArbiter`) and held-input release ordering;
- wire error mapping and log/diagnostic scrubbing (`SensitiveText`).

Windows adapters are read/write executors. They MUST NOT:

- capture or return a frame without a policy `CapturePermit` that contains the consent reference, scope, bound display and plan;
- act, focus, set a value, or post input without a policy `ActionPermit`;
- read any process other than the bound target for UI Automation or Private capture;
- expand the capture region, substitute another display, fall back from Private to full screen, or answer a confirmation;
- decide whether a confirmation is required, change mode, or retry a timed-out mutation;
- log or error-report typed text, password values or secure-field names.

Permits are sealed values constructed only inside `skyfall-policy` (private fields, immutable accessors). A backend signature taking `&CapturePermit` or `&ActionPermit` therefore cannot be called with an invented permit. T-007 kept that visibility rule across crate boundaries in `docs/architecture/rust-workspace-contracts.md`.

```rust
pub struct CapturePermit {
    // sealed by skyfall-policy
    // session_id, consent_id, scope, display_binding, plan, scene_epoch, secure_mask
}

pub struct ActionPermit {
    // sealed by skyfall-policy
    // id, session_id, mode, target, snapshot_id, action_digest, confirmation_ref, expires_at
}
```

### 2.2 Mode-containing policy semantics

- `ExecuteMode` in the MVP is exactly `DryRun | Background`. `Drive` and `Guide` are post-MVP extensions (section 12).
- `DryRun` is the default. It may capture, read UI Automation, plan and report "would act" outcomes, but MUST NOT call `act` or execute input. Confirmations are reported as "would ask" and do not block.
- `Background` requires a bound target app (`no_target_app` error otherwise). It acts only through UI Automation patterns and target-window messages; it never moves the pointer, never uses `SendInput`, and never targets another process.
- Policy checks every command's requested mode against the session mode before issuing an `ActionPermit` (`bad_command: mode ... in a ... session` on mismatch). A backend MUST also reject a permit whose embedded mode does not equal the operation it is executing.
- Policy issues at most one mutation permit at a time for a session; queued actions are cancelled on stop/user takeover/backend failure.
- A confirmation request has an explicit id, summary and countdown. Absent a user answer, a timeout, a stop, a closed UI or a headless client with `ConfirmPolicy::Deny` resolves to **deny**. A backend CANNOT convert a denied or missing confirmation into an action.

### 2.3 Confirmation and deny contract (U-04 boundary)

`skyfall-policy` returns `PolicyVerdict` values in a fixed order: hard `Deny` wins over `Confirm`, which wins over the risk check, which wins over `Allow`. The policy receipt for an action carries the winning rule and risk class so tests can assert why an action was allowed or asked.

The contract fixes these policy facts; T-009 owns the complete rule set and language-specific fixtures:

- Hard-deny rules are checked before everything and cannot be overridden by a low risk score or by disabling confirmations.
- Always-confirm rules include delete shortcuts (Windows `Shift+Delete`), close/quit shortcuts, send shortcuts, system lock/sleep/log-out/restart/shutdown actions, answering OS permission prompts, multi-line typed text that presses Return, typing into a password/credential field, and pressing a sign-in/sign/pay/buy/checkout control or a risky-named button/dialog target.
- "Confirmations off" (an explicit user setting) converts ordinary asks to allow, but credentials, signatures, payments and close/quit shortcuts still ask, and deny rules still apply.
- A low risk score never overrides a hard deny, always-confirm rule or risky-name floor. The offline heuristic decides when the model-based risk decider is absent or times out.
- The exact rule catalogue, fast-path conditions and Windows shell deny patterns are T-009 deliverables. They are not invented in the Windows adapter.

## 3. Window and process identity contract (`WIN-WIN`)

### 3.1 Rules

1. Process identity is `(pid, creation FILETIME)`; the pid alone is never trusted. Before any capture, tree read, action or input post, the adapter MUST confirm the process is still alive and its start time equals the binding. Mismatch or absence returns `TargetExited`; Private capture latches stopped (no fallback).
2. Top-level window enumeration uses `EnumWindows` in z-order (topmost first) and records: HWND internally, pid, visible, cloaked (`DWMWA_CLOAKED`), minimized (`IsIconic`), extended frame bounds (`DWMWA_EXTENDED_FRAME_BOUNDS`, falling back to `GetWindowRect`), class, ex-style (`WS_EX_TOOLWINDOW`, `WS_EX_APPWINDOW`, `WS_EX_LAYERED`, `WS_EX_TRANSPARENT`) and display affinity (`GetWindowDisplayAffinity`).
3. `WindowInfo.on_screen` is true only when visible, not cloaked, not minimized and bounds have positive width/height. Cloaked windows (other virtual desktop or suspended Store frame) and minimized windows are listed for selection diagnostics but are not on-screen targets.
4. Store (UWP) apps: a window of class `ApplicationFrameWindow` whose own process image is exactly `ApplicationFrameHost.exe` and that contains a child `Windows.UI.Core.CoreWindow` owned by another process is attributed to that child's process and its CoreWindow is the UIA/capture root. A frame without a CoreWindow stays with the frame host; a class-name lookalike that is not the real frame-host image is never re-attributed.
5. Target selection (`--private NAME` / binding) matches the executable file stem case-insensitively (full path accepted), chooses the process of the topmost on-screen matching window, and rejects these names with an explicit refusal before looking:
   - `WindowsTerminal` (tabs may host other programs);
   - `ApplicationFrameHost` (frames of every Store app).
   The Store app itself (`Notepad`, `CalculatorApp`, ...) is selectable.
6. No match returns `NoVisibleTarget` with a bounded local diagnostic: visible top-level windows first (max 40), title truncated to 60 chars, executable file name only (never folder), pid and why it did not match. This diagnostic MAY contain user file titles; it MUST be shown locally only and MUST NOT be sent to the model or written to automatic logs without scrubbing.
7. Windows whose process cannot be opened/read (for example a higher-integrity process) are excluded from binding and reported as "process not readable".
8. Explorer's desktop/taskbar shell classes (`Progman`, `WorkerW`, `Shell_TrayWnd`, `Shell_SecondaryTrayWnd`, `#32769`) are excluded from UI Automation reads when the bound Explorer process has a folder window (`CabinetWClass`/`ExploreWClass`); if no folder window exists they remain eligible. An unreadable class is excluded in the folder-window case to avoid reading the wrong surface.
9. `WindowSnapshot` is owned data returned to policy: ordered `WindowInfo` plus a `scene_epoch` incremented whenever the target/display-relevant window set, geometry or on-screen state changes. Policy plans capture and action targeting against a snapshot; the adapter revalidates its epoch before emitting pixels or acting (section 4).

### 3.2 Failure cases and fixture plan (`FIX-WIN`)

| ID | Setup / action | Required outcome |
|---|---|---|
| FIX-WIN-01 | Enumerate normal, hidden, cloaked, minimized, zero-size and unreadable windows | Order topmost-first; only visible/non-cloaked/non-minimized/positive windows are `on_screen`; unreadable process omitted |
| FIX-WIN-02 | Same pid after process exit and after pid reuse | `start_time` is `None` after exit; recreated process has a different start time; old binding rejected |
| FIX-WIN-03 | Select bound fixture by stem inc. exe spelling | Binds exact process instance; refused names `WindowsTerminal` and `ApplicationFrameHost` return explicit refusal without listing windows |
| FIX-WIN-04 | Store-app fixture/frame with suspended frame and lookalike class | Only real CoreWindow app is bound; suspended frame stays with host; lookalike is not re-attributed |
| FIX-WIN-05 | Explorer with and without a folder window; shell windows | Folder case excludes shell classes; no-folder case keeps them |
| FIX-WIN-06 | No-match diagnostic with long title and many windows | Bounded to 40 rows/60 title chars, file name only, never sent to model/log automatically |
| FIX-WIN-07 | Enumerate while window moves/resizes/minimizes | `scene_epoch` changes; stale capture/action request rejected with `SceneChanged` |

## 4. Display and screen capture contract (`WIN-CAP`)

### 4.1 Contract surface

```rust
pub trait WindowsCapture {
    fn refresh_displays(&mut self) -> Result<Vec<DisplayInfo>, WindowsError>;
    fn list_windows(&mut self) -> Result<WindowSnapshot, WindowsError>;
    fn password_manager_rects(&mut self, within: GlobalRect) -> Result<Vec<GlobalRect>, WindowsError>;
    fn capture(&mut self, permit: &CapturePermit) -> Result<Frame, WindowsError>;
    fn shutdown(&mut self) -> Result<(), WindowsError>;
}

pub struct Frame {
    pub jpeg: Vec<u8>,          // opaque encoded bytes; no metadata/EXIF with host names
    pub width: u32,
    pub height: u32,
    pub owner: Option<TargetBinding>, // Some(binding) for Private; None for full screen
    pub region: GlobalRect,
    pub scene_epoch: u64,
    pub privacy: PrivacyStamp,
    pub captured_at_ms: u64,
}
```

### 4.2 Display enumeration and binding

1. `refresh_displays` enumerates monitors with `EnumDisplayMonitors`/`GetMonitorInfoW`, orders the primary first then `(left, top)`, and assigns display ids `1..N`. Display 1 is the primary when a primary exists. Each display carries an opaque `DisplayKey` built from the monitor handle, device name and current rect/primary flags.
2. Policy binds a display at session start, producing a sealed `DisplayBinding { id, key, rect, primary }`:
   - Full screen: the user-selected display (default display 1/primary).
   - Private: the display showing the largest intersection with the topmost visible window of the bound app; ties keep the earlier display (primary first). No on-screen target window returns `Refusal::NoTargetWindow`; never fall back to full screen.
3. The bound display is fixed for the session. At the top of **every** capture cycle the adapter re-enumerates monitors. If the bound display's key/rect/primary status no longer matches its `DisplayBinding`, or the display is gone, capture returns `DisplayChanged` and stops; policy may start a new session/consent. This is stricter than the reference client (which follows the display index after a monitor move) and prevents silently sharing a different monitor. Stale monitor streams are closed on layout change.
4. Display geometry in `DisplayInfo` and `display_bounds` is always from the refreshed layout; startup geometry MUST NOT be reused after a display change.
5. Full-screen capture uses Windows.Graphics.Capture for the bound monitor, D3D11 staging readback and WIC JPEG encoding. Frame content is cropped to the policy `region` (which MUST be inside the bound display); a region outside the display is `InvalidRegion`. Downscaling fits the longer edge to `MAX_EDGE = 1920` preserving aspect and keeping frame-pixel mapping in the sent frame; the policy's `Mapping` uses the same region and final frame size.
6. Capture streams stay open between frames, so the Windows yellow capture border stays visible for the session. Streams MUST be closed on shutdown/drop/session end. Windows may deliver no new frame when nothing changed: reuse the last frame; a minimized/resizing window's empty (`<=0` dimension) frame is skipped and the previous frame reused without calling recreate. A stream whose content size changed recreates its frame pool for the next frames.
7. Cursor inclusion is explicit in the plan (`CursorCapture::{Included, Excluded}`). Default is `Included` to match the reference WGC behaviour. The frame metadata records the effective mode; tests and UI must not assume the cursor is absent from full-screen frames.

### 4.3 Private capture

1. Private capture uses one WGC item per top-level on-screen window of the bound app instance, painted bottom-first in z-order and composited on black inside the policy `region`; pixels from any other window or process never enter the frame.
2. `CapturePlan.keep` lists the target's on-screen window rects intersected with the display region; the capture region is their bounding box expanded by `CROP_PADDING_PT = 8` and clipped to the display. `CapturePlan.windows` is the count of target windows in the frame.
3. No on-screen target window, a missing window capture item, or a window whose owner changed between selection and read returns `NoTargetWindow`/`ForeignFrame` and **no frame**. There is no fallback to the monitor/full screen. A failed window capture fails the whole frame.
4. Before reading a window's item and again after reading its pixels, verify the window's process pid and start time still equal the binding. If ownership changed, drop that window's pixels; if none remain, fail closed. `Frame.owner` is `Some(target)` in Private mode and `None` in full screen.
5. `FrameGuard` in policy checks every returned owner: first foreign/unknown owner, target exit or pid reuse latches capture stopped for the remaining session (`frame not from the bound target` / `target exited or its pid was reused`). No further frames are requested after a latch.
6. Opening/moving/resizing/minimizing/closing the target changes `scene_epoch`; if the scene changed between policy's window snapshot/plan and the grab, the adapter returns `SceneChanged` (retryable) and drops the frame rather than emitting pixels composed against stale rects. Policy re-snapshots and re-plans.

### 4.4 Capture errors

| Error code | Meaning | Retry class |
|---|---|---|
| `not_ready` | Backend not initialized/shut down | Fatal |
| `no_interactive_desktop` | Session 0 (SSH/service) or no interactive desktop | Fatal (session) |
| `capture_unsupported` | WGC unsupported or disabled by session policy/display driver | Fatal |
| `device_lost` | D3D11 device removed/reset | Fatal (recreate only through new session in MVP) |
| `no_display` / `unknown_display` | No monitor or requested display id absent | Fatal |
| `display_changed` | Bound display key/geometry changed | Policy decision (new session) |
| `no_target_window` | Private mode has no on-screen target window | Fatal for Private capture |
| `foreign_frame` | A captured window changed owner | Fatal (fail-closed) |
| `scene_changed` | Target/display scene moved during grab | Retryable with fresh snapshot |
| `privacy_hold` | Mask certainty unavailable; frame retained, not emitted | Policy hold/retry |
| `privacy_mask_failed` | Mask query failed past hold deadline | Policy decision (pause/stop) |
| `capture_timeout` | First frame missed 2 s or grab exceeded deadline | Retryable once, then fatal |
| `encode_failed` | WIC/JPEG failure or short readback | Retryable once, then fatal |
| `invalid_region` | Plan region empty/outside display or invalid flags | Fatal (contract violation) |
| `cancelled` / `shutdown` | Stop/cancel or explicit shutdown | Terminal for operation |

### 4.5 Fixture plan (`FIX-CAP`)

| ID | Setup / action | Required outcome |
|---|---|---|
| FIX-CAP-01 | Full-screen capture of primary display fixture | Valid JPEG of bound display, dimensions cap 1920 longer edge, `owner = None`, region matches display, cursor metadata matches plan |
| FIX-CAP-02 | Full-screen after changing plan region/crop | Pixels and `Mapping` agree; out-of-display region rejected |
| FIX-CAP-03 | Private capture of fixture window overlapping another app | Only fixture pixels; other app blacked out; `owner = Some(fixture)`; windows count correct |
| FIX-CAP-04 | Private target minimized/closed/hidden before grab | `NoTargetWindow`/`ForeignFrame`, no frame, no full-screen fallback |
| FIX-CAP-05 | Target exits and pid is reused; foreign owner frame | Frame guard latches stopped permanently; later frames not requested |
| FIX-CAP-06 | Move/resize fixture between plan and grab; monitor layout change | `SceneChanged` on move; `DisplayChanged` on layout change; no stale frame emitted |
| FIX-CAP-07 | GDI/session tests: session 0, WGC unsupported, no monitor, missing D3D | Typed errors with user-actionable reason; no panic/blank frame |
| FIX-CAP-08 | Open/close WGC session | Windows yellow border appears while active and disappears after shutdown; verifiable manually (Observed) |
| FIX-CAP-09 | `WDA_EXCLUDEFROMCAPTURE` fixture window and DRM/protected surface | WDA window excluded by OS; protected surface stays black/unchanged; documented limitation test |

## 5. UI Automation contract (`WIN-UIA`)

### 5.1 Contract surface

```rust
pub trait WindowsAccessibility {
    fn tree(&mut self, permit: &ReadPermit, region: GlobalRect, frame: [u32; 2])
        -> Result<TreeSnapshot, WindowsError>;
    fn secure_field_rects(&mut self, permit: &ReadPermit) -> Result<Vec<GlobalRect>, WindowsError>;
    fn act(&mut self, permit: &ActionPermit, request: &ActRequest)
        -> Result<ActionOutcome, WindowsError>;
    fn shutdown(&mut self) -> Result<(), WindowsError>;
}

pub struct TreeSnapshot {
    pub id: SnapshotId,
    pub roots: Vec<AxNode>,       // rects already mapped into frame pixels
    pub truncated: bool,
}

pub enum ActAction { Press, Focus, Insert(SensitiveText) }

pub struct ActRequest {
    pub snapshot: SnapshotId,
    pub element: AxElement,       // policy table row addressed by role/names/rect
    pub action: ActAction,
}

pub struct ActionOutcome { pub via: &'static str } // ax-press | ax-focus | ax-value
```

`ReadPermit` is a sealed policy value for target-bound read-only access (session, target binding and purpose); `secure_field_rects` is read-only and returns only screen rectangles of secure fields, never names/values.

### 5.2 Tree read rules

1. Only top-level windows of the bound target across the same binding (pid + start time). Store apps are read from their CoreWindow, never ApplicationFrameHost. Explorer shell exclusion follows `WIN-WIN` rule 8. Other processes' nodes and subtrees are dropped.
2. One cache request per read scoped to `TreeScope_Subtree` with the UIA ControlView filter. Cached properties are: BoundingRectangle, ProcessId, ControlType, Name, HasKeyboardFocus, IsEnabled, AutomationId, HelpText, IsPassword, NativeWindowHandle; dialog properties ClassName, WindowIsModal and IsDialog (IsDialog optional on older builds). The field **value is deliberately not cached**.
3. Bounds are bounded: at most `MAX_NODES = 3000` nodes and depth `40`; exceeding either yields a truncated tree (node budget) or stops descent (depth). One read has `UIA_TREE_TIMEOUT`.
4. Control type normalization MUST match the reference mapping: button/split-button→`button`; edit→`field`; document→`document`; hyperlink→`link`; tab-item→`tab`; menu-item→`menuitem`; data-item→`cell`; list-item/tree-item→`row`; check-box→`checkbox`; radio-button→`radio`; combo-box→`combobox`; slider/spinner→`slider`; text→`text`; image→`image`; window→`window`; unknown/other→`group`.
5. Dialog detection: `IsDialog`, modal window, or a `window` control with class `#32770`. Dialog title/text summarization is bounded to 80 nodes and 200 characters, skips secure subtrees and foreign nodes, collapses whitespace and removes repeats. The same dialog text becomes the `dialog` context of elements under it; an inner empty dialog keeps the outer dialog context.
6. Value reading: `ValuePattern.Value` is read after the tree walk only for non-secure `EDIT`/`COMBO_BOX` elements not under a secure field and clipped to 200 characters. It is never read for a password field or any node under one.
7. Secure fields: `UIA_IsPassword` true, or **unconfirmed/unknown** (property read failed), is secure. A secure node MUST expose only: role `password` (in the policy element table), owner, rect, enabled, focused, and secure flag. Its name, label, placeholder, id, value, dialog text and all descendants MUST be suppressed before data crosses the adapter boundary. A secure field's own `UIA_Name` MAY be read transiently by the provider but MUST NOT appear in tables, wire JSON, errors or logs.
8. Focus in Background: if UIA reports no focused element (app in background), the adapter marks the element whose `NativeWindowHandle` equals the target's resolved focus window as focused (section 6.3). This lets policy detect that typing lands in a secure field even when the app is not foreground.
9. `secure_field_rects` returns screen physical-pixel bounds of every UIA-exposed secure field of the target app instance (all on-screen target windows) for the privacy mask. It reads only secure flag and bounding rectangle, with the bounded scan/deadline in `WIN-PRIV`. If the probe fails/times out, it returns a typed error; the caller holds the frame, never treats failure as "no secure fields".

### 5.3 Policy element table and stale target

Policy builds the wire element table from `TreeSnapshot`:

- only nodes with owner == binding; secure nodes included only if their rect has size >1 and center is inside the frame; secure node traversal stops at the secure node (no children);
- enabled controls first, disabled controls second, text/images third, each ordered by `(y, x)`; at most `MAX_ELEMENTS = 150` rows and a `truncated` flag;
- secure rows carry only `role = "password"` and frame geometry (`x,y,w,h`); all optional names/values/dialog fields are omitted from wire serialization;
- nodes whose center lies outside the frame [0,w)×[0,h) are dropped.

Stale target handling:

1. Each `TreeSnapshot` has a monotonically increasing `SnapshotId`. An action request names an element from a table built from that snapshot. Any newer tree read invalidates earlier snapshot ids for **actions**.
2. Before acting, the adapter verifies target alive/start time, resolves the element inside the stored snapshot walk using the same rules as the table (other processes and password subtrees skipped), compares role + name/label/id and rect within ±1 px, and uses the live `IUIAutomationElement` only if the element is still present. A password row is matched by role + rect only, never by name.
3. Not found, snapshot replaced, target exited, pid reused or rect/name/role changed returns `stale_target` (wire-compatible) / `TargetExited`; no action is attempted. The adapter MUST NOT search other processes or guess a nearby element.

### 5.4 Action semantics and Background focus refusals

The adapter picks exactly one UIA pattern per action; it MUST NOT try one pattern and fall through to another. `ActionOutcome.via` is one of `ax-press`, `ax-focus`, `ax-value`. (The reference `backend.rs` comment also mentions `ax-insert`, but the Rust UIA implementation emits `ax-value` for `ValuePattern.SetValue`; this contract follows the implementation's three values. Policy raises `secure_field` before typing when the focused/clicked target is a password field and the command lacks confirmation.)

| Requested action | Selection rule (first match wins) | Background constraints |
|---|---|---|
| `Press` | InvokePattern → TogglePattern → SelectionItemPattern → ExpandCollapsePattern → Focus if role is `field`/`combobox`/`document` → LegacyIAccessible DoDefaultAction → `bad_command: element has no press action` | If element is secure: any action is refused with `background_focus: a password field is focused before typing, which would steal the foreground in Background mode; click it, then type`. Press on `field`/`combobox`/`document` plans Focus and is refused with `background_focus: focusing would steal the foreground in Background mode; use coordinates or Drive mode`; Invoke/Toggle/Select/Expand/DefaultAction are allowed |
| `Focus` | `SetFocus` (`ax-focus`) | Refused with `background_focus: focusing would steal the foreground in Background mode; use coordinates or Drive mode` |
| `Insert(text)` | Requires non-secure element with ValuePattern; reads current value (not cached) and sets `current + text` via `SetValue` (`ax-value`); read-only value returns `bad_command: the field is read-only`; missing ValuePattern returns `bad_command: element takes no text`; unreadable current value returns `bad_command: could not read the current field value` | Secure fields: refused with `bad_command: secure text fields are never read or typed by element`. `SetValue` is allowed for non-secure fields |
| Secure field (`IsPassword`) | `Focus`/`Press` → Focus only; `Insert` refused | All actions on a secure field are refused with the exact `background_focus: a password field is focused before typing, which would steal the foreground in Background mode; click it, then type` message because they would focus it and can steal foreground |

Background mode never steals foreground focus. Any action that only makes sense by focusing is recoverably refused with the reference `background_focus` code/message; policy/planner may work around it by click + confirmed typing. A failed action never partially sets a value through a second pattern.

### 5.5 Threading, errors and fixtures

- COM is initialized MTA on the UIA worker. All `IUIAutomation` calls, cache requests, `GetCachedChildren` and pattern invocations happen on that worker. No COM interface crosses threads. A `DeadlineExceeded` marks the worker unhealthy; a timed-out `act` is not retried automatically.
- Error codes: `uia_unavailable`, `access_denied` (UIPI/higher-integrity target), `target_exited`, `stale_target`, `bad_command: ...`, `background_focus: ...`, `secure_field`, `deadline_exceeded`, `cancelled`, `shutdown`. Error text never contains secure field metadata.
- Fixture plan (`FIX-UIA`):

| ID | Setup / action | Required outcome |
|---|---|---|
| FIX-UIA-01 | Win32 fixture with Name edit, Password edit (known sentinel), button, checkbox, disabled button, read-only edit | Table has controls in policy order; password row is role+frame only; sentinel and password name/id never appear in JSON/log |
| FIX-UIA-02 | Secure field with child nodes and focused flag | Subtree suppressed; focus flagged; `types_into_secure` true when focused/clicked |
| FIX-UIA-03 | Dialog fixture (`#32770`, modal, IsDialog) and large tree (>150 elements, >3000 nodes) | Dialog text propagated/capped; truncation flags; traversal budgets hold |
| FIX-UIA-04 | Other-process overlay window and Store app frame | Foreign nodes dropped; Store app read from CoreWindow; no other process data |
| FIX-UIA-05 | Stale element after move/rename/close/pid reuse/new tree read; password row move | `stale_target`; password matched by role+rect; no fallback action |
| FIX-UIA-06 | Press/check/select/expand/legacy/default-action/read-only/unsupported cases | Exactly one expected pattern and correct `via`; errors match codes/messages |
| FIX-UIA-07 | Background mode focus/Press-field/password actions | Recoverable `background_focus`/`secure_field`; Invoke/SetValue still succeed |
| FIX-UIA-08 | Elevated target / UIA COM unavailable / hung provider | `access_denied`/`uia_unavailable`/deadline; no wrong-process read; no auto-retry of timed-out act |

## 6. Input contract (`WIN-INP`) — Dry-run and Background

### 6.1 Contract surface

```rust
pub enum ExecuteMode { DryRun, Background } // Drive/Guide post-MVP; see section 12

pub trait WindowsInput {
    fn held(&self) -> Vec<String>;
    fn execute(&mut self, permit: &ActionPermit, batch: &ApprovedInputBatch,
               cancel: &StopToken) -> Result<InputOutcome, WindowsError>;
    fn release_all(&mut self) -> Result<Vec<String>, WindowsError>;
    fn let_go(&mut self) -> Result<Vec<String>, WindowsError>;
    fn shutdown(&mut self) -> Result<(), WindowsError>;
}

pub struct SensitiveText(String); // redacted Debug/Display/Serialize; never logged in clear
pub struct InputOutcome {
    pub via: &'static str,        // "pid-events" (Background)
    pub posted: u32,
    pub released: Vec<String>,
}
```

`ApprovedInputBatch` contains only policy-validated `PlannedEvent`s (or element action requests), mode `Background`, target binding, and a bounded batch deadline. Typed payloads use `SensitiveText`. `StopToken` is a cheap cloneable policy-owned cancellation token checked before each event and during sleeps (at least every 50 ms).

### 6.2 Dry-run

- In `DryRun`, policy MUST NOT call `execute`, `act` or any mutation method. Capture and UI Automation reads are allowed after consent; validation/planning reports would-be actions. Tests use a spy backend asserting zero mutation calls.

### 6.3 Background rules

1. Background requires a bound target and never moves the cursor, never calls `SendInput`, never changes global keyboard state and never activates the target window. Window messages are posted only to windows verified to belong to the target instance (pid + live start time equal binding).
2. Element actions prefer UIA patterns (`WIN-UIA`). Raw event fallback uses `PostMessageW`:
   - Mouse/scroll: preflight every coordinate with `WindowFromPoint`; each hit window MUST belong to the target or the whole batch fails with `off_target_window` and **nothing is posted**. Convert to client coordinates with `ScreenToClient` for button messages; wheel messages keep screen coordinates. `MouseMove` only updates the planned point and posts no move by itself (pointer never moves). Right/middle/left button down/up and wheel/horizontal-wheel deltas match the reference signs/units.
   - Keyboard/text: resolve the target's key window once per batch: target thread's `hwndFocus`, else `hwndCaret`, else `hwndActive`, else the target's topmost window; each candidate MUST belong to the target, otherwise `off_target_window` and nothing posted. Post `WM_KEYDOWN`/`WM_KEYUP` with virtual key, scan code and extended flag, and `WM_CHAR` for Unicode units. A punctuation key needing the layout in Background becomes its character; newlines and tabs become Return/Tab key events. Modifier chords (ctrl/shift/alt/win) are refused with `bad_command: shortcuts with modifiers need drive mode on Windows`.
3. Preflight the entire batch before posting the first message (target liveness, focus window, every point, modifier rule, message synthesis). A batch that fails preflight posts zero messages. If `PostMessageW` fails mid-batch or cancellation arrives between events (checked at least every 50 ms and before each event), stop dispatching remaining events, post compensating key-up/button-up messages for any unpaired down already posted, and return `DeliveryFailed { posted, reason }` or `Cancelled { posted, released }`.
4. `held()` returns virtual key/button names currently held by the agent. `release_all()` and `let_go()` are idempotent, bounded by `INPUT_RELEASE_TIMEOUT`, send compensating ups to the last target window, clear tracked state even if Windows blocks a release, return released names and report `ReleaseFailed` with the count if incomplete. Policy calls them on Esc twice, user takeover, failed batch and exit. In Background `let_go` equals `release_all`; moving a held button back to its down point is a Drive-only future rule.
5. Typed text privacy: `SensitiveText`'s `Debug`/`Display`/serialization prints `[typed N chars]` (or equivalent redaction). Backend errors, logs and diagnostics MUST NOT contain the clear typed payload, including when a post fails. Policy performs confirmation summaries and local scrub-to-wire redaction.

### 6.4 Deferred Drive and Guide seams

- Drive (real `SendInput` pointer/keyboard) is post-MVP. Its contract is not required for MVP implementation; any implementation must add a policy-approved `Drive` mode with explicit drive consent, `EVENT_TAG` in `dwExtraInfo`, cursor/foreground checks in Private mode, modifier guard excluding agent-held keys, 15 ms per-character pacing with a 1,000-character typed cap, per-character user-input/focus checks and held-input release. The reference evidence is in `clients/windows/src/keys.rs` and `win/input.rs`; none of it was executed on a real desktop for T-005.
- Guide (answer/overlay drawing) is post-MVP; it is read-only and `check_mode` MUST refuse acting commands in Guide. No overlay contract is created here.

### 6.5 Fixture plan (`FIX-INP`)

| ID | Setup / action | Required outcome |
|---|---|---|
| FIX-INP-01 | Background click/type/press on Win32 fixture | Fixture logs expected messages/actions; cursor position and foreground window unchanged; outcome `via = pid-events` or UIA `ax-*` |
| FIX-INP-02 | Point over another app; point outside target; target closes mid-batch | `off_target_window`/`TargetExited`; zero posts when preflight fails |
| FIX-INP-03 | Modifier chord in Background; UIA password/field focus action | `bad_command`/`background_focus`; no pointer move or foreground change |
| FIX-INP-04 | Cancel between mouse-down and mouse-up / during typed batch | Remaining events cancelled; matching up posted; `Cancelled` counts returned; no stuck button |
| FIX-INP-05 | Secret string sentinel in failure path and debug output | Sentinel absent from errors/logs/Debug formatting; redaction marker present |
| FIX-INP-06 | `release_all`/`let_go` with no holds, with holds, with blocked SendInput fake | Idempotent, names returned, state cleared, release failure reported bounded |
| FIX-INP-07 | Dry-run spy backend | Zero `execute`/`act` calls; capture/read still possible after consent |
| FIX-INP-08 | Elevated target and session 0 (manual/integration) | `access_denied`/`off_target_window` typed failure; no crash |

## 7. Emergency stop, input monitor and takeover contract (`WIN-STOP`)

### 7.1 Policy arbiter semantics (Verified reference preserved)

`KillSwitch` opens a **1.0 s** window: two Escape key-down events with `0.0 <= t2 - t1 <= 1.0` trigger `KillAll`; a later Escape starts a new attempt. Agent-generated input carries `EVENT_TAG = 0x05C7_D1FE` in `dwExtraInfo` and is ignored by the arbiter. With `agent_busy` true, one Escape/key-down/mouse-down/scroll or three mouse moves within 0.25 s produces `Interrupt` (user takeover); key/mouse-up events and moves when idle are ignored. Esc twice can trigger stop in every mode even when idle. `Interrupt` cancels queued commands and releases held input; `KillAll` latches stop for the rest of the session.

The monitor implementation MUST:

1. Install `WH_KEYBOARD_LL` and `WH_MOUSE_LL` with `SetWindowsHookExW` on its dedicated thread, then run `GetMessageW`/translate/dispatch. Both hooks must install within `HOOK_INSTALL_TIMEOUT`; failure aborts session startup before any acting (typed `InputMonitorUnavailable`).
2. Never swallow an event (`CallNextHookEx` unconditionally). Convert key down/up and mouse move/down/up/wheel events into `UserEvent { kind, tag, t }`; unknown messages are ignored. Agent `SendInput` is tagged; Background `PostMessageW` messages do not traverse these hooks and are not user events. Input injected by any other program has another tag and counts as user input (safe side).
3. Forward events without blocking the hook callback. The queue MUST NOT drop Escape or other user events; session polling drains it between brain messages and before each action. One monitor exists per process.
4. `GetMessageW` returning `-1` is a failure, not a message (`Pumped::Failed`): mark hooks lost, emit two synthetic Escape events at `t` and `t + 0.01` so the arbiter returns `KillAll`, set the typing input counter to `u64::MAX`, unhook and exit the loop. Losing hooks MUST stop the session exactly as Esc twice does; the stop report records `HooksLost`.
5. `Monitor::drop` asks the hook thread to quit with `WM_QUIT`; the thread unhooks itself. No hook survives process exit.

### 7.2 Stop execution deadline

On `KillAll`, user takeover, UI Stop button, session lock/disconnect or backend fatal failure, policy MUST, within `STOP_DEADLINE = 1 s`:

1. issue no new `ActionPermit` and atomically cancel queued actions/confirmations (pending confirmation resolves **Deny**);
2. cancel any in-flight Background batch at the next event/checkpoint, ensuring posted downs receive matching ups;
3. call `let_go()` then `release_all()` on input and include released names in the stop report;
4. stop capture/emission and discard held frames (no frame sent after stop);
5. produce `StopReport { reason, triggered_at_ms, acknowledged_at_ms, cancelled_actions, released_input, within_deadline, degraded }`.

If a Windows call stalls past the deadline, policy reports `within_deadline = false` and continues cleanup; it MUST NOT claim a clean stop. Escape twice while a confirmation dialog is open MUST still work because hooks are process-global, not dependent on dialog focus. Confirmation default remains deny even if the UI is not responding.

### 7.3 Known stop degradation

Windows low-level hooks do not receive keyboard input aimed at a higher-integrity (administrator/elevated) foreground window, and hooks/WGC do not operate on the secure desktop (UAC/lock screen). The contract therefore requires:

- detect and warn when the foreground window has higher integrity than Skyfall (`ElevationGap` degradation in readiness), and surface the UI Stop control as the secondary stop path;
- on workstation lock/disconnect (`WM_WTSSESSION_CHANGE` or equivalent), stop dispatching, release held input, stop capture and do not capture the lock/secured desktop; require resume/new consent after unlock;
- document `Escape twice` guarantee as **normal-integrity desktop only** until an elevated helper/uiAccess design is accepted post-MVP. Automatic fixture tests cover normal desktop; elevated/UAC behavior is manual checklist evidence in T-010/T-015.

### 7.4 Fixture plan (`FIX-STOP`)

| ID | Setup / action | Required outcome |
|---|---|---|
| FIX-STOP-01 | Fake hook event stream: two user Escapes ≤1 s; slow pair >1 s | `KillAll` only inside window; second pair triggers; state latches |
| FIX-STOP-02 | Agent tagged Escape twice | Ignored by arbiter; session keeps running |
| FIX-STOP-03 | Real desktop: user presses Esc twice during fixture session | Session stops within 1 s; stop report has released input | 
| FIX-STOP-04 | User key/mouse/scroll/3 moves during acting; idle events | `Interrupt`/`Ignore` per arbiter; takeover cancels rest of batch |
| FIX-STOP-05 | Hook thread `GetMessageW = -1`, hook install failure | Synthetic two-Esc `KillAll`/fatal startup error; no stuck session |
| FIX-STOP-06 | Esc twice with confirmation open; stop while input held | Confirmation resolves deny; held input released or release failure reported; no new action permit |
| FIX-STOP-07 | Elevated foreground and lock screen (manual) | Warned degradation; stop button works; no capture of lock desktop; limitation recorded |

## 8. Privacy filtering contract (`WIN-PRIV`)

Privacy is a policy requirement, not a model behaviour. This contract fixes frame filtering, UI data filtering, typed-text handling and holds.

### 8.1 Frame emission invariant

**No frame is emitted to the model or wire unless every required privacy check for that frame has completed and all resulting mask rectangles have been applied before JPEG encoding.** If certainty is unavailable, the frame is **held** (not sent). A held frame never falls back to an unmasked frame.

The capture permit contains the policy's privacy plan:

```rust
pub struct CapturePlan {
    pub region: GlobalRect,
    pub keep: Option<Vec<GlobalRect>>,       // Private: target window rects only
    pub windows: Option<u32>,
    pub hide: Vec<GlobalRect>,               // password-manager rects read before grab
    pub hide_password_managers: bool,        // default true
    pub mask_secure_fields: bool,            // default true
    pub secure_field_rects: Vec<GlobalRect>, // policy-approved focused/scan rects
    pub cursor: CursorCapture,
}

pub struct PrivacyStamp {
    pub password_managers_masked: bool,
    pub secure_fields_masked: bool,
    pub focused_field_checked: bool,
    pub masked_rect_count: u32,
    pub hold_reason: Option<PrivacyHoldReason>,
}

pub enum PrivacyHoldReason {
    FocusUnreadable,
    FocusBoundsMissing,
    UiaUnavailable,
    PasswordManagerListUnavailable,
    ScanCappedForFocusedDocument,
    BrowserDocumentUnreadable,
    SceneChangedDuringMask,
}
```

### 8.2 Password-manager windows

- Default-on blackout of on-screen password-manager windows in **both** scopes before JPEG. Normalization is case- and punctuation-insensitive: take the app image basename, strip any `.exe` suffix, lower-case and keep alphanumerics only, then prefix-match (`starts_with`) against `1Password`, `Bitwarden`, `KeePassXC`, `KeePass`, `Dashlane`, `LastPass`, `Proton Pass` and `CredentialUIBroker` (same list/order as `privacy::PASSWORD_MANAGER_APPS`); plus Explorer windows whose normalized owner starts with `explorer` and whose normalized title is exactly `Credential Manager`. A browser titled "Credential Manager" is not masked by the title rule.
- Only the **visible** portion is masked: an opaque, captured, on-screen window in front covers it; a window with `WS_EX_LAYERED`/`WS_EX_TRANSPARENT` or non-`WDA_NONE` display affinity is treated as see-through/excluded from capture and does not cover the vault. An unreadable display affinity counts as excluded so it never leaves a vault uncovered.
- The list is read before the grab (into `plan.hide`) and again immediately after the grab; the union is blacked out, so a password manager opened during the grab is covered. Blackout is rounded outward to pixels and limited to `region`; full-screen and Private frames both use it.
- `--show-password-managers`/explicit user setting may set `hide_password_managers = false`; policy records this explicitly. It is never model-controlled.
- If password-manager enumeration fails when hiding is required, the frame is held with `privacy_hold` and the reason `password_manager_list_unavailable`; it is not sent with an assumed empty list.

### 8.3 Secure-field masking (resolves the G-05/C-04 gap at contract level)

The Rust reference lacks Swift's frame-level secure-field mask. Skyfall MVP MUST implement the following Windows contract; T-010 verifies it on fixtures and records any remaining app-matrix limitations:

1. **Focused field fails closed.** For every frame, the privacy probe asks UI Automation for the focused element (system-wide/foreground app for full screen; bound target app/windows for Private) with `PRIVACY_FOCUS_TIMEOUT`. If the focused element is a secure field with valid bounds, mask its screen rect. If the probe errors, times out, returns unreadable role or missing/empty/non-finite bounds, the frame is **held**. "Accessibility/UIA unavailable" is never treated as "no password field".
2. **Best-effort scan masks other secure fields.** A bounded scan of the source app (Private target or foreground app for full screen) collects bounds of UIA-exposed `IsPassword` controls without reading their values/names. Scan budget is `PRIVACY_SCAN_BUDGET`; results are cached per process instance for at most 0.5 s and refreshed asynchronously. A capped/expired scan never hides the focused-field result; if a scan is capped, policy logs a local warning ("password scan stopped at limit; fields past it are not hidden"). For Private capture only target app windows are scanned; for full screen the focused app's windows and focused element are checked, and other apps' custom secure surfaces remain a documented limitation unless UIA reports them.
3. **Browser/WebView2/Electron documents fail closed.** When the focused element is a document/web content (or the app exposes a UIA tree only on request, as Chromium/Electron can), the probe resolves focus inside the document or checks the document subtree for secure fields within budget. If the document shows no accessible content, the check fails/times out or reaches its cap without a clean result, the frame is held until a clean check or the user's recovery action. Asking a Chromium/WebView2 process for its accessibility tree and restoring it afterwards is allowed, but a failure to restore/verify must not unlock frames.
4. **Mask geometry.** All secure-field and password-manager rects are converted to global physical pixels, clipped to `plan.region`, and blacked out outward before JPEG. A secure field whose bounds are missing/empty is a hold, not a skip. A scene change between policy snapshot/mask and grab returns `SceneChanged` so stale field geometry cannot leak (section 4).
5. **Frame hold semantics.** While held, no frame leaves the adapter. Policy retries the privacy check if it is transient (every ≤250 ms) and keeps a user-visible "Screen paused: ..." reason (for example "a password field is focused", "can't check the focused element", "UIA unavailable", "privacy scan stopped at its limit"). After `PRIVACY_HOLD_DEADLINE` without resolution, the session pauses the run and asks the user to act (click into the app, close the browser dialog) or stop; it does not auto-send. A closed/empty target in Private mode is `NoTargetWindow`, not a privacy hold.
6. **Privacy stamp.** `Frame.privacy` records `{ password_managers_masked: bool, secure_fields_masked: bool, focused_field_checked: bool, masked_rect_count: u32, hold_reason: Option<PrivacyHoldReason> }`. Tests assert a held frame has no stamp/frame delivered; delivered frames have all required checks true.

### 8.4 Protected surfaces, own UI and data

- Skyfall's own UI windows (confirmation prompt, stop control, overlay) MUST set `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` while capture is active so Skyfall does not capture its own UI into model frames. Windows with display affinity other than `WDA_NONE` are excluded from WGC capture; their behaviour (transparent/black) is verified with FIX-CAP-09 and recorded as an OS limitation, not assumed.
- DRM/protected media may appear black in WGC; capture MUST NOT attempt to bypass protected content. The lock screen/UAC secure desktop is not captured (session lock stops capture).
- UI Automation wire table and diagnostics MUST satisfy the secure-field and foreign-process suppression rules in `WIN-UIA`; password values are never read. Plain field values are read only for non-secure edit/combo controls, clipped to 200 chars.
- Typed text is `SensitiveText` in input/backend boundaries and scrubbed by policy in confirmation summaries, logs and diagnostics (reference `typed.rs` pattern `[typed N chars]`). No telemetry is enabled by default.
- Consent: policy MUST have explicit `ConsentGrant` before any frame is captured/emitted or any context is sent. Local-only inference is disclosed and observable; hosted recipients are disclosed before egress.

### 8.5 Fixture plan (`FIX-PRIV`)

| ID | Setup / action | Required outcome |
|---|---|---|
| FIX-PRIV-01 | Password edit focused with plaintext/sentinel visible | Pixel rect of field blacked out in delivered frame; sentinel absent from UIA table/wire/logs |
| FIX-PRIV-02 | Password edit unfocused; second field in scan; click moves focus | Best-effort scan masks fields; focus move invalidates/refreshes masks; scene change retried |
| FIX-PRIV-03 | UIA focus probe timeout/error/missing bounds/COM unavailable | Frame held; no unmasked frame sent; user-visible hold reason; resume after recovery |
| FIX-PRIV-04 | Browser/WebView2 login page with focused password field; document hidden/capped | Focused password masked; hidden/unknown page holds until clean check; passes only after verified clean check |
| FIX-PRIV-05 | Password-manager window opened before/after grab; vault under opaque/layered window | Both scopes mask visible vault parts before JPEG; window opened mid-grab covered; layered window does not create an unmasked hole |
| FIX-PRIV-06 | Password-manager list read fails | Hold, never assume empty; no frame delivered |
| FIX-PRIV-07 | WDA-excluded window, Skyfall own UI, DRM fixture | Own UI excluded from frames; WDA window behaves as OS-defined; protected content not bypassed; held frames never emitted |
| FIX-PRIV-08 | Typed secret in successful and failed Background input; UIA error text | Sentinel absent from errors/logs/debug output; `[typed N chars]` present in confirmation scrub |

## 9. Readiness, permissions and session lifecycle (`WIN-READY`)

### 9.1 Capability report

```rust
pub enum DegradeCode { ElevatedForeground, PrivacyHold, DisplayLayoutChanged }

pub enum CapabilityState {
    Ready,
    Degraded { code: DegradeCode, detail: String }, // e.g. ElevatedForeground, PrivacyHold
    Unavailable { code: ErrorCode, detail: String, recovery: String },
    PermissionDenied { operation: Operation, detail: String, recovery: String },
}

pub struct WindowsReadiness {
    pub interactive_desktop: CapabilityState,
    pub capture_supported: CapabilityState,
    pub display_count: usize,
    pub ui_automation: CapabilityState,
    pub input_monitor: CapabilityState,
    pub target_binding: Option<TargetBinding>,
    pub privacy_scan: CapabilityState,
    pub degradations: Vec<DegradeCode>,
}
```

Readiness is checked before any capture/acting and rechecked when session/desktop state changes:

- `ProcessIdToSessionId(own pid) == 0` → `no_interactive_desktop` (SSH/service logon has no desktop).
- `GraphicsCaptureSession::IsSupported` false or error → `capture_unsupported` with the exact error and recovery text; D3D11 device/encoder initialization failures are explicit `device_lost`/`not_ready`, not a false "Windows too old".
- A display must exist; Private mode requires an on-screen target window and a bound display.
- UIA COM (`CUIAutomation`) failure → `uia_unavailable`; higher-integrity target can yield `PermissionDenied`/`access_denied`.
- Hooks must install for any session that can act or capture (Esc twice is an always-available stop gate); installation failure aborts startup with `InputMonitorUnavailable`.
- Readiness exposes `ElevatedForeground` warning and privacy-hold state to UI. Backend cannot silently continue with a missing safety capability.
- Session lock/disconnect transitions to stopped/held capture and releases held input; unlock requires a fresh readiness check and policy resume/new consent. No capture of the lock screen or secure desktop.

### 9.2 Permission and failure matrix (`FIX-READY`)

| ID | Condition / action | Required outcome |
|---|---|---|
| FIX-READY-01 | Session 0, WGC unsupported, no monitor, D3D failure | Typed unavailable reason with recovery; no capture/act attempted |
| FIX-READY-02 | Hook install failure within timeout | Startup aborted with `InputMonitorUnavailable`; no partial session |
| FIX-READY-03 | UIA/access denied, elevated target, target closed before bind | Typed permission/availability error; target selection diagnostic bounded |
| FIX-READY-04 | Lock/unlock, UAC prompt, foreground elevation change | Stop + release on lock; degraded warning on elevation; no lock-screen capture; resume path |
| FIX-READY-05 | Consent absent / denied / revoked | `consent_missing`; backend receives no `CapturePermit`; no frame captured |

## 10. Fixture application and verification matrix

### 10.1 Controlled fixture application ("SkyfallFixture")

A small Windows test application owned by the future `skyfall-windows` test harness (T-010) MUST provide:

- a unique executable file name and one top-level window with known bounds/title;
- a Name edit (plain text), Password edit (`ES_PASSWORD`, known sentinel value never echoed to logs), read-only edit, Push button, Checkbox, Toggle/Expand/Select controls where UIA patterns exist, classic Win32 legacy button for default-action fallback, and a dialog button opening a `#32770`/modal dialog;
- window-message logging (received click/key/char/down/up, coordinates, target window identity) and UIA action logging to an in-memory/file channel the test can inspect;
- deterministic resize/move/minimize/close and a "reject/ignore posted messages" mode to test Background fallback failures;
- helper windows/processes for overlapping other-app pixels, password-manager process/title simulation, layered/transparent and `WDA_EXCLUDEFROMCAPTURE` windows, DPI/scale cases and a separate elevated instance for manual checks;
- a small WebView2/Chromium login page with a password input for browser/privacy fixtures (may be a separate optional fixture app if the runtime is unavailable in CI; absence must be reported, not silently skipped as pass).

All automated fixture tests run in an interactive Windows desktop session and MUST NOT require Python or Swift at runtime. Pure decision tests run on any OS; desktop integration tests are gated by a Skyfall-specific environment flag and run on the Windows CI runner. Manual tests are listed with explicit checkboxes and evidence artifacts.

### 10.2 Consolidated test matrix

| Contract | Automated pure tests | Windows fixture/integration tests | Manual / environment checks |
|---|---|---|---|
| `WIN-WIN` | Enumeration decisions, Store attribution, selection/refusal, start-time liveness, shell filter, stale diagnostics | FIX-WIN-01..07 against fixture windows/processes | UAC/elevated window selection; multiple virtual desktops |
| `WIN-CAP` | Crop/composite/frame mapping, scale/display bounds, capture-unavailable messages, frame guard/privacy math | FIX-CAP-01..07, 09 against WGC fixture | FIX-CAP-08 yellow border; monitor hotplug/DPI/remote session; protected media |
| `WIN-UIA` | Role mapping, cache/property set, secure suppression, dialog text, element table/ordering, locate/stale, pattern selection | FIX-UIA-01..08 on Win32/Store/WUI fixture | Chromium/WebView2/Electron/Store app matrix; hung/elevated targets |
| `WIN-INP` | Background message synthesis, point/focus preflight, cancellation/compensation, release state, `SensitiveText` redaction | FIX-INP-01..07 on fixture; cursor/foreground invariants | Elevated target; non-US keyboard layouts; apps that ignore posted messages |
| `WIN-STOP` | Kill/arbiter timing, tagged input, hooks-lost events, stop report deadlines | FIX-STOP-01..06 with real hooks/fixture | Elevated foreground/UAC/lock screen; stop while modal confirmation open |
| `WIN-PRIV` | Password-manager rules/visible parts/blackout outward; focused-field decision table; hold reasons; secure table serialization | FIX-PRIV-01..08 incl. WebView2 fixture where available | Browser/Electron/custom canvas password surfaces; DRM; lock screen |
| `WIN-READY` | Capability-state mapping and startup gates | FIX-READY-01..05 | Elevation warning, session lock/unlock, clean-machine readiness |
| `WIN-POL` | Policy verdict ordering, deny-default, sealed permits compile-fail/refusal tests, dry-run zero-mutation, no other process read | Cross-contract tests asserting no backend method without permit; no frame before consent | Adversarial confirmation/deny and secret-leak audit |

### 10.3 Existing reference evidence to preserve

The existing Rust Windows E2E names at baseline (`private_background_session_types_and_presses_through_ui_automation`, `full_screen_capture_sends_the_primary_display`, `the_hooks_see_the_users_escape_twice_and_ignore_the_agents`, `drive_holds_are_tracked_released_and_kept_on_the_target`) are reference expectations only. T-010 MUST port/replace the first three against the fixture without Python, add the failure/privacy/ready cases above, and NOT treat Drive as MVP; its existing test may remain reference evidence for the deferred Drive contract.

## 11. API alternatives and decisions

| Concern | Chosen contract direction | Alternatives considered | Decision status / evidence |
|---|---|---|---|
| Screen capture | Windows.Graphics.Capture per monitor/window + D3D11 staging + WIC | DXGI Desktop Duplication (monitor only, no private window), BitBlt/PrintWindow (occlusion/DRM/app support), Python mss | Candidate from Verified Rust source; contract fixes privacy/display fail-closed rules; no runtime performance claim yet |
| Display topology | `EnumDisplayMonitors` + bound `DisplayKey` fail-on-change | `QueryDisplayConfig`/`GetDisplayConfigBufferSizes` for topology details, DXGI output enumeration | Simple reference path; topology edge cases remain manual/Unknown; revisit for multi-GPU/hotplug |
| Accessibility | UI Automation COM (ControlView cache, MTA worker) | MSAA/IAccessible legacy, WinAppDriver/WebDriver, vision-only | Candidate from Verified Rust source; stale/secure/dialog rules fixed; browser/Electron coverage Unknown until fixture |
| Input, Background | UIA patterns first; `PostMessageW` target-only fallback | `SendInput` (moves pointer/foreground; deferred Drive), `SendMessage`, raw HID, PowerShell automation | Candidate from Verified Rust source; preflight transaction, no pointer move; elevated/modifier limitations recorded |
| User input monitor | `WH_KEYBOARD_LL` + `WH_MOUSE_LL` dedicated message-loop thread | Raw Input (window-targeted, elevation limits), `RegisterHotKey` (combo conflicts), polling `GetAsyncKeyState` | Verified Rust source; unfiltered pass-through, tagged agent input, fail-safe hooks loss; elevation gap not solved |
| Privacy masking | UIA focused-field fail-closed + bounded secure-field scan + password-manager blackout + frame holds | DWM thumbnails/exclusions, OCR/vision, only UIA value suppression, only password-manager blackout | Contract requires stronger than current Rust (closes G-05/C-04 at contract level); browser/custom-surface coverage Unknown |
| Secret/typed text | `SensitiveText` redacted at backend boundary; policy scrubs logs/wire | plain String with call-site scrubbing | Contract-level wrapper required; T-007 implements type; reference has `typed.rs` partial scrubbing |
| OCR | Deferred post-MVP seam; model vision is MVP assumption (PR-026) | Windows.Media.Ocr/OcrEngine, Tesseract, ONNX OCR | No OCR contract required for MVP; do not block T-010; choose only if T-008 task suite shows vision gap |
| Engine/model | Provider-agnostic boundary; T-004 compared, T-008 produces proof evidence; final designation is a separate owner decision | — | Not T-005 scope; no engine selected or model loaded |

## 12. Unresolved OS limitations and deferred seams

These are explicit limits of the Windows contract, not hidden defaults. Each has a follow-up owner.

| ID | Limitation | Impact / mitigation | Follow-up |
|---|---|---|---|
| L-01 | Low-level hooks do not receive input aimed at higher-integrity foreground windows; UAC/secure desktop is separate | Esc-twice may be missed on elevated windows; readiness warns and UI Stop is secondary; UAC should be avoided or explicitly confirmed | T-010 manual tests; optional elevated helper/uiAccess post-MVP; T-015 release evidence |
| L-02 | WGC capture stops/blackens on lock screen, secure desktop, unsupported/remote/virtual displays; DRM content may be black | Session must stop on lock/disconnect; capture unavailable/device failure typed; protected content not bypassed | T-010/T-015 environment matrix |
| L-03 | UIA is not available/complete in every app; Chromium/Electron may need accessibility tree activation; custom/canvas controls may omit password/role info | Privacy focused check fails closed (frame held); element table may be sparse; browser/Electron/custom surfaces need fixture evidence | T-010 WebView2/Chromium fixture; T-015 app matrix; T-008 vision task suite determines if OCR is needed post-MVP |
| L-04 | UIA COM calls to a hung/elevated target cannot be cancelled reliably | Worker isolation + deadlines + unhealthy worker; no auto-retry of mutating act; frame holds prevent blind capture | T-010 hung-target fixture; T-007 worker lifecycle |
| L-05 | Windows Terminal and ApplicationFrameHost cannot be safely bound in Private mode; Store frame attribution depends on real ApplicationFrameHost/CoreWindow | Explicit refusals; Store app target uses app image/CoreWindow; suspended frames stay with host | Preserve refusal messages/diagnostics; fixture test |
| L-06 | Background posted messages are ignored by some apps; modifier chords require Drive; elevated target PostMessage may be denied | Typed domain errors; planner can report unsupported; Drive/Guide deferred | T-010 app compatibility matrix; Drive contract post-MVP |
| L-07 | Display binding is session-fixed; moving target to another monitor requires new session; per-monitor DPI scale reported as 1.0 | Explicit `DisplayChanged` fail-closed instead of silent sharing; mapping stays physical pixels | T-010 monitor-move fixture; revisit multi-monitor UX in T-006/T-012 |
| L-08 | Password-manager detection is name/title based (process image and exact Explorer title); custom browser password UI/canvas fields may not be UIA-reported | Known list + focused fail-closed + bounded scan; hold on uncertainty; no complete parity claim for unexposed surfaces | T-010/T-015 privacy matrix and release wording |
| L-09 | WGC shows the system yellow capture border while a stream is open and may include the cursor | User sees live capture indicator; cursor policy explicit; cannot turn system border off | Manual UX check T-010/T-012; disclose in onboarding |
| L-10 | Own UI exclusion uses `WDA_EXCLUDEFROMCAPTURE`; other windows with WDA/excluded affinity behave OS-defined | Skyfall UI sets affinity; WDA-excluded windows verified; do not assume transparency semantics | FIX-CAP-09/PRIV-07, T-010 verification |
| L-11 | Session 0/SSH/service sessions have no desktop; no WGC support | Typed `no_interactive_desktop`/`capture_unsupported`; readiness recovery text | T-010 CLI readiness tests |
| L-12 | Secure-field masking applies to UIA-exposed fields; non-UIA apps/games/remote-desktop surfaces are best-effort; focused probe can hold capture indefinitely by design | Fail closed on focus uncertainty; local hold reason; bounded hold deadline pauses run and requires user action; release claims bounded | T-010 browser/custom fixture; T-015 privacy audit |
| L-13 | OCR is absent in all reference implementations; no OCR engine selected | Post-MVP seam only: `skyfall-windows` may later expose a `TextRecognition` adapter behind policy; it MUST NOT be required for MVP acceptance | T-008 task evidence; PR-026 post-MVP decision |
| L-14 | Drive and Guide are post-MVP | MVP `ExecuteMode` has only DryRun/Background; Guide never acts; Drive requires a separate consent/held-input/SendInput contract | T-006/T-010/T-011; future ADR/contract |

### 12.1 Disposition of open product decisions touched by T-005

- **U-02 (hardware/CPU fallback):** T-005 fixes operation deadlines and fail-closed capability reporting but does not choose hardware classes or claim performance; measurement remains T-008/T-015.
- **U-04 (confirmation/deny matrix):** T-005 fixes the policy boundary, verdict ordering, deny-by-default timeout, no-bypass permits and confirmation categories; the complete rule catalogue and fixtures remain T-009 implementation scope.
- **U-05 (privacy masking scope):** T-005 resolves the contract for UIA-exposed secure fields (focused-field fail-closed, bounded scan, browser/document hold, password-manager window blackout, frame holds); verification of browser/Electron/custom surfaces and honest release wording remain T-010/T-015.

## 13. T-005 acceptance verification

| T-005 acceptance criterion | Evidence in this document |
|---|---|
| A new implementer can build each contract without guessing ownership, safety policy or error semantics | Sections 1–9 define sealed policy permits, ownership/threading, exact type shapes, deadlines, mode/confirmation rules, error/retry classes, action selection, focus chain, holds, stale-target and stop semantics. |
| Scope includes typed inputs/outputs, threading/lifetime, permission failures, protected content, stale targets, cancellation and fixtures | `WIN-WIN`, `WIN-CAP`, `WIN-UIA`, `WIN-INP`, `WIN-STOP`, `WIN-PRIV`, `WIN-READY`; threats/failures in error tables, limitations L-01–L-14 and fixture matrices. |
| OCR is a deferred post-MVP seam and does not block MVP contract | Sections 11–12 (`L-13`, PR-026); no OCR dependency or type requirement in MVP contracts. |
| No contract bypasses the policy layer | Section 2 sealed `CapturePermit`/`ActionPermit`, policy authority map, mode/confirmation rules, `FrameGuard`, dry-run zero-mutation and policy tests in section 10. |
| API alternatives and unresolved OS limitations are recorded in `INV-003` | Sections 11 and 12, including elevation/hook, capture/protected, UIA/worker, background input, privacy and OCR limits. |
| Each contract has a fixture and failure-case plan | Per-contract tables `FIX-WIN`, `FIX-CAP`, `FIX-UIA`, `FIX-INP`, `FIX-STOP`, `FIX-PRIV`, `FIX-READY` and consolidated matrix section 10. |

No production backends were implemented, no Rust workspace was created, no application code was modified, no inference engine was selected and no model was downloaded/loaded/executed. Verification for T-005 was static document/source correction only; Windows runtime evidence remains owned by T-010/T-015.
