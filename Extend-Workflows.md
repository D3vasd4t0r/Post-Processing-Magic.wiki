## Extend a workflow without application changes

1. Provide/license programs separately. In **Settings → Tools**, save and inspect the absolute server path. This check does not execute the tool or approve a profile.
2. In **Settings → Modes**, use a free ZIP/effort slot and separate relative extraction/output folders. ZIP `C/...` extracted to `Targets` becomes `Targets/C/...`.
3. Add ordered supported steps. KAPE references a tool ID with separate parameter text; omit the executable name from parameters. PowerShell is an explicit step with no tool reference. Set working directory and timeout deliberately.
4. The current compiler permits one KAPE block at most. A parameter shape is `--msource .\Targets\C --mdest .\PostMortem --module YourLocalModule`. Substitute an actually configured local module; this example is syntax, not a supplied or approved profile.
5. Each PowerShell block uses `-NoProfile -NonInteractive -EncodedCommand`. Encoding is transport, not encryption or isolation. The wrapper stops on errors and propagates native exit codes. Create required relative directories before later blocks use them; arbitrary commands retain operator responsibility.
6. Save, export schema 4 and inspect it. On another workstation preview import, resolve conflicts, confirm intended replacement/legacy omission, and recheck paths. Do not treat tokens/databases as portable configuration.
7. Validate first with self-created ZIPs and harmless scripts/programs. A deliberate Run captures that job's plan; later settings do not rewrite it.

New formats, general tool adapters, parallel workers and content parsers require separate product/code/validation work; relabelling an extension or importing unsupported fields cannot enable them.

---
Documentation edition **0.41.0** · [Versioned source](https://github.com/D3vasd4t0r/Post-Processing-Magic/tree/v0.41.0) · [Offline HTML reference](https://github.com/D3vasd4t0r/Post-Processing-Magic/blob/v0.41.0/docs/code-wiki/index.html)
