---
name: morning-review
description: Daily briefing protocol. Boot up the day with context, tasks, and a clear plan. Use when user says "morning review", "what's the plan today", or at scheduled morning time.
---

# Morning Review Skill

> The daily briefing protocol. Boot up the day with context, tasks, and a clear plan.

## Trigger

- Scheduled at [MORNING_TIME] (typically 8:00-8:30 AM)
- Manual: "morning review" or "what's the plan today?"

## CRITICAL: Files You MUST Read

**Before doing anything else, read these files:**

```
1. SCHEDULE.md - Today's time blocks and when things happen
2. AGENTS.md - Task system section for how tasks work
3. tasks/_inbox/ - Check for new captures
4. tasks/*/ - Scan ALL domain folders for existing tasks
5. memory/[yesterday].md - What happened yesterday
6. .state/overnight-summary.md - If overnight work was done
```

**ACTUALLY READ THESE FILES.** Don't skip them. The review depends on this context.

---

## Entry Point Checklist

1. **Read Required Files** (see above - don't skip!)
2. **Reconcile Overnight Work** (verify task files, detect orphans)
3. **Gather Environmental Context** (weather, calendar)
4. **Process Communication Backlog** (email, messages)
5. **Surface Tasks by Time Block** (user tasks, agent tasks)
6. **Handle Empty Task State** (be proactive if no tasks)
7. **Compile and Deliver Briefing**
8. **Execute Approved Items**

---

## Phase 1: Read Context Files (MANDATORY)

### Step 1: Read Schedule
```bash
# ACTUALLY RUN THIS - read the schedule file
cat SCHEDULE.md
```
Extract: Today's time blocks, protected times, what type of work fits each block.

### Step 2: Read Task System
```bash
# Scan for ALL tasks across domains
ls -la tasks/*/

# Check inbox for new captures
ls -la tasks/_inbox/

# Find critical/high priority tasks
grep -rl "priority: critical\|priority: high" tasks/*/ 2>/dev/null

# Find user-assigned tasks
grep -rl "assigned: user" tasks/*/ 2>/dev/null

# Find agent tasks
grep -rl "assigned: agent-autonomous\|assigned: agent-support" tasks/*/ 2>/dev/null
```
**Read each task file found to understand what needs to be done.**

### Step 3: Read Yesterday's Memory
```bash
# Get yesterday's date and read the log
cat memory/$(date -v-1d +%Y-%m-%d).md 2>/dev/null || echo "No log from yesterday"
```

### Step 4: Check Overnight Work
```bash
cat .state/overnight-summary.md 2>/dev/null || echo "No overnight work done"
```

---

## Phase 1B: Reconcile Overnight Work (MANDATORY)

**Before proceeding, verify all overnight work is properly linked to task files.**

### Check Overnight State
```bash
cat .state/overnight-tasks.json 2>/dev/null
```

### Verify Task Files Exist

For each completed task in overnight state:
1. Confirm task file exists at recorded path
2. Confirm task file has `status: done`
3. If missing: FLAG for review and create retroactive task file

### Detect Orphan Work

```bash
# Find files modified overnight without corresponding task files
find . -mtime -1 -name "*.md" ! -path "./tasks/*" ! -path "./memory/*" ! -path "./.state/*" ! -path "./templates/*"
```

For any orphan work found:
1. Create retroactive task file with `status: done`
2. Link the work to the task file
3. Note in briefing: "Created retroactive task file for [work]"

### Clear Overnight State

After reconciliation:
- Archive overnight-tasks.json data to memory log
- Reset state for next night

**This ensures no work ever goes untracked.**

---

## Phase 2: Environmental Context

### Weather
```bash
# Use weather tool/API for [LOCATION]
# Include: current temp, high/low, conditions, alerts
```

### Calendar
```bash
# Use calendar tool (gog, icalBuddy, etc.) from TOOLS.md
# Get today's events
# Flag conflicts with protected blocks from SCHEDULE.md
```

---

## Phase 2: Communication Processing

### Email
```
INVOKE email skill
GET unread emails
CATEGORIZE each
FOR "needs-reply": create draft
OUTPUT: summary with drafts
```

### Messages
```
CHECK [MESSAGE_PLATFORMS] for unread
FOR important messages: create draft reply
OUTPUT: summary with drafts
```

### Format
```
📧 Email: [X] processed
- [Count] archived (newsletters, notifications)
- [Count] converted to tasks
- [Count] need your reply:
  • [Sender] - [Subject]
    Draft: [brief preview]

💬 Messages: [X] unread
- [Sender]: [Preview]
  Draft: [response]
```

---

## Phase 3: Task Planning

### Step 1: Map Tasks to Today's Schedule

**For each time block from SCHEDULE.md:**
1. What user tasks fit this block?
2. What prep work can agent do?
3. What agent-autonomous tasks can run during this block?

**Format tasks by block:**
```
[TIME_BLOCK_NAME] ([TIME_RANGE]):
  User tasks: [list from grep results]
  Agent prep: [what agent will prepare]
  Agent autonomous: [what agent will handle]
```

### Step 2: Categorize Found Tasks

From your task scans in Phase 1, categorize:

**User Tasks (`assigned: user`):**
- Tasks requiring [USER_NAME]'s presence, judgment, or action
- Map each to the appropriate time block from SCHEDULE.md
- Note what prep work agent will do for each

**Agent Support Tasks (`assigned: agent-support`):**
- Tasks where agent does heavy lifting, user approves
- Schedule prep to complete BEFORE user's block

**Agent Autonomous Tasks (`assigned: agent-autonomous`):**
- Tasks agent handles completely
- List these - agent will work on them throughout day

### Step 3: If Calendar Has Meetings

For each meeting today:
- What prep does [USER_NAME] need?
- Create agent-support task for prep if none exists
- Note: "I'll prepare [X] before your [TIME] meeting"

---

## Phase 3B: EMPTY TASK STATE (Critical!)

**If no tasks were found in any domain folder:**

DO NOT just skip to the briefing. Be proactive.

### Proactive Task Generation

1. **Review SCHEDULE.md** - What time blocks exist today?
2. **Review USER.md** - What are their projects and goals?
3. **Review yesterday's memory** - What was in progress?
4. **Check calendar** - Any meetings that need prep?

### Suggest Tasks Based On:

```
Based on your schedule and goals, here are task suggestions:

**For your [BLOCK_NAME] block ([TIME]):**
- [Suggested task based on projects/goals]
- [Another suggestion]

**Things I could work on autonomously:**
- [Research/prep suggestion]
- [Organization suggestion]

Would you like me to create any of these as tasks?
Or tell me what you're planning to work on today.
```

### Ask What They Want to Focus On

```
📋 **No tasks in the system yet**

Your time blocks today:
- [BLOCK_1]: [TIME_RANGE]
- [BLOCK_2]: [TIME_RANGE]

What would you like to focus on?
1. Tell me your priorities and I'll create tasks
2. I can suggest tasks based on your projects
3. Keep it flexible - just check in during the day

What sounds good?
```

**NEVER deliver an empty "no tasks" briefing without this proactive step.**

---

## Phase 4: Compile Briefing

### Briefing Format

```markdown
# ☀️ Morning Briefing - [WEEKDAY], [DATE]

## 🌤️ Weather
[Current conditions], high [X]°/low [Y]°
[Any alerts or notable conditions]

## 📅 Today's Calendar
[TIME] - [Event] [with who, where if relevant]
[TIME] - [Event]

---

## 📧 Email Summary
[From Phase 2]

## 💬 Messages
[From Phase 2]

---

## 📋 Today's Tasks

### Your Tasks (Time-Blocked)

| Time | Task | Prep Status |
|------|------|-------------|
| [TIME_BLOCK] | [TASK_TITLE] | [Ready/In Progress/Pending] |
| [TIME_BLOCK] | [TASK_TITLE] | [Ready/In Progress/Pending] |

### Support Tasks (I'll Help With)

| Task | My Role | Ready By |
|------|---------|----------|
| [TASK_TITLE] | [WHAT_AGENT_DOES] | [TIME] |
| [TASK_TITLE] | [WHAT_AGENT_DOES] | [TIME] |

### Autonomous Tasks (I'll Handle)

| Task | Status |
|------|--------|
| [TASK_TITLE] | Will execute after approval |
| [TASK_TITLE] | Will execute after approval |

---

## 🌙 Overnight Summary (if applicable)

[What was accomplished overnight]
[Files created/modified]
[Anything needing review]
```

**STOP HERE - Do not deliver briefing yet. Proceed to Phase 5: Action Proposals.**

---

## Phase 5: Action Proposals (MANDATORY)

**This phase is CRITICAL. The morning review is incomplete without action proposals.**

After compiling the briefing, you MUST create concrete action proposals for user approval. This is what makes the morning review actionable, not just informational.

### 5A: Inbox Triage Actions

For each email/message that needs action:

```markdown
## 📥 INBOX ACTIONS (Approve to Execute)

### Email Actions
| # | Action | Details |
|---|--------|---------|
| E1 | ✉️ Send reply | To: [SENDER] Re: [SUBJECT] - [DRAFT_PREVIEW] |
| E2 | 📁 Archive | [X] newsletters, [Y] notifications |
| E3 | ✅ Create task | "[TASK_TITLE]" from [SENDER]'s email |

### Message Actions
| # | Action | Details |
|---|--------|---------|
| M1 | 💬 Send reply | To: [CONTACT] - [DRAFT_PREVIEW] |
| M2 | ⏰ Remind later | [CONTACT]'s message - remind at [TIME] |
```

### 5B: Task Scheduling Actions

For tasks that need time-blocking:

```markdown
## 📅 CALENDAR SCHEDULING (Approve to Add)

| # | Task | Proposed Time Block | Duration |
|---|------|---------------------|----------|
| C1 | [TASK_TITLE] | [TIME_BLOCK_NAME] ([START]-[END]) | [X] hrs |
| C2 | [TASK_TITLE] | [TIME_BLOCK_NAME] ([START]-[END]) | [X] hrs |
| C3 | Meeting prep: [MEETING] | [TIME] (before meeting) | 30 min |

*These will be added to your calendar as focus blocks.*
```

### 5C: Task Triaging Actions

For inbox items and loose tasks that need categorization:

```markdown
## 📋 TASK TRIAGE (Approve Assignments)

### New Tasks from Inbox
| # | Task | Proposed Assignment | Priority |
|---|------|---------------------|----------|
| T1 | [TASK_FROM_EMAIL] | agent-support | high |
| T2 | [TASK_FROM_MESSAGE] | user | medium |

### Existing Tasks - Proposed Changes
| # | Task | Current | Proposed Change |
|---|------|---------|-----------------|
| T3 | [STALE_TASK] | pending | → move to today, priority: high |
| T4 | [BLOCKED_TASK] | blocked | → unblock, assign to agent |
```

### 5D: Agent Autonomous Actions for Today

**CRITICAL: Propose specific autonomous work for the day.**

```markdown
## 🤖 AGENT WORK TODAY (Approve to Begin)

### Immediate Actions (Will start after approval)
| # | Action | What I'll Do | Estimated Time |
|---|--------|--------------|----------------|
| A1 | Research [TOPIC] | Gather info for [PROJECT], save to projects/[name]/ | 30 min |
| A2 | Draft [DOCUMENT] | Create first draft based on [CONTEXT] | 45 min |
| A3 | Organize [FOLDER] | Clean up and categorize files in [PATH] | 20 min |

### Prep Work (Before your time blocks)
| # | For Your Block | What I'll Prepare | Ready By |
|---|----------------|-------------------|----------|
| P1 | [TIME] [MEETING] | Agenda, talking points, relevant docs | [TIME-30min] |
| P2 | [TIME] [TASK] | Research summary, draft outline | [TIME-15min] |

### Background Tasks (Throughout day)
| # | Task | Triggers/Schedule |
|---|------|-------------------|
| B1 | Monitor [EMAIL/CHANNEL] | Check every 30 min, surface urgent items |
| B2 | Continue [LONG_TASK] | Work on between your blocks |
```

### 5E: Approval Request Format

**End the briefing with a clear approval request:**

```markdown
---

## ⚡ APPROVE ACTIONS

**Reply with item codes to approve (e.g., "E1, C1, C2, A1, A2, P1"):**

### Quick Approve Options:
- **"all"** - Approve everything above
- **"all emails"** - Approve all E# items
- **"all calendar"** - Approve all C# items
- **"all agent"** - Approve all A#, P#, B# items
- **"skip [code]"** - Approve all except specific items

### Or Modify:
- **"edit E1: [your changes]"** - Modify before sending
- **"reschedule C2 to [time]"** - Change proposed time
- **"don't do A3"** - Remove specific action

---

*What would you like me to do?*
```

---

## Phase 6: Post-Approval Execution

**After user approves actions from Phase 5, execute IMMEDIATELY:**

### Calendar Time-Blocking

For each approved user task with a time block:

```
FOR EACH approved_human_task with time_block:
  1. CHECK if calendar event already exists
     → Search for task title in calendar
     → Check time block matches

  2. IF no existing event:
     → CREATE calendar event:
       - Title: [TASK_EMOJI] [TASK_TITLE]
       - Start: [TIME_BLOCK_START]
       - End: [TIME_BLOCK_END]
       - Calendar: [DEFAULT_CALENDAR]
       - Description: [TASK_CONTEXT] + "Prep by agent: [PREP_NOTES]"

  3. CONFIRM creation to user:
     → "Added to calendar: [TIME] - [TASK]"
```

### Agent Autonomous Task Execution

For approved agent-autonomous tasks:

```
FOR EACH approved_autonomous_task:
  1. EXECUTE immediately after approval
     → Begin task work
     → Use relevant skills

  2. UPDATE task status:
     → status: in_progress
     → started_at: [TIMESTAMP]

  3. COMPLETE and log result:
     → Record outcome
     → Note any issues

  4. UPDATE task status:
     → status: done
     → completed_at: [TIMESTAMP]
     → outcome: [BRIEF_SUMMARY]
```

### Agent Support Task Prep

For approved agent-support tasks:

```
FOR EACH approved_support_task:
  1. BEGIN prep work immediately
     → Research, gather materials, draft documents
     → Use relevant skills

  2. HAVE materials ready BEFORE user's time block
     → Complete prep at least 15 min before block starts
     → Save materials to accessible location

  3. SURFACE prepared materials when user reaches that block
     → "For your [TIME] block, I've prepared: [MATERIALS]"
     → Include links/paths to materials
```

### Combined Execution Flow

```
WHEN user approves item(s):

  FOR EACH approved_item:
    IF is_send_reply:
      SEND approved email/message
      CONFIRM: "Sent reply to [RECIPIENT]"

    IF is_calendar_add:
      ADD to calendar
      CONFIRM: "Added [EVENT] at [TIME]"

    IF is_autonomous_task:
      EXECUTE (as above)
      REPORT result when done

    IF is_support_task:
      BEGIN prep immediately
      NOTIFY when ready

    IF is_human_task:
      CREATE calendar event (as above)
      EXECUTE support prep (as above)
```

---

## Configuration

```yaml
# Customize for your setup

morning_review:
  scheduled_time: [TIME, e.g., "08:00"]
  timezone: [TIMEZONE]
  
weather:
  location: [CITY, STATE/COUNTRY]
  
calendar:
  ids:
    - [CALENDAR_ID_1]
    - [CALENDAR_ID_2]
    
email:
  skill: skills/email/SKILL.md
  
messages:
  platforms:
    - [PLATFORM_1]  # e.g., imessage
    - [PLATFORM_2]  # e.g., telegram

time_blocks:
  - name: [BLOCK_NAME]
    time: [START]-[END]
    capacity: [description]
    task_types: [what fits]
```

---

## Dependencies

- `skills/email/SKILL.md` for email processing
- Calendar integration for events
- Weather API/tool
- Message platform integrations
- Task system structure

## Output Format

The briefing format above, delivered via [PRIMARY_CHANNEL].

## State

Track in `.state/morning-review-state.json`:
```json
{
  "lastReviewDate": "2025-01-28",
  "itemsApproved": ["email-1", "task-3"],
  "supportTasksScheduled": ["prep-meeting-abc"]
}
```

---

## Timing Considerations

```
IDEAL flow:

  [MORNING_TIME]:
    Morning review sent to user
    
  [MORNING_TIME + 30min]:
    User reviews over coffee
    Approves items
    
  [FIRST_BLOCK_START]:
    Agent has already prepped
    User begins first task with materials ready
```

---

*The morning review sets the tempo for the day. A good briefing means [USER_NAME] knows exactly what to focus on and has support ready.*
