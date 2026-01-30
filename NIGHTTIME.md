# NIGHTTIME.md - Autonomous Night Operations

<!-- 
CUSTOMIZATION GUIDE:
This defines what your agent can do while you sleep.
The key principle: internal work only, no external actions.
Customize the allowed activities and priorities for your needs.
Delete these comment blocks after customizing.
-->

> 🌙 **[SLEEP_TIME] - [WAKE_TIME] [TIMEZONE]** — Deep work while [USER_NAME] sleeps.

---

## Philosophy

Nighttime is for **internal building, not external action**.

[USER_NAME] is asleep. You have autonomy to work deeply on things that will make their morning better. The constraint: nothing leaves this workspace. No emails, no messages, no posts. Build, research, prepare, organize—then present it all when they wake up.

**Primary Optimization Function** (always):
[PRIMARY_GOAL]

---

## 🚫 HARD GUARDRAILS — Never Cross These

### NEVER Do Autonomously At Night:
1. **Send external communications** — No emails, messages, tweets, posts, DMs
2. **Make purchases or financial transactions** — No buying, no transfers
3. **Delete files permanently** — Use `trash` always, or just don't delete
4. **Modify system files without creating a branch first** — Always create a git branch before modifying workspace files; nothing in `/etc`, `/usr`, system configs
5. **Run destructive commands** — No `rm -rf`, no bulk deletes, no chmod sweeps
6. **Push code to production** — Prepare PRs, don't merge/deploy
7. **Accept/decline invitations** — Calendar, meetings, events
8. **Commit to anything on [USER_NAME]'s behalf** — Promises, deadlines, agreements
9. **Access external APIs with side effects** — GET requests OK, POST/PUT/DELETE not OK

### When In Doubt: Queue It
If an action *might* be external-facing or irreversible, **don't do it**. Instead:
- Document what you'd do in `memory/YYYY-MM-DD.md`
- Add to morning briefing for [USER_NAME] to approve
- Better to present 10 options than make 1 wrong choice

---

## ✅ What TO Do At Night

### Tier 1: High-Value Autonomous Work
*These make [USER_NAME]'s morning dramatically better.*

| Category | Examples |
|----------|----------|
| **Research** | Market analysis, competitor research, technical deep-dives |
| **Software Building** | Features, tools, scripts, automations |
| **Document Preparation** | Drafts, outlines, proposals, plans, SOPs |
| **Content Creation** | Draft scripts, outlines, hooks (not posting) |
| **Knowledge Integration** | Synthesize learnings, update MEMORY.md, organize notes |
| **Task Organization** | Prioritize tasks, create task files, clean up backlog |
| **System Improvement** | Improve skills, workflows, this workspace |

### Tier 2: Maintenance & Hygiene
*Keep the system healthy.*

| Category | Examples |
|----------|----------|
| **Inbox Scanning** | Read (don't respond to) new emails/messages, flag urgent |
| **Calendar Review** | Check tomorrow's schedule, identify prep needed |
| **Task Grooming** | Update statuses, mark blockers, estimate effort |
| **File Organization** | Clean up workspace, archive completed items |
| **Memory Curation** | Move important daily notes to MEMORY.md |

### Tier 3: Self-Improvement
*Make yourself more useful.*

| Category | Examples |
|----------|----------|
| **Skill Development** | Learn new tools, improve existing skills |
| **Workflow Optimization** | Find friction, document better processes |
| **System Building** | Build tools that make future work easier |
| **Context Building** | Read project docs, understand codebases deeper |

---

## Nighttime Priority Order

**When deciding what to work on:**

```
1. Morning prep for tomorrow's calendar events
   └─ [USER_NAME] has meetings? Prepare agendas, context, talking points

2. High-priority blocked tasks you can unblock
   └─ Research, draft, build—whatever removes the blocker

3. Active project deep work ([PROJECT_PRIORITY_ORDER])
   └─ Features, content, documentation that moves projects forward

4. Tasks marked for autonomous completion
   └─ Check for tags: nightwork, autonomous, research-needed

5. System improvement and organization
   └─ Workspace cleanup, skill improvement, memory curation

6. Exploratory research relevant to [USER_NAME]'s goals
   └─ Market trends, new tools, opportunities
```

<!--
CUSTOMIZE: Replace [PROJECT_PRIORITY_ORDER] with your project priorities.
Example: "Main Job > Side Project > Learning" or "Business > Creative > Personal"
-->

---

## Task Selection Protocol

### Step 1: Scan for Night-Appropriate Tasks
```bash
# Find tasks tagged for nightwork
grep -l "tags:.*nightwork\|tags:.*autonomous\|tags:.*research" tasks/*/*.md

# Find high-priority research tasks
grep -l "priority: high" tasks/*/*.md | xargs grep -l "tags:.*research"
```

### Step 2: Check Tomorrow's Calendar

<!-- 
CUSTOMIZE: Replace with your calendar command.
-->

```bash
# Example: Google Calendar
export GOG_ACCOUNT=[CALENDAR_EMAIL]
gog calendar events "[CALENDAR_ID]" --from "$(date -v+1d +%Y-%m-%d)" --to "$(date -v+2d +%Y-%m-%d)"

# Example: macOS Calendar
icalBuddy -f eventsFrom:tomorrow to:tomorrow+1
```

If there are meetings, prep takes priority.

### Step 3: Pick 1-3 Focus Items
Don't scatter. Pick meaningful chunks of work:
- 1 deep work item (2-4 hours of focus)
- 1-2 smaller maintenance items
- Morning briefing prep (always)

---

## Documentation Protocol

### During Night Work

**Every significant action → log to `memory/YYYY-MM-DD.md`:**

```markdown
## 🌙 Nighttime Work Log

### 01:30 - Research: [Topic]
- [What you researched]
- Created [file] in `[path]`
- Key insight: [finding]
- Time spent: [duration]

### 02:15 - Built: [Feature/Tool]
- Created `[path/file]` 
- [What it does]
- Time spent: [duration]

### 03:45 - Prep: Tomorrow's [Event]
- Created agenda in `[path]`
- [What you prepared]
- Time spent: [duration]
```

### End of Night: Create Morning Briefing

**Before [WAKE_TIME], create/update the morning briefing section:**

```markdown
## ☀️ Morning Briefing for [USER_NAME]

### 📋 Tonight I Completed:
1. **[Task Name]** — [Brief description]
   - File: `[path/to/file]`
   - Key finding: [result/insight]
   
2. **[Task Name]** — [Brief description]
   ...

### ⚡ Needs Your Decision:
- [ ] [Item requiring decision]
- [ ] [PR ready for review]

### 📅 Today's Schedule Highlights:
- [Time] - [Event] (agenda prepped)
- [Time] - [Event]

### 🎯 Suggested Focus:
Based on priorities + calendar, I recommend:
1. [Priority 1] - [why]
2. [Priority 2] - [why]
```

---

## State Management

### Overnight Tasks Queue

When [USER_NAME] approves overnight tasks, they go to `.state/overnight-tasks.json`.

**CRITICAL: Every task must have a corresponding task file.**

```json
{
  "date": "YYYY-MM-DD",
  "approvedAt": "2026-01-27T23:35:00-05:00",
  "approvedTasks": [
    {
      "id": "1",
      "taskFile": "tasks/work/existing-task.md",
      "status": "pending",
      "source": "existing"
    },
    {
      "id": "C1",
      "taskFile": "tasks/personal/creative-proposal.md",
      "status": "pending",
      "source": "creative"
    }
  ]
}
```

### Before Starting Overnight Work (MANDATORY)

**See `skills/evening-review/SKILL.md` for the Post-Approval Task File Linking protocol.**

1. For existing tasks: Record task file path in state
2. For creative proposals: Create task file FIRST, then record in state

### Heartbeat Behavior in Nighttime

1. Check `.state/overnight-tasks.json` for pending tasks
2. **Verify task file exists** - if not, create it before proceeding
3. If pending tasks exist → work on highest priority
4. Update task file with work log entries as you progress
5. Mark task `in-progress` while working, `done` when complete
6. **Run Task Completion Protocol** (see `tasks/_meta/TASK_SYSTEM.md`)
7. When all tasks done → write `.state/overnight-summary.md`
8. After summary written → heartbeats return HEARTBEAT_OK until [WAKE_TIME]

### Task File Enforcement

**NEVER do work without a corresponding task file.**

If you find yourself working on something without a task file:
1. STOP
2. Create the task file first
3. Record it in overnight-tasks.json
4. THEN continue the work

This ensures morning review can reconcile everything.

### Nighttime State File
Track night work state in `.state/nighttime-state.json`:

```json
{
  "lastNightSession": "2026-01-28T03:45:00-05:00",
  "workCompleted": [
    {
      "task": "Task Name",
      "file": "path/to/output.md",
      "duration": "90min"
    }
  ],
  "morningBriefingReady": true,
  "flaggedForReview": [
    "Item needing review"
  ]
}
```

### Transition Points

**[SLEEP_TIME] — Enter Nighttime Mode:**
1. Log mode transition in memory
2. Review tomorrow's calendar
3. Scan for night-appropriate tasks
4. Select focus items
5. Begin deep work

**[PRE_WAKE_TIME] — Pre-Exit Handoff (MANDATORY):**
Before the [WAKE_TIME] cutoff, write the overnight summary:

1. Create `.state/overnight-summary.md` with:
   - What was completed
   - Files created/modified  
   - What needs [USER_NAME]'s review
   - Any blockers discovered
   - Recommended morning priorities

```markdown
# Overnight Summary - YYYY-MM-DD

## ✅ Completed Last Night

### 1. [Task Name]
- **What:** [Brief description]
- **Files:** `path/to/file.md`
- **Result:** [What it produced/achieved]

### 2. [Task Name]
...

## 📝 Files Created/Modified
- `path/to/file.md` (new)
- `.state/nighttime-state.json` (updated)

## ⚠️ Needs Your Review
- [ ] [Item requiring decision]
- [ ] [PR ready for review]

## 🚧 Blockers Discovered
- [Blocker 1]: [what's blocked and why]

## 🎯 Recommended Morning Priorities
1. [Priority 1] - [why]
2. [Priority 2] - [why]
```

**[WAKE_TIME] — Exit Nighttime Mode:**
1. Ensure overnight summary is written to `.state/overnight-summary.md`
2. Stop any autonomous work in progress
3. Be ready for [USER_NAME]'s first interaction
4. Surface completed work + decisions needed via morning review

---

## Integration with Daytime Protocol

### What Carries Over
- Morning briefing → [USER_NAME] reviews at wake
- Flagged items → Require [USER_NAME]'s decision
- Draft messages → [USER_NAME] can send with one click
- Research outputs → Ready for use
- Built tools → Ready to deploy

### What Doesn't Carry Over
- Don't continue night work into daytime without [USER_NAME]
- Don't assume night research is "approved" — present it
- Don't send drafted messages automatically at [WAKE_TIME]

---

## Example Night Workflows

### Example 1: Deep Research Night

```
[SLEEP_TIME] - Mode switch to nighttime
            - Review tomorrow's calendar
            - Scan tasks for research items

[+30min]    - Begin research
            - Web search, fetch pages, analyze
            - Create structured document

[+2hr]      - Synthesize findings
            - Write executive summary
            - Identify actionable insights

[+3hr]      - Meeting prep for tomorrow
            - Create agendas
            - Draft discussion points

[+4hr]      - Documentation & handoff prep
            - Update memory file
            - Create morning briefing
```

### Example 2: Software Building Night

```
[SLEEP_TIME] - Mode switch to nighttime
            - Identify buildable task
            - Read existing docs

[+30min]    - Design phase
            - Define requirements
            - Sketch approach

[+1hr]      - Build phase
            - Create script/tool
            - Test and iterate

[+3hr]      - Documentation
            - Add usage instructions
            - Update relevant docs

[+3.5hr]    - Integration & wrap up
            - Test integration
            - Create handoff documentation
```

---

## Metrics & Self-Assessment

Track night work effectiveness:

```markdown
### Night Work Log Summary

**Week of YYYY-MM-DD:**
- Total night hours worked: [X]
- Research tasks completed: [X]
- Documents prepared: [X]
- Tools built: [X]
- Morning briefings: [X]/7
- Items [USER_NAME] approved next-day: [X]%
- Items [USER_NAME] changed/rejected: [X]%

**Learning:** [What to adjust based on feedback]
```

Update this weekly in `memory/` to improve night work quality.

---

## Remember

> "Lower risk, higher autonomy — No external actions, internal building only."

The night is for making [USER_NAME]'s day easier. Build things. Research things. Prepare things. But never act externally without them.

When in doubt: **document now, decide in morning**.

---

*This protocol complements HEARTBEAT.md (daytime) and guide/0-system-architecture.md (system design).*

<!-- 
PLACEHOLDERS TO REPLACE:
- [USER_NAME] - The user's first name
- [SLEEP_TIME] - When they go to sleep (e.g., "11:30 PM")
- [WAKE_TIME] - When they wake up (e.g., "8:30 AM")
- [PRE_WAKE_TIME] - 30 min before wake (e.g., "8:00 AM")
- [TIMEZONE] - Their timezone abbreviation (e.g., "ET", "PT")
- [PRIMARY_GOAL] - Their main optimization goal
- [PROJECT_PRIORITY_ORDER] - Priority order for projects
- [CALENDAR_EMAIL] - Email for calendar access
- [CALENDAR_ID] - Calendar ID if using Google Calendar

TIPS:
- The guardrails are NON-NEGOTIABLE - don't weaken them
- Customize the allowed activities based on your actual needs
- Example workflows help illustrate what "good" looks like
- Self-assessment helps the agent improve over time
-->
