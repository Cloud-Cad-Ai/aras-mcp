# FAQ

## Where is the source?

This is a public distribution repository. The host and server source are not published here. Releases contain the installer. The `skills/` folder contains the companion skill copied from the product.

## Which clients can connect?

Claude Desktop, Claude Code, Cursor, and Codex on the same PC. Each one starts the local exe and talks to it on standard input and output. The registered server name is `aras`.

## Does the setup need administrator rights?

No. Install and upgrade are per-user, under `%USERPROFILE%\CloudCadAi\ArasMcp`.

## Where do I find my Install ID?

Open **CloudCAD AI MCP for Aras Innovator Settings** from the Start menu. Under **License & support**, select **Email Install ID** or **Copy Install ID**.

## What gets sent off this computer?

The host sends license identifiers to cloudcadai.com. It does not send the Aras password to the license service. Aras tool results can include PLM data, and the AI client may send those results to its provider. See [PRIVACY.md](PRIVACY.md).

## When does my trial start?

The trial starts the first time the host runs. No card is required.

## Do I need an Aras license?

Yes. Aras Innovator is a separate license. This product does not replace it.
