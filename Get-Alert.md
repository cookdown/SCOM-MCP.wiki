# `scom_get_alert`

Read one alert’s current record, the workflow that raised it and any requested supporting data. [Investigate an alert](https://github.com/cookdown/SCOM-MCP/wiki/Investigate-an-Alert)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `id` | Required | Alert GUID from `alerts[].id` in a recent-alert list or alert search. |
| `includeContext` | `true` | Includes the trigger context captured when it fired. |
| `includeHistory` | `false` | Reads the alert's audit history, capped at 200 entries. |
| `includeKnowledge` | `false` | Reads and renders relevant management pack knowledge. |
| `includeCustomFields` | `false` | Includes populated custom-field values. |

## Example

```json
{"name":"scom_get_alert","arguments":{"id":"11111111-1111-4111-8111-111111111111","includeHistory":true,"includeKnowledge":true}}
```

Use `alert.source.id` to investigate the affected object and `alert.raisedBy.id`, when present, to inspect the rule or monitor. Check `alert.context.truncated` before quoting trigger text. [Get object](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object) · [Get workflow](https://github.com/cookdown/SCOM-MCP/wiki/Get-Workflow)

`lastModified` dates the last alert edit. History and knowledge can each perform an extra SDK read. Omitted sections skip their optional reads. Check history truncation before drawing conclusions about older changes. For the raising monitor's latest state, read `actions.reset` through action discovery. For repeated transitions, use the source and monitor IDs with `scom_get_state_changes`. [Get alert actions](https://github.com/cookdown/SCOM-MCP/wiki/Get-Alert-Actions) · [Monitor transitions](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object-Health-Tree#monitor-transitions)

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/005-alert-details/spec.md)
