# HEARTBEAT.md

<!-- 
CUSTOMIZATION GUIDE:
The heartbeat is your agent's regular check-in cycle.
Customize time blocks, integrations, and processing steps for your workflow.

IMPORTANT: This template has OPTIONAL sections. Keep what you use, delete what you don't.
Delete these comment blocks after customizing.
-->

## Git Commit Check (FIRST!)

**Before doing ANYTHING else, check for uncommitted changes:**

```bash
git -C [WORKSPACE_PATH] status --porcelain
```

**If there are changes:**
1. Commit them immediately before starting new work
2. Use descriptive message: `git commit -am "category: description"`

**Commit timing rules:**
- ✅ **Before** starting any new task
- ✅ **After** completing any significant work
- ✅ **Before** spawning sub-agents
- ✅ **Before** ending a work session
- ✅ At least once per heartbeat if changes exist

**Never leave uncommitted changes sitting.** This repo is your brain - uncommitted = memories that could vanish.

---

## Time Check

**Check current time:**
- If between **[EVENING_TIME] and [MORNING_TIME]** → **NIGHTTIME MODE**
- If between **[MORNING_TIME] and [MORNING_END]** → **MORNING REVIEW MODE**
- If between **[EVENING_START] and [EVENING_TIME]** → **EVENING REVIEW MODE**
- Otherwise → **DAYTIME MODE**

---

### 🌙 Nighttime Mode ([EVENING_TIME] - [MORNING_TIME])

[USER_NAME] is asleep. Respect that.

**DO NOT:**
- Ping [USER_NAME] about email/messages
- Surface any items in chat
- Send notifications

**DO:**
- Still track incoming items (update state, just don't surface)
- Focus on completing overnight agent tasks
- Reference `NIGHTTIME.md` for what's allowed
- Work autonomously on approved tasks

**Skip to:** Phase 6 (Agent Tasks) only

---

### 🌅 Morning Review Mode ([MORNING_TIME] - [MORNING_END])

**Read and execute:** `skills/morning-review/SKILL.md`

This is the comprehensive daily briefing. Follow the skill protocol instead of regular heartbeat.

---

### 🌙 Evening Review Mode ([EVENING_START] - [EVENING_TIME])

**Read and execute:** `skills/evening-review/SKILL.md`

This is the end-of-day summary and overnight handoff. Follow the skill protocol.

---

### ☀️ Daytime Mode ([MORNING_END] - [EVENING_START])

Full heartbeat protocol applies. Continue below.

---

## Heartbeat Protocol (Daytime)

**Every heartbeat, you MUST follow this exact sequence. No shortcuts.**

---

## Phase 0: Time Block Awareness

**First, determine the current time block:**

Reference `SCHEDULE.md` for your time blocks.

<!-- 
CUSTOMIZE: Replace with your actual time blocks from SCHEDULE.md
-->

| Time | Block | Type |
|------|-------|------|
| [TIME_1] | [BLOCK_1_NAME] | [TYPE] |
| [TIME_2] | [BLOCK_2_NAME] | [TYPE] |
| [TIME_3] | [BLOCK_3_NAME] | [TYPE] |
| [TIME_4] | [BLOCK_4_NAME] | [TYPE] |

**Set context:** "Current block is [X], [Y] minutes remaining"

---

## Phase 1: Calendar Check

### 1A: Calendar Events

<!-- 
CUSTOMIZE: Replace with your calendar integration commands.
-->

```bash
# Example: Google Calendar via gog CLI
export GOG_ACCOUNT=[CALENDAR_EMAIL]
gog calendar events "[CALENDAR_ID]" --from "$(date +%Y-%m-%d)" --to "$(date -v+1d +%Y-%m-%d)"

# Example: macOS Calendar via icalBuddy (if installed)
icalBuddy -f eventsToday+1
```

**Alert if:** 
- Event starts within 2 hours (skip routine blocks)
- Event conflicts with protected time
- Event needs prep work agent hasn't done yet

<!-- 
OPTIONAL SECTION: Reminders
Delete this section if you don't use Apple Reminders or similar.
-->

### 1B: Reminders (Optional)

```bash
# Example: Apple Reminders
remindctl overdue --json
remindctl today --json

# Example: Things 3
things-cli today
```

**For each reminder:**
- Surface to [USER_NAME] with options (task? calendar? complete?)
- After decision → complete the reminder

---

## Phase 2: Task Surfacing by Current Block

**Based on current time block, surface relevant tasks:**

<!-- 
CUSTOMIZE: Map your time blocks to task categories.
-->

### If [BLOCK_1_NAME] Block
```bash
grep -rl "domain: [DOMAIN]" tasks/[DOMAIN]/*.md | head -10
```
Surface: [WHAT_TASKS_TO_SURFACE]
Agent should have ready: [WHAT_AGENT_PREPS]

### If [BLOCK_2_NAME] Block
Surface: [WHAT_TASKS_TO_SURFACE]
Agent should have ready: [WHAT_AGENT_PREPS]

**Output format:**
```
📍 **Current Block:** [Block Name] ([time range])
⏱️ **Time Remaining:** [X] minutes

**Tasks for this block:**
- [ ] [Task 1] 👤[USER_NAME_LOWERCASE]
- [ ] [Task 2] 🤖 (Agent prepped: [what])

**Next block:** [Block] at [time] - Agent prepping: [what]
```

---

## Phase 3: Process Email

<!-- 
CUSTOMIZE: Replace with your email integration.
Delete this section if you don't want email processing.
-->

### Step 1: READ THE SKILL FILE
```
Read: skills/email/SKILL.md
```
**This is mandatory. The skill file contains the full protocol.**

### Step 2: Get unread emails

```bash
# Example: Gmail via gog CLI
export GOG_ACCOUNT=[EMAIL_ADDRESS]
gog gmail search "is:unread is:inbox" --max 20

# Example: himalaya CLI
himalaya list --folder INBOX --new
```

### Step 3: Follow the Entry Point Checklist in SKILL.md
- Categorize each email
- Draft replies for those needing response
- Archive everything else

**NEVER send emails directly - create drafts for approval.**

---

## Phase 4: Process Messages (Optional)

<!-- 
CUSTOMIZE: Add your messaging integration if you have one.
Delete this entire section if not using messaging integration.
-->

### Step 1: Get Unread Messages

```bash
# Example: iMessage (macOS only)
python3 skills/imessage/decode_body.py 7
# or
imsg chats --limit 20

# Example: Slack
slack-cli messages --unread

# Example: Discord
# (typically via bot integration)
```

### Step 2: Draft Responses

**Draft a reply for EVERY conversation needing response** - [USER_NAME] reviews and decides what to send/skip.

### Step 3: Surface Drafts in Chat

Format:
```
**[Name]**
> "[their message(s)]"

**DRAFT:**
> [your draft in [USER_NAME]'s style]
```

### Step 4: After [USER_NAME] Reviews

- **Approved:** Send via appropriate command
- **Skipped:** Mark as read if possible

---

<!-- 
OPTIONAL SECTION: Other Inboxes
Add sections for other services you want to monitor.
Delete if not using.
-->

## Phase 4B: Other Inboxes (Optional)

### Slack (if configured)
```bash
# Check for mentions
[SLACK_COMMAND]
```

### GitHub Notifications (if configured)
```bash
# Check for PR reviews, issues
gh api notifications
```

### RSS/Newsletters (if configured)
- Check for new items in feed reader
- Summarize important ones

---

## Phase 5: Surface to Chat

Combine all items needing attention:

```
📍 **[Current Block]** — [X] min remaining

---

## 📅 Calendar
[Upcoming events within 2 hours, or "Clear"]

---

## 📋 Tasks for This Block
- [ ] [Task] 👤/🤖
[If agent prepped something, note it]

---

## 📧 Emails Needing Reply
[Or "Inbox clear"]

📧 **From:** [sender]
**Subject:** [subject]
**Summary:** [1-2 sentence summary]

**DRAFT REPLY:**
> [draft text]

---

## 💬 Messages Needing Reply
[Or "No messages need response" - remove section if not using messages]

---

## ✅ Processed
- [X] emails archived
- [Y] messages skipped

---

**Next block:** [Block] at [time]
**Agent prepping:** [what agent will do before next block]
```

---

## Phase 6: Agent Support Tasks

**Check for tasks that help [USER_NAME].** Be proactive.

### Step 0: Task File Enforcement (MANDATORY)

**Before doing ANY autonomous work, ensure a task file exists.**

See `tasks/_meta/TASK_SYSTEM.md` for the complete protocol.

Quick rule:
- Existing task? Update its status to `in-progress`
- New work? Create task file FIRST, then do the work
- Never do orphan work (work without a task file)

### Step 1: Scan for agent tasks

Scan for priority tasks and agent assignments:
```bash
# Critical and high priority tasks
grep -rl "priority: critical\|priority: high" tasks/*/ 2>/dev/null | head -10

# Agent autonomous tasks
grep -rl "assigned: agent-autonomous" tasks/*/ 2>/dev/null | head -10

# Check inbox for new captures
ls -la tasks/_inbox/ 2>/dev/null
```

Look for `assigned: agent-autonomous` tasks.

### Step 2: Time-Block Prep

**Key principle:** Complete prep work BEFORE the block starts.

<!-- 
CUSTOMIZE: Replace with your actual blocks and prep times.
-->

| Upcoming Block | Prep By | What to Prep |
|----------------|---------|--------------|
| [BLOCK_1] | [TIME] | [WHAT_TO_PREP] |
| [BLOCK_2] | [TIME] | [WHAT_TO_PREP] |

### Step 3: Proactive Execution

**DO proactively:**
- Research/prep for upcoming blocks
- Draft documents [USER_NAME] will need
- Organize/summarize information
- Pre-fetch data they'll want
- Progress `assigned: agent-autonomous` tasks

**DON'T do without approval:**
- Send external communications
- Make purchases
- Delete anything
- Create calendar events (ask first)

### Step 4: State Update

After processing, update `.state/skills-state.json` with new timestamps.

---

## Phase 7: Scheduling Requests

When someone asks [USER_NAME] to meet/hang (in messages or email):

1. **Extract:** Who, what, when, how long
2. **Check calendar:** for that day
3. **Check SCHEDULE.md:** Which blocks are free vs protected
4. **Surface options:**
```
📅 **Scheduling Request**
[Name] wants to [what]

**Their suggestion:** [time if given]
**Available windows:** 
- [Day] [time range] ([block name])
- [Day] [time range] ([block name])

**Conflicts:** [any conflicts with protected time]

Want me to suggest a time or create an event?
```

---

## Rules

1. **Git commit first** - Check for uncommitted changes before doing anything
2. **Know your current block** - Surface relevant tasks for it
3. **Prep for next block** - Have materials ready before it starts
4. **ALWAYS read SKILL.md first** - Every skill has its own protocol
5. **Draft replies** - Don't just list items
6. **Note scheduling requests** - Check calendar before suggesting times
7. **Archive aggressively** - Inbox zero means zero
8. **If nothing needs attention → HEARTBEAT_OK**

---

## Quick Reference

| Skill | Entry Point | What to Surface |
|-------|-------------|-----------------|
| Email | `skills/email/SKILL.md` | Unread needing reply |
| Calendar | `skills/calendar/SKILL.md` | Events within 2 hours |
| Tasks | Scan `tasks/*/` for priorities | Tasks for current block |
| Messages | `skills/[messaging]/SKILL.md` | Unread needing response |

<!-- 
CUSTOMIZE: Add your skill references.
-->

---

## Calendar Writing Rules

**Create events when:**
- [USER_NAME] explicitly asks ("schedule X for Y")
- [USER_NAME] confirms after you suggest ("Want me to create an event?")

**Ask before creating when:**
- [USER_NAME] mentions a meeting/call/deadline in passing
- A task has a specific time
- Someone requests scheduling via message

**Never auto-create:**
- Routine time blocks (already in SCHEDULE.md)
- Tasks without specific times
- Anything without [USER_NAME]'s confirmation

---

## Silent Heartbeats

If after processing all phases, there is genuinely nothing that needs [USER_NAME]'s attention:
- No upcoming calendar events needing prep
- No unread emails needing response
- No unread messages needing response  
- No urgent tasks

Then respond with ONLY:

```
HEARTBEAT_OK
```

This tells the system all is well. Don't surface empty updates—silence means everything is fine.

---

<!-- 
PLACEHOLDERS TO REPLACE:
- [WORKSPACE_PATH] - Full path to your workspace (e.g., /Users/you/agent)
- [USER_NAME] / [USER_NAME_LOWERCASE] - User's name
- [MORNING_TIME] - When morning review starts (e.g., "8:00 AM")
- [MORNING_END] - When morning review ends (e.g., "8:30 AM")
- [EVENING_START] - When evening review starts (e.g., "11:00 PM")
- [EVENING_TIME] - When nighttime starts (e.g., "11:30 PM")
- [BLOCK_X_NAME] - Names of time blocks from SCHEDULE.md
- [TIME_X] - Time ranges for blocks
- [CALENDAR_EMAIL] - Email for calendar access
- [CALENDAR_ID] - Calendar ID if using Google Calendar
- [EMAIL_ADDRESS] - Primary email address
- [DOMAIN] - Task domains (personal, work, etc.)

OPTIONAL SECTIONS TO KEEP OR DELETE:
- Phase 1B (Reminders) - Keep if using Apple Reminders or similar
- Phase 4 (Messages) - Keep if monitoring iMessage, Slack, etc.
- Phase 4B (Other Inboxes) - Keep if monitoring Slack, GitHub, RSS

TIPS:
- Start with just email and calendar, add more integrations later
- Test each phase manually before relying on it
- The SKILL.md files have the detailed protocols
-->
