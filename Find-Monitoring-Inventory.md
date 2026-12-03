# `scom_find_monitoring_inventory`

Find a monitored server by name or list the objects SCOM discovered beneath it. [Find monitored objects on a server](https://github.com/cookdown/SCOM-MCP/wiki/Find-Monitored-Objects)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `query` | All names | Case-insensitive literal text. Servers match on short or fully qualified name. |
| `match` | `exact` | Also accepts `prefix` or `contains`. |
| `type` | `server` across the estate, `any` under a root | Accepts `server`, `disk`, `iisSite`, `database` or `any`. |
| `withinObjectId` | Whole estate | Monitored-object GUID. Searches descendants of this object. |
| `limit` | 50 | Distinct rows per page across all roles, 1–200. |
| `cursor` | Fresh search | Pass `nextCursor` unchanged with the same name, match mode, type and root. The capture expires five minutes after it starts. |

## Example

```json
{"name":"scom_find_monitoring_inventory","arguments":{"query":"APP01"}}
```

Follow all pages and check `inventory.coverage.families` and `coverage.issues` before treating a server as unique or a role as absent. Pick the server by qualified name and ID in `inventory.groups[].rows[]`. To list its discovered objects, call again with just that ID as `withinObjectId`.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/024-find-monitoring-inventory/spec.md)
