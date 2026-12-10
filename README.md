# CMsoft Import for AVEVA System Platform

🌐 **[www.cmsoft.com.pl](https://www.cmsoft.com.pl)** — all CMsoft extensions, the shop and contact

<!-- VERSION-BADGE -->
[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://marketplace.visualstudio.com/items?itemName=MariuszCzyrnek.aveva-platform-import)
<!-- /VERSION-BADGE -->

Import AVEVA System Platform 2026 Galaxy templates, instances, QuickScripts and Industrial Graphics into VS Code, edit them and export them back - with Copilot tools, a chat assistant and an MCP server.

Work on your **AVEVA System Platform 2026** projects from Visual Studio Code: browse the
project, import objects into the workspace, edit them with the tools you
like (Copilot included), export them back and compile — or let an AI agent do
the round trip through the built-in Language Model tools and MCP server.

> **Requirements:** Windows, AVEVA System Platform 2026 (AVEVA Group Limited) installed and licensed —
> the extension drives it through the GRAccess and GraphicAccess interfaces of AVEVA Application Server and does not replace it.
> Nothing else — no Node.js, npm or build tools: the extension comes ready to
> run, and VS Code provides its runtime.

## Features

| | FREE | PRO |
|---|:-:|:-:|
| Connect to System Platform, browse the project structure, compile | ✅ | ✅ |
| Import objects and sections into the workspace | up to 10 objects per operation | ✅ unlimited |
| Export edited files back to System Platform | up to 10 objects per operation | ✅ unlimited |
| Next import or export | 15 minutes after the previous | ✅ at once |
| Deploy / Undeploy objects (an instance, area, engine or platform with what it hosts) | ⛔ | ✅ |
| Compile after an export (Always / Ask) — in FREE: **Compile Section** | ⛔ | ✅ |
| Copilot tools (`aveva_*`), `@aveva` chat participant, MCP server, CLI bridge | ⛔ | ✅ |
| Prepare Workspace — instructions for AI agents in the workspace | ⛔ | ✅ |

**FREE plan limits** — the same as in CMsoft Import for TiaPortal: one operation
(one command such as importing an object, a section or the whole project,
or exporting a file) moves at most 10 objects in either direction, and the next
import or export is available 15 minutes after the previous one has ended, in
every VS Code window and after a restart. An operation over the limit is
refused before anything is read or changed, and the dialog says what the limit
is and when the next operation is possible. PRO and the free trial have no
limits.

PRO comes as a monthly or yearly subscription per seat, with a free trial
— see **CMsoft Import for AVEVA System Platform: Manage License / Subscription** and the shared
**CMsoft** item in the status bar.

## What you work with

A Galaxy shows up in four sections, each in the format AVEVA itself uses (the IDE loads these files too):

| Section | In the workspace | Content |
|---|---|---|
| **Templates** | `Templates/<toolset>/…/$Name.csv` — template text (*Export template to text*) | attributes, IO, history, alarms and QuickScripts of a template |
| **Instances** | `Instances/<area>/…/<Tagname>.csv` — one Galaxy Dump row per file | the configured values of an instance; the tree shows its template and whether it is deployed |
| **Graphics** | `Graphics/<Graphic Toolbox folder>/…/<Name>.xml` | Industrial Graphics symbols |
| **Communication** | `Communication/<OI server>/<name>.AAcfg` | the OI server configuration of the SMC (ports, devices, scan groups); the tree shows whether the server is active |

An OI server reads its configuration when it is activated: after an export, deactivate and activate it in the SMC.

## Getting started

1. Open a folder (the projects are imported into `<folder>/AvevaImport/`).
2. Open the **CMsoft Import for AVEVA System Platform** view in the activity bar and click **Connect**. The Galaxy
   Repository node, the Galaxy and the user are settings (`avevaPlatformImport.galaxy.*`); a password is stored
   with **Set Galaxy Password...** in the VS Code secret storage.
3. In the **Project** view, import a section or a single object.
4. Edit the imported file, right-click it → **Export File to System Platform**,
   compile, and read the results in the **Problems** panel. Imports and exports list
   there what they could not transfer: an object System Platform did not import (a click opens
   *Import from System Platform.log* with the whole message), a file it refused.
5. PRO: right-click an instance (or the Instances section) → **Deploy** / **Undeploy**.

No System Platform at hand? Turn on `avevaPlatformImport.demoMode` and connect to a
simulated project.

## AI assistants

- **Copilot / VS Code chat:** the `aveva_*` Language Model tools, or ask
  `@aveva`. Exports ask for confirmation unless
  `avevaPlatformImport.lmTools.autoConfirmExports` is on.
- **MCP clients** (Claude Code, Claude Desktop, other agents): the extension
  runs a localhost MCP server (Streamable HTTP, `avevaPlatformImport.mcp.enabled`,
  on by default). The endpoint and its Bearer token are written to
  `.aveva/mcp.json`. VS Code 1.99+ discovers it by itself. MCP clients
  act without confirmation dialogs.
- **Scripts** (PRO): the opt-in CLI bridge (`avevaPlatformImport.cli.enabled`),
  endpoint and token in `.aveva/cli.json` — see below.
- **Prepare Workspace** (PRO) puts the instructions for AI agents into the
  workspace: `.github/instructions/aveva-platform-import.instructions.md` (Copilot applies
  it to every file), `aveva-platform-import-cli.instructions.md`, `Tools/aveva_cli_example.py`,
  and a section of this extension in `AGENTS.md`, `CLAUDE.md`,
  `.github/copilot-instructions.md`, `.gitignore` and `Tools/README.md` — next
  to the sections of the other CMsoft extensions; your own text stays.

The CLI bridge is plain HTTP, so any language works — PowerShell needs
nothing else installed:

```powershell
$s = Get-Content .aveva/cli.json | ConvertFrom-Json
$h = @{ Authorization = "Bearer $($s.token)" }
Invoke-RestMethod -Method Post -Uri "http://$($s.host):$($s.port)/api" -Headers $h -ContentType 'application/json' `
                  -Body '{"command":"current_project","args":{}}'
```

The extension also ships a command-line helper, which runs on the runtime
built into VS Code — no Node.js needed. Put this function into your
PowerShell profile (`notepad $PROFILE`) and call it from the workspace folder:

```powershell
function aveva-platform-import {
    $cli = Get-ChildItem "$env:USERPROFILE\.vscode\extensions\MariuszCzyrnek.aveva-platform-import-*\scripts\aveva-platform-import-cli.js" |
           Sort-Object LastWriteTime | Select-Object -Last 1
    $code = Join-Path (Split-Path (Split-Path (Get-Command code).Source)) 'Code.exe'
    $env:ELECTRON_RUN_AS_NODE = '1'   # Code.exe works as Node.js while this is set
    try { & $code $cli.FullName @args | ForEach-Object { $_ } }   # the pipe makes PowerShell wait for the answer
    finally { Remove-Item Env:ELECTRON_RUN_AS_NODE }
}

aveva-platform-import current_project --pretty
```

If VS Code was installed without *Add to PATH*, write the full path of
`Code.exe` into `$code` (for an installation for the current user
`"$env:LOCALAPPDATA\Programs\Microsoft VS Code\Code.exe"`).

AI-generated changes are your responsibility: review and test them before they
reach a real machine.

## Settings

| Setting | Default | |
|---|---|---|
| `avevaPlatformImport.demoMode` | `false` | simulated project instead of System Platform |
| `avevaPlatformImport.importFolderName` | `AvevaImport` | folder in the workspace the projects are imported into |
| `avevaPlatformImport.autoConnect` | `false` | connect when a workspace opens |
| `avevaPlatformImport.compileAfterExport` | `ask` | compile after an export (PRO) |
| `avevaPlatformImport.lmTools.autoConfirmExports` | `false` | Copilot exports without asking |
| `avevaPlatformImport.mcp.enabled` | `true` | localhost MCP server |
| `avevaPlatformImport.cli.enabled` | `false` | localhost CLI bridge (PRO) |
| `avevaPlatformImport.showDetails` | `false` | details of failed calls in the log |

## Privacy and licensing

The extension sends no telemetry and no project data. What the license
functions send, and when, is described in the Privacy Policy (`PRIVACY.md`);
the license terms are in the End User License Agreement (`LICENSE.md`), the
terms of sale in `TERMS.md`. The three ship with the extension and the license
panel opens them; how to report a vulnerability is in `SECURITY.md` in the
extension folder.

AVEVA System Platform 2026 is a product of AVEVA Group Limited. This extension is not affiliated with
or endorsed by AVEVA Group Limited.
