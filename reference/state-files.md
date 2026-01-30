# State Files Reference

> JSON state files that track operational state between sessions. Located in `.state/` folder.

---

## Overview

State files allow the agent to maintain continuity across sessions. They track:
- When workflows last ran
- What tasks are in progress
- Approved overnight work
- Skill execution history

**Location:** `your-workspace/.state/`

**Format:** JSON

**Principle:** State files are operational, not memory. They track "what's happening" not "what happened."

---

## State Files Index

| File | Purpose | Updated By |
|------|---------|------------|
| `heartbeat-state.json` | Current mode, block, surfaced items | Heartbeat protocol |
| `skills-state.json` | Per-integration status and stats | All skills |
| `tasks-in-progress.json` | Active agent tasks, blocked items | Task execution |
| `evening-state.json` | Evening review completion, scores | Evening review skill |
| `overnight-tasks.json` | Approved overnight work queue | Evening review + nighttime |
| `nighttime-state.json` | Overnight session tracking | Nighttime protocol |
| `delegation-state.json` | Task delegation tracking | Task delegation skill |
| `morning-review-state.json` | Morning review state | Morning review skill |

---

## File Schemas

### heartbeat-state.json

Tracks heartbeat execution, current operating mode, and surfaced items.

```json
{
  "lastHeartbeat": null,
  "currentMode": "daytime",
  "currentBlock": null,
  "tasksInProgress": [],
  "itemsSurfaced": [],
  "nextHeartbeatDue": null
}
```

| Field | Type | Description |
|-------|------|-------------|
| `lastHeartbeat` | ISO timestamp or null | When last heartbeat completed |
| `currentMode` | string | "daytime", "nighttime", "morning_review", "evening_review" |
| `currentBlock` | string or null | Current time block name (e.g., "deep_work", "buffer") |
| `tasksInProgress` | array | Task IDs currently being worked on |
| `itemsSurfaced` | array | Items shown to user this heartbeat |
| `nextHeartbeatDue` | ISO timestamp or null | When next heartbeat should run |

---

### skills-state.json

Tracks per-integration status and execution statistics.

```json
{
  "version": 1,
  "skills": {
    "[INTEGRATION_NAME]": {
      "enabled": true,
      "lastProcessed": null,
      "stats": {
        "checksToday": 0,
        "itemsSeen": 0,
        "tasksCreated": 0
      }
    }
  },
  "cooldowns": {
    "[SKILL_NAME]": 1800
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `version` | number | Schema version for migrations |
| `skills` | object | Per-integration execution data |
| `skills[name].enabled` | boolean | Whether this integration is active |
| `skills[name].lastProcessed` | ISO timestamp or null | When integration last ran |
| `skills[name].stats` | object | Usage statistics |
| `skills[name].stats.checksToday` | number | Times checked today |
| `skills[name].stats.itemsSeen` | number | Items processed today |
| `skills[name].stats.tasksCreated` | number | Tasks created from this integration |
| `cooldowns` | object | Minimum seconds between skill runs |

**Example with real integrations:**
```json
{
  "version": 1,
  "skills": {
    "email": {
      "enabled": true,
      "lastProcessed": "2025-01-28T14:30:00-05:00",
      "stats": {
        "checksToday": 5,
        "itemsSeen": 23,
        "tasksCreated": 2
      }
    },
    "calendar": {
      "enabled": true,
      "lastProcessed": "2025-01-28T08:00:00-05:00",
      "stats": {
        "checksToday": 3,
        "itemsSeen": 8,
        "tasksCreated": 0
      }
    }
  },
  "cooldowns": {
    "email": 1800,
    "content-scrape": 86400
  }
}
```

---

### tasks-in-progress.json

Tracks active agent tasks, items awaiting approval, and blocked work.

```json
{
  "lastUpdated": null,
  "inProgress": [],
  "awaitingApproval": [],
  "blockedTasks": [],
  "notes": ""
}
```

| Field | Type | Description |
|-------|------|-------------|
| `lastUpdated` | ISO timestamp or null | When state was last modified |
| `inProgress` | array | Task IDs agent is actively working on |
| `awaitingApproval` | array | Task IDs waiting for user approval |
| `blockedTasks` | array | Task IDs blocked on external factors |
| `notes` | string | Agent notes on current work state |

**Example with active tasks:**
```json
{
  "lastUpdated": "2025-01-28T14:30:00-05:00",
  "inProgress": [
    {
      "id": "research-competitor-pricing",
      "startedAt": "2025-01-28T14:00:00-05:00",
      "progress": "Gathered 3 of 5 competitor prices"
    }
  ],
  "awaitingApproval": [
    {
      "id": "send-email-investor",
      "draftedAt": "2025-01-28T13:45:00-05:00",
      "draftLocation": "drafts/investor-email.md"
    }
  ],
  "blockedTasks": [
    {
      "id": "api-integration",
      "blockedBy": "Waiting for API key from vendor",
      "blockedSince": "2025-01-27T10:00:00-05:00"
    }
  ],
  "notes": "Prioritizing research over email follow-ups today"
}
```

---

### evening-state.json

Tracks evening review and self-evaluation.

```json
{
  "lastReviewDate": "2025-01-28",
  "reviewCompletedAt": "2025-01-28T23:35:00-05:00",
  "selfEvaluation": {
    "usefulness": 4,
    "proactivity": 3,
    "accuracy": 5,
    "communication": 4,
    "learning": 4
  },
  "keyLearning": "[IMPROVEMENT_FOCUS]",
  "whatWorked": "[SUCCESS_TO_REPEAT]",
  "overnightApproved": true,
  "approvedTasks": ["[TASK_ID_1]", "[TASK_ID_2]"],
  "tasksCompleted": 8,
  "tasksPending": 3
}
```

| Field | Type | Description |
|-------|------|-------------|
| `lastReviewDate` | date string | Date of last evening review |
| `reviewCompletedAt` | ISO timestamp | When review completed |
| `selfEvaluation` | object | Scores 1-5 for each dimension |
| `keyLearning` | string | Tomorrow's improvement focus |
| `whatWorked` | string | Success to repeat |
| `overnightApproved` | boolean | Whether user approved overnight work |
| `approvedTasks` | array | Task IDs approved for overnight |
| `tasksCompleted` | number | Tasks done today |
| `tasksPending` | number | Tasks still pending |

---

### overnight-tasks.json

Queue of approved overnight work.

```json
{
  "approvedAt": "2025-01-28T23:35:00-05:00",
  "approvedBy": "user",
  "tasks": [
    {
      "id": "[TASK_ID]",
      "name": "[TASK_NAME]",
      "priority": 1,
      "status": "pending",
      "startedAt": null,
      "estimatedDuration": "90min"
    }
  ],
  "completed": [],
  "notes": ""
}
```

| Field | Type | Description |
|-------|------|-------------|
| `approvedAt` | ISO timestamp | When overnight work was approved |
| `approvedBy` | string | Who approved (usually "user") |
| `tasks` | array | Pending/in-progress overnight tasks |
| `tasks[].id` | string | Task identifier |
| `tasks[].status` | string | "pending", "in-progress", "done", "skipped" |
| `completed` | array | Tasks finished overnight |
| `completed[].output` | string | Path to deliverable |
| `notes` | string | Agent notes on decisions |

---

### nighttime-state.json

Tracks overnight autonomous session.

```json
{
  "sessionStarted": null,
  "mode": "idle",
  "workCompleted": [],
  "workInProgress": null,
  "morningBriefingReady": false,
  "flaggedForReview": [],
  "guardrailsChecked": false,
  "externalActionsAttempted": 0
}
```

| Field | Type | Description |
|-------|------|-------------|
| `sessionStarted` | ISO timestamp or null | When nighttime mode began |
| `mode` | string | "idle", "active", "completed" |
| `workCompleted` | array | Finished overnight work |
| `workInProgress` | object or null | Currently active task |
| `morningBriefingReady` | boolean | Whether summary is written |
| `flaggedForReview` | array | Items needing human attention |
| `guardrailsChecked` | boolean | Confirms safety rules active |
| `externalActionsAttempted` | number | Should always be 0 |

---

### delegation-state.json

Tracks task delegation and processing.

```json
{
  "lastTriageRun": null,
  "inboxProcessed": 0,
  "agentTasksActive": [],
  "agentTasksCompleted": [],
  "pendingHumanTasks": 0,
  "tasksByDomain": {}
}
```

| Field | Type | Description |
|-------|------|-------------|
| `lastTriageRun` | ISO timestamp or null | When inbox was last processed |
| `inboxProcessed` | number | Tasks triaged this run |
| `agentTasksActive` | array | Task IDs agent is working on |
| `agentTasksCompleted` | array | Task IDs agent finished |
| `pendingHumanTasks` | number | Tasks waiting for human |
| `tasksByDomain` | object | Count per domain |

---

### morning-review-state.json

Tracks morning review execution.

```json
{
  "lastReviewDate": null,
  "reviewStartedAt": null,
  "reviewCompletedAt": null,
  "itemsApproved": [],
  "itemsDeclined": [],
  "supportTasksScheduled": [],
  "weatherFetched": false,
  "calendarFetched": false,
  "emailProcessed": false,
  "messagesProcessed": false
}
```

| Field | Type | Description |
|-------|------|-------------|
| `lastReviewDate` | date string or null | Date of last morning review |
| `reviewCompletedAt` | ISO timestamp or null | When review finished |
| `itemsApproved` | array | Items user approved |
| `itemsDeclined` | array | Items user declined |
| `supportTasksScheduled` | array | Agent prep tasks created |
| `*Fetched/*Processed` | boolean | Which phases completed |

---

## Initialization

When setting up workspace, create empty state files:

```bash
mkdir -p .state

# Core state files
echo '{"lastHeartbeat":null,"currentMode":"daytime","currentBlock":null,"tasksInProgress":[],"itemsSurfaced":[],"nextHeartbeatDue":null}' > .state/heartbeat-state.json

echo '{"version":1,"skills":{},"cooldowns":{}}' > .state/skills-state.json

echo '{"lastUpdated":null,"inProgress":[],"awaitingApproval":[],"blockedTasks":[],"notes":""}' > .state/tasks-in-progress.json

echo '{}' > .state/evening-state.json
echo '{"tasks":[],"completed":[]}' > .state/overnight-tasks.json
echo '{}' > .state/nighttime-state.json
echo '{}' > .state/delegation-state.json
echo '{}' > .state/morning-review-state.json
```

---

## Best Practices

### Reading State

```
BEFORE workflow:
  READ relevant state file
  CHECK last run time
  DETERMINE if workflow should run
```

### Writing State

```
AFTER workflow:
  UPDATE state file with results
  INCLUDE timestamp
  PRESERVE historical data if useful
```

### State vs Memory

| State Files | Memory Files |
|-------------|--------------|
| Operational | Informational |
| JSON format | Markdown format |
| Ephemeral (reset OK) | Persistent (preserve) |
| "What's happening now" | "What happened" |
| `.state/` folder | `memory/` folder |

### Recovery

If state becomes corrupted:
1. Delete the corrupted file
2. Create fresh from template
3. Agent will rebuild state naturally

---

## Git Handling

State files should generally be in `.gitignore`:

```gitignore
# .gitignore
.state/
```

**Why:** State is machine-specific and session-specific. Different machines may have different states.

**Exception:** If you want to preserve state across machines, track it but expect merge conflicts.

---

*State files are the agent's short-term operational memory. They answer "where are we?" not "what do we know?"*
