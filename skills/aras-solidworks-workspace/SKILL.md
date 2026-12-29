---
name: aras-solidworks-workspace
description: >-
  Get native CAD from the Aras vault into a separate workspace, open and update
  it in SolidWorks, and check the saved native files back in. Use when the user
  asks for Aras vault CAD, a workspace get, opening an Aras assembly in
  SolidWorks, updating that workspace copy, or checking native files back into
  Aras.
---

# Aras vault workspace in SolidWorks

The registered MCP server name is `aras`. SolidWorks MCP is a separate server. SolidWorks resolves children from file references inside the SLDASM, not from Aras CAD Structure.

Call `aras_how_to` before an unusual write, and again when an error is unclear. `aras_ping` first: writes run only when Settings has read-only turned off. Restart the MCP server after changing it. A permission denial is HTTP 500. `unappliedProperties` means properties were dropped. On Part, Document, and CAD, re-find by `item_number` after a write.

## Get

Call `aras_workspace_get` with `item_number` (root CAD), `percorso` (workspace directory), and `alberoAutore` (authoring tree). The tool walks CAD Structure, downloads only members with a native file, skips empty duplicate CAD rows, writes the workspace, and fails on checksum mismatch or if the workspace is the authoring tree or inside it. Use the returned manifest. Do not download with `aras_read_file`. Do not use the authoring tree as the workspace.

## Open

SolidWorks must be running. Downloaded SLDASM files still contain absolute paths from the authoring machine. Remap references on the workspace assemblies only (`ReplaceReferencedDocument` through `invoke` after `describe_api`). Do not edit the authoring files.

`open_or_activate_document` with the workspace top-assembly path. `assembly_structure` must show every component `resolved` true, every path under the workspace, and none under the authoring folder. Instance counts must match CAD Structure (quantity is instance count; this CAD Structure has no quantity property).

## Update

Edit and save only the workspace copies. `save` with an empty `path` saves in place. Do not Save As into the authoring directory.

## Status and check-in

Call `aras_workspace_status` with the same `item_number`, `percorso`, and `alberoAutore`.

Call `aras_workspace_checkin` with those inputs. `dryRun` defaults to true: inspect the preview, then call again with `dryRun` false for a real check-in. The tool uploads only locally changed files onto the existing CAD, re-finds by `item_number`, and verifies checksum, Part CAD `item_number`, and CAD Structure parent/child/instance counts. It replaces the native file. It does not rewrite paths inside the SolidWorks file and does not rebuild CAD Structure.

After check-in, confirm the authoring directory is untouched. If a result reports a failed link or checksum, stop and report it.
