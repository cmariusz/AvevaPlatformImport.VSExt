<!-- cmsoft:managed aveva-platform-import - Prepare Workspace of CMsoft Import for AVEVA System Platform updates this file; delete this line to keep your own version -->
# CLI Example — CMsoft Import for AVEVA System Platform

`aveva_cli_example.py` is a minimal Python client for the CLI bridge of CMsoft Import for AVEVA System Platform.

## Requirements

- Python 3.8+ and a PRO license of CMsoft Import for AVEVA System Platform.
- The CLI bridge enabled in VS Code (`avevaPlatformImport.cli.enabled` or *Toggle CLI Bridge*).

## What it does

1. Reads the port and token from `.aveva/cli.json` in the workspace.
2. Calls `current_project` — the connection and the selected project.
3. Calls `list_devices` — the sections of the Galaxy (Templates, Instances, Graphics, Communication).
4. Calls `list_items` for the Instances section — each instance with its area, template and deployment state.

## Usage

```powershell
python Tools/aveva_cli_example.py
```

## Safety

- The bridge binds only to `127.0.0.1`; read `.aveva/cli.json` at runtime — never hard-code the token.
- Do not commit `.aveva/`.
