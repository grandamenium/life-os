# Task System Protocol

> Core rules for task creation, tracking, and completion. Every piece of work must trace back to a task file.

---

## Core Principle

**Every piece of work the agent does must have a corresponding task file.**

This ensures:
- Work is traceable and archivable
- Progress is visible
- Nothing gets lost
- [USER_NAME] can see what was done and when

---

## Task Assignment Types

| Type | Who Does What | Typical Tasks |
|------|---------------|---------------|
| `user` | [USER_NAME] executes, agent prepares/supports | Calls, decisions, external communications |
| `agent-support` | Agent does heavy lifting, [USER_NAME] approves | Research, drafts, analysis |
| `agent-autonomous` | Agent handles completely | Internal organization, prep work, safe reversible tasks |

---

## Task File Format

Every task file must have this structure:

```markdown
---
title: [Task Title]
domain: [personal/work/project-name]
assigned: [user/agent-support/agent-autonomous]
priority: [critical/high/normal/low]
status: [todo/in-progress/done/blocked]
created: YYYY-MM-DD
tags: [optional - nightwork, research, etc.]
---

## Description
[What needs to be done]

## Acceptance Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]

## Notes
[Context, links, references]

## Work Log
[Agent adds entries here as work progresses]
- YYYY-MM-DD HH:MM: [What was done]
```

---

## Task Completion Protocol (MANDATORY)

**Every time a task is completed, follow these steps:**

### Step 1: Update Task File
```markdown
---
status: done
completed: YYYY-MM-DD
---

## Work Log
- YYYY-MM-DD HH:MM: [Final entry describing completion]

## Outcome
[What was delivered/achieved]
```

### Step 2: Log in Daily Memory
Add entry to `memory/YYYY-MM-DD.md`:
```markdown
### Completed: [Task Title]
- File: `tasks/[domain]/[task-file].md`
- Outcome: [Brief description]
- Time spent: [Duration if tracked]
```

### Step 3: Archive if Appropriate
If task is complete and doesn't need future reference:
```bash
mv tasks/[domain]/[task-file].md tasks/_meta/archive/YYYY-MM/[task-file].md
```

### Step 4: Commit Changes
```bash
git add tasks/ memory/
git commit -m "task: complete [task-title]"
```

---

## Creating New Tasks

### From Inbox Captures
1. Process `tasks/_inbox/` items
2. Create proper task file in appropriate domain folder
3. Delete the inbox capture
4. Commit changes

### From Overnight/Agent Work
**CRITICAL:** Before starting any significant work:
1. Create the task file FIRST
2. Then do the work
3. Update task file as you go
4. Mark complete when done

This ensures no "orphan work" exists.

---

## Task State Tracking

Track active tasks in `.state/tasks-in-progress.json`:

```json
{
  "activeTasks": [
    {
      "file": "tasks/work/task-name.md",
      "status": "in-progress",
      "startedAt": "YYYY-MM-DDTHH:MM:SS",
      "lastUpdate": "YYYY-MM-DDTHH:MM:SS"
    }
  ],
  "completedToday": [
    {
      "file": "tasks/work/another-task.md",
      "completedAt": "YYYY-MM-DDTHH:MM:SS"
    }
  ]
}
```

---

## Orphan Work Detection

During morning review, check for work without task files:

```bash
# Find files modified in last 24 hours outside task system
find . -mtime -1 -name "*.md" ! -path "./tasks/*" ! -path "./memory/*" ! -path "./.state/*"
```

If work exists without a corresponding task:
1. Create retroactive task file with status: done
2. Link the work to the task
3. Log the gap for process improvement

---

## Overnight Task Tracking

See `NIGHTTIME.md` and `skills/evening-review/SKILL.md` for overnight-specific protocols.

Key rule: **Every approved overnight task must have a task file before work begins.**

`.state/overnight-tasks.json` format:
```json
{
  "date": "YYYY-MM-DD",
  "approvedTasks": [
    {
      "id": "1",
      "taskFile": "tasks/[domain]/[task-name].md",
      "status": "pending|in-progress|done"
    }
  ]
}
```

---

## Task Domains

Standard domains (customize in onboarding):
- `_inbox/` - New captures, unprocessed
- `_meta/` - Task system docs, archive
- `personal/` - Personal tasks
- `work/` - Work tasks
- `[project-name]/` - Project-specific tasks

---

## Quick Reference

| Action | Steps |
|--------|-------|
| Start task | Update status to `in-progress`, add to state file |
| Complete task | Update status to `done`, add completion date, log in memory, commit |
| Create task | Write task file with proper frontmatter, commit |
| Archive task | Move to `_meta/archive/YYYY-MM/`, commit |

---

*This protocol ensures nothing falls through the cracks. Every piece of work is traceable, archivable, and visible.*
