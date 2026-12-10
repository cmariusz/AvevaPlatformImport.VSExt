---
applyTo: "**"
description: "CMsoft Import for AVEVA System Platform - AVEVA System Platform 2026 project files in the workspace: workflow, aveva_* tools and rules"
---
<!-- cmsoft:managed aveva-platform-import - Prepare Workspace of CMsoft Import for AVEVA System Platform updates this file; delete this line to keep your own version -->
# CMsoft Import for AVEVA System Platform — Workspace Instructions

## Project Description

The file `.github/ProjectDescription.md` describes the automation project of this workspace. It is shared with the
other CMsoft add-ons of the workspace — keep their parts.

**Rule:** When a change affects the structure of the project (objects added, removed or renamed, communication,
data flow), **always** update `.github/ProjectDescription.md`.

**Rule:** If `.github/ProjectDescription.md` is empty, still the template text or does not exist, and you analyze
the project, **always** fill it in before proceeding — with **Mermaid diagrams** of the structure, the
communication and the data flow.

## Workspace layout

| Path | Content |
| --- | --- |
| `AvevaImport/<Galaxy>/Templates/<toolset>/…/$Name.csv` | Templates — AVEVA template text. |
| `AvevaImport/<Galaxy>/Instances/<area>/…/<Tagname>.csv` | Instances — GRDump CSV, one instance per file, in the folder of its area. |
| `AvevaImport/<Galaxy>/Graphics/<Graphic Toolbox folder>/…/<Name>.xml` | Industrial Graphics (symbols) — XML. |
| `AvevaImport/<Galaxy>/Communication/<OI server>/<name>.AAcfg` | The OI server (SMC) configuration: ports, devices, device groups / topics. |
| `.aveva/` | State files of the MCP server and the CLI bridge (port, token) — never commit them. |
| `Tools/`, `UserFiles/` | Your scripts and their output (`UserFiles/` is git-ignored). |

## File formats (the formats of AVEVA itself — the IDE loads them too)

**Template text** (`$Name.csv`, IDE: *Export template to text*): `#` comment lines, `.option = {...}` import
options, then the declaration line

```text
$CMsoft Demo\Equipment\$CM_Tank{Default} -> $UserDefined
```

(toolset folder path, the template, `{security group}`, the parent template), then the sections:

- `&User-defined Attributes` — one row per UDA: `Attribute,Type,Value,LockStatus,SecurityClassification,Category,…`
  and the `#IO`, `#History`, `#Limit.HiHi` … columns that switch the extensions on (`EnabledByMe`).
- `&Extended Attributes` — one row per attribute of an extension: `Primitive,Attribute,PrimitiveType,Value,LockStatus,…`
  — IO references (`Level,InputSource,Input,...`), history, alarm limits and priorities, and the **scripts**
  (`CountHi,ExecuteText,Script,<text>`, `TriggerType`, `Expression`, `TriggerPeriod`).

**GRDump** (`<Tagname>.csv`, IDE: *Galaxy Dump*): a `:TEMPLATE=$Parent` line, the header
`:Tagname,Area,SecurityGroup,Container,ContainedName,…,Attr(MxType),…` and **one row**. CSV quoting: a field with a
comma or a quote is quoted, quotes are doubled, line breaks of scripts are written `\n`.

**OI server configuration** (`.AAcfg`): XML with the root `<DASConfiguration>`; device groups
(`<DeviceGroup NAME="Fast" UPDATEINTERVAL="555"/>`) are the scan groups the DI objects (`$OPCClient`, `$DDESuiteLinkClient`)
of the Galaxy read through — references look like `Simulator.Fast.fT101Level`.

## Workflow

1. **Connect**: `aveva_connect`; with several Galaxies `aveva_list_projects`, `aveva_select_project`.
2. **Inspect**: `aveva_list_devices`, `aveva_list_items` (an instance shows its template and deployment state).
3. **Import** into the workspace: `aveva_import_item`, `aveva_import_device`.
4. **Edit** the imported files — keep the format.
5. **Export** back to System Platform: `aveva_export_file` (it asks before it overwrites objects). Templates before
   the instances derived from them; a new template needs its parent template in the Galaxy.
6. **Compile** (validation): `aveva_compile`, then `aveva_get_problems` — fix and repeat until it is clean.
7. **Deploy** only when the user asks: `aveva_deploy` (an instance, area, engine or platform with everything it hosts;
   `undeploy: true` stops them).

## Rules

- **New instance**: copy an instance file, change the tagname (first field of the row) and the file name, adjust the
  IO references (`…InputSource`) and the description. **New template**: copy a template file and change the name in
  the declaration line (and the file name).
- Never change the header line of a GRDump file or the column order of a template section; never remove the
  `:TEMPLATE=` line.
- A value of an unlocked template attribute does not reach existing instances — change the instances too (or lock
  the attribute in the template).
- An OI server reads its `.AAcfg` when it is activated: after an export, deactivate and activate it in the SMC.
- Always connect first; after every export compile and read the problems.
- Never bypass a confirmation dialog and never delete or move user files unless asked.
- Validate every change in System Platform before it is deployed to a running system.
