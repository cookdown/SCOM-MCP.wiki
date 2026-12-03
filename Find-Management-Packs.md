# `scom_find_management_packs`

Find installed management packs by name or GUID and check their versions and sealed state. [Check monitoring and overrides](https://github.com/cookdown/SCOM-MCP/wiki/Check-Monitoring-and-Overrides)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `query` | All visible packs | Pack GUID or text, up to 256 characters after trimming. Text matches exact system or display names first, then falls back to a case-insensitive substring search. |
| `limit` | 100 | Packs per page, 1–200. |
| `cursor` | Fresh search | Pass the returned `nextCursor` unchanged with the same `query`. |

## Example

```json
{"name":"scom_find_management_packs","arguments":{"query":"Example"}}
```

Check `managementPacks.match` to see how the query matched. `total` counts all saved matches. Follow `nextCursor` to read more of that capture. It expires five minutes after the first call starts. Omit the cursor to refresh.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/017-get-management-packs/spec.md)
