# Claude export and interruption protocol

## Claude checkpoint

Claude must provide a handoff with exactly these fields:

- Task ID and task status.
- Repository commit observed at start.
- Completed work.
- Remaining work.
- Files fully completed.
- Files partially completed, with the exact incomplete sections.
- Files not changed.
- Commands actually run and their complete results.
- Known problems and rejected approaches.
- Decisions made, with links to the task and decision record.
- Exact next steps for DeepSeek or the next profile.
- Export format: complete files preferred; otherwise an exact unified patch.

A partial file must never be labelled complete. Claude must say that the export is not committed unless it personally has repository evidence, and this workflow does not grant commit authority.

## DeepSeek integration

DeepSeek first inspects the repository and the export, then checks scope, dependencies, file completeness, conflicts and verification. It may accept files independently, reject or request rework, and must not advance status for work that is absent or unverified. After integration it runs the task checks, updates `STATUS.md`, the Markdown index and `manifest.json`, records unresolved issues, and commits only accepted work.

## Recovery by a new profile

1. Read `START_HERE.md`, `STATUS.md` and the task.
2. Inspect `git status`, the current commit and task status.
3. If the task is COMPLETE, select the next dependency-ready task.
4. If an export is explicitly available, compare it to the repository before using it.
5. If files are partial or provenance is unclear, ask DeepSeek to re-integrate or restart the task cleanly.
6. Never infer completion from chat history, filenames or an unverified export.
