# `scom_get_object_effective_monitoring`

Check which rules and monitors apply to one object and what determines each workflow's effective Enabled setting. [Check monitoring and overrides](https://github.com/cookdown/SCOM-MCP/wiki/Check-Monitoring-and-Overrides)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `objectId` | Required | Monitored-object GUID, such as `alert.source.id` or a row ID from [Find monitoring inventory](https://github.com/cookdown/SCOM-MCP/wiki/Find-Monitoring-Inventory). |
| `limit` | 25 | Workflow rows to return, 1–200. |

## Example

```json
{"name":"scom_get_object_effective_monitoring","arguments":{"objectId":"11111111-1111-4111-8111-111111111111"}}
```

In `effectiveMonitoring.workflows`, compare `defaultValue` with `effective` and check `override` for the winning Enabled override. Counts cover all applicable workflows even when `truncated` is true. Check `settingsEstablished` and `unavailable` for unresolved settings. Thresholds, intervals and evidence that a workflow actually ran require separate checks.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/019-get-object-effective-monitoring/spec.md)
