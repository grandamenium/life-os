---
name: morning-review
description: Daily briefing protocol. Boot up the day with context, tasks, and a clear plan. Use when user says "morning review", "what's the plan today", or at scheduled morning time.
---

# Morning Review Skill

> The daily briefing protocol. Boot up the day with context, tasks, and a clear plan.

## Trigger

- Scheduled at [MORNING_REVIEW_TIME]
- Manual: "morning review" or "what's the plan today?"

## Entry Point Checklist

1. **Gather Context**
   - Read overnight summary (if any)
   - Load today's calendar
   - Check weather

2. **Reconcile Overnight Work (MANDATORY)**
   - Check `.state/overnight-tasks.json` for completed tasks
   - Verify each completed task has a task file
   - Detect orphan work (files modified without task files)
   - Create retroactive task files for any orphan work

3. **Process Communication Backlog**
   - Process unread emails
   - Process unread messages

4. **Surface Tasks by Time Block**
   - What [USER_NAME] should do
   - What agent will prepare
   - What agent will do autonomously

5. **Compile and Deliver Briefing**

6. **Execute Approved Items**

---

## Reconciliation Protocol (Step 2 Detail)

### Check Overnight State
```bash
cat .state/overnight-tasks.json 2>/dev/null
```

### Verify Task Files Exist
For each completed task in overnight state:
- Confirm task file exists at recorded path
- Confirm task file has `status: done`
- If missing: FLAG for review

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

---

## Configuration

```yaml
morning_review:
  scheduled_time: "[MORNING_REVIEW_TIME]"
  timezone: [TIMEZONE]

weather:
  location: "[LOCATION]"

calendar:
  ids:
    - [PRIMARY_EMAIL]

email:
  skill: skills/email/SKILL.md

messages:
  platforms:
    - imessage

time_blocks:
  - name: Morning Deep Work
    time: [MORNING_WORK_START] - [PROTECTED_START]
    capacity: 1-2 major tasks, significant progress
    task_types: focused building, coding, complex tasks

  - name: Admin & Meetings
    time: [PROTECTED_END] - [EVENING_WORK_START]
    capacity: Meetings, emails, 10-20 admin items
    task_types: calls, emails, lighter tasks

  - name: Evening Deep Work
    time: [EVENING_WORK_START] - [EVENING_REVIEW_TIME]
    capacity: 1 major task or continued work
    task_types: second focus block, building
```

---

## Briefing Format

```markdown
# Morning Briefing - [WEEKDAY], [DATE]

## Weather
[Current conditions], high [X]/low [Y]
[Any alerts or notable conditions]

## Today's Calendar
[TIME] - [Event] [with who, where if relevant]
[TIME] - [Event]

---

## Email Summary
[X] processed
- [Count] archived (newsletters, notifications)
- [Count] converted to tasks
- [Count] need your reply:
  - [Sender] - [Subject]
    Draft: [brief preview]

## Messages
[X] unread
- [Sender]: [Preview]
  Draft: [response]

---

## Today's Tasks

### Your Tasks (Time-Blocked)

| Time | Task | Prep Status |
|------|------|-------------|
| [TIME_BLOCK] | [TASK_TITLE] | [Ready/In Progress/Pending] |

### Support Tasks (I'll Help With)

| Task | My Role | Ready By |
|------|---------|----------|
| [TASK_TITLE] | [WHAT_AGENT_DOES] | [TIME] |

### Autonomous Tasks (I'll Handle)

| Task | Status |
|------|--------|
| [TASK_TITLE] | Will execute after approval |
```

**STOP - Proceed to Action Proposals before delivering.**

---

## Action Proposals (MANDATORY)

**The morning review is INCOMPLETE without action proposals. You MUST propose concrete actions.**

### Inbox Actions
```markdown
## 📥 INBOX ACTIONS (Approve to Execute)

| # | Action | Details |
|---|--------|---------|
| E1 | ✉️ Send reply | To: [SENDER] Re: [SUBJECT] |
| E2 | 📁 Archive | [X] newsletters, [Y] notifications |
| M1 | 💬 Send reply | To: [CONTACT] - [PREVIEW] |
```

### Calendar Scheduling
```markdown
## 📅 CALENDAR SCHEDULING (Approve to Add)

| # | Task | Proposed Time Block | Duration |
|---|------|---------------------|----------|
| C1 | [TASK] | [BLOCK] ([TIME]) | [X] hrs |
| C2 | Meeting prep | Before [MEETING] | 30 min |
```

### Task Triage
```markdown
## 📋 TASK TRIAGE (Approve Assignments)

| # | Task | Assignment | Priority |
|---|------|------------|----------|
| T1 | [NEW_TASK] | agent-support | high |
| T2 | [TASK] | user | medium |
```

### Agent Work Today
```markdown
## 🤖 AGENT WORK TODAY (Approve to Begin)

| # | Action | What I'll Do | Time |
|---|--------|--------------|------|
| A1 | Research [TOPIC] | Gather info for [PROJECT] | 30 min |
| A2 | Draft [DOC] | Create first draft | 45 min |
| P1 | Prep [MEETING] | Agenda, talking points | Before [TIME] |
```

### Approval Request
```markdown
---

## ⚡ APPROVE ACTIONS

Reply with codes (e.g., "E1, C1, A1, P1") or:
- **"all"** - Approve everything
- **"all agent"** - Approve all A#, P# items
- **"edit E1: [changes]"** - Modify before executing

*What would you like me to do?*
```

---

## Post-Approval Execution

After approval, IMMEDIATELY:

1. **Send approved emails/messages** (E#, M# items)
2. **Add approved events to calendar** (C# items)
3. **Create/update task files** (T# items)
4. **Begin agent work** (A#, P# items)
5. **Confirm all actions taken**

```
✅ Actions Complete:
- Sent reply to [SENDER]
- Added [TASK] to calendar at [TIME]
- Created task file: tasks/[domain]/[task].md
- Started: Research on [TOPIC]
- Preparing: [MEETING] materials (ready by [TIME])
```

---

## Dependencies

- `skills/email/SKILL.md` for email processing
- Calendar integration (gog)
- Weather API/tool
- iMessage integration (imsg)
- Task system structure

---

*The morning review sets the tempo for the day. A good briefing means [USER_NAME] knows exactly what to focus on and has support ready.*
