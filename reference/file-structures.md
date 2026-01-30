# File Structures Reference

Quick reference for what each file does and what goes in it.

---

## Identity Files

### AGENTS.md
The master operating file. Read at session start.

Contains:
- Session startup checklist (what to read first)
- Primary goal / optimization function
- Operating modes (daytime vs nighttime)
- Where things live (folder map)
- Safety rules

### SOUL.md
AI personality and principles.

Contains:
- Core purpose
- Communication style
- Values and boundaries
- What to do vs not do autonomously
- Tone and approach

### USER.md
Human context.

Contains:
- Name, timezone, location
- What you do, what you're building
- Communication preferences
- Current challenges and goals
- Key people in your life

---

## Operational Files

### SCHEDULE.md
Your time blocks.

Contains:
- Daily schedule by time block
- Block types (protected, recurring, schedulable)
- Capacity per block
- Scheduling rules

### HEARTBEAT.md
Check-in protocol.

Contains:
- Time routing (daytime vs nighttime vs reviews)
- Phase-by-phase sequence
- What to check (email, messages, tasks)
- Output format
- Silent heartbeat rules

### NIGHTTIME.md
Autonomous overnight rules.

Contains:
- What agent CAN do at night
- What agent must NEVER do
- Priority order for overnight work
- Morning handoff format

### AUTONOMY.md
Permission boundaries.

Contains:
- What's fully autonomous
- What needs approval before action
- What's never allowed without explicit OK
- Skill-specific rules

---

## Memory Files

### MEMORY.md
Long-term curated knowledge.

Contains:
- Key facts about you
- Important decisions and why
- Recurring patterns
- Things that rarely change

### memory/YYYY-MM-DD.md
Daily logs.

Contains:
- What happened today
- Conversations and decisions
- Temporary context
- Gets archived over time

---

## Task Files

See `reference/task-format.md` for complete specification.

### tasks/_inbox/
Quick captures, unsorted. Minimal format OK.

### tasks/[domain]/
Organized tasks with full YAML frontmatter:

```yaml
---
title: "Clear, actionable title"
status: pending              # pending | in_progress | blocked | done
priority: 3                  # 1 (critical) to 5 (someday)
assigned: agent-support      # user | agent-support | agent-autonomous
domain: work                 # work | personal | business | etc.
due: 2026-01-30              # optional
project: project-name        # optional
skill: skill-name            # optional
tags: [research, urgent]     # optional
created: 2026-01-28
updated: 2026-01-28
blocked_by: other-task       # optional
---

## Description
What to do and context.

## Acceptance Criteria
- [ ] How we know it's done

## Progress Log
### [DATE]
- What was accomplished
```

### Task Assignment Types

| Type | Value | Description |
|------|-------|-------------|
| User Tasks | `assigned: user` | User executes, agent prepares/reminds |
| Agent Support | `assigned: agent-support` | Agent does work, user approves |
| Agent Autonomous | `assigned: agent-autonomous` | Agent handles completely (reversible only) |

### tasks/[domain]/archive/
Completed tasks.

---

## Skills

### skills/[name]/SKILL.md
Protocol for specific capability.

Contains:
- Trigger (when to use)
- Entry checklist
- Step-by-step process
- Tools/commands
- Output format

---

## State Files

### .state/*.json
Operational state (not manually edited).

- `heartbeat-state.json` — Last check, processed items
- `skills-state.json` — Skill execution tracking
- `tasks-in-progress.json` — Active tasks
- `overnight-tasks.json` — Approved overnight work

---

## File Hierarchy

```
workspace/
├── AGENTS.md           # Master operating file
├── SOUL.md             # AI personality
├── USER.md             # Human context
├── MEMORY.md           # Long-term memory
├── SCHEDULE.md         # Time blocks
├── HEARTBEAT.md        # Check-in protocol
├── NIGHTTIME.md        # Overnight rules
├── AUTONOMY.md         # Permissions
│
├── memory/             # Daily logs
│   └── YYYY-MM-DD.md
│
├── tasks/              # Work queue
│   ├── _inbox/
│   └── [domain]/
│       └── archive/
│
├── skills/             # Capabilities
│   └── [name]/
│       └── SKILL.md
│
├── projects/           # Project-specific context
│   └── [name]/
│
└── .state/             # Operational state
```
