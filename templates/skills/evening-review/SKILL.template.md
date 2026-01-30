---
name: evening-review
description: End-of-day protocol. Summarize the day, update memory, and propose overnight work. Use when user says "evening review", "wrap up the day", or at scheduled evening time.
---

# Evening Review Skill

> End-of-day protocol. Summarize the day, update memory, and propose overnight work.

## Trigger

- Scheduled at [EVENING_TIME] (typically 10:30-11:30 PM)
- Manual: "evening review" or "let's wrap up the day"
- Before transitioning to nighttime mode

## Entry Point Checklist

1. **Summarize the Day**
   - What was completed
   - What's still pending
   - Any blockers

2. **Self-Evaluation**
   - How useful was the agent today?
   - Key learnings

3. **Prepare Tomorrow**
   - Preview tomorrow's calendar
   - Identify prep needed

4. **Propose Overnight Work**
   - Tasks for autonomous work
   - Get approval

5. **Update Memory**
   - Log the day
   - Update long-term memory if needed

6. **Transition to Night Mode**

---

## Phase 1: Day Summary

### Completed Tasks
```
SCAN tasks marked done today
LIST with brief outcomes

Format:
✅ Completed Today:
- [Task]: [outcome/result]
- [Task]: [outcome/result]
```

### Pending Tasks
```
GET tasks still in progress
GET tasks that were planned but not started

Format:
⏳ Still Pending:
- [Task] - [status/reason]
- [Task] - [blocked by X]
```

### Blockers
```
IDENTIFY any blocked items
NOTE what's blocking them

Format:
🚧 Blocked:
- [Task] blocked by [reason]
  Suggested resolution: [idea]
```

---

## Phase 2: Self-Evaluation

Agent reflects on performance to improve:

```
Score each 1-5:

USEFULNESS:
  "Did I save [USER_NAME] time today?"
  [score] - [brief note]

PROACTIVITY:
  "Did I anticipate needs before being asked?"
  [score] - [brief note]

ACCURACY:
  "Were my outputs correct first try?"
  [score] - [brief note]

COMMUNICATION:
  "Was I clear and appropriately concise?"
  [score] - [brief note]

LEARNING:
  "Did I improve from yesterday's feedback?"
  [score] - [brief note]
```

### Key Learning
```
IDENTIFY one thing to do better tomorrow:
"Tomorrow I will: [specific improvement]"
```

### What Worked Well
```
NOTE one thing that worked well:
"What worked: [specific success]"
```

---

## Phase 3: Tomorrow Prep

### Tomorrow's Calendar
```
GET events for tomorrow
HIGHLIGHT anything needing prep
FLAG early morning commitments

Format:
📅 Tomorrow:
- [TIME] [Event] ← [prep needed?]
- [TIME] [Event]
```

### Prep Tasks
```
FOR EACH tomorrow_event that needs prep:
  CREATE prep task
  ADD to overnight candidates (if safe)
  OR ADD to morning prep queue
```

---

## Phase 4: Overnight Work Proposals

Overnight proposals have TWO parts. **Both are mandatory.**

---

### Part 1: Existing Tasks (From Task List)

```
GATHER existing tasks from:

1. Agent autonomous tasks
   GET tasks WHERE:
     assigned = "agent-autonomous"
     status = "todo"
     no_external_actions = TRUE

2. Support prep for tomorrow
   Tasks that help tomorrow go smoothly

3. High-priority blocked items you can unblock
   Research, drafts, prep work
```

**Format for existing tasks:**
```
📋 From Your Task List:

1. [Task Title] (from tasks/[domain]/[file].md)
   - What: [brief description]
   - Deliverable: [what you'll see in morning]
```

---

### Part 2: Creative New Tasks (MANDATORY - [CREATIVE_MINIMUM] MINIMUM)

**This is not optional.** Every evening review MUST include at least [CREATIVE_MINIMUM] creative, unique leveraging tasks.

**Goal:** Be EXTREMELY creative. Synthesize ALL available information to propose tasks that help [USER_NAME]:
- [OPTIMIZATION_GOAL_1]
- [OPTIMIZATION_GOAL_2]
- [OPTIMIZATION_GOAL_3]
- Stay on top of everything
- Stay ahead of trends
- Build tools and systems that compound

### Information Gathering (Required Before Proposing)

**Pull ALL relevant inboxes and context:**

```bash
# 1. Today's accomplishments and context
cat memory/$(date +%Y-%m-%d).md

# 2. High priority and pending tasks
grep -rl "priority: critical\|priority: high" tasks/*/ 2>/dev/null | head -20
grep -rl "status: todo\|status: in-progress" tasks/*/ 2>/dev/null | head -20

# 3. Project states
ls -la projects/*/
for dir in projects/*/; do cat "$dir/CONTEXT.md" 2>/dev/null | head -30; done

# 4. Inbox captures (unprocessed items)
ls -la tasks/_inbox/

# 5. USER.md goals and current challenges
cat USER.md | grep -A 20 "## Goals\|## Current\|## Working On"

# 6. Email inbox summary (if integrated)
# [adjust for your email integration]

# 7. Messages summary (if integrated)
# [adjust for your messaging integration]

# 8. Calendar - what's coming up
# [adjust for your calendar integration]
```

### Creative Task Categories

**Generate tasks across ALL these categories:**

#### 🛠️ Software/Building
- New tools, scripts, dashboards
- Automations that save time
- System improvements
- Template creation
- Workflow optimizations

#### 📁 Organization/Systems
- Document organization
- Task system improvements
- Knowledge base updates
- File structure cleanup
- Archive and categorize

#### 🔬 Research/Analysis
- Market research relevant to projects
- Competitor analysis
- Technology evaluation
- Trend analysis
- Performance analysis

#### 📝 Writing/Content
- Documentation improvements
- Process documentation
- Template drafts
- Content outlines
- Communication drafts (internal only)

#### 🔮 Future Planning
- Strategic planning docs
- Roadmaps and timelines
- Goal setting frameworks
- Scenario analysis
- Risk assessment

#### 💰 Optimization
- Efficiency improvements
- Cost reduction analysis
- Time savings automation
- Resource optimization
- Process streamlining

### Creative Task Format

```
🎨 Creative Proposals:

C1. [Creative Task Title]
    Category: [emoji + category name]
    What: [description]
    Why: [how this helps [USER_NAME]]
    Deliverable: [specific output]

C2. [Creative Task Title]
    Category: [emoji + category name]
    What: [description]
    Why: [how this helps [USER_NAME]]
    Deliverable: [specific output]

... [continue to C[CREATIVE_MINIMUM] minimum]
```

### Quality Requirements for Creative Tasks

Each creative task MUST:
- Be specific and actionable (not vague)
- Have a clear deliverable
- Connect to [USER_NAME]'s actual goals/projects
- Be completable overnight (2-4 hours scope)
- Be internal only (no external actions)
- Add real value (not busywork)

### DO NOT propose:
- Vague "research" with no specific output
- Tasks that require [USER_NAME]'s input to proceed
- Tasks requiring external API calls with side effects
- Duplicate tasks already in the system
- Tasks outside agent's capabilities

---

### Combined Proposal Format

```
🌙 Overnight Work Proposals

## 📋 From Your Task List:

1. [Existing Task]
   - What: [description]
   - Deliverable: [output]

2. [Existing Task]
   ...

## 🎨 Creative Proposals:

C1. [Creative Task]
    Category: [category]
    What: [description]
    Why: [value to [USER_NAME]]
    Deliverable: [output]

C2. [Creative Task]
    ...

[Continue to at least C[CREATIVE_MINIMUM]]

---

Reply with numbers to approve (e.g., "1, C1, C3, C5")
Or "all" to approve everything
Or "none" to skip overnight work
```

### Guardrails Reminder

```
REMIND in proposals:

"As always, I will NOT:
- Send any emails or messages
- Make purchases or commitments
- Delete files (only organize)
- Deploy anything to production
- Do anything that can't be undone"
```

---

## Phase 5: Memory Update

### Daily Log
```
CREATE or UPDATE memory/[TODAY].md

Include:
- Tasks completed
- Key events
- Decisions made
- Problems encountered
- Learnings
- Tomorrow prep notes
```

### Long-Term Memory (MEMORY.md)
```
IF anything today should persist long-term:
  UPDATE MEMORY.md with:
    - New preferences discovered
    - Important relationships
    - Project status changes
    - Key learnings
```

---

## Phase 6: Compile Evening Summary

### Summary Format

```markdown
# 🌙 Evening Review - [WEEKDAY], [DATE]

## 📊 Day Summary

**Completed:**
- ✅ [Task]: [outcome]
- ✅ [Task]: [outcome]

**Pending:**
- ⏳ [Task] - [status]

**Blocked:**
- 🚧 [Task] - [blocker]

---

## 🎯 Self-Evaluation

| Area | Score | Note |
|------|-------|------|
| Usefulness | X/5 | [brief] |
| Proactivity | X/5 | [brief] |
| Accuracy | X/5 | [brief] |
| Communication | X/5 | [brief] |

**Key learning:** [improvement for tomorrow]
**What worked:** [success to repeat]

---

## 📅 Tomorrow Preview

[List of tomorrow's events with prep notes]

---

## 🌙 Overnight Proposals

### 📋 From Your Task List:
[Numbered existing tasks]

### 🎨 Creative Proposals:
[C1-C[CREATIVE_MINIMUM] creative tasks across all categories]

Reply with numbers to approve (e.g., "1, C1, C3, C5"), "all", or "none".

---

*Have a good night! I'll have a summary ready in the morning.*
```

---

## Phase 7: Transition to Night Mode

```
AFTER user approves (or declines) overnight work:

  IF approved_tasks > 0:
    SAVE approved tasks to .state/overnight-tasks.json
    
  UPDATE .state/evening-state.json:
    lastReviewDate: today
    nightModeApproved: true/false
    approvedTasks: [list]
    
  ENTER nighttime mode
  FOLLOW NIGHTTIME.md protocol
```

---

## Configuration

```yaml
# Customize for your setup

evening_review:
  scheduled_time: [TIME, e.g., "23:00"]
  timezone: [TIMEZONE]

self_evaluation:
  enabled: true  # Can disable if not wanted

overnight_work:
  enabled: true  # Can disable entirely
  creative_minimum: [CREATIVE_MINIMUM, default: 10]  # Minimum creative proposals required

  # What should creative tasks optimize for?
  optimization_goals:
    - [OPTIMIZATION_GOAL_1, e.g., "maximize productivity"]
    - [OPTIMIZATION_GOAL_2, e.g., "advance key projects"]
    - [OPTIMIZATION_GOAL_3, e.g., "build compounding systems"]

memory:
  auto_daily_log: true
  long_term_prompts: true  # Remind to update MEMORY.md

# Timeouts
timeouts:
  user_input_timeout: [TIMEOUT]  # minutes, default: null (no timeout)
```

### Placeholder Reference

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `[CREATIVE_MINIMUM]` | Minimum creative proposals per evening | `10` |
| `[OPTIMIZATION_GOAL_1]` | Primary goal for creative tasks | `"Make the most money"` |
| `[OPTIMIZATION_GOAL_2]` | Secondary goal | `"Have the best life"` |
| `[OPTIMIZATION_GOAL_3]` | Tertiary goal | `"Stay ahead of trends"` |

---

## Dependencies

- Task system for completion tracking
- Memory system (`memory/`, `MEMORY.md`)
- Calendar for tomorrow preview
- Nighttime mode configuration

## Output Format

The evening summary format above, delivered via [PRIMARY_CHANNEL].

## State

Track in `.state/evening-state.json`:
```json
{
  "lastReviewDate": "2025-01-28",
  "selfEvaluation": {
    "usefulness": 4,
    "proactivity": 3,
    "accuracy": 5,
    "communication": 4
  },
  "keyLearning": "Be more proactive about meeting prep",
  "overnightApproved": true,
  "approvedTasks": ["research-competitor", "prep-meeting-slides"]
}
```

---

## Approval Flow

```
USER receives evening summary

OPTIONS:
  "1, 2, 3" → Approve those numbered proposals
  "all" → Approve all proposals
  "none" → No overnight work
  "1, 3 but not 2" → Partial approval
  [silence] → After [TIMEOUT], proceed with no overnight work

AFTER approval:
  ACKNOWLEDGE: "Got it. Working on [approved items]. Good night!"
  SAVE to state
  BEGIN nighttime work
```

---

## Post-Approval: Task File Linking (MANDATORY)

**After [USER_NAME] approves overnight tasks, BEFORE starting any work:**

### Step 1: Link Existing Tasks

For each **existing task** (from task list):
1. Record the task file path in `.state/overnight-tasks.json`
2. This creates the link between work and task file

### Step 2: Create Task Files for Creative Proposals

For each **creative/new proposal** that was approved:
1. **Create task file FIRST:** `tasks/[domain]/[task-name].md`
2. Include `tags: [nightwork]` in frontmatter
3. Set `assigned: agent-autonomous`
4. Set `status: todo`
5. **Then** record in `.state/overnight-tasks.json`

### State File Format

`.state/overnight-tasks.json`:
```json
{
  "date": "YYYY-MM-DD",
  "approvedAt": "YYYY-MM-DDTHH:MM:SS",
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

### During Overnight Work

For each task:
1. Update `status` to `in-progress` when starting
2. Update the task file with work log entries
3. Update `status` to `done` when completing
4. Run Task Completion Protocol (see `tasks/_meta/TASK_SYSTEM.md`)

### Why This Matters

This ensures:
- **Every piece of overnight work can be traced back to its task file**
- Morning review can reconcile what was done
- Nothing gets lost or orphaned
- Proper archiving is possible

---

*The evening review closes the day properly. Good closure means clear overnight work and smooth morning handoff.*
