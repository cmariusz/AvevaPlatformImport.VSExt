## CMsoft Import for AVEVA System Platform

AVEVA System Platform 2026 projects are imported into `AvevaImport/` and exported back with the **CMsoft Import for AVEVA System Platform** VS Code
extension. Read before working with these files:

- [.github/instructions/aveva-platform-import.instructions.md](.github/instructions/aveva-platform-import.instructions.md) — the workflow,
  the `aveva_*` tools and the rules;
- [.github/instructions/aveva-platform-import-cli.instructions.md](.github/instructions/aveva-platform-import-cli.instructions.md) — the
  MCP server (`.aveva/mcp.json`) and the CLI bridge for scripts and agents.

Conventions:

- Do not edit what the extension regenerates (its cache, the state files in `.aveva/`).
- Keep changes scoped to the requested objects; after an export to System Platform always compile and read
  the problems.
- Never bypass a confirmation dialog.
