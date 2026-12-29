# Phased roadmap

The sequence prioritizes unknowns that could invalidate later implementation. Each phase produces evidence and small tasks rather than a large translation effort.

## Phase 0 — Foundation (current)

Repository inventory, requirements, behaviour reconciliation, architecture, workflow, task graph, risks and testing strategy. Preserve the baseline in `backup/freefall-c6c9dc3`. No app code.

## Phase 1 — Evidence and product decisions

Reference reconciliation is complete (`T-001`): Python, Swift and Rust responsibilities, conflicts and gaps are recorded in `docs/inventory/` and `docs/investigations/INV-005-inventory-gaps.md`. Remaining Phase 1 work is to define the first Windows product slice, resolve the product identity, and decide the local-model recovery or replacement policy.

## Phase 2 — Inference proof

Build the smallest isolated inference experiment after the foundation. Prove engine operation separately from designated-model loading, output quality, local-only operation and resource limits on the RTX 5080 and CPU fallback.

## Phase 3 — Rust foundation

Create the Rust workspace and domain contracts, policy layer, persistence, structured diagnostics and test fixtures. Keep OS and model adapters behind interfaces.

## Phase 4 — Windows capabilities

Implement and verify screen capture, UI Automation, input, window targeting, privacy masks, emergency stop and fixture application workflows.

## Phase 5 — Local agent core

Integrate the proven local model adapter with context, streaming, structured tools, safety gate, task/session state and post-action verification. Core workflows must work with network disabled.

## Phase 6 — Windows product shell

Implement onboarding, tray/window/overlay UI, model management, configuration, permissions, diagnostics and recoverable sessions.

## Phase 7 — Voice and extended tools

Add local or explicitly disclosed speech input/output, MCP or developer tools, and optional capabilities only after the core local workflow is stable.

## Phase 8 — Hardening and distribution

Run behavioural regression, security, performance, GPU/CPU matrix, install/update/uninstall and clean-machine tests. Produce signed, reproducible Windows distributions and release evidence.

## Dependency rule

No UI or broad feature implementation can make the local model optional. Generic models may unblock engine experiments, but designated-model and end-to-end local acceptance remain release gates.
