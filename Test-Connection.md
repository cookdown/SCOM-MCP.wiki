# `scom_test_connection`

Identify the SCOM management group and effective account before reading data or approving changes. [Check management group status](https://github.com/cookdown/SCOM-MCP/wiki/Check-Management-Group-Status)

## Inputs

No arguments.

## Example

```json
{"name":"scom_test_connection","arguments":{}}
```

When `isConnected` is `true`, compare `managementServer`, `managementGroup` and `identity` with the expected environment. The account’s SCOM role and scope determine access on subsequent calls. On failure, read `error` for the first check. [Troubleshooting](https://github.com/cookdown/SCOM-MCP/wiki/Troubleshooting)

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/001-mcp-studio-base/spec.md)
