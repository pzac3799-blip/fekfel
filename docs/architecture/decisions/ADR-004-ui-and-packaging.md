# ADR-004 — Windows UI and packaging approach

- Status: Accepted (selection; T-012/T-014 proof gates remain blocking conditions)
- Date: T-006 contract pass (repository working tree; see `STATUS.md`)
- Decision owner: Architecture / T-006

## Context and constraints

T-002 requires a minimal native Windows 11 UI for consent, text task entry, status/errors, confirmation (deny-by-default), stop and local model status; Python and Swift are not runtime dependencies; the core workflow must work offline. T-005 adds privacy/frame-hold and `WDA_EXCLUDEFROMCAPTURE`/stop constraints; T-007 requires `skyfall-ui` to depend only on `skyfall-app` + `skyfall-domain`, never directly on policy/Windows/inference/storage. Packaging must be reproducible, installable and removable on clean Windows 11 x64 with an explicit runtime inventory; automatic updates and signing automation are post-MVP. T-006 excludes building the UI, installer or workspace, so this decision documents limitations and blocking proof gates instead of claiming executed runtime proof.

## Options considered

UI:
1. WinUI 3/Windows App SDK through Rust interop — best native Fluent UI/accessibility, but no official Rust WinUI app template/observed workflow; requires Windows App SDK runtime bootstrapper/MSIX packages + VC++ redistributable (or app-local self-contained framework with extra registration), adding deployment complexity.
2. WebView2/Tauri v2 — stable Rust backend, strong HTML accessibility/IME, built-in MSI (WiX v3)/NSIS and capabilities ACL; adds WebView2 browser runtime/process surface, capability/CSP security work, and offline installer weight (~127 MB offline installer or ~180 MB fixed version per Tauri docs; WebView2 fixed runtime >250 MB per Microsoft).
3. **egui/eframe** — pure-Rust minimal-dependency UI, MIT/Apache-2.0, no WebView2/WinAppSDK/JS runtime, AccessKit native Windows accessibility support enabled by default in eframe, direct Rust integration with `skyfall-app`, small offline installer; limitations: not native-looking (README non-goal), rapid breaking-change cadence, custom accessibility/IME/font/DX12/WDA-exclusion proof required.
4. Iced — pure Rust, MIT, built-in widgets/wgpu with tiny-skia fallback; README calls it experimental and does not document native accessibility; rejected for MVP as weaker accessibility evidence.

Packaging:
1. **Inno Setup installer EXE** — open-source Windows installer builder, Windows 11 x64, per-user/admin, silent install/uninstall, Start-menu/Apps & Features uninstall entry, signing support, small overhead; single installer works offline; licence permits use/redistribution with notices and requests commercial purchase. No built-in updater (post-MVP T-014).
2. MSI via WiX Toolset — standard Windows Installer/enterprise deployment; existing reference uses WiX 5.0.2; heavier XML/upgrade model and WiX current licence MS-RL + Open Source Maintenance Fee statement require review; not needed for MVP.
3. MSIX — clean package-identity install/uninstall and differential updates, but requires signed package/certificate trust and container/identity changes; automatic updates/Store are post-MVP.
4. NSIS — Tauri's alternative scripted setup; not selected standalone as it offers no advantage for this MVP over Inno Setup.

## Decision

Select **egui/eframe (with AccessKit, wgpu/DX12 on Windows) for the minimal MVP UI** and **Inno Setup (pinned release; current observed 6.7.4) for an x64 per-user installer executable**.

- `skyfall-ui` implements one normal window for consent/disclosure, task entry, live status/errors, confirmation prompt, stop and local model status; it uses only `skyfall-app`/`skyfall-domain`, displays no raw screenshots/typed secrets by default, and sets `WDA_EXCLUDEFROMCAPTURE` on its window per INV-003.
- MVP packaging is `SkyfallSetup-<version>-x64.exe`: per-user install under `%LOCALAPPDATA%\Programs\Skyfall` without admin/UAC by default; Start-menu shortcut; Apps & Features uninstall entry; silent install/uninstall; no services/drivers/scheduled tasks/network; static CRT (`+crt-static`); model files imported separately (not bundled); user data under `%LOCALAPPDATA%\Skyfall` preserved by default on uninstall with documented cleanup option.
- Tray icon and overlay/companion UI are post-MVP extensions (possible via winit/`tray-icon` or Win32 Shell_NotifyIcon; overlay must remain policy-gated and excluded from capture). They do not block MVP.

## Licensing and deployment inventory

- Project code MIT; `skyfall-ui` uses egui/eframe (MIT OR Apache-2.0) and transitive Rust crates (exact inventory/notices required at implementation); bundled open-licensed Unicode font(s) (e.g. Noto OFL) with licence; Inno Setup compiler not shipped but installer attribution/licence notice included; inference engine/CUDA/cuDNN native runtime inventory is **TBD by T-008** and must be added by T-014; all notices included in installer/About/docs.
- Concrete deployment inventory for MVP: `skyfall-ui.exe`, `skyfall-cli.exe` (diagnostics/model management), bundled font(s), engine/native runtime libraries from T-008/T-014, Windows system APIs/DX12/GPU driver provided by OS/user. Explicitly excluded: Python, Swift, Node, WebView2, Windows App SDK, .NET, VC++ redistributable (static CRT), external local servers. Models are user-imported and verified separately from the app installer; no cloud dependency or bundled model weights.
- Packaging licence review: Inno Setup licence permits use/redistribution including commercial use with copyright/notice conditions and requests a commercial licence purchase; WiX's MS-RL/OSMF terms are why MSI is deferred unless enterprise deployment requires it.

## Trade-offs and rejected alternatives

- WinUI 3 offers the best native look/accessibility but Rust hosting and runtime deployment are unproven without a prototype; it remains the strongest future native-shell upgrade if Fluent UI becomes a requirement.
- Tauri v2/WebView2 is the documented fallback if egui fails decisive T-012 proof (accessibility/IME/renderer/WDA exclusion); it brings better web-style input/accessibility but adds browser runtime/process surface and offline installer weight. Do not switch silently; amend this ADR.
- Iced is pure Rust with a software-render fallback but experimental and lacking documented accessibility evidence.
- MSIX/MSI are deferred to enterprise/Store/updater work; Inno Setup gives a reproducible offline per-user installer now without package identity/runtime prerequisites.

## Security implications

- Minimal native process/attack surface: no WebView2/JS/HTTP server in MVP; model/UI text rendered as text; no HTML/script injection; UI cannot call policy/backends directly.
- Policy/privacy enforcement stays in Rust (`skyfall-app`/`skyfall-policy`): consent before first frame, redacted events/confirmation summaries, no raw screenshots/secrets in UI events, UI window excluded from capture, Escape-twice stop independent of UI focus, confirmation deny-by-default on timeout/stop.
- Offline/no-network installer and core; no auto-update/telemetry in MVP; per-user install requires no elevation; static CRT removes VC++ prerequisite.
- Release signing (Authenticode) is required for release quality/Smart App Control; unsigned builds may trigger SmartScreen or be blocked by Smart App Control. Certificate procurement/signing automation and public-release signing are T-014/T-015 gates; unsigned development installs are allowed only with documented limitation.
- Pin exact Rust dependency versions with committed Cargo.lock; audit third-party/font/engine/model licences and notices; verify model file paths/hashes before load.

## Clean-machine verification plan

On a clean Windows 11 x64 VM without Python, Swift, Node, WebView2, Windows App SDK, VC++ redistributable or a prior install:

1. Build the installer reproducibly from a clean checkout with the pinned Inno Setup compiler; record version/hash, output hash and notice files.
2. Test offline interactive and silent per-user install (no admin/UAC); verify Start-menu shortcut, Apps & Features entry, installed runtime inventory/DLLs and no missing CRT/DLL; launch UI and complete consent → task entry → status → confirmation approve/deny/timeout → stop → model status with fakes/local fixture.
3. Verify keyboard-only flow, Narrator/UIA/AccessKit labels/focus, Unicode/CJK/IME input with bundled font, high-DPI/multi-monitor scaling, DX12/WARP rendering on target RTX 5080 and clean VM, and UI exclusion from agent capture (`WDA_EXCLUDEFROMCAPTURE`).
4. Verify uninstall removes binaries/shortcuts/install registry entries and leaves no running process/service/hook; preserves user data/models by default with documented cleanup path; verify reinstall/upgrade and offline behavior.
5. Audit process tree and DLL/import inventory for no Python/Swift/WebView2/Windows App SDK/.NET/external server; verify redacted local logs/config, no telemetry, model files not bundled, licence/notices present.
6. Record signed vs unsigned SmartScreen/Smart App Control behavior; T-014/T-015 repeat on signed release artifacts and clean machines.

## Blocking conditions before implementation acceptance

- **T-012 UI proof:** must pass the five gates in `docs/investigations/INV-004-ui-and-packaging.md` §5.1 — Accessibility/Narrator/keyboard, Unicode/IME/high-DPI, egui/wgpu DX12/WARP startup, UI WDA exclusion/Escape-twice/confirmation behavior, and process/runtime isolation. Failure requires amending ADR-004 (fallback Tauri v2/WebView2 or WinUI 3 proof).
- **T-014 packaging proof:** must complete `INV-004` §5.2 — reproducible Inno Setup build, clean-VM per-user install/uninstall, explicit runtime inventory including T-008 engine/CUDA libs, licence notices, signing/Smart App Control behavior.
- These proof gates block acceptance/merge of those implementation tasks even though T-006 selection is accepted; no runtime prototype was built in T-006.

## Follow-up tasks and risks

T-012 (minimal UI; depends T-006/T-011), T-014 (packaging/signing; depends T-012), T-015 (release qualification). Risks: R-009 UI/packaging runtime dependencies, R-015 egui accessibility/IME/renderer proof and breaking-change risk, R-016 unsigned/Smart App Control/signing risk. Detailed comparison and evidence are in `docs/investigations/INV-004-ui-and-packaging.md`.
