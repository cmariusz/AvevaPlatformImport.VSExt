# Changelog

## [Unreleased]

- Icons in the CMsoft family: the cloud with *cm Import* on the colour of the AVEVA logo, and the
  cloud with the letter A in the activity bar.
- License documents (EULA, Terms of Sale, Privacy Policy, Security Policy) and the third-party
  notices of the bundled packages.
- First version, created with the CMsoft `cmsoft-addon-create` skill
  (TIA Import architecture): connection and project views, import / export /
  compile, Copilot Language Model tools, `@aveva` chat participant,
  MCP server, CLI bridge, CMsoft licensing (FREE / PRO, trial, subscription),
  obfuscated .NET host.
- FREE plan: import and export up to 10 objects per operation, 15 minutes
  between operations (the limits of CMsoft Import for TiaPortal, enforced by the
  .NET host); PRO and the free trial have no limits. Compile after an export
  (Always / Ask) is PRO, as in TIA Import - FREE compiles with Compile Section.
- The Problems panel lists what an import or export could not transfer, as in
  TIA Import: an object the system did not import (the read-only document
  *Import from System Platform.log* tells the whole message) until it is imported
  again, a file the system refused on its first line; `aveva_get_problems` returns them.
- AVEVA System Platform adapter (GRAccess, GraphicAccess, Galaxy SQL): four sections —
  Templates (template text), Instances (GRDump CSV, one instance per file, by area), Graphics
  (Industrial Graphics XML) and Communication (OI server `.AAcfg` configurations) — import,
  export, compile (validation).
- Deploy / Undeploy (PRO): an instance, area, engine or platform with everything it hosts,
  from the Instances tree, `aveva_deploy` (MCP / Copilot) and the API. In FREE the license
  dialog comes first, before any question.
- The Communication section shows whether each OI server is active (DAS agent of the SMC); an
  exported `.AAcfg` says which server to deactivate and activate in the SMC.
- Graphics lists only symbols: client controls and widgets (which GraphicAccess cannot export)
  are left out.
- The CLI bridge runs only with PRO; in FREE the Connection view says "on (requires PRO)".
- Import Object, Import Section and Compile Section are in the context menus of the Project view too.
- The tool descriptions for Copilot and MCP agents speak of Galaxies, sections and the file formats.
- Prepare Workspace: the Python example of the CLI bridge lists the sections and the instances
  (it called `list_items` without a section).
