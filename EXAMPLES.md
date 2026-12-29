# Examples

The server name in the client is `aras`. Parameter names such as `percorso` and `alberoAutore` stay unchanged.

## Check the connection

Ask the client to ping Aras and report the database and user.

## Read a Part

Ask for a Part by `item_number`. If a write result includes `unappliedProperties`, those properties were dropped.

## Native CAD workspace

Ask to get an assembly from Aras into a workspace folder that is not the authoring tree. Pass `item_number`, `percorso`, and `alberoAutore`. Open and remap the workspace copies in SolidWorks with the SolidWorks MCP. Check the saved native files back in with `aras_workspace_checkin`. `dryRun` defaults to true.
