# State Transitions

How state files change during workflows.

## Overview

State files track operational state between sessions. This document explains how they change during each workflow.

> **ClawdBot vs Claude Code:** ClawdBot manages state transitions automatically through scheduled workflows. Claude Code users should understand these flows to manually maintain state consistency.

---

## Evening → Overnight Flow

```
Evening Review
│
├─► READ evening-state.json (check last review)
├─► WRITE evening-state.json {lastRun, tasksProposed}
│
│   [User approves overnight work]
│
├─► WRITE overnight-tasks.json {tasks, approvedAt}
└─► WRITE evening-state.json {approvalReceived: true}

Nighttime Mode
│
├─► READ overnight-tasks.json (get task queue)
├─► WRITE nighttime-state.json {sessionStarted, mode: active}
│
│   [For each task]
│   ├─► WRITE overnight-tasks.json {task.status: in-progress}
│   ├─► [Execute task]
│   └─► WRITE overnight-tasks.json {task.status: done, task.result}
│
└─► WRITE nighttime-state.json {morningBriefingReady: true}

Morning Review
│
├─► READ nighttime-state.json (check overnight work)
├─► READ overnight-tasks.json (get results)
└─► WRITE heartbeat-state.json (reset for new day)
```

### Key Transition Points

| Transition | Trigger | State Changes |
|------------|---------|---------------|
| Evening → Approved | User approval | `evening-state.approvalReceived: true` |
| Approved → Nighttime | Time enters [NIGHTTIME_WINDOW] | `nighttime-state.mode: active` |
| Nighttime → Morning | Time exits [NIGHTTIME_WINDOW] | `nighttime-state.morningBriefingReady: true` |

---

## Heartbeat Flow

```
Heartbeat (every [INTERVAL])
│
├─► READ heartbeat-state.json (last state)
├─► READ SCHEDULE.md (current time block)
│
├─► [Check inboxes per HEARTBEAT.md]
├─► [Surface items needing attention]
│
├─► WRITE skills-state.json (update per-skill stats)
└─► WRITE heartbeat-state.json {lastHeartbeat, itemsSurfaced}
```

### Heartbeat State Updates

```json
// Before heartbeat
{
  "lastHeartbeat": "[PREVIOUS_TIMESTAMP]",
  "status": "idle"
}

// After heartbeat
{
  "lastHeartbeat": "[CURRENT_TIMESTAMP]",
  "status": "active",
  "lastCheck": {
    "email": "[TIMESTAMP]",
    "messages": "[TIMESTAMP]",
    "calendar": "[TIMESTAMP]"
  },
  "itemsSurfaced": [NUMBER]
}
```

---

## Task Lifecycle Flow

```
Task Creation
│
├─► Create task file in tasks/[domain]/
├─► WRITE tasks-in-progress.json (if assigned to agent)
│
Task Execution
│
├─► READ tasks-in-progress.json
├─► Update task file {status: in_progress}
├─► [Do work]
├─► Update task file {status: done}
└─► WRITE tasks-in-progress.json (remove from list)
│
Task Archival
│
├─► Move task file to tasks/[domain]/archive/
└─► WRITE tasks-in-progress.json (cleanup references)
```

### Task State Progression

```
pending → in_progress → done → archived
           │
           └─► blocked (can occur at any point)
```

---

## Skill Execution Flow

```
Skill Invocation
│
├─► READ skills-state.json (check cooldown, history)
│
│   [If cooldown active]
│   └─► SKIP (return cached or wait)
│
│   [If cooldown clear]
│   ├─► [Execute skill]
│   ├─► WRITE skills-state.json {
│   │       [skill].lastRun,
│   │       [skill].runCount++,
│   │       [skill].lastResult
│   │   }
│   └─► RETURN result
```

### Skill Cooldowns

| Skill Category | Default Cooldown | Override Condition |
|----------------|------------------|-------------------|
| Email check | [INTERVAL] | User request |
| Calendar sync | [INTERVAL] | Event creation |
| Content scrape | [INTERVAL] | Manual trigger |
| Message check | [INTERVAL] | User request |

---

## State File Dependencies

| File | Read By | Written By |
|------|---------|------------|
| heartbeat-state.json | Heartbeat | Heartbeat, Morning Review |
| evening-state.json | Evening Review | Evening Review |
| overnight-tasks.json | Nighttime, Morning | Evening Review, Nighttime |
| nighttime-state.json | Morning Review | Nighttime Mode |
| skills-state.json | Heartbeat, Skills | Skills after execution |
| tasks-in-progress.json | Heartbeat, Any skill | Task operations |

### Dependency Graph

```
heartbeat-state.json ◄─── Morning Review
        │
        ▼
skills-state.json ◄─── Individual Skills
        │
        ▼
tasks-in-progress.json ◄─── Task Operations
        │
        ▼
evening-state.json ◄─── Evening Review
        │
        ▼
overnight-tasks.json ◄─── Nighttime Mode
        │
        ▼
nighttime-state.json ──► Morning Review (cycles)
```

---

## Recovery from Inconsistent State

If state files become inconsistent:

### 1. Check Timestamps
Most recent write wins for conflicting data.

```bash
# Check file modification times
ls -la [WORKSPACE]/.state/*.json
```

### 2. Validate JSON
Corrupted files should be reset to template.

```bash
# Validate JSON syntax
cat [STATE_FILE] | jq . 2>/dev/null || echo "Invalid JSON"
```

### 3. Cross-Reference
Compare related files for consistency.

| Check | Files to Compare | Expected Condition |
|-------|------------------|-------------------|
| Task sync | tasks-in-progress.json vs task files | IDs should match |
| Evening flow | evening-state.json vs overnight-tasks.json | Timestamps should align |
| Skill runs | skills-state.json | lastRun should be < now |

### 4. Safe Reset
When in doubt, reset to clean state with backup.

```bash
# Backup current state
cp [STATE_FILE] [STATE_FILE].bak

# Reset to template (copy from templates/.state/)
cp [WORKSPACE]/templates/.state/[STATE_FILE] [WORKSPACE]/.state/[STATE_FILE]
```

---

## Common State Inconsistencies

### Evening Review Without Approval
**Symptom:** `overnight-tasks.json` has tasks but `evening-state.approvalReceived` is false
**Fix:** Either get user approval or clear overnight tasks

### Stale Heartbeat
**Symptom:** `lastHeartbeat` is hours old during active session
**Fix:** Run heartbeat manually, check for process issues

### Orphaned Tasks in Progress
**Symptom:** `tasks-in-progress.json` lists tasks that are already done/archived
**Fix:** Sync by checking actual task file statuses

### Nighttime Mode Stuck
**Symptom:** `nighttime-state.mode` is "active" during daytime
**Fix:** Manually set `mode: idle` and `morningBriefingReady: true`

---

## Platform-Specific Notes

### ClawdBot
- State transitions happen automatically via scheduled workflows
- Cron jobs trigger at appropriate times
- Recovery is automated with validation scripts

### Claude Code
- State must be checked manually at session start
- Run validation when starting sessions after gaps
- Use templates to reset corrupted state files

---

*Note: ClawdBot manages state automatically. Claude Code users may need to manually verify state consistency.*
