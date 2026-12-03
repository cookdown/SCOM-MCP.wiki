# `scom_list_maintenance`

See which monitored objects are currently in maintenance and when their windows are due to end. [Check maintenance mode](https://github.com/cookdown/SCOM-MCP/wiki/Check-Maintenance-Mode)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `limit` | 25 | Maximum returned objects, 1–200. |
| `nameContains` | Omitted | Narrows the listed objects by a name substring. |
| `endingWithinHours` | Omitted | Includes windows with a scheduled end in the selected number of hours. Orders results by soonest scheduled end. |

## Example

```json
{"name":"scom_list_maintenance","arguments":{"endingWithinHours":2,"limit":5}}
```

`total` counts affected objects, including those covered by recursive maintenance. Several rows can share one window. Read `objects[].window.scheduledEndTime` for the planned end. `windowFound: false` can mean the window ended during the scan. `truncated` means more objects qualified. For retained windows on one object, use [Get timeline](https://github.com/cookdown/SCOM-MCP/wiki/Get-Timeline).

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/006-maintenance-overview/spec.md)
