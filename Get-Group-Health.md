# `scom_get_group_health`

Count the health and availability of a group's visible direct members and find the members that need attention. [Trace an unhealthy object or group member](https://github.com/cookdown/SCOM-MCP/wiki/Trace-Unhealthy-Objects)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `objectId` | Required | Monitored-object GUID of the SCOM group. |
| `countsOnly` | `false` | Set to `true` to omit `members` and `truncated`. |
| `limit` | 25 | Maximum member rows, 1–200. Counts always cover all visible direct members. |

## Example

```json
{"name":"scom_get_group_health","arguments":{"objectId":"11111111-1111-4111-8111-111111111111","countsOnly":true}}
```

`groupHealth.counts` reports health, availability and maintenance separately. A nested group contributes its own state. Omit `countsOnly` to see Error and Warning members first, followed by any unrecognized states. If `truncated` is true, more members qualified than the limit allowed.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/018-get-group-health/spec.md)
