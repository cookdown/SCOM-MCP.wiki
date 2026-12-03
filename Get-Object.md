# `scom_get_object`

Read one monitored object's class, health, availability, maintenance and recent top-level health changes. [Trace an unhealthy object or group member](https://github.com/cookdown/SCOM-MCP/wiki/Trace-Unhealthy-Objects)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `objectId` | Required | Monitored-object GUID, such as `alert.source.id` from [Get alert](https://github.com/cookdown/SCOM-MCP/wiki/Get-Alert). |
| `historyLimit` | 10 | Retained top-monitor changes to return, newest first, 1–50. |

## Example

```json
{"name":"scom_get_object","arguments":{"objectId":"11111111-1111-4111-8111-111111111111","historyLimit":5}}
```

Read `object.health`, `isAvailable` and `maintenance` together. Follow `object.host.id` to inspect the immediate host, which may itself be an application. Check `object.unavailable` for any part that failed. `history.changes` covers the object's top monitor. Use the [health tree](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object-Health-Tree) to trace currently unhealthy branches.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/007-object-details/spec.md)
