## Processes and data ownership

```text
run_app.py / python -m forensic_app
    → launcher.main() → regular Windows UAC when required
    → desktop.ServerWindow → desktop_session.DesktopSession
        → headless launcher → FastAPI / Uvicorn (one server)
            → JobService.start() → spawned worker_main()
                → ProcessGuard → KAPE / explicit PowerShell blocks

Browser ── authenticated HTTP / streamed events ──→ API
                         │                         │
                         └──────── SQLite ─────────┘
                                     │
                registered root: evidence / work / results
```

The desktop panel and server are separate processes. The server creates one worker with the multiprocessing `spawn` context; tool commands run in that worker's owned process tree. HTTP routes admit and describe jobs but do not run tool commands synchronously. Plan compilation/hashing, input upload and file delivery are separate I/O activities.

**Persistent storage**

<table><thead><tr><th>Location</th><th>Responsibility</th></tr></thead><tbody>
<tr><td><code>LOCALAPPDATA/PostProcessingMagic</code> or <code>--data-dir</code></td><td>Default writable application root, never the PyInstaller temporary extraction directory.</td></tr>
<tr><td><code>state.sqlite3</code></td><td>Tools, modes, limits, preferences, jobs/snapshots/events, queue control, archive requests, cleanup state/events, source-stream leases and audits. Stores initialize their own tables; the base schema marker is distinct from the portable configuration schema.</td></tr>
<tr><td><code>config/</code></td><td>Current launch token, TLS keys/certificate, backups and control state. Secrets must not enter Git, portable configuration or releases.</td></tr>
<tr><td><code>evidence/&lt;job-id&gt;/Evidence.zip</code></td><td>Uploaded original finalized from <code>upload.part</code>. Local sources retain an external reference instead of an app-owned copy.</td></tr>
<tr><td><code>work/&lt;job-id&gt;/</code></td><td>One preparation workspace: requested/effective configuration, extraction tree, configured output directory and bounded <code>command.log</code>.</td></tr>
<tr><td><code>results/&lt;job-id&gt;.zip</code> and <code>results/&lt;job-id&gt;/</code></td><td>Result archive and external HTML/JSON completion reports.</td></tr>
<tr><td><code>logs/server.log</code></td><td>Rotating technical log; distinct from command output and persistent audits.</td></tr>
</tbody></table>

`workspaces.job_paths()` returns `(root, work, archive)` from the frozen plan and canonical UUID. Alternate roots require registration and a matching `.ppm-owner.json`. A destination change applies only to future jobs. Paths in tool settings, local input references and workspace settings belong to the server, not a remote browser's computer.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
