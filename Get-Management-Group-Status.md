# `scom_get_management_group_status`

Check management server health and open alerts alongside agent totals for the management group. [Check management group status](https://github.com/cookdown/SCOM-MCP/wiki/Check-Management-Group-Status)

## Inputs

No arguments. Send `{}`.

## Example

```json
{"name":"scom_get_management_group_status","arguments":{}}
```

Each entry in `managementGroupStatus.managementServers` reports the health service's stored `state` and `isAvailable`. Its `openAlerts` counts alerts on the server computer, hosted roles and health service watcher. This list excludes gateways and resource pools.

`agents` counts health, availability and maintenance separately. An unavailable agent can still have stored `Success`. Check `unavailable` for failed reads before interpreting a missing count. A returned zero is a completed count.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/020-get-management-group-status/spec.md)
