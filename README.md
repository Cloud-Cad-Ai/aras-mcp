# CloudCAD AI MCP for Aras Innovator

Connect Claude Desktop, Cursor, or Codex to Aras Innovator and work with Parts, BOMs, documents, changes, and native CAD files in plain language. The server runs on the same Windows PC as the Aras client connection. Read-only is the default.

**[Install CloudCAD AI MCP for Aras Innovator](INSTALLATION.md)** · **[Product page](https://www.cloudcadai.com/)**

This repository publishes the installer, release notes, and the companion skill. The server source is not published here. See the [license](LICENSE), [terms](TERMS.md), and [privacy notice](PRIVACY.md).

## What you can ask it to do

Ask about Parts, BOMs, documents, changes, workflows, and vault files. Call `aras_how_to` before an unusual write. For native CAD, use `aras_workspace_get`, `aras_workspace_status`, and `aras_workspace_checkin`. Parameter names such as `percorso` and `alberoAutore` stay as they are.

## Clients

| Client | How it connects |
|---|---|
| Claude Desktop | The setup writes the `aras` server into Claude Desktop’s config. |
| Cursor | The setup writes it into `%USERPROFILE%\.cursor\mcp.json`. |
| Codex | The setup writes it into `%USERPROFILE%\.codex\config.toml`. |
| Claude Code | Add the same installed exe yourself. The command is in [INSTALLATION.md](INSTALLATION.md). |

## Install

Download `CWMArasMCPSetup.exe` from the Releases page for this repository, and compare the published SHA-256 before you run it.

The setup installs for the current user, under `%USERPROFILE%\CloudCadAi\ArasMcp`. By default it registers Claude Desktop, Cursor, and Codex, and copies the companion skill into skill folders that already exist.

The free trial starts the first time the host runs, with no card required.

## Settings

Open **CloudCAD AI MCP for Aras Innovator Settings** from the Windows Start menu. Save the Aras URL, database, user, and password on this PC. The host does not send the Aras password to the license service.

Aras tool results can include PLM data, and the AI client may send those results to its provider. Aras Innovator is a separate license.
