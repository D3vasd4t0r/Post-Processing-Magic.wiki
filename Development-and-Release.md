## Development, validation and release

**Entry/build/package files**

<table><thead><tr><th>Path</th><th>Role</th></tr></thead><tbody>
<tr><td><code>run_app.py</code></td><td>Frozen EXE entry with guarded <code>freeze_support()</code> and <code>launcher.main()</code>. Never create workers at import time.</td></tr>
<tr><td><code>pyproject.toml</code></td><td>Python/dependency/dev extras and version/tool metadata. Version agrees with <code>forensic_app.__version__</code>.</td></tr>
<tr><td><code>build.ps1</code></td><td>Full pytest and Ruff before PyInstaller; unique build workspace; one-file/windowed EXE with local web/assets/catalogues; environment/version inventory. Build success does not replace actual EXE startup checks.</td></tr>
<tr><td><code>tools/package_release.py</code></td><td>Packages an explicit EXE and allowed license/documentation/checksum files, validates versions/ZIP/members. Release integration includes this offline wiki for the documentation edition. Never recursively package app runtime data.</td></tr>
<tr><td><code>.github/workflows/release.yml</code></td><td>Windows build, seven synthetic EXE groups, versioned prerelease/checksums/environment inventory. Existing releases are not replaced. GitHub is the sole current distribution destination.</td></tr>
</tbody></table>

### Commands

```text
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m ruff check .
.\build.ps1 -OutputDirectory dist/release
.\.venv\Scripts\python.exe tests/smoke_startup.py --exe dist/release/PostProcessingMagic.exe
.\.venv\Scripts\python.exe tools/package_release.py --exe dist/release/PostProcessingMagic.exe --output release-files
```

Development uses Python 3.12+ on Windows. Target workstations need no Python, Node, Docker, Redis or internet. `--test-no-admin` is only for synthetic automated tests, never a substitute for the user's normal elevated instance or real KAPE evidence run.

**Where to look for regression coverage**

<table><thead><tr><th>Concern</th><th>Tests under <code>tests/</code></th></tr></thead><tbody>
<tr><td>Lifecycle/workflows/queue/provenance</td><td><code>test_processing.py</code>, <code>test_workflows.py</code>, <code>test_large_batch.py</code>, <code>test_command_timeout.py</code>, <code>test_history_queue.py</code>, <code>test_kape_manifest.py</code>.</td></tr>
<tr><td>Original access and identity</td><td><code>test_sources040.py</code>: bearer auth, one-use capabilities, local-reference rejection, leases/cleanup admission, missing/hardlinked/reparse sources, replacement after authorization and changes during streaming.</td></tr>
<tr><td>Metadata reports/removal boundaries</td><td><code>test_metadata_report040.py</code>, <code>test_artifact_inventory.py</code>, <code>test_zip_only040.py</code>, <code>test_report_sections.py</code>, <code>test_report_i18n.py</code>: projection idempotence, output basename preservation, direct bounded directory counts and passive history.</td></tr>
<tr><td>Configuration/settings</td><td><code>test_config_transfer.py</code>, <code>test_mode_slots.py</code>, <code>test_modes.py</code>, <code>test_settings.py</code>, <code>test_file_browser.py</code>: preview/staleness/rollback, legacy confirmation, slots, references and picker.</td></tr>
<tr><td>Operations/UI/package</td><td><code>test_cleanup.py</code>, <code>test_maintenance.py</code>, <code>test_server_control.py</code>, <code>test_storage_overview.py</code>, <code>test_desktop_session.py</code>, <code>test_web_job_views040.py</code>, <code>test_web_i18n.py</code>, <code>test_web_presentation.py</code>, <code>test_release_package.py</code>.</td></tr>
</tbody></table>

Seven release EXE groups: `smoke_startup.py`, `smoke_batch.py`, `smoke_control.py`, `smoke_maintenance.py`, `smoke_processing.py`, `smoke_unified.py`, `smoke_sources.py`. They exercise frozen startup, workflow/archive/cleanup, control, TLS/maintenance, direct KAPE provenance, configuration and sources/reports with synthetic fixtures. `smoke_support.py` supplies shared fixture/process/API helpers; other smoke scripts are focused/manual helpers, not additional release gates.

For a documentation-only change, inspect the diff for executable changes, compare parsed Python behavior-sensitive structure, validate HTML anchors/assets, then run repository checks. The integrator owns final build/release evidence. Listing a command here does not claim it ran. Permission-dependent skips, synthetic scale limits and manual visual checks belong in the actual release notes.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
