## Python module map

All active top-level `forensic_app/*.py` modules are listed here. File paths are repository-relative. The symbol appendix below provides actual declared classes/functions/methods; internal declarations are not a stable extension API.

**Responsibilities and key relationships**

<table><thead><tr><th>Module</th><th>What it owns</th></tr></thead><tbody>
<tr><td><code>__init__.py</code></td><td><code>__version__</code>, shared by reports, exports and release tooling; keep consistent with <code>pyproject.toml</code>.</td></tr>
<tr><td><code>__main__.py</code></td><td>Guarded Python module entry: <code>freeze_support()</code> then <code>launcher.main()</code>.</td></tr>
<tr><td><code>api.py</code></td><td><code>create_app()</code> service graph/lifespan, <code>authorize()</code>, public assets/health and system control. <code>InterfaceJSONResponse</code> applies selected localization.</td></tr>
<tr><td><code>api_presentation.py</code></td><td><code>Presentation</code>/<code>present_response()</code> clone and localize explicit response fields, never arbitrary user text or persisted raw output.</td></tr>
<tr><td><code>app_errors.py</code></td><td><code>ErrorText</code> stable codes/parameters, <code>AppValueError</code>, request locale and presentation helpers.</td></tr>
<tr><td><code>artifact_inventory.py</code></td><td><code>collect_inventory()</code>: bounded paths/sizes/counts from freshly extracted input; explicit partial reasons, no content parsing.</td></tr>
<tr><td><code>artifacts.py</code></td><td><code>metadata_report()</code>, <code>render_report()</code>, <code>prepare_report()</code>, <code>make_archive()</code> and serial deferred <code>ArchiveQueue</code>.</td></tr>
<tr><td><code>certificates.py</code></td><td><code>local_names()</code>/<code>ensure_certificate()</code>: local self-signed TLS identities/material, no trust-store or firewall changes.</td></tr>
<tr><td><code>cleanup.py</code></td><td><code>Cleanup.manifest()/preview()/apply()</code>: confirmed bounded deletion with path/identity checks, active-work/lease exclusion and outcome recording.</td></tr>
<tr><td><code>config_transfer.py</code></td><td><code>ConfigurationFile</code>, preview/apply request models and <code>ConfigurationTransfer</code>: schema validation, diff, tickets, stale-state checks, backup, transaction.</td></tr>
<tr><td><code>desktop.py</code></td><td><code>ServerWindow</code>/<code>run_panel()</code>: native Tk controls, <code>tick()</code> refresh, settings/diagnostic dialogs and tray interaction.</td></tr>
<tr><td><code>desktop_i18n.py</code></td><td><code>DesktopTranslations.t()</code> and <code>DesktopError.translated()</code>: explicit DE/EN labels, not OS dialog translation.</td></tr>
<tr><td><code>desktop_session.py</code></td><td><code>DesktopSession.start()/poll()/stop()/force()</code>: owned headless server, authenticated control identity, ready/error state and shutdown.</td></tr>
<tr><td><code>diagnostics.py</code></td><td><code>technical_event()</code> explicit allowlist and <code>Diagnostics.preview()/export()</code>: local technical support package without evidence/raw job logs.</td></tr>
<tr><td><code>explorer.py</code></td><td><code>ResultExplorer</code>: validates successful job folder, loopback client and interactive desktop before opening a directory, never a result executable.</td></tr>
<tr><td><code>feedback.py</code></td><td><code>FeedbackDraft</code>/<code>FeedbackStore</code>: bounded local feedback records and explicit export, no external submission.</td></tr>
<tr><td><code>file_browser.py</code></td><td><code>BrowseRequest</code>, <code>roots()</code>, <code>browse()</code>: bounded server-side picker. Selection alone is not execution approval.</td></tr>
<tr><td><code>interface_preferences.py</code></td><td><code>InterfacePreferences</code> with validated state/patch models: persisted locale and onboarding dismissal, separate from portable configuration.</td></tr>
<tr><td><code>job_errors.py</code></td><td><code>describe_error()</code>: operational phase/message/recommendation, not assessment of forensic contents.</td></tr>
<tr><td><code>jobs.py</code></td><td><code>JobStore</code> persistence/recovery/events, <code>JobService</code> admission/worker lifetime, <code>jobs_router()</code>/<code>results_router()</code> HTTP delivery.</td></tr>
<tr><td><code>kape_manifest.py</code></td><td><code>capture_manifest()</code>/<code>verify_manifest()</code>: bounded direct literal module/helper/RECmd rule provenance. No complete YAML/dependency resolver or execution.</td></tr>
<tr><td><code>kape_plan.py</code></td><td><code>windows_arguments()</code>, <code>compile_kape()</code>, <code>compile_plan()</code>: restricted arguments, ordered commands, hash/version capture and explicit PowerShell wrapper.</td></tr>
<tr><td><code>launcher.py</code></td><td><code>parser()/validate()/main()</code>: UAC, native/headless selection, data lock, fresh token, socket binding and Uvicorn. <code>open_when_ready()</code> checks local health before browser opening.</td></tr>
<tr><td><code>local_paths.py</code></td><td><code>validate_local_path()</code> validates absolute local Windows path syntax; consumers must still check existence and identity.</td></tr>
<tr><td><code>modes.py</code></td><td><code>CommandStep</code>/<code>ModeDraft</code> validation and <code>ModeStore</code> transactional slots/audits. One-time editable KAPE template has no automatic tool association.</td></tr>
<tr><td><code>onboarding.py</code></td><td><code>tool_guidance()</code> describes missing/incomplete setup links; never installs a program or runs a mode.</td></tr>
<tr><td><code>process_guard.py</code></td><td><code>ProcessGuard.assign()/resume()/active()/close()</code>, Win32 structure layouts and kill-on-close process ownership.</td></tr>
<tr><td><code>processing_settings.py</code></td><td><code>ProcessingLimits</code>/<code>ProcessingSettings</code>, <code>read_limits()/write_limits()</code>: shared current limits copied into each new job.</td></tr>
<tr><td><code>queue_control.py</code></td><td><code>QueueControl.get()/set()/claim()</code>: persistent pause and atomic serial claim with drain/cleanup checks.</td></tr>
<tr><td><code>report_i18n.py</code></td><td><code>ReportText</code>: labels/known values in frozen job locale; stable JSON keys and untouched user/tool text.</td></tr>
<tr><td><code>server_control.py</code></td><td><code>accepting()/draining()</code>, <code>ServerControl.request()</code>: stop admission, wait for active owned work, invoke shutdown callback.</td></tr>
<tr><td><code>server_preferences.py</code></td><td><code>ServerPreferences</code>/<code>PreferenceStore</code>: local port/LAN/log settings; <code>prune_server_logs()</code> affects eligible rotated server logs only.</td></tr>
<tr><td><code>source_access.py</code></td><td><code>SourceAccess.metadata()/ticket()/stream()</code>: upload-original capabilities, checked local references, read handles and renewable cleanup leases.</td></tr>
<tr><td><code>storage.py</code></td><td><code>Storage</code> directories/schema/tools/audits; referenced-tool removal protection. <code>InstanceLock</code> prevents shared-root competing instances; <code>default_data_dir()</code> chooses default writable root.</td></tr>
<tr><td><code>storage_overview.py</code></td><td><code>StorageOverview.scan()/get()</code>: bounded registered-root accounting and cached measurements, no deletion.</td></tr>
<tr><td><code>tool_settings.py</code></td><td><code>ToolLocation</code>, <code>inspect_path()</code>, <code>settings_router()</code>: path validation/inspection, picker and authenticated tool CRUD through Storage.</td></tr>
<tr><td><code>windows_access.py</code></td><td>Privilege/UAC/desktop helpers; <code>locked_input()</code>/<code>input_identity()</code>; checked caller-controlled <code>open_explorer()</code>.</td></tr>
<tr><td><code>windows_tray.py</code></td><td><code>TrayIcon</code> Win32 message loop and desktop action dispatch, language refresh and clean icon/thread shutdown.</td></tr>
<tr><td><code>worker.py</code></td><td><code>worker_main()</code> single consumer; <code>process_job()</code> extract/inventory/commands/report; <code>execute()</code> hash checks, shell-free suspended launch and process/log/time/cancel limits.</td></tr>
<tr><td><code>workspaces.py</code></td><td><code>Workspaces</code>, <code>registered_root()</code>, <code>job_root()/job_paths()</code>, <code>no_links()</code>: owned destinations frozen per job, no automatic migration.</td></tr>
<tr><td><code>zip_safety.py</code></td><td><code>bounded_directory()</code>, <code>safe_name()</code>, <code>extract_checked()</code>, <code>output_files()</code>, <code>ensure_space()</code>: ZIP entry and generated-output filesystem/resource boundaries.</td></tr>
</tbody></table>

### Declared symbol index

Static source declarations, grouped by file. Private underscore helpers and nested callbacks are omitted. Constructors are covered by the class entry.

<details>
<summary>`forensic_app/api.py`</summary>

`InterfaceJSONResponse` · `InterfaceJSONResponse.render()` · `create_app()`

</details>

<details>
<summary>`forensic_app/api_presentation.py`</summary>

`is_presentation_path()` · `catalog()` · `Presentation` · `Presentation.exact()` · `Presentation.application_error()` · `Presentation.phase()` · `Presentation.job()` · `present_response()`

</details>

<details>
<summary>`forensic_app/app_errors.py`</summary>

`catalog()` · `ErrorText` · `ErrorText.localized()` · `AppValueError` · `error_detail()` · `present_detail()`

</details>

<details>
<summary>`forensic_app/artifact_inventory.py`</summary>

`collect_inventory()`

</details>

<details>
<summary>`forensic_app/artifacts.py`</summary>

`utc()` · `hashes()` · `report_folder()` · `archive_files()` · `directory_statistics()` · `metadata_report()` · `render_report()` · `save_report()` · `prepare_report()` · `make_archive()` · `ArchiveQueue` · `ArchiveQueue.request()` · `ArchiveQueue.claim()` · `ArchiveQueue.run()`

</details>

<details>
<summary>`forensic_app/certificates.py`</summary>

`local_names()` · `ensure_certificate()`

</details>

<details>
<summary>`forensic_app/cleanup.py`</summary>

`Preview` · `Apply` · `Apply.must_confirm()` · `Cleanup` · `Cleanup.initialize()` · `Cleanup.idle()` · `Cleanup.checked()` · `Cleanup.manifest()` · `Cleanup.preview()` · `Cleanup.apply()` · `cleanup_router()`

</details>

<details>
<summary>`forensic_app/config_transfer.py`</summary>

`ExportTool` · `ExportMode` · `ConfigurationFile` · `ConfigurationFile.complete_unified_document()` · `PreviewRequest` · `ApplyRequest` · `dump()` · `snapshot()` · `document()` · `fingerprint()` · `validate_state()` · `changes()` · `ConfigurationTransfer` · `ConfigurationTransfer.initialize()` · `ConfigurationTransfer.current()` · `ConfigurationTransfer.export()` · `ConfigurationTransfer.preview()` · `ConfigurationTransfer.apply()` · `read_payload()` · `configuration_router()`

</details>

<details>
<summary>`forensic_app/desktop.py`</summary>

`draw_server_banner()` · `ServerWindow` · `ServerWindow.bind_text()` · `ServerWindow.localized_label()` · `ServerWindow.localized_button()` · `ServerWindow.bind_title()` · `ServerWindow.choose_language()` · `ServerWindow.error_text()` · `ServerWindow.sync_language()` · `ServerWindow.refresh_status()` · `ServerWindow.label()` · `ServerWindow.background()` · `ServerWindow.tick()` · `ServerWindow.pause_follow()` · `ServerWindow.copy()` · `ServerWindow.preview_diagnostics()` · `ServerWindow.diagnosis_dialog()` · `ServerWindow.settings_dialog()` · `ServerWindow.action()` · `ServerWindow.hide()` · `ServerWindow.show()` · `ServerWindow.exit_requested()` · `ServerWindow.close()` · `run_panel()`

</details>

<details>
<summary>`forensic_app/desktop_i18n.py`</summary>

`catalog()` · `DesktopTranslations` · `DesktopTranslations.t()` · `DesktopError` · `DesktopError.translated()`

</details>

<details>
<summary>`forensic_app/desktop_session.py`</summary>

`DesktopSession` · `DesktopSession.set_problem()` · `DesktopSession.set_exception()` · `DesktopSession.problem_description()` · `DesktopSession.configure()` · `DesktopSession.start()` · `DesktopSession.context()` · `DesktopSession.api()` · `DesktopSession.poll()` · `DesktopSession.stop()` · `DesktopSession.force()` · `DesktopSession.startup_log()` · `DesktopSession.log_tail()`

</details>

<details>
<summary>`forensic_app/diagnostics.py`</summary>

`technical_event()` · `Diagnostics` · `Diagnostics.preview()` · `Diagnostics.export()` · `ExportRequest` · `diagnostics_router()`

</details>

<details>
<summary>`forensic_app/explorer.py`</summary>

`local_client()` · `ResultExplorer` · `ResultExplorer.folder()` · `ResultExplorer.checked_folder()` · `ResultExplorer.availability()` · `ResultExplorer.open()`

</details>

<details>
<summary>`forensic_app/feedback.py`</summary>

`FeedbackDraft` · `FeedbackDraft.valid_text()` · `FeedbackStore` · `FeedbackStore.list()` · `FeedbackStore.create()` · `feedback_router()`

</details>

<details>
<summary>`forensic_app/file_browser.py`</summary>

`BrowseRequest` · `BrowseRequest.local_path()` · `roots()` · `browse()`

</details>

<details>
<summary>`forensic_app/interface_preferences.py`</summary>

`InterfaceState` · `InterfacePatch` · `InterfacePreferences` · `InterfacePreferences.initialize()` · `InterfacePreferences.get()` · `InterfacePreferences.update()`

</details>

<details>
<summary>`forensic_app/job_errors.py`</summary>

`describe_error()`

</details>

<details>
<summary>`forensic_app/jobs.py`</summary>

`JobMetadata` · `LocalJob` · `JobStore` · `JobStore.initialize()` · `JobStore.recover()` · `JobStore.search()` · `JobStore.plan()` · `JobStore.paths()` · `JobStore.get()` · `JobStore.update()` · `JobStore.fail()` · `JobStore.log()` · `JobStore.events()` · `JobStore.cancel()` · `JobService` · `JobService.start()` · `JobService.stop()` · `JobService.available()` · `JobService.catalog()` · `JobService.begin()` · `JobService.local()` · `jobs_router()` · `results_router()`

</details>

<details>
<summary>`forensic_app/kape_manifest.py`</summary>

`ManifestVerificationError` · `capture_manifest()` · `verify_manifest()`

</details>

<details>
<summary>`forensic_app/kape_plan.py`</summary>

`windows_arguments()` · `sha256_file()` · `file_version()` · `compile_kape()` · `compile_plan()`

</details>

<details>
<summary>`forensic_app/launcher.py`</summary>

`parser()` · `validate()` · `open_when_ready()` · `main()`

</details>

<details>
<summary>`forensic_app/local_paths.py`</summary>

`validate_local_path()`

</details>

<details>
<summary>`forensic_app/modes.py`</summary>

`canonical_effort()` · `SlotConflict` · `CommandStep` · `CommandStep.script_text()` · `CommandStep.relative_working_directory()` · `CommandStep.powershell_without_tool()` · `CommandStep.no_control_characters()` · `ModeDraft` · `ModeDraft.normalize_effort()` · `ModeDraft.plain_label()` · `ModeDraft.readable_text()` · `ModeDraft.job_relative_folder()` · `ModeDraft.separate_input_output()` · `ModeStore` · `ModeStore.initialize()` · `ModeStore.list_modes()` · `ModeStore.configuration()` · `ModeStore.save()` · `ModeStore.delete()` · `modes_router()`

</details>

<details>
<summary>`forensic_app/onboarding.py`</summary>

`tool_guidance()`

</details>

<details>
<summary>`forensic_app/process_guard.py`</summary>

`BasicLimit` · `ExtendedLimit` · `Accounting` · `ThreadEntry` · `ProcessGuard` · `ProcessGuard.assign()` · `ProcessGuard.active()` · `ProcessGuard.resume()` · `ProcessGuard.close()`

</details>

<details>
<summary>`forensic_app/processing_settings.py`</summary>

`ProcessingLimits` · `read_limits()` · `write_limits()` · `ProcessingSettings` · `ProcessingSettings.initialize()` · `ProcessingSettings.get()` · `ProcessingSettings.save()` · `processing_settings_router()`

</details>

<details>
<summary>`forensic_app/queue_control.py`</summary>

`QueueChange` · `QueueControl` · `QueueControl.initialize()` · `QueueControl.get()` · `QueueControl.set()` · `QueueControl.claim()` · `queue_router()`

</details>

<details>
<summary>`forensic_app/report_i18n.py`</summary>

`catalog()` · `ReportText` · `ReportText.known_text()` · `ReportText.value()`

</details>

<details>
<summary>`forensic_app/server_control.py`</summary>

`accepting()` · `draining()` · `ServerControl` · `ServerControl.reset()` · `ServerControl.status()` · `ServerControl.request()` · `ServerControl.close()`

</details>

<details>
<summary>`forensic_app/server_preferences.py`</summary>

`ServerPreferences` · `PreferenceStore` · `PreferenceStore.get()` · `PreferenceStore.save()` · `prune_server_logs()`

</details>

<details>
<summary>`forensic_app/source_access.py`</summary>

`initialize_sources()` · `check_cleanup()` · `checked_file()` · `SourceAccess` · `SourceAccess.metadata()` · `SourceAccess.ticket()` · `SourceAccess.stream()` · `source_router()` · `source_download_router()`

</details>

<details>
<summary>`forensic_app/storage.py`</summary>

`default_data_dir()` · `Storage` · `Storage.database()` · `Storage.initialize()` · `Storage.record_start()` · `Storage.list_tools()` · `Storage.save_tool()` · `Storage.tool_usage()` · `Storage.delete_tool()` · `InstanceLock`

</details>

<details>
<summary>`forensic_app/storage_overview.py`</summary>

`StorageOverview` · `StorageOverview.get()` · `StorageOverview.scan()` · `storage_overview_router()`

</details>

<details>
<summary>`forensic_app/tool_settings.py`</summary>

`ToolLocation` · `ToolLocation.no_control_characters()` · `ToolLocation.absolute_local_path()` · `inspect_path()` · `settings_router()`

</details>

<details>
<summary>`forensic_app/windows_access.py`</summary>

`is_admin()` · `interactive_desktop()` · `open_explorer()` · `elevate()` · `locked_input()` · `input_identity()`

</details>

<details>
<summary>`forensic_app/windows_tray.py`</summary>

`TrayIcon` · `TrayIcon.refresh_language()` · `TrayIcon.close()`

</details>

<details>
<summary>`forensic_app/worker.py`</summary>

`Cancelled` · `Interrupted` · `relative_path()` · `execute()` · `process_job()` · `worker_main()`

</details>

<details>
<summary>`forensic_app/workspaces.py`</summary>

`no_links()` · `registered_root()` · `job_root()` · `job_paths()` · `all_roots()` · `Destination` · `Workspaces` · `Workspaces.get()` · `Workspaces.save()` · `workspace_router()`

</details>

<details>
<summary>`forensic_app/zip_safety.py`</summary>

`ensure_space()` · `bounded_directory()` · `safe_name()` · `extract_checked()` · `output_files()`

</details>

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
