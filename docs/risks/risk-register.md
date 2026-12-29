# Risk register

| ID | Risk | Severity | Likelihood | Mitigation / evidence task |
|---|---|---:|---:|---|
| R-001 | Repository is Freefall while target identity is Skyfall | High | High | T-001/T-002; require explicit product decisions |
| R-002 | Original model artifact and T0.2 evidence are gone | Critical | High | T-003; bounded search and justified replacement criteria |
| R-003 | Engine supports a generic model but not the designated model | Critical | High | T-004/T-008 separate acceptance gates |
| R-004 | Vision loads but performs poorly on computer-use tasks | High | High | curated task suite, correctness scoring and regression evidence |
| R-005 | 16 GB VRAM limits context or multimodal inference | High | Medium | measured quantisation/context matrix and resource policy |
| R-006 | Windows UIA/capture/input behaviour differs across apps | High | High | T-005/T-010 fixture and app matrix |
| R-007 | Computer-use actions create security or privacy harm | Critical | Medium | policy boundary, consent, redaction, kill switch and adversarial tests |
| R-008 | Existing implementations disagree | High | High | reconciliation matrix and decision records |
| R-009 | UI or packaging technology creates unsupported runtime dependencies | Medium | Medium | T-006 and clean-machine packaging tests |
| R-010 | Free-tier agent interruption produces ambiguous partial work | High | High | export protocol and complete-file preference |
| R-011 | Documentation and manifest drift | Medium | Medium | one authority, same-commit sync and review checklist |
| R-012 | Third-party inference licensing or redistribution blocks release | High | Medium | license inventory in T-004 and packaging gate |
| R-013 | Local-only claim is false because a hidden network path remains | Critical | Medium | deny-network test, dependency audit and observable inference routing |
