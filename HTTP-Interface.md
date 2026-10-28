## HTTP interface map

Routers are composed in `api.create_app()`. Decorators and request models are definitive; Swagger/OpenAPI endpoints are disabled. Except public assets/health and one-use capability URLs, operational routes use bearer `authorize()`. The token is shared by the instance, not a multi-user role/tenant authorization system.

**Primary routes and owners**

<table><thead><tr><th>Route family</th><th>Responsibility</th></tr></thead><tbody>
<tr><td><code>GET /</code>, <code>/i18n.js</code>, <code>/workspace.js</code>, <code>/job-views.js</code>, <code>/locales/web/{locale}.json</code>, <code>/health</code></td><td><code>api.py</code>: public local assets, allowlisted DE/EN catalogues and minimal liveness. Health alone proves neither admin rights nor worker readiness.</td></tr>
<tr><td><code>/api/system</code>, <code>/api/system/control</code>, <code>POST /api/system/stop</code></td><td>Version/runtime/admin/worker status and graceful drain. Desktop control identity distinguishes the owned server from another instance.</td></tr>
<tr><td><code>/api/settings/tools</code>, <code>/check</code>, <code>/browse</code></td><td><code>settings_router()</code>: CRUD, non-executing path inspection and picker.</td></tr>
<tr><td><code>/api/settings/modes</code></td><td><code>modes_router()</code>: GET/POST and PUT/DELETE by mode ID, including slot conflicts.</td></tr>
<tr><td><code>/api/settings/configuration/export</code>, <code>/preview</code>, <code>/apply</code></td><td>GET portable export; POST bounded preview and confirmed atomic application.</td></tr>
<tr><td><code>/api/settings/processing</code>, <code>/workspace</code>, <code>/interface</code>, <code>/onboarding</code>, <code>/storage</code>, <code>/cleanup</code></td><td>Limits, future-job destination, locale/guidance, storage accounting and previewed cleanup. Consult owning routers for action suffixes.</td></tr>
<tr><td><code>/api/queue</code></td><td>GET state and PUT pause flag. Pause controls admission, not an active command.</td></tr>
<tr><td><code>/api/jobs</code>, <code>/api/jobs/catalog</code>, <code>/api/jobs/local</code>, <code>/api/jobs/browse</code></td><td><code>jobs_router()</code>: paginated list/readiness, explicit local admission, picker and raw streamed ZIP upload (<code>POST /api/jobs</code>). Removed UI search tools are not part of the simplified list.</td></tr>
<tr><td><code>/api/jobs/{ident}</code>, <code>/events</code>, <code>/cancel</code>, <code>/log</code>, <code>/diagnostics</code></td><td>State, resumed SSE, cancellation, terminal log and job diagnostic text. Logs may contain commands/paths; they are not sanitized completion reports.</td></tr>
<tr><td><code>/api/jobs/{ident}/report</code>, <code>/archive</code>, <code>/download</code>, <code>/download-ticket</code></td><td>Sanitized HTML/JSON reports, explicit later archive, authenticated ZIP download and native-download ticket creation.</td></tr>
<tr><td><code>/api/jobs/{ident}/source</code>, <code>/source/download-ticket</code></td><td><code>source_access.py</code>: checked source metadata and uploaded-original ticket. Local sources cannot mint source-download tickets.</td></tr>
<tr><td><code>/api/results/{ticket}</code>, <code>/api/sources/{ticket}</code></td><td>Native download URLs consume a one-use, 120-second capability minted through a bearer-authenticated route. Keep these URLs secret.</td></tr>
<tr><td><code>/api/jobs/{ident}/explorer</code>, <code>/api/feedback</code>, <code>/api/diagnostics</code></td><td><code>explorer.py</code>, <code>feedback.py</code>, <code>diagnostics.py</code>: checked local folder action, local feedback storage/export and allowlisted technical preview/export. See their decorators for exact suffixes.</td></tr>
</tbody></table>

Responses set no-store, nosniff, no-referrer and a content-security policy. Loopback mode restricts trusted hostnames. LAN uses self-signed HTTPS with explicit client trust, without automatic firewall/trust-store edits. The main controller remains inline, so the main page policy permits inline scripts/styles. Report responses have a separate restrictive sandbox policy.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
