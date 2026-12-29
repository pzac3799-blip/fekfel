# INV-004 — Windows UI and packaging

Status: COMPLETE — T-006 selection recorded in `docs/architecture/decisions/ADR-004-ui-and-packaging.md`. This is a static investigation and decision; no product UI, installer, workspace or application code was created. Selected approach: **egui/eframe (with AccessKit) for the minimal MVP UI and Inno Setup for the pinned Windows installer**. Runtime implementation proofs are listed as blocking conditions for T-012/T-014.

Evidence labels: **Verified (repo)** = checked-in source/config/docs; **Observed (docs)** = official external documentation read for T-006 but not executed here; **Unknown** = unproven runtime behavior requiring T-012/T-014 proof.

## 1. Requirements and constraints

Authoritative inputs: T-002 `docs/requirements/product-requirements.md` (D-04, D-06, D-07, PR-001, PR-003, PR-015, PR-018, PR-020–PR-022), T-005 `docs/investigations/INV-003-windows-automation.md` (privacy filters/holds, WDA exclusion, Escape-twice stop independent of UI), T-007 `docs/architecture/rust-workspace-contracts.md` (UI depends only on `skyfall-app` + `skyfall-domain`, cannot bypass policy; no Python/Swift runtime), and T-004 `docs/investigations/INV-002-inference-engine.md` (local-first/no-required-network core, model files separate from app install).

MVP minimal native Windows UI must provide: consent/onboarding notice before capture, text task entry, live status/errors, confirmation prompt with deny-by-default timeout, stop control, and local model status/setup/import status. Tray/overlay, rich onboarding, voice/Live UI, automatic updates and signing automation are post-MVP unless proven necessary. Packaging must be reproducible and installable/removable on clean Windows 11 x64, with an explicit runtime inventory and no Python/Swift runtime. Core workflow must work offline.

## 2. UI toolkit comparison

| Candidate | Strengths | Limitations / decisive concerns | Runtime requirements and licence | Disposition |
|---|---|---|---|---|
| **WinUI 3 / Windows App SDK** (Rust interop) | Best Windows 11 Fluent/native look; mature WinUI accessibility/UIA, keyboard and IME behavior; natural for a Windows product | Rust interop is not turnkey: WinUI 3 app hosting requires Windows App SDK bootstrapper/initialization and WinRT/XAML interop; official deployment docs describe C#/C++ and C#/C++/WinRT workflows, not an official Rust WinUI template; framework-dependent unpackaged apps need the Windows App SDK runtime installer/MSIX packages plus VC++ redistributable, or app-local self-contained Windows App SDK binaries with extra app-local runtime registration; larger deployment/verification surface | Windows App SDK requires runtime deployment (framework-dependent) or app-local framework binaries; Windows 10 1809+ (Windows 11 target). Windows App SDK repository licence MIT; Windows SDK/runtime components have Microsoft terms. | Rejected for MVP selection; strongest future option if native Fluent UI is required. Documented limitation: pure-Rust WinUI hosting and packaging proof is unproven and would be a blocked condition before T-012 implementation. |
| **WebView2 / Tauri v2** | Stable Rust-backed desktop framework; HTML/CSS/JS UI gives strong web accessibility/IME/text layout if semantic markup is used; built-in Windows MSI (WiX v3) and NSIS bundlers; tray/notifications/updater ecosystem; Tauri uses system WebView2 and no localhost HTTP server | Adds a browser-engine runtime and multi-process `msedgewebview2` surface; WebView2 Runtime is included with Windows 11 per Microsoft docs but is not guaranteed on every image/older device, and production apps cannot rely on Edge Stable as the web platform; offline cleanup needs embedded offline installer (~127 MB per Tauri docs) or fixed runtime (~180 MB per Tauri/site; >250 MB WebView2 fixed runtime per Microsoft docs) or an internet bootstrapper; web frontend adds HTML/JS build/runtime layer and CSP/IPC/capability hardening; Tauri capability docs explicitly exclude protection against compromised Rust core or unpatched WebView vulnerabilities | Requires WebView2 Runtime (Evergreen on Windows 11 or installed/bundled); Tauri licence MIT/Apache-2.0; frontend may require Node/npm build tooling unless static assets are used (no Node needed at runtime). | Fallback if egui/eframe fails its T-012 accessibility/IME/renderer proof; not selected for MVP to avoid extra browser runtime/process surface and offline installer weight. |
| **egui / eframe** | Pure-Rust immediate-mode GUI with minimal dependencies; MIT OR Apache-2.0; native Windows/macOS/Linux via eframe/winit and wgpu (DX12 on Windows); no WebView2, WinAppSDK, .NET or browser runtime; AccessKit optional accessibility support is documented and enabled by default in eframe with native Windows/macOS accessibility APIs; simple to keep all UI state in Rust and call `skyfall-app` directly; small installer/runtime footprint; good fit for minimal task/status/confirm/stop/consent UI; easy deterministic UI tests via `egui_kittest` if adopted | Explicitly **not** a native-looking interface (egui README lists native look as a non-goal); immediate-mode UI still needs deliberate keyboard/focus/labels and AccessKit/Narrator verification; README warns interfaces are in active development with breaking changes; non-Latin text requires bundling a font; wgpu/DX12 needs a working graphics driver (target RTX 5080, but clean VM/WARP fallback must be verified); tray/overlay are not built-in (post-MVP extension); custom widget accessibility coverage must be tested | No extra OS runtime beyond Windows 11/DX12-capable graphics driver and bundled fonts; eframe/egui/winit/wgpu crates (MIT/Apache-style; exact dependency licences to be inventoried in T-012/T-014); Rust static CRT (`+crt-static`) avoids VC++ redistributable. | **Selected for MVP minimal UI**, subject to blocking T-012 proof gates in section 5. |
| **Iced** | Pure-Rust retained/reactive (Elm-style) UI with type-safe state/messages; MIT licence; built-in widgets and text inputs; Windows/macOS/Linux/Web; wgpu renderer (DX12 on Windows) plus `iced_tiny_skia` software fallback | README describes Iced as **experimental software**; does not document native accessibility/AccessKit support in the fetched material; no built-in tray/overlay strategy; less evidence for minimal Windows accessibility/keyboard/IME workflow; another custom-drawn UI | No WebView2/WinAppSDK runtime; own renderer/graphics stack; MIT licence. | Rejected for MVP; retained as a Rust-native alternative if egui proves insufficient, but its accessibility/experimental status makes it weaker than egui/eframe for the MVP. |

Key UI conclusions:

- WinUI 3 is the best native UX/a11y target but carries the largest pure-Rust integration and runtime-deployment unknowns; selecting it without a prototype would create a broad blocked condition.
- Tauri is a strong fallback with built-in installers and excellent web accessibility/IME behavior, but adds WebView2 runtime/process dependencies and offline installer weight to an otherwise no-extra-runtime Rust application.
- egui/eframe provides the smallest, purely Rust, offline-friendly path for the required minimal UI and has documented AccessKit support on Windows. Its lack of native Fluent look and unproven custom-screen-reader/IME/renderer behavior are explicit limitations that T-012 must prove before implementation is accepted.
- Iced has appealing architecture/software-renderer fallback but is experimental and lacks documented accessibility evidence.

## 3. Packaging comparison

| Approach | Strengths | Limitations / licensing | Disposition |
|---|---|---|---|
| **Inno Setup installer EXE** | Open-source installer builder with Windows 11 support, x64, per-user or admin installs, Start-menu shortcuts/registry entries, complete uninstall, silent install/uninstall, signing support, multilingual UI, small ~2 MB compiler overhead; single EXE is easy to build reproducibly in CI and install offline | Not an MSI database (enterprise GPO/MSI-centric deployment may prefer MSI); licence permits use/redistribution including commercial use with copyright/notice conditions, and the project requests a commercial licence purchase for commercial users (legal notice/attribution required in docs/About); no built-in auto-update (post-MVP T-014) | **Selected for MVP**; pin a specific Inno Setup release (current observed 6.7.4; record compiler version/hash and licence notices in T-014). |
| **MSI via WiX Toolset** | Standard Windows Installer MSI; enterprise deployment/GPO, silent install/uninstall, Apps & Features integration; existing Freefall Windows packaging is a verified reference using pinned WiX 5.0.2 (`clients/windows/packaging/Freefall.wxs`, `build-msi.ps1`) | MSI authoring/upgrade/feature logic is heavier; WiX licence is MS-RL and current WiX README states an Open Source Maintenance Fee applies to use/release downloads when generating revenue (must be reviewed for a free project); existing reference MSI bundles Python and is per-machine/admin; Tauri's bundled MSI uses WiX v3, showing toolchain version split | Not selected for MVP; valid future/enterprise packaging option. WiX 5 reference patterns can inform T-014 if MSI is requested. |
| **MSIX** | Modern package identity, reliable install/clean uninstall, differential updates, containerization, enterprise/Store management; Microsoft documents all MSIX packages must be signed | Requires a trusted signing certificate/package identity and signing pipeline; container/virtualization and package identity add model-file/inference-runtime path and deployment complexity; sideloading/enterprise policy considerations; automatic updates/Store are post-MVP; not needed for standalone Rust exe | Not selected for MVP; future Store/enterprise channel option once signing/update work exists. |
| **NSIS / Tauri bundler** | Small scriptable setup executable; Tauri's built-in alternative to WiX (cross-build caveats, Windows-hosted recommended); Tauri's webview install modes document internet/offline size tradeoffs | Tied to Tauri's bundler in this comparison; no evidence it improves over the chosen standalone Inno Setup flow without Tauri; less standard for per-user enterprise policy than MSI/MSIX | Not selected standalone; remains available if Tauri fallback is triggered. |

Packaging conclusion: for a pure-Rust, per-user, no-extra-runtime MVP with an explicit offline installer and simple reproducible build, **Inno Setup is the best fit**. It avoids MSIX signing/identity and WinAppSDK bootstrapper requirements, avoids Python bundling, and avoids WiX's current OSMF licensing question. Inno Setup's output is a single signed/unsigned setup executable that performs a normal per-user installation and registers an uninstall entry.

## 4. Selected approach and deployment inventory

### 4.1 Selected UI and packaging

- **UI:** `skyfall-ui` crate uses **egui/eframe** with AccessKit accessibility enabled (default in eframe) and wgpu on Windows/DX12. UI is a single normal Windows window for MVP: consent/disclosure, text task entry, status/progress/errors, confirmation prompt (deny-by-default timeout), stop control and local model status/setup. It depends only on `skyfall-app` and `skyfall-domain`; no direct policy, Windows, inference or storage access.
- **Tray/overlay:** post-MVP. egui does not provide a built-in tray/system overlay; a future T-012/T-013 extension may add a tray icon (`tray-icon`/Win32 Shell_NotifyIcon) and a separate transparent click-through overlay window using winit/Win32, with `WDA_EXCLUDEFROMCAPTURE` and policy gating. No tray/overlay is required for MVP acceptance.
- **Packaging:** `skyfall/packaging/` produces a pinned **Inno Setup** x64 installer (`SkyfallSetup-<version>-x64.exe`). Default install is per-user under `%LOCALAPPDATA%\Programs\Skyfall` without administrator/UAC; Start-menu shortcut and Apps & Features uninstall entry are created; silent install/uninstall flags are supported; no services, drivers, scheduled tasks or network access are added by the installer. Model files are not bundled; users import/install a local model profile separately via model management (T-012), stored under user data/model directories.

### 4.2 MVP deployment inventory (to be finalized by T-012/T-014)

| Component | Included / target | Notes and licensing |
|---|---|---|
| `skyfall-ui.exe` | Yes | Rust static CRT (`+crt-static`); egui/eframe/winit/wgpu dependencies; project MIT; third-party notices required. |
| `skyfall-cli.exe` | Yes (diagnostics/model management) | Rust static CRT; optional Start-menu/CLI docs; no Python/Swift. |
| Inference engine native library/runtime + CUDA/cuDNN redistributables if required | **TBD by T-008** | Engine/profile evidence from T-008/`INV-002`; final engine/profile designation remains a separate owner decision; T-014 must add exact DLLs/runtime/notice inventory. No unbundled external server as a core requirement. |
| Bundled font(s) for egui | Yes | Open-licensed Unicode fallback (e.g. Noto/SIL OFL or equivalent); include licence; egui default fonts cover Latin only; non-Latin input requires font. |
| Windows system APIs / DirectX 12 runtime / GPU driver | OS/user-provided | No DirectX redistribution assumed for Windows 11; NVIDIA driver is user/system-provided; wgpu DX12 renderer verified in T-012. |
| Python, Swift, Node, WebView2, Windows App SDK, .NET, VC++ redistributable | **Excluded** | Runtime inventory must prove no Python/Swift/WebView2/WinAppSDK/VC++ dependency; static CRT. |
| Model files | Not bundled in MVP app installer | User imports verified local files; candidate profile hash/licence/provenance recorded by T-008 and finalized on designation; separate model directory under local app data or user-selected path. |
| User data (sessions/history/config/logs) | Local per-user | `%LOCALAPPDATA%\Skyfall\...`; redacted; no cloud/telemetry default; uninstall preserves by default with documented cleanup path/option. |
| Installer metadata/notices | Yes | Inno Setup attribution/licence notice, project MIT licence, third-party Rust/engine/font/model notices; installer compiler version pinned and recorded. |

### 4.3 Security implications

- **Minimal surface:** no WebView2/JavaScript engine or localhost HTTP server in MVP; egui renders all model text/status as text (no HTML/script injection); UI has no backend handles and can only call typed `skyfall-app` methods.
- **Policy/privacy preserved:** consent must be granted through the app/policy flow before capture; confirmation prompts show policy-redacted summaries only; no raw screenshot preview by default; UI window sets `WDA_EXCLUDEFROMCAPTURE` so the agent does not capture its own UI (INV-003); secure-field/password values never enter UI events; diagnostics/logs redacted.
- **No hidden network:** installer and core UI perform no network download; no automatic updater/telemetry in MVP; local inference state is visible; optional hosted providers are post-MVP and consent-gated.
- **Least privilege:** per-user installation avoids admin elevation; user data under user-writable local app data; fixture/model imports validate paths/hashes; no services/drivers.
- **Binary/integrity:** code signing (Authenticode) is required for release quality and Smart App Control compatibility; unsigned builds may trigger SmartScreen and can be blocked by Smart App Control (reference `build-msi.ps1` documents unsigned-binary blocking). Signing certificate/automation is a T-014/T-015 gate; MVP development installers may be unsigned only with that limitation recorded.
- **Renderer/supply chain:** pin exact Rust dependency versions with Cargo.lock; licence/notice audit; wgpu/egui/winit update cadence and breaking changes managed by pinned versions and T-012 tests; no telemetry/WASM/web content.

## 5. Blocking proof conditions and clean-machine verification plan

No prototype was built in T-006 (T-006 excludes product UI/workspace), so the following are **blocking conditions** before the selected implementation is accepted. They are not claims of executed proof.

### 5.1 T-012 UI proof gates (must pass or ADR-004 must be amended)

1. **Accessibility/keyboard:** clean Windows 11 x64, keyboard-only completion of consent, task entry, confirmation (approve/deny/timeout), stop and model status; Narrator/UIA inspection of AccessKit labels/focus/roles; no focus trap or inaccessible custom widget.
2. **Input/display:** Unicode/CJK/IME text entry with bundled font; high-DPI and multi-monitor scaling; normal window lifecycle/minimize/focus; confirmation prompt stays usable while agent acts.
3. **Rendering:** eframe/wgpu starts and renders on target RTX 5080 and clean VM (DX12 hardware/WARP fallback); no missing runtime/DLL; startup/memory measured.
4. **Privacy/self-capture:** UI window is excluded from agent capture (`WDA_EXCLUDEFROMCAPTURE`) and does not leak UI content into frames; Escape-twice stop works independent of UI focus; confirmation default deny verified.
5. **Isolation:** UI runs with `skyfall-app` fakes/real backend and no Python, Swift, WebView2, Windows App SDK, .NET or external server in the process tree; only `skyfall-ui` + `skyfall-app` + `skyfall-domain` crate dependencies.

If any decisive gate fails, stop and amend ADR-004 before implementation continues; documented fallback is Tauri v2 + WebView2 (with MSI/NSIS and WebView2 offline installer) or a WinUI 3 proof, not a silent toolkit swap.

### 5.2 T-014 packaging proof gates (must pass or blocked)

1. **Reproducible build:** pinned Inno Setup compiler version/hash and script build the installer from a clean checkout in CI; output hash/records and licence/notice files included; no build-machine paths in binaries.
2. **Clean-machine install/uninstall:** clean Windows 11 x64 VM without Python, Swift, Node, WebView2, Windows App SDK, VC++ redistributable or prior install; offline install (interactive and silent); no admin/UAC for per-user default; Start menu entry and Apps & Features entry present; launch and complete a fixture task with local model/engine runtime; uninstall removes binaries/shortcuts/install registry entries and leaves no running process/service/hook, preserving user data/models by default with documented cleanup option.
3. **Runtime inventory:** verify no Python/Swift/WebView2/WindowsAppSDK/.NET/VC++ dependency; static CRT and all engine/native DLLs present; exact engine/CUDA/cuDNN footprint from T-008; no network required.
4. **Signing/security:** signed installer/executables verified where signing is available; unsigned behavior (SmartScreen/Smart App Control) recorded; per-user permissions and model import validation checked.
5. **Upgrade/rollback:** same AppId/version upgrade and uninstall/reinstall behavior verified; no stale shortcuts/processes; T-015 clean-machine release qualification repeats/extends this.

## 6. T-006 acceptance verification

| T-006 criterion | Evidence |
|---|---|
| ADR with selected approach, alternatives, licensing, deployment inventory, security implications and clean-machine verification plan | `docs/architecture/decisions/ADR-004-ui-and-packaging.md` selects egui/eframe + Inno Setup, lists WinUI 3/Tauri/Iced and MSI/MSIX/WiX alternatives, licence findings, MVP deployment inventory, security implications and the clean-machine verification plan; this record holds detailed comparison and blocking proof conditions. |
| Compare WinUI 3, WebView2/Tauri, egui and Iced for accessibility, startup, runtime dependencies, signing/update support | Section 2 compares all four with evidence labels and limitations; tray/overlay post-MVP is documented. |
| Compare MSI/MSIX and tooling | Section 3 compares Inno Setup, WiX MSI, MSIX and NSIS/Tauri bundler including licensing/runtime/signing tradeoffs. |
| Small proof or documented limitation for each decisive concern; unresolved proof is a blocked condition | No workspace/UI/installer was created; section 5 records documented limitations and explicit T-012/T-014 blocking proof gates. |
| Tray/overlay treated as post-MVP unless required | Selected UI is one normal MVP window; tray/overlay deferred to post-MVP T-012/T-013 with WDA exclusion noted. |

No application code, UI, installer or workspace was implemented; no runtime prototype was executed. Verification for T-006 was static repository review, official documentation inspection and consistency review against T-002/T-005/T-007.

## 7. Sources consulted for T-006

Repository evidence (Verified):

- `docs/requirements/product-requirements.md` (D-04/D-06/D-07, PR-001/PR-003/PR-015/PR-018/PR-020–PR-022); `docs/investigations/INV-003-windows-automation.md`; `docs/architecture/rust-workspace-contracts.md`; `docs/architecture/windows-rust.md`.
- `clients/windows/packaging/build-msi.ps1` and `clients/windows/packaging/Freefall.wxs` — verified existing WiX 5.0.2 per-machine MSI reference, static CRT, Python bundle, Smart App Control/unsigned-binary note; `clients/windows/README.md` packaging notes.
- `app/Sources/FreefallApp/` and `docs/inventory/original-implementations.md` — Swift macOS UI feature reference only (menu bar/tray, popover, onboarding, settings, history, confirmation); not a Windows runtime.

Official external documentation consulted during T-006 (Observed; not executed; live pages may change):

- egui: repository README and licence — `https://github.com/emilk/egui` (pure Rust, immediate mode, AccessKit support enabled by default in eframe, native-look non-goal, breaking-change warning, MIT/Apache-2.0).
- Iced: repository README and LICENSE — `https://github.com/iced-rs/iced` (experimental status, Elm architecture, wgpu/tiny-skia, MIT; no accessibility claim observed in README).
- Tauri: README, Windows Installer guide and capabilities/security docs — `https://github.com/tauri-apps/tauri`, `https://v2.tauri.app/distribute/windows-installer/`, `https://v2.tauri.app/security/capabilities/` (WebView2, MSI via WiX v3/NSIS, WebView2 install modes and sizes, capability boundaries).
- Microsoft WebView2 distribution — `https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution` (Evergreen Runtime included in Windows 11, not guaranteed on every image; startup/installation/pinning/security-update implications; fixed runtime size).
- Windows App SDK / WinUI 3 deployment — `https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/deploy-unpackaged-apps`, `https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/self-contained-deploy/deploy-self-contained-apps`, Windows App SDK README/licence — `https://github.com/microsoft/WindowsAppSDK` (MIT; runtime bootstrapper/MSIX/VC++ requirements; self-contained app-local framework; C#/C++ deployment docs).
- MSIX overview — `https://learn.microsoft.com/en-us/windows/msix/overview` (package identity, containerization, clean uninstall/updates, all MSIX packages must be signed).
- Inno Setup — `https://jrsoftware.org/inno-setup` and `https://raw.githubusercontent.com/jrsoftware/issrc/main/license.txt` (Windows 11 x64, per-user/admin, silent/uninstall/signing, ~2 MB overhead, licence/attribution terms, commercial purchase request).
- WiX Toolset — `https://github.com/wixtoolset/wix` README and `LICENSE.TXT` (MS-RL; Open Source Maintenance Fee statement; tooling documentation); existing reference uses WiX 5.0.2.
