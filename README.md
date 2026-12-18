# CMsoft Import for AVEVA System Platform

🌐 **[www.cmsoft.com.pl](https://www.cmsoft.com.pl)** — all CMsoft extensions, the shop and contact

<!-- VERSION-BADGE -->
[![Version](https://img.shields.io/badge/version-1.4.0-blue)](https://marketplace.visualstudio.com/items?itemName=MariuszCzyrnek.aveva-platform-import)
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
| Delete objects, back up as `.aaPKG` (the IDE's *Export → Object(s)* package) | ⛔ | ✅ |
| Compile after an export (Always / Ask) — in FREE: **Compile Section** | ⛔ | ✅ |
| Copilot tools (`aveva_*`), `@aveva` chat participant, MCP server, CLI bridge | ⛔ | ✅ |
| Prepare Workspace — instructions for AI agents in the workspace | ⛔ | ✅ |
| Graphic editor and preview — Industrial Graphics drawn and edited from their XML, without a connection | ✅ | ✅ |
| Object editor — templates and instances in the tabs of the IDE's Object Editor, scripts in a QuickScript editor | ✅ | ✅ |
| Pre-check — what System Platform would refuse, in the Problems panel while you edit and before every export | ✅ | ✅ |
| S7-GRAPH sequence popup — a Galaxy object, its online chart and its sequence control panel, generated from the TIA Portal export of a GRAPH block | ⛔ | ✅ |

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

**Graphic editor** (FREE, no connection needed): a click on a symbol under `AvevaImport/<galaxy>/Graphics` opens it
in the **AVEVA Graphic Editor** (or **Open Graphic Editor** in the Explorer menu and the editor title). Select
elements (click, Shift / Ctrl, a frame), move them with the mouse or the arrow keys, resize them with the handles,
draw rectangles, rounded rectangles, ellipses and texts, edit a text with a double click, copy and paste (also
between symbols), duplicate, delete, order and align them, and change their properties, the symbol's description
and its custom properties in the inspector. Every change is written to the XML of the file - only what it is about
changes - so Ctrl+Z, save, git and Export work as for any edit; animations are listed and changed in the XML or in
the Graphic Editor of System Platform.

**Graphic preview** (FREE, no connection needed): open a symbol's XML and click **Open Graphic Preview** in the
editor title (or right-click the file in the Explorer, or *Reopen Editor With... → AVEVA Graphic Preview*). The
symbol is drawn as the Graphic Editor shows it and follows your edits before you save them. Point at an element to
see its name, type and animations; click it to go to its line in the XML; double-click an embedded symbol to open
its own preview (embedded symbols are read from the `Graphics` folder of the workspace; a symbol of an object,
such as `Pump101.Icon`, is drawn with the Graphic Toolbox symbol its template links - found through the instance
and its templates in `Instances` and `Templates`; a symbol the template owns without a link stays a hatched box). Elements with
*Visible = False* are drawn, faded or left out as you choose; a symbol with a Symbol Wizard is drawn with its
default options, which you can change on the page (the file stays as it is). Client controls, trend pens and
the controls of check boxes or combo boxes are hatched boxes, and Galaxy element styles are not applied (an
element shows its own colors). Right-click an element to open what it shows: an embedded symbol, the object a
symbol belongs to with its template, or an object its animations refer to.

**Object editor** (FREE, no connection needed): open a template (`Templates/.../$Name.csv`) or an instance
(`Instances/.../<Tagname>.csv`) and click **Open Object Editor** in the editor title (or right-click the file in
the Explorer, or *Reopen Editor With... → AVEVA Object Editor*). The tabs are those of the IDE's Object Editor:
*Object Information*, *Attributes* (each attribute with its value, data type, writeability, security, description,
units and locks, and the settings of its I/O, history, alarm and log change extensions), *Scripts* (trigger,
expression, period and the script texts), *Graphics* and the *Object Wizard*. Pick an item in the list on the left
(type in the filter, move with the arrow keys) and change its details on the right; a change goes into its field of
the file at once - Ctrl+Z undoes it, save the file and export it as usual. Click a parent template, the template of an
instance, its area or container to open it, a linked symbol to see its preview. An instance shows the scripts and
symbols of its templates as well (read only; open them in the template). **Open in QuickScript editor** (or
**Edit Object Script...**) opens a script text in an editor with QuickScript highlighting; saving it writes the text
back into the CSV. Extensions are added or removed in the IDE; their settings can be changed here. A script or value
locked in a parent template is read only in a derived template and in an instance (change it in the template).

**Instance table** (FREE, no connection needed; as the Process Object View of PCS 7): **Show all instances** in the
object editor (or **Show All Instances** on a template or instance file in the Explorer) lists every instance of the
template - *Derived templates* adds those of its derived templates - with the Explorer path in the first column and a
column per value: object, attributes, I/O, alarms, history and scripts, each group shown or hidden, a filter under
every column header (`text`, `=exact` with `*` `?`, `!not`, `=` empty, `!` not empty, `>5`, `/regex/`). Edit a cell
(double click, F2 or typing; paste a block from a spreadsheet; Fill column; Replace), **Add instance** (a copy of the
selected row), then **Update** writes the changes into the instance files or **Cancel** drops them; **Export
changed** sends the changed instances to System Platform in one GRLoad and **Delete** removes instances from the
Galaxy (PRO) and their files. **Save CSV** / **Load CSV** take the table to Excel and back: the cells that differ and
the rows with new tagnames are staged for Update.

**Pre-check** (FREE, no connection needed): while a file of `Templates`, `Instances`, `Graphics` or
`Communication` is edited, the Problems panel (source *AVEVA pre-check*) shows what System Platform would refuse or
load into a broken object: a value with a comma or a quote out of quotes (the values after it move into other
columns), a quote that is not closed, an invalid, too long or duplicate name, a value of the wrong type, an unknown
trigger, a QuickScript block without its end (`IF` … `ENDIF`, `FOR` … `NEXT`, `WHILE` … `ENDWHILE`, `TRY` …
`ENDTRY`) or a bracket, text or comment that is not closed - in templates, instances and the scripts of graphics -,
XML that is not well-formed the way System Platform reads it. It follows the **inheritance** with the templates of
the workspace: the parent of a template and the template of an instance must be there (or be base templates such as
`$UserDefined`), an `<inherited>` attribute must be defined by a parent and keep its data type, a value locked in a
parent cannot be changed, and an instance of a `$UserDefined` derivative may only set attributes of its templates or
its own (a UDA renamed or deleted in a template shows up on the instances that still set it). Right-click a folder,
a file or a section of the Project view → **Check Files Before Export** for a whole folder or the import folder. An
export stops at a file with errors (**Show Problems** / **Export Anyway**) before System Platform or the FREE
limits see it; `avevaPlatformImport.precheck.beforeExport` makes it `warn` or `off`.

**S7-GRAPH sequence popup** (PRO, no connection needed): right-click the XML export of an S7-GRAPH function block
(TIA Portal, `Program blocks/...`) → **Generate S7-GRAPH Sequence Popup for AVEVA System Platform...** - the Explorer offers it only on GRAPH
exports. Pick the instance DB(s) of the block (found among the exports beside it, or typed in), the
`<DI object>.<scan group>` of the references and the area. The extension writes a template with one attribute per
step state (active, interlock, supervision), transition and sequencer output and per command, one instance per
instance DB with every I/O reference set, the OPC UA device items of those references, and the Graphic Toolbox
symbols the template links: **Sequence** (and **SequenceFull** for the whole screen), the chart that draws the
sequence as CMsoft Viewer for TiaPortal does - active steps green, interlock faults yellow, supervision faults red,
fulfilled transitions green - at 1:1, with scroll bars when it is larger than its window; **SequenceControl**, the
viewer's Sequence control panel beside it (initialize, deactivate, acknowledge, the modes, ignore transition, next,
manual step selection); and **SeqButton**, a tile a screen embeds to open them. A click on a step or a transition
opens its view online. The commands go out as pulses to the
variables wired at the call of the block (found in the SCL, SIMATIC SD and LAD / FBD exports), or to the instance DB.
Export the graphics, then the template, then the instances. Prepare Workspace writes the instructions for agents
(how a screen opens the sequence); `avevaPlatformImport.graph.parentTemplate`, `avevaPlatformImport.graph.toolset` and
`avevaPlatformImport.graph.graphicFolder` follow your project's conventions (the attributes the parent template already
defines are inherited, not declared again).

System Platform loads template text only for templates derived from `$UserDefined` or `$Area` (its default): any
other template - a `$ViewApp`, a platform or an engine template - is imported for reading, and its export fails with
System Platform's reason ("unsupported codebase"). Change such a template in the IDE.

## Getting started

1. Open a folder (the projects are imported into `<folder>/AvevaImport/`).
2. Open the **CMsoft Import for AVEVA System Platform** view in the activity bar and click **Connect**. The Galaxy
   Repository node, the Galaxy and the user are settings (`avevaPlatformImport.galaxy.*`). A Galaxy with security
   asks for the user and the password when the login fails (as TIA Import does); the password is kept in the VS Code
   secret storage. **Log In to Galaxy...** (the user row of the Connection view) logs in with another user.
3. In the **Project** view, import a section or a single object. A long operation shows its progress - the
   percentage, the object at hand and the time left - in a notification with a **Cancel** button, in the status bar
   and as a row of the Connection view (with a stop button), whoever started it: you, Copilot or an MCP client.
   Cancel stops it before its next object; what it did so far stays. An interrupted import of a section - your
   Cancel, an MCP client whose call timed out - continues where it stopped: the log names the object it stopped
   before, the cancel notification has a **Continue** button, and **Import Section** offers *Continue from ...*
   (also after a restart).
4. Edit the imported file (the pre-check shows what System Platform would refuse in the **Problems** panel at
   once), right-click it → **Export File to System Platform**,
   compile, and read the results in the **Problems** panel. Imports and exports list
   there what they could not transfer: an object System Platform did not import (a click opens
   *Import from System Platform.log* with the whole message), a file it refused.
5. PRO: right-click an instance (or the Instances section) → **Deploy** / **Undeploy**.
6. PRO: right-click an object → **Back Up as .aaPKG...** (or a section for all its objects): the package the IDE
   imports back with *Import → Object(s)*, by default in `AvevaImport/<Galaxy>/Backups/`. **Delete from Galaxy...**
   deletes a template, instance or graphic - never forced: a deployed or checked-out object, a template other
   objects derive from and an object that holds others are refused, with what to do first.

No System Platform at hand? Turn on `avevaPlatformImport.demoMode` and connect to
*DemoGalaxy*, a simulated Galaxy in the four sections: the templates `$CM_Tank`, `$CM_Pump`,
`$CM_Valve` and `$CM_Mixer` with QuickScripts, a platform, an engine and the areas Sys, Plant and
Mixing with their instances (deployed, undeployed, changes pending), three symbols and the OI.SIM
configuration. Import, export, Compile and Deploy work on it in the same file formats.

**The user manual ships with the extension**: **Open User Manual** in the Command Palette opens it in VS Code
(installation, setting up System Platform, every view and command with screenshots, a worked example, Copilot, MCP,
CLI, license, troubleshooting), **Search User Manual** finds a section; the walkthrough *Get started with CMsoft Import
for AVEVA System Platform* leads through the first steps.

## AI assistants

- **Copilot / VS Code chat:** the `aveva_*` Language Model tools, or ask
  `@aveva`. Exports, Deploy and Delete ask for confirmation; the setting
  `avevaPlatformImport.lmTools.autoConfirmExports` turns off the question of the exports only. `aveva_check_files` runs the pre-check (a file, a folder
  or the import folder) before `aveva_export_file`, which refuses a file with errors (`PRECHECK_FAILED`).
  `aveva_instances_to_csv` and `aveva_instances_from_csv` create and change instances in bulk through a CSV (the
  instance table): `dryRun` lists the changes, `exportToGalaxy` exports them in one GRLoad.
- **MCP clients** (Claude Code, Claude Desktop, other agents): the extension
  runs a localhost MCP server (Streamable HTTP, `avevaPlatformImport.mcp.enabled`,
  on by default). The endpoint and its Bearer token are written to
  `.aveva/mcp.json`. VS Code 1.99+ discovers it by itself. MCP clients
  act without confirmation dialogs. A call with a progress token gets
  `notifications/progress` while an import or compile runs - at least every
  20 seconds, also while System Platform works minutes on one batch - and the client
  cancels it with `notifications/cancelled` - you can cancel it too, in
  VS Code, like any other operation. When a call of `aveva_import_device`
  times out, the import stops before its next object and keeps what it
  imported; call it again with `continue: true` to import the rest
  (`aveva_list_devices` shows an interrupted import).
- **Scripts** (PRO): the opt-in CLI bridge (`avevaPlatformImport.cli.enabled`),
  endpoint and token in `.aveva/cli.json` — see below.
- **Prepare Workspace** (PRO) puts the instructions for AI agents into the
  workspace: `.github/instructions/aveva-platform-import.instructions.md` (Copilot applies
  it to every file), `aveva-platform-import-engineering.instructions.md` (how to program
  System Platform: plant model, templates, attributes, I/O, scripts, alarms, history,
  graphics, naming), `aveva-platform-import-cli.instructions.md`, `Tools/aveva_cli_example.py`,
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
    $cli = Get-ChildItem "$env:USERPROFILE\.vscode\extensions\mariuszczyrnek.aveva-platform-import-*\scripts\aveva-platform-import-cli.js" |
           Sort-Object LastWriteTime | Select-Object -Last 1
    $code = Join-Path (Split-Path (Split-Path (Get-Command code).Source)) 'Code.exe'
    $encoding = [Console]::OutputEncoding
    $env:ELECTRON_RUN_AS_NODE = '1'                       # Code.exe works as Node.js while this is set
    [Console]::OutputEncoding = [Text.Encoding]::UTF8     # the helper writes UTF-8: letters outside ASCII stay intact
    try { & $code $cli.FullName @args | ForEach-Object { $_ } }   # the pipe makes PowerShell wait for the answer
    finally { Remove-Item Env:ELECTRON_RUN_AS_NODE; [Console]::OutputEncoding = $encoding }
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
| `avevaPlatformImport.demoMode` | `false` | simulated Galaxy (DemoGalaxy) instead of System Platform |
| `avevaPlatformImport.importFolderName` | `AvevaImport` | folder in the workspace the projects are imported into |
| `avevaPlatformImport.autoConnect` | `false` | connect when a workspace opens |
| `avevaPlatformImport.compileAfterExport` | `ask` | compile after an export (PRO) |
| `avevaPlatformImport.precheck.enabled` | `true` | pre-check of the Galaxy files in the Problems panel while they are edited |
| `avevaPlatformImport.precheck.beforeExport` | `block` | a file with pre-check errors is not exported (`warn`: exported, errors in the log; `off`) |
| `avevaPlatformImport.lmTools.autoConfirmExports` | `false` | Copilot exports without asking (deploy, undeploy and delete always ask) |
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
