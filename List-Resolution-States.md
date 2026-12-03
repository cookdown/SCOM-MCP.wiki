# `scom_list_resolution_states`

Look up the codes for this management group’s built-in and custom alert states. [Update an alert](https://github.com/cookdown/SCOM-MCP/wiki/Update-an-Alert)

## Inputs

No arguments.

## Example

```json
{"name":"scom_list_resolution_states","arguments":{}}
```

`resolutionStates` lists `code`, `name` and `isSystem` in code order. Use the selected code to find alerts or request an approved update. The connection caches the list. If a recent edit is missing, check again on a fresh host connection. [Find alerts](https://github.com/cookdown/SCOM-MCP/wiki/Find-Alerts) · [Update alert](https://github.com/cookdown/SCOM-MCP/wiki/Update-Alert)

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/003-resolution-states/spec.md)
