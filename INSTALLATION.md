# Installation

CloudCAD AI MCP for Aras Innovator is a Windows desktop program. The download is `CWMArasMCPSetup.exe` on the GitHub Releases page for this repository. Each release also publishes `CWMArasMCPSetup.exe.sha256`. Compare it before you run the setup.

The setup is per-user. It does not ask for an administrator. Files install under:

`%USERPROFILE%\CloudCadAi\ArasMcp`

That folder holds `CWM.Aras.Mcp.Host.exe`, the bundled Node runtime, the Aras server, and the companion skill. The setup adds one Start menu shortcut, **CloudCAD AI MCP for Aras Innovator Settings**. A later release upgrades this install in place and keeps the folder already recorded on this PC.

## What the setup turns on

These options are selected by default:

| Option | What it does |
|---|---|
| CloudCAD AI MCP for Aras Innovator | Installs the host. Required. |
| Register with Claude Desktop | Writes the `aras` server into Claude Desktop's config. |
| Register with Cursor | Writes the `aras` server into `%USERPROFILE%\.cursor\mcp.json`. |
| Register with Codex | Writes the `aras` server into `%USERPROFILE%\.codex\config.toml`. |
| Install companion skill | Copies the companion skill into skill folders that already exist. |

Quiet install keeps those options on:

```text
CWMArasMCPSetup.exe /quiet
```

Turn one off with `RegisterClaude=0`, `RegisterCursor=0`, `RegisterCodex=0`, or `InstallSkill=0`.

## After install

Open Settings and save the Aras URL, database, user, and password. Reload MCP servers in Cursor, or restart Cursor. Restart Claude Desktop. The server name is `aras`.

The registered command is:

`C:\Users\<user>\CloudCadAi\ArasMcp\CWM.Aras.Mcp.Host.exe`

Claude Code does not read the Claude Desktop config. Add the same exe yourself:

```text
claude mcp add aras -- "C:\Users\<user>\CloudCadAi\ArasMcp\CWM.Aras.Mcp.Host.exe"
```
