# `scom_get_alert_actions`

Discover actions for an alert and where to perform each one. This call only reads SCOM. [Preview an alert action](https://github.com/cookdown/SCOM-MCP/wiki/Preview-an-Alert-Action)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `alertId` | Required | Alert GUID from `alerts[].id`. |
| `limit` | 50 | Maximum rows in each task, diagnostic and recovery list, 1–200. |

## Example

```json
{"name":"scom_get_alert_actions","arguments":{"alertId":"11111111-1111-4111-8111-111111111111","limit":5}}
```

Read `runWith` and follow `consoleHint` for the Operations console. With writes enabled, the update route points to `scom_update_alert`, and eligible action hints explain how to preview the ID against `actions.alert.source.id`. SCOM checks permissions when the action runs. [Execute action](https://github.com/cookdown/SCOM-MCP/wiki/Execute-Action) · [Host options](https://github.com/cookdown/SCOM-MCP/wiki/Getting-Started#choose-host-options)

Check list totals, `truncated` and `unavailable` before concluding an action is absent. Monitor alerts can include `actions.reset.currentState` and `stateLastModified` for the raising monitor. Rule alerts omit the monitor sections.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/011-alert-actions/spec.md)
