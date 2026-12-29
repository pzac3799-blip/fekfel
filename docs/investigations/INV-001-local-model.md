# INV-001 — Skyfall model recovery and local ownership

Status: OPEN

## Question

What is Skyfall's designated model, and can it be recovered, converted or rebuilt reproducibly?

## Current evidence

At baseline `c6c9dc3`, the repository contains configurable provider names, model catalogs and local speech model documentation, but no identified Skyfall planner weights, pin, training configuration or T0.2 report. The original model evidence supplied in the request is unavailable. This is an absence finding from the inspected repository, not proof that no external copy exists.

## Required investigation

1. Search tracked files, history, release assets and package metadata for model identity, hashes and architecture.
2. Identify whether any packaged representation can be extracted or converted.
3. Determine training/fine-tuning provenance and license if an artifact is found.
4. Compare candidate formats and engines without treating generic Gemma or another model as Skyfall.
5. If recovery fails, define a replacement decision based on product behaviour, licensing, local performance and reproducible provenance.

## Acceptance criteria

The investigation must produce either a reproducible recovery/conversion recipe with hashes and supported operations, or a bounded evidence report showing why recovery is currently impossible and what product decision is required. It must define tests for loading, useful task output, safety, local-only operation and deployment without Python or Swift.

## Related tasks

T-003, T-004, T-008, T-011. Related risks: R-002, R-003, R-005, R-013.
