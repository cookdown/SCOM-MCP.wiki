# `scom_get_workflow`

Read the management-pack definition and available knowledge for one rule or monitor. [Investigate an alert](https://github.com/cookdown/SCOM-MCP/wiki/Investigate-an-Alert)

## Inputs

| Argument | Required or default | Meaning |
| --- | --- | --- |
| `workflowId` | Required | Rule or monitor GUID, such as `alert.raisedBy.id`. |

## Example

```json
{"name":"scom_get_workflow","arguments":{"workflowId":"11111111-1111-4111-8111-111111111111"}}
```

`workflow` identifies the kind, target class, pack and version. A monitor can also identify its parent. Product and company knowledge articles are capped at 8,000 characters each. Check each article’s `truncated` flag and `workflow.unavailable` for failed reads. To check whether the workflow is enabled on a specific object, use [Get effective monitoring](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object-Effective-Monitoring).

[Back to tools](https://github.com/cookdown/SCOM-MCP/wiki/Tools) · [Feature specification](https://github.com/cookdown/SCOM-MCP/blob/4d26487e04a6a024a8887888d50b64274e54da3d/specs/008-workflow-details/spec.md)
