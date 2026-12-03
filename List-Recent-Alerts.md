# `scom_list_recent_alerts`

List visible alerts by time raised, newest first, including Closed alerts. [Review recently raised alerts](https://github.com/cookdown/SCOM-MCP/wiki/Review-Recent-Alerts)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `since` | 24 hours ago | Inclusive start time as an ISO 8601 string with `Z` or an explicit offset. |
| `limit` | 25 | Maximum rows, 1–200. |

## Example

```json
{"name":"scom_list_recent_alerts","arguments":{"limit":5}}
```

`timeRaised` dates the trigger and `lastModified` dates the last alert edit. An empty `alerts` array means no visible alerts qualified. If `truncated` is `true`, more alerts qualified than fit the limit. Open a row by `alerts[].id`. For older alerts that are still open, search by state. [Get alert](https://github.com/cookdown/SCOM-MCP/wiki/Get-Alert) · [Find alerts](https://github.com/cookdown/SCOM-MCP/wiki/Find-Alerts)

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/004-recent-alerts/spec.md)
