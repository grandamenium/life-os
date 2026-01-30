---
name: evening-review
description: End-of-day protocol. Summarize the day, update memory, and propose overnight work. Use when user says "evening review", "let's wrap up the day", or at scheduled evening time.
---

# Evening Review Skill

> End-of-day protocol. Summarize the day, update memory, and propose overnight work.

## Trigger

- Scheduled at [EVENING_REVIEW_TIME]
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

## Configuration

```yaml
evening_review:
  scheduled_time: "[EVENING_REVIEW_TIME]"
  timezone: [TIMEZONE]

self_evaluation:
  enabled: true

overnight_work:
  enabled: true
  creative_minimum: 10  # MANDATORY minimum creative proposals

  # What should creative tasks optimize for?
  optimization_goals:
    - "maximize productivity"
    - "advance key projects"
    - "build compounding systems"

memory:
  auto_daily_log: true
  long_term_prompts: true
```

---

## Evening Summary Format

```markdown
# Evening Review - [WEEKDAY], [DATE]

## Day Summary

**Completed:**
- [Task]: [outcome]
- [Task]: [outcome]

**Pending:**
- [Task] - [status]

**Blocked:**
- [Task] - [blocker]

---

## Self-Evaluation

| Area | Score | Note |
|------|-------|------|
| Usefulness | X/5 | [brief] |
| Proactivity | X/5 | [brief] |
| Accuracy | X/5 | [brief] |
| Communication | X/5 | [brief] |

**Key learning:** [improvement for tomorrow]
**What worked:** [success to repeat]

---

## Tomorrow Preview

| Time | Event | Prep Needed |
|------|-------|-------------|
| [TIME] | [Event] | [Yes/No - what] |

---

## Overnight Proposals

### 📋 From Your Task List:

1. [Existing Task]
   - What: [description]
   - Deliverable: [output]

### 🎨 Creative Proposals (10 minimum):

C1. [Creative Task]
    Category: 🛠️ Software/Building
    What: [description]
    Why: [how this helps]
    Deliverable: [output]

C2. [Creative Task]
    Category: 📁 Organization
    ...

[Continue to at least C10]

**Creative categories:** 🛠️ Software/Building, 📁 Organization, 🔬 Research/Analysis, 📝 Writing/Content, 🔮 Future Planning, 💰 Optimization

Reply with numbers to approve (e.g., "1, C1, C3, C5"), "all", or "none".

As always, I will NOT:
- Send any emails or messages
- Make purchases or commitments
- Delete files (only organize)
- Deploy anything to production
- Do anything that can't be undone

---

*Have a good night! I'll have a summary ready in the morning.*
```

---

## Post-Approval: Task File Linking (MANDATORY)

**After approval, BEFORE starting any overnight work:**

### Step 1: Link Existing Tasks

For each **existing task** (from task list):
1. Record the task file path in `.state/overnight-tasks.json`
2. This creates the link between work and task file

### Step 2: Create Task Files for Creative Proposals

For each **creative/new proposal** that was approved:
1. **Create task file FIRST:** `tasks/[domain]/[task-name].md`
2. Include `tags: [nightwork]` in frontmatter
3. Set `assigned: agent-autonomous`
4. **Then** record in `.state/overnight-tasks.json`

### State File Format

`.state/overnight-tasks.json`:
```json
{
  "date": "YYYY-MM-DD",
  "approvedTasks": [
    {"id": "1", "taskFile": "tasks/work/task-name.md", "status": "pending"},
    {"id": "C1", "taskFile": "tasks/personal/creative-task.md", "status": "pending"}
  ]
}
```

### During Overnight Work

- Update `status` to `in-progress` when starting
- Update `status` to `done` when completing
- Run Task Completion Protocol (see `tasks/_meta/TASK_SYSTEM.md`)

**This ensures:** Every piece of overnight work can be traced back to its task file for proper archiving.

---

## Dependencies

- Task system for completion tracking (`tasks/_meta/TASK_SYSTEM.md`)
- Memory system (`memory/`, `MEMORY.md`)
- Calendar for tomorrow preview
- Nighttime mode configuration

---

*The evening review closes the day properly. Good closure means clear overnight work and smooth morning handoff.*
