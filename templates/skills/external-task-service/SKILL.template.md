---
name: external-task-service
description: Integrates with external task management services (Notion, Jira, Linear, etc.). Use when syncing tasks with external platforms or querying external task systems.
---

# External Task Service Skill

> Integrates with external task management services (Notion, Jira, Linear, Asana, Todoist, etc.). Syncs tasks between local system and external platforms.

**NOTE:** This skill is a bridge between your local task system and external tools. It does NOT replace the local task system - it extends it to work with tools your team or workflow requires.

## Trigger

- Task creation (sync new task to external)
- Sync interval (periodic bidirectional sync)
- Manual: "sync tasks" or "update [SERVICE]"
- Webhook/notification from external service (if configured)

## Entry Point Checklist

1. **Check Service Configuration**
   - Which service is configured?
   - What sync direction is set?
   - Are credentials/API valid?

2. **Determine Sync Action**
   - New local task to push?
   - External updates to pull?
   - Conflicts to resolve?

3. **Execute Sync**
   - Map fields between systems
   - Handle any conflicts
   - Log sync activity

4. **Update State**
   - Record last sync
   - Note any failures

---

## Service Configuration

### Supported Services

This skill supports any task management service with API/CLI access:

```yaml
services:
  notion:
    type: "database"
    tool: "[NOTION_MCP_OR_API]"
    database_id: "[DATABASE_ID]"

  jira:
    type: "issue_tracker"
    tool: "[JIRA_MCP_OR_CLI]"
    project_key: "[PROJECT]"

  linear:
    type: "issue_tracker"
    tool: "[LINEAR_MCP_OR_CLI]"
    team_id: "[TEAM]"

  asana:
    type: "task_manager"
    tool: "[ASANA_API]"
    project_id: "[PROJECT]"

  todoist:
    type: "task_manager"
    tool: "[TODOIST_CLI]"
    project_id: "[PROJECT]"

  github_issues:
    type: "issue_tracker"
    tool: "gh"
    repo: "[OWNER/REPO]"

  trello:
    type: "board"
    tool: "[TRELLO_API]"
    board_id: "[BOARD]"

  clickup:
    type: "task_manager"
    tool: "[CLICKUP_API]"
    list_id: "[LIST]"
```

### Service Template

```yaml
[SERVICE_NAME]:
  enabled: true
  type: "[database | issue_tracker | task_manager | board]"
  tool: "[MCP_SERVER_OR_CLI]"

  # Connection details
  connection:
    [SERVICE_SPECIFIC_CONFIG]

  # Commands
  commands:
    create: "[COMMAND_TO_CREATE]"
    read: "[COMMAND_TO_READ]"
    update: "[COMMAND_TO_UPDATE]"
    delete: "[COMMAND_TO_DELETE]"
    list: "[COMMAND_TO_LIST]"
    search: "[COMMAND_TO_SEARCH]"
```

---

## Sync Direction Options

### Direction Types

| Direction | Description | Use Case |
|-----------|-------------|----------|
| **bidirectional** | Changes sync both ways | Full integration, team use |
| **local_to_external** | Push local changes out | Personal system is source of truth |
| **external_to_local** | Pull external changes in | External system is source of truth |
| **manual** | Only sync on explicit request | Occasional reference |

### Configuration

```yaml
sync:
  direction: "[bidirectional | local_to_external | external_to_local | manual]"

  # For bidirectional
  conflict_resolution: "[local_wins | external_wins | newest_wins | ask]"

  # Sync triggers
  triggers:
    on_create: true  # Sync when task created locally
    on_update: true  # Sync when task updated locally
    interval: "[INTERVAL]"  # e.g., "1h", "30m", "daily"
    manual_only: false
```

---

## Task Mapping

### Field Mapping

Map local task fields to external service fields:

```yaml
field_mapping:
  # Local field → External field
  title: "[EXTERNAL_TITLE_FIELD]"
  status: "[EXTERNAL_STATUS_FIELD]"
  priority: "[EXTERNAL_PRIORITY_FIELD]"
  due: "[EXTERNAL_DUE_FIELD]"
  assigned: "[EXTERNAL_ASSIGNEE_FIELD]"
  description: "[EXTERNAL_DESCRIPTION_FIELD]"
  tags: "[EXTERNAL_TAGS_FIELD]"

  # Custom mappings
  custom:
    "[LOCAL_FIELD]": "[EXTERNAL_FIELD]"
```

### Status Mapping

Different services use different status values:

```yaml
status_mapping:
  local_to_external:
    todo: "[EXTERNAL_TODO_STATUS]"
    in-progress: "[EXTERNAL_IN_PROGRESS]"
    blocked: "[EXTERNAL_BLOCKED]"
    done: "[EXTERNAL_DONE]"

  external_to_local:
    "[EXTERNAL_STATUS_1]": "todo"
    "[EXTERNAL_STATUS_2]": "in-progress"
    "[EXTERNAL_STATUS_3]": "done"
```

### Priority Mapping

```yaml
priority_mapping:
  local_to_external:
    critical: "[EXTERNAL_CRITICAL]"
    high: "[EXTERNAL_HIGH]"
    medium: "[EXTERNAL_MEDIUM]"
    low: "[EXTERNAL_LOW]"

  external_to_local:
    "[EXTERNAL_P1]": "critical"
    "[EXTERNAL_P2]": "high"
    "[EXTERNAL_P3]": "medium"
    "[EXTERNAL_P4]": "low"
```

### Example Mappings by Service

```yaml
# Notion Database Example
notion_mapping:
  title: "Name"
  status: "Status"
  priority: "Priority"
  due: "Due Date"
  assigned: "Assignee"
  description: "Description"

# Jira Example
jira_mapping:
  title: "summary"
  status: "status"
  priority: "priority"
  due: "duedate"
  assigned: "assignee"
  description: "description"

# Linear Example
linear_mapping:
  title: "title"
  status: "state"
  priority: "priority"
  due: "dueDate"
  assigned: "assignee"
  description: "description"
```

---

## Conflict Resolution

### Conflict Types

```yaml
conflicts:
  field_mismatch:
    # Same task, different values
    resolution: "[STRATEGY]"

  delete_conflict:
    # Deleted in one system, modified in other
    resolution: "[STRATEGY]"

  status_conflict:
    # Status changed in both systems
    resolution: "[STRATEGY]"
```

### Resolution Strategies

```
CONFLICT detected:

→ IF conflict_resolution = "local_wins":
    OVERWRITE external with local
    LOG: "Local value used for [FIELD]"

→ IF conflict_resolution = "external_wins":
    OVERWRITE local with external
    LOG: "External value used for [FIELD]"

→ IF conflict_resolution = "newest_wins":
    COMPARE timestamps
    USE newer value
    LOG: "Newer value ([SOURCE]) used for [FIELD]"

→ IF conflict_resolution = "ask":
    SURFACE to user:
    """
    Sync Conflict: [TASK_TITLE]

    Local: [LOCAL_VALUE] (updated [TIME])
    External: [EXTERNAL_VALUE] (updated [TIME])

    Use: "local" | "external" | "skip"
    """
    WAIT for resolution
```

---

## When to Use External vs Local

### Decision Guide

```yaml
use_external_when:
  - Team collaboration required
  - Service-specific features needed (sprints, boards, etc.)
  - Integration with other team tools
  - Stakeholder visibility required
  - "[CUSTOM_CRITERIA]"

use_local_when:
  - Personal tasks only
  - Quick capture
  - Agent-managed tasks
  - No team visibility needed
  - "[CUSTOM_CRITERIA]"

sync_both_when:
  - Task starts personal, becomes team-relevant
  - External task needs agent support
  - Unified view desired
```

### Auto-Routing Rules

```yaml
routing_rules:
  # Auto-push to external
  push_to_external:
    conditions:
      - "domain: [TEAM_DOMAIN]"
      - "priority: critical"
      - "tag: [SHARED_TAG]"

  # Keep local only
  local_only:
    conditions:
      - "assigned: agent-autonomous"
      - "domain: personal"
      - "tag: private"
```

---

## API/CLI Tool Configuration

### Tool Placeholder

Replace with your actual integration method:

```yaml
tool_config:
  method: "[mcp | cli | api | webhook]"

  # If MCP
  mcp:
    server: "[MCP_SERVER_NAME]"
    tools:
      create: "[MCP_TOOL_NAME]"
      read: "[MCP_TOOL_NAME]"
      update: "[MCP_TOOL_NAME]"

  # If CLI
  cli:
    binary: "[CLI_PATH]"
    auth: "[AUTH_METHOD]"
    commands:
      create: "[CLI_COMMAND]"
      read: "[CLI_COMMAND]"
      update: "[CLI_COMMAND]"

  # If API
  api:
    base_url: "[API_URL]"
    auth_header: "[AUTH_HEADER]"
    endpoints:
      create: "POST [ENDPOINT]"
      read: "GET [ENDPOINT]"
      update: "PATCH [ENDPOINT]"
```

### Command Examples

```yaml
# Example: Notion via MCP
notion_commands:
  create: |
    mcp__notion__create_page
    database_id: [DATABASE_ID]
    properties: [MAPPED_PROPERTIES]

  read: |
    mcp__notion__query_database
    database_id: [DATABASE_ID]
    filter: [FILTER]

# Example: Jira via CLI
jira_commands:
  create: |
    jira issue create \
      --project [PROJECT] \
      --type Task \
      --summary "[TITLE]" \
      --description "[DESC]"

  read: |
    jira issue view [ISSUE_KEY] --output json

# Example: gh for GitHub Issues
github_commands:
  create: |
    gh issue create \
      --repo [REPO] \
      --title "[TITLE]" \
      --body "[DESC]"

  read: |
    gh issue view [NUMBER] --repo [REPO] --json title,body,state
```

---

## Sync Protocol

### Initial Sync

```
FIRST TIME setup:

1. VALIDATE connection to external service
2. QUERY all tasks from external
3. IMPORT to local with:
   - external_id: [SERVICE_ID]
   - sync_source: [SERVICE_NAME]
4. CREATE mapping table
5. SET lastSync timestamp
```

### Incremental Sync

```
PERIODIC sync:

1. GET local tasks modified since lastSync
2. GET external tasks modified since lastSync

3. FOR EACH local_modified:
   IF has external_id:
     UPDATE external
   ELSE IF should_push:
     CREATE in external
     STORE external_id

4. FOR EACH external_modified:
   IF has local_id:
     UPDATE local (check conflicts)
   ELSE IF should_pull:
     CREATE locally
     STORE mapping

5. UPDATE lastSync timestamp
6. LOG sync activity
```

---

## Configuration

```yaml
# External Task Service Configuration

# Active service (only one primary)
primary_service: "[SERVICE_NAME]"

# Service details
services:
  [SERVICE_NAME]:
    enabled: true
    type: "[TYPE]"
    tool: "[TOOL]"

    connection:
      [SERVICE_SPECIFIC]

    commands:
      create: "[COMMAND]"
      read: "[COMMAND]"
      update: "[COMMAND]"
      list: "[COMMAND]"

# Sync settings
sync:
  direction: "[DIRECTION]"
  interval: "[INTERVAL]"
  conflict_resolution: "[STRATEGY]"

# Field mappings
mapping:
  fields:
    title: "[EXTERNAL]"
    status: "[EXTERNAL]"
    priority: "[EXTERNAL]"
    due: "[EXTERNAL]"

  status_values:
    todo: "[EXTERNAL]"
    in-progress: "[EXTERNAL]"
    done: "[EXTERNAL]"

  priority_values:
    critical: "[EXTERNAL]"
    high: "[EXTERNAL]"
    medium: "[EXTERNAL]"
    low: "[EXTERNAL]"

# Routing
routing:
  auto_push_when:
    - "[CONDITION]"
  local_only_when:
    - "[CONDITION]"
```

---

## Output Formats

### Sync Summary

```
Task Sync Complete ([SERVICE])

Pushed: [X] tasks
- [TASK_1] → [EXTERNAL_ID]
- [TASK_2] → [EXTERNAL_ID]

Pulled: [X] tasks
- [EXTERNAL_TITLE] → local

Conflicts: [X]
- [TASK]: [RESOLUTION]

Errors: [X]
- [ERROR_DESCRIPTION]

Last sync: [TIMESTAMP]
```

### Conflict Notification

```
Sync Conflict Detected

Task: [TITLE]
Service: [SERVICE]

Field: [FIELD_NAME]
Local: [VALUE] (updated [TIME])
External: [VALUE] (updated [TIME])

Resolution needed:
- "use local" - keep local value
- "use external" - accept external value
- "skip" - don't sync this field
```

---

## Dependencies

- Service-specific tool (MCP server, CLI, API client)
- Authentication configured
- Local task system operational
- Network access to service

## State

Track in `.state/external-task-state.json`:
```json
{
  "service": "[SERVICE_NAME]",
  "lastSync": "[TIMESTAMP]",
  "syncStats": {
    "totalPushed": 0,
    "totalPulled": 0,
    "conflicts": 0,
    "errors": 0
  },
  "taskMappings": {
    "[LOCAL_ID]": {
      "externalId": "[EXTERNAL_ID]",
      "lastSynced": "[TIMESTAMP]",
      "syncStatus": "synced | pending | conflict"
    }
  },
  "pendingSync": [
    {
      "localId": "[ID]",
      "action": "push | pull",
      "reason": "[WHY_PENDING]"
    }
  ],
  "recentErrors": [
    {
      "timestamp": "[TIME]",
      "task": "[ID]",
      "error": "[MESSAGE]"
    }
  ]
}
```

---

## Error Handling

```
IF service unavailable:
  LOG error
  QUEUE changes for retry
  SURFACE: "[SERVICE] sync failed - [reason]. [X] tasks queued."
  RETRY after [BACKOFF_TIME]

IF auth fails:
  STOP sync
  SURFACE: "[SERVICE] authentication failed. Re-auth needed."
  DO NOT retry automatically

IF mapping fails:
  SKIP task
  LOG: "Could not map [TASK] - [reason]"
  SURFACE in sync summary

IF rate limited:
  PAUSE sync
  RESUME after rate limit window
  LOG rate limit event
```

---

## Autonomy Boundaries

```yaml
autonomous:
  - Pull updates from external
  - Update local tasks from external
  - Log sync activity
  - Queue changes for sync

needs_approval:
  - Push new tasks to external
  - Resolve conflicts
  - Delete tasks in external

never_without_asking:
  - Change sync direction
  - Modify field mappings
  - Re-authenticate
```

---

## Multi-Service Support

If using multiple services:

```yaml
multi_service:
  enabled: false  # Enable if using multiple

  services:
    - name: "[SERVICE_1]"
      scope: "[WHICH_TASKS]"  # e.g., "work domain"

    - name: "[SERVICE_2]"
      scope: "[WHICH_TASKS]"  # e.g., "personal domain"

  routing:
    "[DOMAIN_1]": "[SERVICE_1]"
    "[DOMAIN_2]": "[SERVICE_2]"
```

---

*External services are tools, not masters. Your local system is the source of truth. Sync extends reach without surrendering control.*
