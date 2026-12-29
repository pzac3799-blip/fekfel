# Master task index

## Status definitions

- `NOT STARTED`: task exists but no work is accepted.
- `READY`: dependencies are complete and one agent can execute the scope.
- `IN PROGRESS`: an agent has started; repository status is not implied.
- `EXPORTED / AWAITING INTEGRATION`: Claude supplied a handoff; DeepSeek has not accepted it.
- `INTEGRATED / AWAITING VERIFICATION`: files are in the repository but required checks are incomplete.
- `COMPLETE`: DeepSeek integrated the work, ran the listed verification, updated records and committed it.
- `BLOCKED`: a named dependency, decision or external input prevents progress.
- `REJECTED / REQUIRES REWORK`: export or integration failed acceptance and needs correction.

Claude may set only its working/export state in a handoff. DeepSeek may set repository task status. Only a verified commit may become `COMPLETE`.

## Initial task graph

| ID | Title | Status | Depends on | Scope |
|---|---|---|---|---|
| T-001 | Complete evidence inventory | COMPLETE | — | Inventory and functional reconciliation |
| T-002 | Resolve product requirements | COMPLETE | T-001 | Product decisions and first Windows slice |
| T-003 | Investigate Skyfall model recovery | COMPLETE | T-001 | Artifact and provenance investigation |
| T-004 | Compare local inference engines | COMPLETE | T-003 | Engine/model/backend proof plan |
| T-005 | Specify Windows capability contracts | COMPLETE | T-001, T-002 | Capture, UIA, input and privacy interfaces |
| T-006 | Select UI and packaging approach | COMPLETE | T-002, T-005 | Windows shell/distribution decision |
| T-007 | Define Rust workspace contracts | COMPLETE | T-002, T-004, T-005 | Domain and adapter interfaces |
| T-008 | Build inference proof harness | READY | T-004, T-007 | Isolated local inference evidence |
| T-009 | Implement Rust policy core | READY | T-005, T-007 | Safety, consent and redaction |
| T-010 | Implement Windows fixture slice | NOT STARTED | T-005, T-009 | Capture/UIA/input end to end |
| T-011 | Integrate local agent loop | NOT STARTED | T-008, T-009, T-010 | Core local workflow |
| T-012 | Build Windows shell | NOT STARTED | T-006, T-011 | Tray, overlay, onboarding and settings |
| T-013 | Add voice capabilities | NOT STARTED | T-011, T-012 | Local/disclosed audio workflows |
| T-014 | Package and update | NOT STARTED | T-012 | Installer, signing and updates |
| T-015 | Release qualification | NOT STARTED | T-013, T-014 | Full evidence and clean-machine release |

Task specifications are in `docs/tasks/`. T-001 through T-007 are complete; T-008 and T-009 now have complete specifications and are READY. T-010 depends on T-005/T-009; T-011 depends on T-008/T-009/T-010; T-012 depends on T-006/T-011; T-013 depends on T-011/T-012; T-014 depends on T-012; T-015 depends on T-013/T-014. Later tasks have index-level scope and must be expanded before becoming READY.
