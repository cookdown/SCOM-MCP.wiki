# `scom_list_performance_counters`

Find collected performance series and identify the object that owns each one. [Read a performance trend](https://github.com/cookdown/SCOM-MCP/wiki/Read-a-Performance-Trend)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `objectId` | Required | Monitored-object GUID, such as `alert.source.id`. |
| `scope` | `object` | Use `computer` to include the computer and monitored objects on it. |
| `nameFilter` | All names | Case-insensitive substring of the performance object, counter or instance name. Use 1–256 characters without control characters. |
| `limit` | 50 | Maximum counter rows, 1–200. |

## Example

```json
{"name":"scom_list_performance_counters","arguments":{"objectId":"11111111-1111-4111-8111-111111111111","scope":"computer","nameFilter":"memory"}}
```

For history, pass the owner ID from `counters.objects[].id` and its counter's `seriesId` to [Get performance data](https://github.com/cookdown/SCOM-MCP/wiki/Get-Performance-Data). `samples24h` and `lastSample` indicate recent collection. Check `truncated`, `objectsCut`, `seriesCut` and each counter's `samplesCut` before treating rows or counts as complete. If there are no rows, read `empty.note` and `unavailable`.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/012-list-performance-counters/spec.md)
