# Tools

Ask “What SCOM tools are installed?” The assistant can call `scom_get_help` with `{}` even when SCOM is unreachable. For one tool's help, pass its exact name, for example `{"toolName":"scom_list_recent_alerts"}`.

The host's launch options determine the installed list. The two write tools require opt-in. SQL warehouse history is enabled by default and can be disabled independently. [Host options](https://github.com/cookdown/SCOM-MCP/wiki/Getting-Started#choose-host-options)

Each reference shows the parameters for an MCP `tools/call` request. Replace example GUIDs with IDs from your management group. For prompts and console checks, see the [operator walkthroughs](https://github.com/cookdown/SCOM-MCP/wiki/Operations).

| Tool | What it does | SCOM impact |
| --- | --- | --- |
| [`scom_get_help`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Help) | Lists installed tools or explains how to use one. | Offline |
| [`scom_test_connection`](https://github.com/cookdown/SCOM-MCP/wiki/Test-Connection) | Identifies the connected management group and effective account. | Read-only |
| [`scom_get_overview`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Overview) | Counts open alerts visible across the management group. | Read-only |
| [`scom_list_recent_alerts`](https://github.com/cookdown/SCOM-MCP/wiki/List-Recent-Alerts) | Lists alerts by the time they were raised, including Closed alerts. | Read-only |
| [`scom_find_alerts`](https://github.com/cookdown/SCOM-MCP/wiki/Find-Alerts) | Finds active alerts of any age by default, with optional state, severity, name, entity and raised-time filters. | Read-only |
| [`scom_get_alert`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Alert) | Reads an alert and its raising workflow, with options for context, history, knowledge and custom fields. | Read-only |
| [`scom_list_resolution_states`](https://github.com/cookdown/SCOM-MCP/wiki/List-Resolution-States) | Looks up the management group's resolution codes and names. | Read-only |
| [`scom_get_alert_actions`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Alert-Actions) | Lists the actions available for an alert. | Read-only |
| [`scom_update_alert`](https://github.com/cookdown/SCOM-MCP/wiki/Update-Alert) | Updates fields or adds a history comment to one alert. | Write opt-in |
| [`scom_execute_action`](https://github.com/cookdown/SCOM-MCP/wiki/Execute-Action) | Previews a task, diagnostic or recovery and can run the approved preview. | Write opt-in |
| [`scom_find_objects`](https://github.com/cookdown/SCOM-MCP/wiki/Find-Monitored-Objects#search-across-the-management-group) | Finds estate-wide monitored objects by name, path, class, health or maintenance mode. | Read-only |
| [`scom_find_monitoring_inventory`](https://github.com/cookdown/SCOM-MCP/wiki/Find-Monitoring-Inventory) | Finds monitored computers by name and lists discovered objects beneath a selected server. | Read-only |
| [`scom_get_object`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object) | Reads a monitored object's health, class and maintenance state. | Read-only |
| [`scom_get_object_health_tree`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object-Health-Tree) | Traces an object's stored Warning and Error monitor states. | Read-only |
| [`scom_get_health`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object-Health-Tree#local-health-explorer-hierarchy) | Reads the local Health Explorer hierarchy, with optional healthy branches. | Read-only |
| [`scom_get_state_changes`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object-Health-Tree#monitor-transitions) | Reads retained state transitions by monitor, including transitions hidden by unchanged aggregate health. | Read-only |
| [`scom_get_group_health`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Group-Health) | Reads health for the visible direct members of a known group. | Read-only |
| [`scom_list_maintenance`](https://github.com/cookdown/SCOM-MCP/wiki/List-Maintenance) | Lists current maintenance windows with optional name and scheduled-end filters. | Read-only |
| [`scom_get_timeline`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Timeline) | Shows retained events and changes around an alert or object. | Read-only |
| [`scom_get_object_effective_monitoring`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Object-Effective-Monitoring) | Shows applicable rules and monitors, their effective Enabled settings and winning Enabled overrides. | Read-only |
| [`scom_get_workflow`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Workflow) | Reads the definition and available knowledge for a rule or monitor. | Read-only |
| [`scom_find_management_packs`](https://github.com/cookdown/SCOM-MCP/wiki/Find-Management-Packs) | Finds installed management packs by name or ID. | Read-only |
| [`scom_list_performance_counters`](https://github.com/cookdown/SCOM-MCP/wiki/List-Performance-Counters) | Finds collected counters and identifies the object that owns each series. | Read-only |
| [`scom_get_performance_data`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Performance-Data) | Reads the values collected for one performance series over a time window. | Read-only |
| [`scom_get_performance_series`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Performance-Data#sql-warehouse-performance-history) | Reads historical values by counter name over raw, hourly or daily warehouse views. | Optional SQL read |
| [`scom_get_management_group_status`](https://github.com/cookdown/SCOM-MCP/wiki/Get-Management-Group-Status) | Shows management server health, open alert counts and group-wide agent counts. | Read-only |
