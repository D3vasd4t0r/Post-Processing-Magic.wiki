## Configuration schema 4

`ConfigurationFile` in `config_transfer.py` declares `format = "post-processing-magic.configuration"`, `schema_version`, `app_version`, `exported_at`, `tools`, `modes` and `limits`. Exports emit schema 4. Schemas 1–3 remain controlled inputs; retired legacy fields require an explicit warning and `confirm_legacy_fields`. Schema 4 rejects retired fields.

**Portable versus server-local state**

<table><thead><tr><th>Included</th><th>Excluded</th></tr></thead><tbody><tr><td>Tool IDs/names/absolute paths; mode metadata; relative folders; ordered tool/PowerShell steps, parameters/scripts, working directories, timeouts; processing limits.</td><td>Tokens, TLS private keys, evidence, jobs, outputs and executable binaries; port/LAN/log settings, work destination and interface locale.</td></tr></tbody></table>

`ConfigurationTransfer.preview()` validates IDs/names, slots and tool references; computes merge/replace changes; checks path availability; and stores a 600-second ticket with a fingerprint of current configuration. `apply()` requires replace/legacy confirmations, uses `BEGIN IMMEDIATE`, rejects intervening configuration changes, backs up configuration and writes atomically. Expired or stale previews need a new preview. Import and Save never execute commands.

### Mode contract

`ModeDraft` owns `name`, `description`, `evidence_format`, `effort`, `source_folder`, `extract_folder`, `output_folder`, `command_reference` and ordered `steps`. Only ZIP is executable. Extraction and output may not overlap. `CommandStep` carries ID/name, explicit type, tool reference or script, parameters, relative working directory and integer timeout.

`ModeStore.save()` enforces unique format/effort slots transactionally. Existing duplicate slots remain visible conflicts rather than being silently reassigned. `Storage.delete_tool()` rejects removing a referenced tool and names the affected modes. Tool-path availability is not approval of an imported workflow.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
