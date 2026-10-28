## Integrity and resource boundaries

### Paths and handles

`validate_local_path()` checks syntax; `ModeDraft.job_relative_folder()` restricts run-relative folders; `no_links()` rejects reparse/link traversal; `registered_root()` checks registration/ownership. `locked_input()` and `input_identity()` pin/check sources at use time. A suffix or path check alone proves neither valid contents nor protection against a privileged administrator.

### ZIP limits

Defaults: 50 GiB uploaded, 2,000,000,000,000 extracted bytes. `zip_safety.py` also caps ZIP entries at 200,000 and central-directory allocation at 64 MiB, bounds depth/name length, rejects duplicate/file-directory conflicts and retains a 512 MiB disk reserve. Absolute/UNC/drive paths, traversal, ADS, reserved Windows names, links/special files and encrypted entries are rejected. Extraction does not recursively process nested ZIPs.

New jobs permit compression ratios above 1000:1 with a recorded notice. Other path/count/size/disk limits still apply. High compression does not add encryption support or make every possible archive acceptable.

### Execution and direct provenance

The compiler supports at most one offline KAPE block plus explicit PowerShell blocks, or PowerShell-only workflows. KAPE accepts validated `--msource`, `--mdest`, `--module` and optional `--gui`. Registering a tool does not create a generic runner. Tools and PowerShell inherit administrator rights; they are operator-controlled code, not a sandbox.

`kape_manifest.py` caps selected modules (64), files (128), single-file reads (64 MiB), total reads (256 MiB), module text (1 MiB), scanned entries (10,000) and depth (16). Only supported literal relationships are captured. Changed captured files block command start. Unresolved references are recorded; they are neither silently verified nor a complete dependency preflight.

### Logs and reports

The worker bounds command/job output around 16 MiB; excess output is discarded with a notice. SQLite keeps a 65,536-character tail with bounded event chunks. `command.log` is not an unlimited transcript.

`collect_inventory()` defaults to 500,000 scanned entries, 10 seconds and 20,000 stored file paths. Projection/rendering impose additional output bounds and identify partial/truncated metadata. `metadata_report()` is a recursive, detached, idempotent allowlist for new and retrieved historical reports. It excludes command lines/scripts, terminal output and content findings. Missing historical hashes are not manufactured by rereading old evidence.

User outputs remain in archives even if their basenames resemble old app artifacts; filtering excludes concrete app-owned paths. The external report can show final ZIP hashes; an embedded report cannot include the hash of the ZIP containing itself.

### Original and result downloads differ

`SourceAccess.stream()` consumes a ticket, opens a checked read handle and verifies the identity recorded at authorization. It rejects hardlinks/reparse changes and streams 1 MiB chunks. A SQLite source-stream lease expires after 300 seconds and is renewed every 30 seconds independently of client demand. Completion/disconnect/error releases the handle/lease. Cleanup admission checks live source leases.

Result ZIP tickets also expire after 120 seconds and are one-use, but `results_router()` returns `FileResponse` after availability checks. That path does **not** use the original-source lease mechanism. Do not claim all downloads have identical identity/cleanup guarantees.

### Cleanup and trust

Cleanup's 10-minute preview fingerprints a bounded manifest; apply rechecks it, uses `cleanup_state` to block new claims/admission and verifies deletion targets. Local originals/history/settings remain protected. Cache, uploaded original copies and result/report deletion are separate categories.

Diagnostics include allowlisted status and normalized known technical events, not arbitrary raw tool/server logs. The preview is the prepared export. Local hashes are integrity metadata, not proof of provenance or legal admissibility. This wiki documents implementation; it is not a security audit or certification.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
