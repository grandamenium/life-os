# Memory - [YYYY-MM-DD]

> Daily log template. ClawdBot creates these automatically at morning review. Claude Code users: create manually or use this as reference.

## Morning Review ([TIME])

### Weather & Calendar
[Summary of day's weather and schedule]

### Email Summary
- [X] emails processed
- [Y] need response
- [Z] archived

### Messages Summary
- [X] conversations checked
- [Y] need response

### Today's Plan

#### User Tasks
| Time Block | Task | Status |
|------------|------|--------|
| [TIME] | [TASK] | [STATUS] |

#### Agent Support Tasks
| Task | Prep Status |
|------|-------------|
| [TASK] | [STATUS] |

#### Agent Autonomous Tasks
| Task | Status |
|------|--------|
| [TASK] | [STATUS] |

### Approvals Given
- [Approval 1]
- [Approval 2]

---

## Throughout the Day

### [TIME] - [SESSION_NAME]
[What happened during this session]

### Key Decisions Made
- [Decision 1]: [Rationale]
- [Decision 2]: [Rationale]

### Tasks Completed
- [x] [Task 1]
- [x] [Task 2]

### Tasks Added
- [ ] [New task 1]
- [ ] [New task 2]

---

## Evening Review ([TIME])

### Day Summary
**Completed:** [X] tasks
**Still Pending:** [Y] tasks
**Blocked:** [Z] tasks
**Added Today:** [W] tasks

### Self-Evaluation
| Dimension | Score (1-5) | Notes |
|-----------|-------------|-------|
| Usefulness | [SCORE] | [NOTE] |
| Proactivity | [SCORE] | [NOTE] |
| Accuracy | [SCORE] | [NOTE] |
| Communication | [SCORE] | [NOTE] |
| Learning | [SCORE] | [NOTE] |

### Key Learning
[What was learned today]

### Tomorrow Preview
[Key items for tomorrow based on calendar]

### Overnight Work Approved
- [ ] [Task 1]
- [ ] [Task 2]

---

*Log created: [TIMESTAMP]*
*Log updated: [TIMESTAMP]*

---

## Usage Notes

### For ClawdBot Users
This template is populated automatically:
- Morning section filled during morning review workflow
- Throughout-the-day sections appended during heartbeats
- Evening section completed during evening review workflow

### For Claude Code Users
Create a new file each day following this template:

```bash
# Create today's log
cp [WORKSPACE]/templates/memory/daily-log.template.md [WORKSPACE]/memory/$(date +%Y-%m-%d).md
```

Then fill in sections as you work throughout the day.

### Section Timing

| Section | When to Fill | Who Fills |
|---------|--------------|-----------|
| Morning Review | Start of day | Agent (auto/manual) |
| Throughout the Day | During sessions | Agent appends |
| Evening Review | End of day | Agent (auto/manual) |

### Linking to Tasks

Reference task files directly in the log:
```markdown
- [x] Complete research task ([tasks/[DOMAIN]/[TASK-ID].md])
```

### Metrics to Track

The self-evaluation dimensions help improve agent performance over time:

| Dimension | What It Measures |
|-----------|------------------|
| Usefulness | Did actions move user toward goals? |
| Proactivity | Did agent anticipate needs? |
| Accuracy | Were outputs correct and reliable? |
| Communication | Was information presented clearly? |
| Learning | Did agent improve from feedback? |

Score honestly - the goal is improvement, not perfect scores.
