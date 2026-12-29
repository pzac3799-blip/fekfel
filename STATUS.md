# Project status

## Milestone

Foundation: discovery, requirements, architecture, investigations and workflow. Application implementation has not started.

## Repository identity

- Remote: `https://github.com/pzac3799-blip/fekfel`
- Current branch: `main`
- Baseline commit: `c6c9dc3` (`Initial build commit`)
- Backup branch: `backup/freefall-c6c9dc3`
- Tags at inspection: none
- Working tree at foundation start: clean
- Original Skyfall model pin and T0.2 reports: unavailable; no substitute evidence is claimed

## Inspected source families

- Python brain and CLI: `src/freefall/`
- Swift macOS app, client and core: `app/`
- Rust protocol, shared client, Windows/Linux clients and partial brain crates: `clients/`
- JSON protocol and benchmark evidence: `protocol/`, `benchmarks/`, `BENCHMARKS.md`
- Python tests and fixtures: `tests/`
- Swift tests: `app/Tests/`
- Rust tests: `clients/**/tests/`
- Packaging and CI: `Makefile`, `packaging/`, `scripts/`, `.github/`

## Status authority

`docs/tasks/master-index.md` is the human-readable task authority. `docs/tasks/manifest.json` mirrors the same task IDs, dependencies and statuses for tooling; it is not independently authoritative. A status change must update both in one integrated commit.

## Task state

The evidence inventory is complete and committed on `main` (T-001; static repository inspection, no application code changed). `T-002` (product requirements) and `T-003` (Skyfall model recovery investigation) are READY. No application implementation, model recovery or inference proof has started.

## Known limitations

The repository name and code describe Freefall, while the requested target is Skyfall. Product identity, designated model, licensing, and intended behaviour therefore require explicit investigation. The evidence inventory records that uncertainty instead of inventing a model or claiming recovery; see `docs/inventory/functional-reconciliation.md` and `docs/investigations/INV-005-inventory-gaps.md`.
