# `scom_get_help`

List the tools in the running host or read one tool’s argument schema and guide. Help works without a SCOM or SQL connection. Write and warehouse entries follow the host's launch settings. [Host options](https://github.com/cookdown/SCOM-MCP/wiki/Getting-Started#choose-host-options)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `toolName` | List installed tools | Exact, case-sensitive name from `tools[].name`, with any MCP client prefix removed. |

## Example

```json
{"name":"scom_get_help","arguments":{"toolName":"scom_list_recent_alerts"}}
```

For the named tool, read `inputSchema` for the arguments, `guide` for examples and limits, and `changesScom` for possible writes. `serverVersion` identifies the build. If a name is unknown, call with `{}` and copy the name from the catalogue.

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/014-offline-tool-help/spec.md)
