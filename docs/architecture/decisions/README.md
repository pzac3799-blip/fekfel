# Architecture decision records

Use one file per significant decision: `ADR-NNN-short-title.md`.

Each record must contain:

- Status: Proposed, Accepted, Superseded or Rejected
- Date and decision owner
- Context and constraints
- Options considered
- Decision
- Trade-offs and rejected alternatives
- Evidence and reproducible checks
- Consequences
- Follow-up tasks and risks

Do not record a technology as selected merely because it appears in the proposal. Model, inference, UI and packaging decisions require the evidence gates described in the relevant investigation.

Initial records to create when evidence exists:

- `ADR-001-target-product-boundary.md` — accepted by T-007 (product/workspace boundary).
- `ADR-002-local-inference-engine.md` — proposed by T-007; adapter boundary accepted, engine/profile selection pending T-008.
- `ADR-003-windows-automation.md` — accepted by T-007 (Windows adapter boundary from T-005).
- `ADR-004-ui-and-packaging.md` — accepted by T-006 (egui/eframe MVP UI + Inno Setup packaging; T-012/T-014 proof gates remain).
- `ADR-005-rust-workspace-boundaries.md` — accepted by T-007 (crate graph, policy gateway).
- `ADR-006-persistence-and-test-seams.md` — accepted by T-007 (local persistence and test seams).
