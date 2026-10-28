## Browser controllers and local assets

**No frontend build system or remote assets**

<table><thead><tr><th>File</th><th>Responsibility and key entry points</th></tr></thead><tbody>
<tr><td><code>forensic_app/web/index.html</code></td><td>Layout, CSS and main inline controller. <code>connect()</code> authorizes; <code>api()</code> adds bearer headers; <code>navigate()/showSettings()</code> change five pages/four tabs without cancelling work. <code>loadPreparation()</code>, <code>loadTools()</code>, <code>loadModes()</code>, <code>renderModeSteps()</code>, <code>browsePath()</code>, <code>refreshJob()/watchJob()</code> connect forms, picker and events. Import preview/apply is explicit.</td></tr>
<tr><td><code>forensic_app/web/workspace.js</code></td><td>Sidebar/mobile presentation: <code>updateWorkspaceStatus()</code> shows ongoing-work context; <code>closeWorkspaceMenu()</code> restores focus. Menu handlers implement Escape/focus cycling. Navigation does not stop worker/upload state.</td></tr>
<tr><td><code>forensic_app/web/job-views.js</code></td><td><code>loadJobLogs()/loadSelectedLog()</code> paginated case dropdown and terminal following. <code>loadResultJobs()/loadSelectedResult()</code> downloads/source references. Generation counters and page/selection checks reject stale async responses; <code>clearJobViewTimers()</code> invalidates loads. <code>jvTicketDownload()</code> starts native large-ZIP delivery instead of a JS Blob.</td></tr>
<tr><td><code>forensic_app/web/i18n.js</code></td><td><code>I18n.ready</code> loads two local catalogues; <code>t()</code>, <code>apply()</code>, <code>setLocale()</code> update marked labels. <code>setUiText()/refreshUiText()</code> register known dynamic renderers. No search/replace translation of paths, scripts, user names or terminal output.</td></tr>
<tr><td><code>forensic_app/locales/{web,desktop,report,presentation,errors}.{de,en}.json</code></td><td>Explicit layer-specific vocabulary. Keep keys stable and paired across languages. Interface and frozen per-job report locale are separate state.</td></tr>
<tr><td><code>forensic_app/assets/shield.ico</code></td><td>Local panel/tray/EXE icon.</td></tr>
</tbody></table>

The application UI is served by its server; only this wiki is intended for direct file opening. Render names, paths and tool output as text, not HTML. View changes must not silently discard active uploads or unsaved settings. Locale updates must preserve raw values and selections.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
