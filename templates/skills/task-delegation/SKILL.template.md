---
name: task-delegation
description: Protocols for triaging, assigning, and routing tasks between human and agent. Use when processing task inbox or deciding task assignments.
---

# Task Delegation Skill

> Protocols for triaging, assigning, and routing tasks between human and agent. The operational queue manager.

## Trigger

- New task captured in `tasks/_inbox/`
- Morning review (task surfacing)
- Heartbeat (inbox check)
- User explicitly asks about tasks
- Task requires assignment decision

## Entry Point Checklist

1. **Scan Inbox**
   - Check `tasks/_inbox/` for new captures
   - Identify unprocessed items

2. **Triage Each Task**
   - Add YAML metadata
   - Determine priority
   - Assign to human or agent

3. **Route to Domain**
   - Move from inbox to appropriate folder
   - Link to project if relevant

4. **Surface Appropriately**
   - User tasks: Surface in briefings
   - Agent tasks: Queue for execution

---

## Task Structure

### Required YAML Frontmatter

```yaml
---
title: [Clear, actionable title]
status: todo | in-progress | blocked | done
priority: critical | high | medium | low
assigned: [username] | agent
domain: [personal | work | project-name | etc.]
created: YYYY-MM-DD
due: YYYY-MM-DD  # optional
project: [project-name]  # optional
skill: [skill-name]  # optional, if skill should handle
tags: [tag1, tag2]  # optional
blocked_by: [task-id]  # optional
---
```

### Task Body

```markdown
## Description

[What needs to be done]

## Context

[Why this matters, background info]

## Acceptance Criteria

- [ ] [Criterion 1]
- [ ] [Criterion 2]

## Notes

[Any additional information]
```

---

## The Delegation Decision Tree

```
NEW TASK arrives

→ Can agent complete this autonomously?

  YES, if:
    - Requires only internal actions (research, draft, organize)
    - Has clear deliverable
    - No external communication required
    - Within autonomy boundaries

  → assigned: agent-autonomous
  → Route to appropriate domain folder
  → Add to agent queue

  NO, if:
    - Requires [USER_NAME]'s judgment
    - Involves external communication
    - Needs physical action
    - Outside autonomy boundaries

  → assigned: [username]
  → Route to appropriate domain folder
  → Surface in next briefing
```

### Hybrid Tasks

Some tasks need both:

```yaml
assigned: [username]
agent_support:
  - prep: "Research X before [USER_NAME] decides"
  - follow_up: "After decision, implement Y"
```

---

## Triage Protocol

### Step 1: Read Raw Capture

```
CHECK tasks/_inbox/ for new files
FOR EACH file:
  READ content
  EXTRACT:
    - What is the task?
    - Any implicit deadline?
    - What domain does it belong to?
    - Who should do it?
```

### Step 2: Add Metadata

```
CREATE YAML frontmatter:
  - title: [imperative verb] + [object]
  - status: todo
  - priority: [assess urgency + importance]
  - assigned: [decision from tree]
  - domain: [categorize]
  - created: [today]
```

### Step 3: Priority Assessment

| Priority | Criteria |
|----------|----------|
| **critical** | Deadline today, blocking other work, high stakes |
| **high** | This week deadline, important but not urgent |
| **medium** | No hard deadline, should do soon |
| **low** | Nice to have, do when time permits |

### Step 4: Route to Domain

```
MOVE task from:
  tasks/_inbox/[task].md
TO:
  tasks/[domain]/[task].md

IF has project:
  ADD link: project: [project-name]
```

---

## Task Surfacing

### Morning Review: Surface User Tasks

```
FOR EACH time_block in today:
  GET tasks WHERE:
    assigned = [username]
    status = todo
    matches_block_type(task, block)

  SURFACE with:
    - Task title
    - Priority indicator
    - What agent will prep
    - Time estimate if known
```

### Heartbeat: Check for New Tasks

```
1. SCAN tasks/_inbox/
2. IF new tasks:
   TRIAGE immediately
   SURFACE if urgent
3. CHECK assigned agent tasks
4. PROGRESS any in-progress
```

### Agent Task Execution

```
GET tasks WHERE:
  assigned = agent
  status = todo

FOR EACH task:
  IF has_skill:
    INVOKE skill
  ELSE:
    EXECUTE based on task type

  UPDATE status = in-progress

  WHEN complete:
    UPDATE status = done
    LOG to memory
    SURFACE completion in next briefing
```

---

## Task Lifecycle

```
CAPTURE
  → Raw note/email/message arrives
  → Goes to tasks/_inbox/

TRIAGE
  → Add metadata
  → Assess priority
  → Assign owner
  → Route to domain

EXECUTE
  → Surface to human at right time
  → Agent preps/supports
  → Work happens

COMPLETE
  → Mark done
  → Archive to domain/archive/
  → Log in memory
```

---

## Commands & Scripts

### Scan Priorities

To scan task priorities, run these commands inline:

```bash
# Critical priority tasks
echo "=== CRITICAL ==="
grep -rl "priority: critical" tasks/*/ 2>/dev/null | head -10

# High priority tasks
echo "=== HIGH ==="
grep -rl "priority: high" tasks/*/ 2>/dev/null | head -10

# Inbox items
echo "=== INBOX ==="
ls -la tasks/_inbox/ 2>/dev/null

# Agent autonomous tasks
echo "=== AGENT TASKS ==="
grep -rl "assigned: agent-autonomous" tasks/*/ 2>/dev/null | head -10
```

### Archive Completed

```bash
#!/bin/bash
# tasks/_meta/archive-done.sh

for domain in tasks/*/; do
  if [[ "$domain" != "tasks/_inbox/" && "$domain" != "tasks/_meta/" ]]; then
    mkdir -p "${domain}archive"
    grep -l "status: done" ${domain}*.md 2>/dev/null | while read f; do
      mv "$f" "${domain}archive/"
      echo "Archived: $f"
    done
  fi
done
```

---

## Domain Mapping

Configure your task domains:

```yaml
domains:
  personal:
    description: "Life admin, errands, health"
    block_affinity: buffer

  work:
    description: "Day job tasks"
    block_affinity: deep_work

  [PROJECT_1]:
    description: "[Project description]"
    block_affinity: [which block]

  [PROJECT_2]:
    description: "[Project description]"
    block_affinity: [which block]
```

---

## Integration Points

### From Email

```
WHEN email contains task:
  CREATE task in _inbox with:
    - Source: email
    - From: [sender]
    - Original: [link or quote]
```

### From Messages

```
WHEN message contains request:
  CREATE task in _inbox with:
    - Source: [platform]
    - From: [sender]
    - Original: [message]
```

### From Calendar

```
WHEN meeting needs prep:
  CREATE task with:
    - title: "Prep for [meeting]"
    - due: [meeting time - buffer]
    - assigned: agent-autonomous
    - skill: research (if applicable)
```

---

## Configuration

```yaml
task_delegation:
  inbox_path: "tasks/_inbox/"

  domains:
    - personal
    - work
    - [domain_3]

  default_priority: medium

  auto_archive:
    enabled: true
    after_days: 7  # Archive done tasks after 7 days

  agent_task_limit: 5  # Max concurrent agent tasks

  time_block_mapping:
    [BLOCK_1]: [domain1, domain2]
    [BLOCK_2]: [domain3]
```

---

## Autonomy Rules

```yaml
autonomous:
  - Scan inbox for new tasks
  - Add metadata to tasks
  - Route to domain folders
  - Execute assigned agent tasks
  - Archive completed tasks
  - Update task status

needs_approval:
  - Change task priority to critical
  - Reassign user task to agent
  - Delete tasks

never_without_asking:
  - Commit to deadlines on [USER_NAME]'s behalf
  - Mark user tasks as done (only user can)
```

---

## Dependencies

- Task folder structure (`tasks/`, `tasks/_inbox/`, `tasks/[domain]/`)
- Morning/evening review skills
- Heartbeat protocol
- Memory system for logging

## Output Format

Varies by context:
- Triage: Silent processing
- Surfacing: Task list in briefing format
- Completion: Brief notification

## State

Track in `.state/delegation-state.json`:
```json
{
  "lastTriageRun": "2025-01-28T08:00:00",
  "inboxProcessed": 3,
  "agentTasksActive": ["task-1", "task-2"],
  "agentTasksCompleted": ["task-3"],
  "pendingHumanTasks": 5
}
```

---

## Quick Reference

| Action | Command/Location |
|--------|------------------|
| New task capture | `tasks/_inbox/[name].md` |
| Check priorities | `grep -rl "priority: critical\|priority: high" tasks/*/` |
| Find agent tasks | `grep -rl "assigned: agent-autonomous" tasks/*/` |
| Archive completed | Move done tasks to `tasks/[domain]/archive/` |

---

*Tasks flow like water: capture everywhere, triage at the gate, route to the right place, execute at the right time.*
