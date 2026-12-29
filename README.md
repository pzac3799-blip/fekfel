# Skyfall Windows/Rust rebuild foundation

This repository is the authoritative planning and implementation record for rebuilding the checked-in voice and screen agent as Skyfall: a native Windows 11 application with application logic in Rust and a mandatory locally hosted Skyfall model.

The current source tree is the original Freefall implementation. It is preserved as reference material while the target is redesigned from first principles. The rebuild does not assume that the Python, Swift or existing Rust code is correct, complete or reusable.

## Start a fresh agent

Read [`START_HERE.md`](START_HERE.md), [`STATUS.md`](STATUS.md), and the assigned task file. Claude implements and exports one small task. DeepSeek integrates, verifies, updates the records and commits.

## Foundation documents

- Requirements: [`docs/requirements/product-requirements.md`](docs/requirements/product-requirements.md)
- Inventory: [`docs/inventory/original-implementations.md`](docs/inventory/original-implementations.md)
- Behaviour reconciliation: [`docs/inventory/functional-reconciliation.md`](docs/inventory/functional-reconciliation.md)
- Target architecture: [`docs/architecture/windows-rust.md`](docs/architecture/windows-rust.md)
- Roadmap: [`docs/roadmap.md`](docs/roadmap.md)
- Task index: [`docs/tasks/master-index.md`](docs/tasks/master-index.md)
- Risks: [`docs/risks/risk-register.md`](docs/risks/risk-register.md)
- Testing: [`docs/quality/testing-strategy.md`](docs/quality/testing-strategy.md)
- Workflow: [`docs/workflow/export-protocol.md`](docs/workflow/export-protocol.md)

## Non-negotiable product constraints

1. The finished application runs natively on Windows 11.
2. Skyfall application logic and orchestration are implemented in Rust.
3. Python and Swift are not runtime dependencies.
4. Skyfall's designated model runs locally on the user's hardware; paid remote AI is not required for core agent operation.
5. Loading a generic model does not prove that Skyfall's model works.
6. A model response does not prove task correctness or safe computer use.
7. The source repository is the single source of truth; chat history is not.

## Current state

The foundation milestone is documentation-only. Existing implementation files remain untouched. The original model evidence is unavailable, so local-model recovery is an explicit investigation rather than a claim. See [`STATUS.md`](STATUS.md).

## Reference implementation commands

The old implementation's commands and build systems are documented in the inventory. They are reference evidence, not target build instructions. Do not begin a migration by translating files.
