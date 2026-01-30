# Workflows Reference

The logic behind key workflows, in plain English.

---

## Heartbeat Workflow

```
HEARTBEAT runs:

1. Check for uncommitted git changes
   → If changes exist, commit them first
   
2. Check current time
   → Determine: nighttime, morning review, evening review, or regular
   
3. Route based on time:

   IF nighttime:
     → Work on approved overnight tasks
     → Do NOT surface anything to user
     → Skip to step 7
     
   IF morning review time:
     → Run morning review workflow (see below)
     → EXIT
     
   IF evening review time:
     → Run evening review workflow (see below)
     → EXIT
     
   OTHERWISE (regular heartbeat):
     → Continue to step 4
     
4. Check inboxes:
   → Calendar (next 2 hours)
   → Email (unread)
   → Messages (unread)
   
5. Process items:
   → For each email: categorize, draft if needed, archive
   → For each message: draft response if important
   → Update task statuses
   
6. Surface to user:
   → Only if there's something needing attention
   → Include drafts for approval
   → If nothing needs attention: return HEARTBEAT_OK
   
7. Agent work:
   → Prep for upcoming time blocks
   → Progress assigned agent tasks
   → Update state files
```

---

## Morning Review Workflow

```
MORNING REVIEW runs at wake time:

1. Gather context:
   → Read overnight summary (if any)
   → Check weather
   → Load today's calendar

2. Process communication backlog:
   → All unread emails since yesterday
   → Categorize: needs-reply, task, archive, spam
   → Draft replies for needs-reply
   → All unread messages
   → Draft replies for important ones

3. Plan tasks using three-stage classification:

   Stage 1 - User Tasks (Time-Blocked):
     → Map tasks to appropriate time blocks
     → Respect block capacity
     → Note prep status for each

   Stage 2 - Support Tasks (Agent Helps):
     → Identify prep work for user tasks
     → Research, drafting, material gathering
     → Schedule to complete BEFORE user's block

   Stage 3 - Autonomous Tasks (Agent Handles):
     → Tasks agent can complete independently
     → No human involvement required
     → Clear deliverable defined

4. Compile and deliver briefing:
   → Weather + calendar
   → Email summary + drafts
   → Message summary + drafts
   → Three-stage task tables
   → Overnight summary
   → Quick approvals needed

5. Wait for user approval:
   → User approves items by number
   → This triggers post-approval automation

6. Execute post-approval automation:
   → See Post-Approval Automation section below
```

---

## Three-Stage Task Classification

Tasks are classified into three stages based on who executes them and how:

```
STAGE 1: USER TASKS (Time-Blocked)
─────────────────────────────────
Definition:
  → Tasks that require human presence, voice, or decision
  → Mapped to specific time blocks in user's schedule
  → Agent provides support but human executes

Characteristics:
  → Has assigned time block
  → May have prep status (Ready/In Progress/Pending)
  → Added to calendar upon approval

Examples:
  → Meetings, calls, presentations
  → Recording content, filming
  → External communications requiring human voice
  → Decisions requiring human judgment


STAGE 2: SUPPORT TASKS (Agent Helps)
────────────────────────────────────
Definition:
  → Agent work that supports a user task
  → Must complete BEFORE user's time block
  → Deliverable handed to user for their task

Characteristics:
  → Linked to a specific user task
  → Has "ready by" deadline
  → Clear deliverable for user

Examples:
  → Research before a meeting
  → Draft documents for review
  → Gather data/materials
  → Prepare briefing notes
  → Create outlines or frameworks


STAGE 3: AUTONOMOUS TASKS (Agent Handles)
─────────────────────────────────────────
Definition:
  → Agent can complete independently
  → No human involvement needed
  → Clear deliverable and success criteria

Characteristics:
  → assigned: agent-autonomous
  → requires_human: false
  → has_clear_deliverable: true

Examples:
  → File organization
  → Research compilation
  → Content drafting (internal)
  → Data analysis
  → System maintenance
```

### Classification Decision Tree

```
NEW TASK arrives:

  Does it require human voice/presence?
    YES → Stage 1: User Task
    NO  → Continue

  Does it send external communication?
    YES → Stage 1: User Task
    NO  → Continue

  Does it make purchases or commitments?
    YES → Stage 1: User Task
    NO  → Continue

  Is it prep work for a user task?
    YES → Stage 2: Support Task
    NO  → Continue

  Can agent complete independently with clear deliverable?
    YES → Stage 3: Autonomous Task
    NO  → Stage 1: User Task (default to human)
```

---

## Post-Approval Automation

After user approves the morning briefing, automation executes:

```
POST-APPROVAL FLOW:

1. CALENDAR TIME-BLOCKING
   ─────────────────────
   For each approved user task with time block:

   → Check if calendar event already exists
   → If not, create event:
     - Title: [TASK_EMOJI] [TASK_TITLE]
     - Time: [BLOCK_START] - [BLOCK_END]
     - Calendar: [DEFAULT_CALENDAR]
     - Description: Task context + prep notes
   → Confirm creation to user


2. AUTONOMOUS TASK EXECUTION
   ─────────────────────────
   For each approved autonomous task:

   → Execute immediately
   → Update status: in_progress
   → Complete work
   → Log result
   → Update status: done
   → Report outcome to user


3. SUPPORT TASK PREP
   ──────────────────
   For each approved support task:

   → Begin prep work immediately
   → Target completion: 15 min before user's block
   → Save materials to accessible location
   → Notify user when ready
   → Surface materials at block start


4. COMMUNICATION SENDS
   ────────────────────
   For each approved send:

   → Send email/message
   → Confirm: "Sent reply to [RECIPIENT]"


TIMING:
  [USER_APPROVES]
       │
       ├─→ Calendar events created (immediate)
       │
       ├─→ Autonomous tasks begin (immediate)
       │
       └─→ Support task prep begins (immediate)
              │
              └─→ Materials ready before user's block
```

### Post-Approval State Tracking

```json
{
  "approvalTimestamp": "[ISO_TIMESTAMP]",
  "calendarEventsCreated": [
    {"task": "[TASK_ID]", "eventId": "[CAL_EVENT_ID]", "time": "[TIME]"}
  ],
  "autonomousTasksStarted": [
    {"task": "[TASK_ID]", "status": "in_progress", "startedAt": "[TIME]"}
  ],
  "supportTasksPrepping": [
    {"task": "[TASK_ID]", "forUserTask": "[USER_TASK_ID]", "readyBy": "[TIME]"}
  ],
  "communicationsSent": [
    {"type": "email", "to": "[RECIPIENT]", "sentAt": "[TIME]"}
  ]
}
```

---

## Evening Review Workflow

```
EVENING REVIEW runs at wind-down time:

1. Summarize the day:
   → What tasks completed
   → What didn't get done (and why)
   → Key decisions made
   
2. Update memory:
   → Finalize today's log
   → Promote important items to MEMORY.md
   
3. Preview tomorrow:
   → What's on the calendar
   → What needs preparation
   
4. Propose overnight tasks:
   → From existing agent tasks
   → Creative proposals (research, drafting, prep)
   → Only internal work, nothing external
   
5. Request approval:
   → User approves which overnight tasks to proceed with
   → Save approved tasks to state
   
6. Enter nighttime mode:
   → Begin working on approved tasks
   → No notifications until morning
```

---

## Task Lifecycle

```
CAPTURE:
  → Raw idea or mention enters system
  → Goes to tasks/_inbox/
  → Minimal formatting, just capture it

TRIAGE (during heartbeat or morning review):
  → Add metadata: priority, domain, assigned, due
  → Classify into three stages:
    - Stage 1: User task (time-blocked)
    - Stage 2: Support task (agent helps)
    - Stage 3: Autonomous task (agent handles)
  → Move to correct domain folder
  → Link to project if applicable

SURFACE (during morning review):
  → Present tasks in three-stage format
  → Show time blocks for user tasks
  → Show prep status for support tasks
  → List autonomous tasks pending approval

APPROVE (user action):
  → User approves items by number
  → Triggers post-approval automation:
    - Calendar events created for user tasks
    - Autonomous tasks execute immediately
    - Support task prep begins

EXECUTE:
  → Stage 1: User executes with agent support
  → Stage 2: Agent preps, surfaces materials to user
  → Stage 3: Agent completes independently
  → Update status as work progresses

ARCHIVE (during evening review):
  → Mark status: done
  → Add completion notes
  → Move to domain/archive/
```

---

## Assignment Decision

```
When a new task appears:

IF requires human voice or presence → assigned: user
IF sends external communication → assigned: user
IF makes purchases or commitments → assigned: user
IF irreversible action → assigned: user

IF research or investigation → assigned: agent-autonomous
IF drafting (not sending) → assigned: agent-autonomous
IF organizing or summarizing → assigned: agent-autonomous
IF internal file work → assigned: agent-autonomous
```

---

## Skill Invocation

```
When task involves a specific skill:

1. Check if skill exists:
   → Look for skills/[skill-name]/SKILL.md
   
2. Read the SKILL.md:
   → Understand the protocol
   → Note required tools
   
3. Follow the protocol:
   → Step by step
   → Use specified commands
   → Match expected output format
   
4. Update state:
   → Note skill was used
   → Track success/failure
```

---

## Error Handling

```
IF integration fails (email, calendar, etc):
  → Log the error
  → Continue with other phases
  → Surface issue to user if repeated
  → Add retry to queue

IF task execution fails:
  → Set status to blocked
  → Log what went wrong
  → Surface to user with context
  → Suggest alternatives

IF heartbeat fails completely:
  → Log error
  → Attempt simpler status check
  → Schedule retry
  → Notify user if repeated
```

---

## Memory Persistence

```
AT SESSION START:
  → Read MEMORY.md (long-term)
  → Read today's daily log
  → Read yesterday's daily log
  → Agent now has full context

DURING SESSION:
  → Append significant items to today's log
  → Update operational state files

AT SESSION END:
  → Commit any changes
  → Today's log persists for next session

WEEKLY:
  → Review daily logs
  → Promote important learnings to MEMORY.md
  → Archive old daily logs
```
