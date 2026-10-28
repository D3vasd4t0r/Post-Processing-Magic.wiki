## Trace one ZIP preparation

1. **Configure deliberately.** `Storage`, `ModeStore` and `ConfigurationTransfer` hold tools, ordered steps and limits. Catalogue readiness uses `compile_plan()`; incomplete, conflicting or unsupported modes cannot start.
2. **Freeze admission.** `JobService.begin()` checks worker/admin state, unique mode slot, destination, drain/cleanup admission and outstanding-job count. It captures commands, tool hashes/versions, direct KAPE provenance, locale, case/device, destination and limits into `config_json`. New jobs always permit high compression; old snapshots are not rewritten.
3. **Finalize input.** Uploaded bytes are size/space checked and hashed with SHA-1/SHA-256, written to `upload.part` and atomically renamed before queuing. Client filenames become bounded metadata, never host storage paths. `JobService.local()` records file identity; the worker rechecks, locks and hashes the reference before extracting.
4. **Claim once.** `QueueControl.claim()` selects the oldest eligible queued job under `BEGIN IMMEDIATE`. Pause, drain and cleanup checks share that transaction. A queue does not imply parallel processing.
5. **Validate before extraction.** `extract_checked()` bounds central-directory allocation and validates the entry set before writing. Streamed extraction is bounded and cancellation-aware. Archive-relative names are preserved. Input metadata inventory is collected before configured commands run.
6. **Execute the frozen sequence.** `process_job()` resolves each relative working directory. `execute()` checks executable SHA-256 and captured KAPE files, launches with `shell=False`, assigns the suspended child to a Job Object and then resumes it. PowerShell blocks are separate invocations: `cd` cannot change the next block's initial directory.
7. **Persist real progress.** Status/log events are stored in SQLite; SSE consumers resume with a numeric cursor. Completed block counts are known, arbitrary progress inside a tool is not. Cancellation or timeout closes the owned tool Job Object and remaining descendants.
8. **Describe and package.** `prepare_report()` records hashes/inventory, timing/exit/tool metadata and output paths/counts. `make_archive()` packages user outputs and sanitized reports, hashes the finished archive and updates external reports. A later explicit `ArchiveQueue.request()` can archive a successful old run without rerunning commands.
9. **Serve or retain.** Views expose case/device/date/ID, status, terminal and available downloads. Source metadata distinguishes retained uploads from local references. Cleanup is a separate previewed and confirmed operation.

### Status and restart semantics

The usual transition is `uploading → queued → running → succeeded`. Terminal alternatives are `failed`, `cancelled` and `interrupted`. Archive requests have their own state. `JobStore.recover()` marks unfinished supported jobs interrupted on startup, including queued jobs; it never silently retries them. Historical unsupported-workspace records remain passive instead of being reactivated or deleted.

When exactly one drive-letter directory is present, the worker may resolve the configured source drive to that directory. It records `source_resolution` and an effective configuration. Archive names are not renamed. Ambiguous or invalid layouts fail explicitly.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
