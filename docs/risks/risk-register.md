# Risk register

| ID | Risk | Severity | Likelihood | Mitigation / evidence task |
|---|---|---:|---:|---|
| R-001 | Repository is Freefall while target product is a separate Skyfall alternative | Medium | Medium | T-002 defines product identity and non-goals; preserve provenance and avoid presenting Freefall as recovered Skyfall |
| R-002 | Original proprietary model artifact and T0.2 evidence are gone | Medium | High | T-002 removes original-model recovery as a requirement; T-004 comparison is complete in `INV-002`; T-008 must prove a local model profile and produce decision-ready evidence; final designation is a separate owner decision |
| R-003 | Engine supports a generic model but not the designated local model profile | Critical | High | T-004 experiment order and candidate compatibility checks in `INV-002`; T-008 separates engine/profile/task gates |
| R-004 | Vision loads but performs poorly on computer-use tasks | High | High | curated task suite, correctness scoring and regression evidence |
| R-005 | 16 GB VRAM limits context or multimodal inference | High | Medium | INV-002 VRAM/context measurement protocol; T-008 measured quantisation/context matrix and resource policy |
| R-006 | Windows UIA/capture/input behaviour differs across apps | High | High | T-005/`INV-003` contracts and fixture matrices; T-010 app matrix |
| R-007 | Computer-use actions create security or privacy harm | Critical | Medium | policy boundary/sealed permits, consent, fail-closed privacy holds, redaction, kill switch and adversarial tests (`INV-003`; T-007 contract; T-009/T-010) |
| R-008 | Existing implementations disagree | High | High | reconciliation matrix and decision records |
| R-009 | UI or packaging technology creates unsupported runtime dependencies | Medium | Medium | T-006/ADR-004 selects egui/eframe + Inno Setup; T-012/T-014 proof gates and clean-machine/runtime inventory audit |
| R-010 | Free-tier agent interruption produces ambiguous partial work | High | High | export protocol and complete-file preference |
| R-011 | Documentation and manifest drift | Medium | Medium | one authority, same-commit sync, ADR updates and T-007 dependency-direction guard |
| R-012 | Third-party inference licensing or redistribution blocks release | High | Medium | preliminary engine/model licence review in `INV-002`; full licence inventory and packaging gate in T-008/T-014 |
| R-013 | Local-only claim is false because a hidden network path remains | Critical | Medium | INV-002 telemetry/offline checks; T-007 `InferencePort` local-only observability; T-008/T-011 deny-network tests and dependency audit |
| R-014 | Workspace boundaries erode and UI/inference/OS backends bypass policy | High | Medium | T-007 `rust-workspace-contracts.md`, ADR-005/006, sealed permits, dependency-direction guard and policy-bypass tests (T-008/T-009) |
| R-015 | Selected egui/eframe UI fails Accessibility/Narrator, IME/Unicode, DX12/WARP rendering or WDA self-exclusion proof, or breaking changes disrupt UI work | High | Medium | T-006/`INV-004` T-012 blocking proof gates; pinned dependency versions; fallback Tauri/WebView2 or WinUI proof requires ADR-004 amendment |
| R-016 | Unsigned installer/binaries are warned or blocked by SmartScreen/Smart App Control, or packaging licence/runtime inventory is incomplete | High | Medium | T-006/ADR-004 clean-machine plan; T-014/T-015 signing, static CRT, licence/notice and runtime inventory gates |
