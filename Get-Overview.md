# `scom_get_overview`

Count open alerts visible to the connected account. [Triage active alerts](https://github.com/cookdown/SCOM-MCP/wiki/Triage-Active-Alerts)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `hours` | 24 | Whole hours (1–168) to look back for `openRaisedSince`. |

## Example

```json
{"name":"scom_get_overview","arguments":{"hours":8}}
```

Under `scomOverview.counts`, `open` includes every state except Closed (255). `openRaisedSince` counts alerts still open that were raised at or after `since`. `openError` counts open Critical alerts (SCOM severity 2) of any age.

SCOM reads the counts separately, so changes during the call can make a subtotal exceed `open`. Check `unavailable` for missing counts. To see individual open alerts, use [Find alerts](https://github.com/cookdown/SCOM-MCP/wiki/Find-Alerts).

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/021-get-scom-overview/spec.md)
