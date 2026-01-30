# Stage 7: Heartbeat & Workflow Configuration

> Configure the heartbeat protocol, morning/evening review timing, and daily workflow patterns. Creates HEARTBEAT.md and finalizes AGENTS.md.

**Time:** 10-15 minutes
**Creates:** HEARTBEAT.md, AGENTS.md
**Dependencies:** All previous stages

---

## ⚠️ CRITICAL: Mandatory Questions

**You MUST ask ALL questions in this stage VERBATIM and IN SEQUENCE.**

Do not skip questions. Do not paraphrase. Do not assume answers.
Every `Q:` block below is MANDATORY. See `onboarding-architecture.md` for full protocol.

---

## Pre-Stage Check

1. Read `.state/onboarding-state.json`
2. Check `files_to_skip`
3. Update `current_stage` to `8` when complete

---

## Understanding the Heartbeat (Explain to User)

Before asking questions, walk through what the heartbeat actually does:

### The Heartbeat Concept

The heartbeat is your agent's regular check-in. Every X minutes (or when you trigger it manually), the agent runs through a sequence of checks and surfaces anything needing your attention.

### What Happens During a Heartbeat

**The 7 Phases (in order):**

| Phase | Name | What It Does |
|-------|------|--------------|
| **0** | Time Block | Checks SCHEDULE.md, determines current block (deep work, buffer, etc.) |
| **1** | Calendar | Fetches upcoming events, flags meetings starting within 2 hours |
| **2** | Tasks | Surfaces tasks relevant to current time block |
| **3** | Email | Processes unread emails, drafts replies for important ones |
| **4** | Messages | Checks messaging platforms, drafts responses |
| **5** | Surface | Combines everything into one update for you |
| **6** | Agent Tasks | Works on autonomous tasks, preps materials for upcoming blocks |
| **7** | Scheduling | Handles meeting requests found in messages/email |

### Time-Based Routing

The heartbeat routes to different modes based on time:

```
[WAKE_TIME] → Morning Review Mode (full daily briefing)
[After morning] → Daytime Mode (standard heartbeat)
[EVENING_START] → Evening Review Mode (day summary)
[SLEEP_TIME] → Nighttime Mode (silent, agent works alone)
```

### Silent Heartbeats

If nothing needs your attention (no urgent emails, no upcoming meetings, tasks on track), the agent just outputs:

```
HEARTBEAT_OK
```

This means: "Everything's fine, nothing needs you right now."

### Example Output

Show user an example heartbeat:

```markdown
📍 **Deep Work Block** — 45 min remaining

## 📅 Calendar
Meeting with [colleague] at 2:00 PM (in 90 min)
→ I've prepared meeting notes template

## 📋 Tasks for This Block
- [ ] Finish proposal draft 🤖 (research ready in projects/startup/)
- [ ] Review contract 👤

## 📧 Emails Needing Reply

📧 **From:** [Contact Name]
**Subject:** Partnership proposal
**Summary:** Wants to discuss collaboration on the ML project

**DRAFT REPLY:**
> Thanks for reaching out! I've reviewed the proposal and I'm interested...

---

**Next block:** Buffer at 12:00
**Agent prepping:** Talking points for [colleague] call
```

### Confirm Understanding

```
Question: "This is how heartbeats work. Make sense?"
Options:
  - "Yes, let's configure it"
  - "Show me another example"
  - "What if I don't want email checked?"
  - "What about messages?"
```

---

## Information to Gather

### Heartbeat Timing

| Field | Default | Options | Maps To |
|-------|---------|---------|---------|
| `heartbeat_interval` | 30 min | 15, 30, 60 min, manual only | AGENTS.md, config |
| `heartbeat_trigger` | automatic (Clawdbot) / manual (Claude Code) | automatic, manual | HEARTBEAT.md |
| `quiet_hours[]` | None | Times for zero non-urgent interruptions | HEARTBEAT.md |

**Questions:**

```
Q: "How often should I check in?" (For Clawdbot users)
Header: "Interval"
Options:
  - "Every 15 minutes" - Frequent, real-time feel
  - "Every 30 minutes (Recommended)" - Balanced
  - "Every 60 minutes" - Less frequent
  - "Manual only" - You trigger when you want
```

```
Q: "For Claude Code: Heartbeats are triggered manually. Use /heartbeat or say 'heartbeat'.
    How often do you plan to check in?"
Header: "Frequency"
Options:
  - "Frequently (every hour or so)"
  - "A few times a day"
  - "Morning and evening only"
  - "When I need it"
```

This helps calibrate expectations rather than actual interval.

### Morning Review

| Field | Default | Maps To |
|-------|---------|---------|
| `morning_review_trigger` | automatic (ClawdBot) / manual (Claude Code) | HEARTBEAT.md |
| `morning_review_depth` | full (15 min) | skills/morning-review/SKILL.md |

Depth options: quick (5 min), full (15 min), comprehensive (30 min)

### Evening Review

| Field | Default | Maps To |
|-------|---------|---------|
| `evening_review_trigger` | when_active | HEARTBEAT.md |

Trigger options: manual, automatic, when_active

### Heartbeat Content

| Field | Default | Maps To |
|-------|---------|---------|
| `heartbeat_checks[]` | email, calendar, messages, tasks | HEARTBEAT.md |
| `silent_heartbeat` | completely_silent | HEARTBEAT.md |

**Questions:**

```
Q: "What should I check during heartbeats?"
Header: "Checks"
multiSelect: true
Options:
  - "Email inbox" - Process unread, draft replies
  - "Calendar" - Upcoming events, conflicts
  - "Tasks" - Surface priorities by time block
  - "Messages" - iMessage, Slack, etc. (if configured)

Additional suggestions if custom: weather, GitHub notifications, RSS/news
```

```
Q: "When nothing needs your attention, what should I do?"
Header: "Silent mode"
Options:
  - "Stay completely silent (Recommended)" - Just HEARTBEAT_OK
  - "Quick all-clear message" - "All clear: 0 emails, 0 tasks urgent"
  - "Always show status" - Full status even when empty
```

### Workflow Patterns

| Field | Default | Maps To |
|-------|---------|---------|
| `prep_lead_time` | 30 min | HEARTBEAT.md |
| `task_surfacing` | by_block | HEARTBEAT.md, SCHEDULE.md |
| `task_progress_updates` | on_completion | HEARTBEAT.md |

### Approval Workflow

| Field | Default | Maps To |
|-------|---------|---------|
| `approval_format` | numbered | AUTONOMY.md |
| `approval_timeout_important` | wait indefinitely | AUTONOMY.md |
| `approval_timeout_routine` | 24 hours | AUTONOMY.md |

Format options: numbered (reply with numbers), sequential (one at a time), batch (approve all option)

### Notification Channel

| Field | Default | Maps To |
|-------|---------|---------|
| `primary_channel` | chat | Heartbeat output |

Options: chat, files, both

---

## Files to Create

### HEARTBEAT.md

Use template: `templates/workspace/HEARTBEAT.md`

Key sections:
- Git commit check (always first)
- Time check (route to nighttime/morning/evening/daytime mode)
- Daytime heartbeat protocol phases:
  - Phase 0: Time block awareness
  - Phase 1: Calendar check
  - Phase 2: Task surfacing by block
  - Phase 3: Email processing
  - Phase 4: Message processing
  - Phase 5: Surface to chat
  - Phase 6: Agent tasks (prep, progress, update state)
- Silent heartbeat behavior

### AGENTS.md (Master File)

Use template: `templates/workspace/AGENTS.md`

This file ties everything together. Key sections:
- Every session startup protocol
- Primary optimization function
- Operating modes (daytime/nighttime)
- Where things live (memory, tasks, projects, skills)
- Heartbeat reference
- Safety guidelines
- External vs internal actions
- Version control guidelines

Key placeholders from all previous stages:
- Identity: `[USER_NAME]`, `[PRIMARY_GOAL]`
- Schedule: `[WAKE_TIME]`, `[SLEEP_TIME]`, `[HEARTBEAT_INTERVAL]`
- Integrations: Tool references
- Skills: Skill index
- Autonomy: Tier summaries

### .state/heartbeat-state.json

Use template from `templates/state/heartbeat-state.template.json` or create:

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

---

## Skip Conditions

- Can skip: Detailed surfacing rules (use defaults)
- Can skip: Approval format (use numbered)
- Cannot skip: Heartbeat interval
- Cannot skip: Review timing

---

---

## ✅ VERIFICATION CHECKLIST (MANDATORY)

**STOP. Before proceeding to Stage 8, verify ALL questions were asked:**

### Heartbeat Education
| ID | Question | Asked? |
|----|----------|--------|
| Q7.1 | "This is how heartbeats work. Make sense?" | ☐ |

### Heartbeat Timing
| ID | Question | Asked? |
|----|----------|--------|
| Q7.2 | (Clawdbot) "How often should I check in?" | ☐ or N/A |
| Q7.3 | (Claude Code) "For Claude Code: Heartbeats are triggered manually. How often do you plan to check in?" | ☐ or N/A |

### Heartbeat Content
| ID | Question | Asked? |
|----|----------|--------|
| Q7.4 | "What should I check during heartbeats?" | ☐ |
| Q7.5 | "When nothing needs your attention, what should I do?" | ☐ |

**Note:** Q7.2 is for Clawdbot users, Q7.3 is for Claude Code users. Mark N/A for the platform not being used.

**If ANY checkbox is unchecked (and applicable), GO BACK and ask that question NOW.**

**Log to state:**
```json
{
  "questions_asked": {
    "stage_7": ["Q7.1", "Q7.2", "Q7.3", "Q7.4", "Q7.5"]
  }
}
```

---

## 🛑🛑🛑 MANDATORY STAGE COMPLETION ENFORCEMENT 🛑🛑🛑

**BEFORE PROCEEDING TO THE NEXT STAGE, YOU MUST:**

### 1. REVIEW ALL ANSWERS COLLECTED

List out EVERY piece of information you gathered from the user in this stage. Do not proceed until you can account for all data collected.

### 2. VERIFY ALL RELEVANT FILES WERE UPDATED

Check that you have written the collected information to ALL relevant files in the workspace, including but not limited to those explicitly listed in this stage. Think: "Where else in the codebase would this information be useful?"

### 3. VERIFY NO PLACEHOLDERS REMAIN

For any file you modified, confirm that ALL `[PLACEHOLDER]` values have been replaced with the user's ACTUAL answers. Read the files back and check.

### 4. UPDATE ONBOARDING STATE

Ensure `.state/onboarding-state.json` is updated with:
- All questions asked (by ID)
- All answers collected
- Current stage progress

### 5. FIX ANY ISSUES FOUND

If ANY verification fails:
1. Identify what's missing
2. Fix it NOW before proceeding
3. Re-verify

**DO NOT PROCEED TO THE NEXT STAGE UNTIL ALL VERIFICATIONS PASS.**

---

## Next

Show workflow configuration to user.

Then proceed to **Stage 8: Finalization**
