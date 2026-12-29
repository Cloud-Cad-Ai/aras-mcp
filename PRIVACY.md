# Privacy

CloudCAD AI MCP for Aras Innovator runs on your computer. Cursor, Claude Desktop, Claude Code, or Codex starts `CWM.Aras.Mcp.Host.exe` and talks to it through standard input and output.

## Local storage

Settings stores the Aras URL, database, user, and password on this PC under `%USERPROFILE%\CWM\ArasMcp`, protected for the current Windows user. Client registration edits the local MCP configuration for the clients you select.

## Licensing

The host contacts `https://www.cloudcadai.com/wp-json/cwm-mcp/v1` at startup. The service receives the product code `aras` and the machine ID, user SID, and Install ID. The host does not send the Aras password to the license service.

## Your AI client and provider

The host returns requested results to your AI client. Those results can include Aras PLM data. Depending on its configuration, the client may send your prompts and results to an external AI provider.

Aras Innovator is a separate product and follows its own network behavior.
