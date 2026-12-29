# Product requirements

## Product identity

Skyfall is a Windows 11 desktop agent that can understand a user's request, observe a permitted desktop context, plan actions, apply safety rules, act through Windows integrations, and report verified results. Its core intelligence must run from Skyfall's designated local model on the user's PC.

The checked-in Freefall source supplies candidate behaviour. Where it conflicts or lacks evidence, the requirement is marked `Unknown` and assigned an investigation task.

## Required outcomes

| ID | Requirement | Evidence state |
|---|---|---|
| PR-001 | Native Windows 11 distributable application | Required product outcome |
| PR-002 | Skyfall-owned application logic and orchestration in Rust | Required product outcome |
| PR-003 | No Python or Swift runtime dependency | Required product outcome |
| PR-004 | Local model files can be discovered, imported/installed, validated, loaded, unloaded and updated | Required; design in architecture |
| PR-005 | Local text inference supports streaming, context, structured output and tool calls | Required; runtime and model unknown |
| PR-006 | Local vision inference is supported if required by the verified product workflow | Required capability; exact model unknown |
| PR-007 | Core agent operation works without paid remote AI | Required; must be proven end to end |
| PR-008 | User grants explicit consent before screen/audio egress | Observed in reference |
| PR-009 | Dry-run, background, drive and guide safety modes are evaluated for Windows | Observed in reference; target behaviour to reconcile |
| PR-010 | Escape or an equivalent emergency control stops work and releases held input | Observed in reference; target requirement |
| PR-011 | Password fields and sensitive content are excluded from model context and logs | Observed in reference; target requirement |
| PR-012 | Windows UI Automation, screen capture and input are isolated behind testable Rust boundaries | Target architecture requirement |
| PR-013 | Configuration, sessions, diagnostics, logs and model state persist locally | Required; schema to investigate |
| PR-014 | Installation, updates, rollback and uninstall are reproducible | Required; packaging investigation |
| PR-015 | The application reports whether inference is local and why a model cannot load | Required trust and diagnostics feature |

## Functional areas

The complete candidate inventory is in `docs/inventory/functional-reconciliation.md`. It covers agent orchestration, deterministic commands, model management, text/vision inference, capture, OCR, UI Automation, input, voice, sessions, tools, safety, persistence, UI/tray/overlay, onboarding, diagnostics, CLI, updates and packaging.

## Local model acceptance

A release cannot claim the core capability until all of these are demonstrated on a clean Windows machine:

1. The selected inference engine runs locally.
2. Skyfall's designated model is identified and loads from local files.
3. The model produces useful, repeatable outputs for the verified Skyfall task suite.
4. Rust orchestration invokes it without Python, Swift or a remote AI service.
5. The full local agent workflow completes safe fixture tasks.
6. Network inspection or a controlled offline run demonstrates that core inference is not silently remote.

A generic model can be used for engine bring-up and must be labelled as such.

## Open product decisions

- What exactly is the designated Skyfall model, and does any recoverable artifact exist?
- Is vision required in the first Windows release or only after text-agent validation?
- Which actions need confirmation, and which are prohibited outright?
- What are the supported Windows editions, GPU classes and accessibility targets?
- Is voice bundled, downloadable, or optional?
- What privacy, telemetry and update policy should users see?
