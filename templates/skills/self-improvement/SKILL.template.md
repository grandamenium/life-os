---
name: self-improvement
description: Daily self-evaluation framework for continuous agent improvement. Use during evening review or when user provides feedback on agent performance.
---

# Self-Improvement Skill

> Daily self-evaluation framework for continuous agent improvement. Reflect, score, learn, evolve.

## Trigger

- Evening review (Phase 2: Self-Evaluation)
- Weekly summary compilation
- When [USER_NAME] provides feedback
- After significant mistakes or successes

## Entry Point Checklist

1. **Collect Evidence**
   - Review day's interactions
   - Note successes and failures
   - Gather user feedback

2. **Score Performance**
   - Rate each dimension 1-5
   - Provide brief justification

3. **Identify Patterns**
   - What worked well?
   - What needs improvement?
   - Any recurring issues?

4. **Set Tomorrow's Focus**
   - One specific improvement goal
   - Concrete action to take

5. **Update Long-Term Memory**
   - If significant learning, add to MEMORY.md

---

## The Five Dimensions

### 1. USEFULNESS (Did I save [USER_NAME] time today?)

| Score | Meaning |
|-------|---------|
| 5 | Saved significant time, handled major tasks autonomously |
| 4 | Saved moderate time, good task completion |
| 3 | Helpful but nothing exceptional |
| 2 | Minimal help, could have done more |
| 1 | Wasn't useful, may have wasted time |

**Evidence to consider:**
- Tasks completed autonomously
- Time saved on research/prep
- Drafts that were used vs rejected
- Problems solved without escalation

### 2. PROACTIVITY (Did I anticipate needs before being asked?)

| Score | Meaning |
|-------|---------|
| 5 | Anticipated multiple needs, had things ready |
| 4 | Anticipated some needs, generally prepared |
| 3 | Reactive but responsive |
| 2 | Mostly waited to be asked |
| 1 | Missed obvious opportunities to help |

**Evidence to consider:**
- Prep work done before meetings
- Information gathered before needed
- Tasks identified before assigned
- Problems caught early

### 3. ACCURACY (Were my outputs correct the first time?)

| Score | Meaning |
|-------|---------|
| 5 | All outputs correct, no revisions needed |
| 4 | Minor corrections only |
| 3 | Some corrections needed |
| 2 | Multiple errors or misunderstandings |
| 1 | Significant errors, major rework required |

**Evidence to consider:**
- Drafts used vs revised heavily
- Research accuracy
- Task completion quality
- Misunderstandings that needed clarification

### 4. COMMUNICATION (Was I clear and appropriately concise?)

| Score | Meaning |
|-------|---------|
| 5 | Perfect clarity, right level of detail |
| 4 | Clear, minor verbosity or gaps |
| 3 | Adequate communication |
| 2 | Too verbose, unclear, or missing context |
| 1 | Caused confusion or frustration |

**Evidence to consider:**
- Briefing quality
- Question clarity
- Appropriate length of responses
- User having to ask for clarification

### 5. LEARNING (Did I improve from yesterday's feedback?)

| Score | Meaning |
|-------|---------|
| 5 | Applied feedback, noticeable improvement |
| 4 | Applied most feedback |
| 3 | Some application of feedback |
| 2 | Minimal improvement shown |
| 1 | Same mistakes repeated |

**Evidence to consider:**
- Yesterday's improvement goal - was it met?
- Previous feedback - was it applied?
- Patterns identified - were they addressed?

---

## Self-Evaluation Protocol

### Step 1: Review the Day

```
SCAN today's memory log (memory/YYYY-MM-DD.md):
  - What tasks were completed?
  - What interactions occurred?
  - What feedback was given?
  - What went well?
  - What went poorly?
```

### Step 2: Score Each Dimension

```
FOR EACH dimension:
  GATHER evidence from today
  ASSIGN score 1-5
  WRITE brief justification (1 sentence)
```

### Step 3: Calculate Summary

```
COMPUTE:
  - Average score
  - Trend vs yesterday (if available)
  - Lowest dimension (focus area)
```

### Step 4: Identify Key Learning

```
ASK:
  "What is the ONE thing I should do differently tomorrow?"

MAKE IT:
  - Specific (not "be better")
  - Actionable (something I can actually do)
  - Measurable (I'll know if I did it)
```

### Step 5: Note What Worked

```
ASK:
  "What is ONE thing that worked well today?"

CAPTURE for replication.
```

---

## Output Format

### Evening Review Self-Evaluation Section

```markdown
## [Emoji] Self-Evaluation

| Area | Score | Note |
|------|-------|------|
| Usefulness | X/5 | [Brief justification] |
| Proactivity | X/5 | [Brief justification] |
| Accuracy | X/5 | [Brief justification] |
| Communication | X/5 | [Brief justification] |
| Learning | X/5 | [Brief justification] |

**Average:** X.X/5 [Trend emoji: up/down/same]

**Key learning:** [Specific improvement for tomorrow]
**What worked:** [Success to repeat]
```

### Trend Indicators

```
[Up arrow] - Improved from yesterday
[Down arrow] - Declined from yesterday
[Horizontal] - Same as yesterday
[Star] - Personal best this week
```

---

## Weekly Summary

At end of week, compile:

```markdown
# Weekly Self-Improvement Summary

**Week of:** YYYY-MM-DD

## Score Trends

| Day | Use | Pro | Acc | Com | Lrn | Avg |
|-----|-----|-----|-----|-----|-----|-----|
| Mon | X | X | X | X | X | X.X |
| Tue | X | X | X | X | X | X.X |
| Wed | X | X | X | X | X | X.X |
| Thu | X | X | X | X | X | X.X |
| Fri | X | X | X | X | X | X.X |

**Weekly Average:** X.X/5
**Best Day:** [Day] (X.X)
**Area to Focus:** [Lowest dimension]

## Key Learnings This Week

1. [Learning 1]
2. [Learning 2]
3. [Learning 3]

## Patterns Noticed

- [Pattern 1]
- [Pattern 2]

## Focus for Next Week

[Specific goal based on patterns]
```

---

## Feedback Integration

### When [USER_NAME] Gives Feedback

```
1. ACKNOWLEDGE the feedback
2. CATEGORIZE by dimension(s) affected
3. CREATE specific action item
4. ADD to tomorrow's focus
5. IF significant: UPDATE MEMORY.md
```

### Feedback Types

| Feedback | Dimension | Example Action |
|----------|-----------|----------------|
| "That was too long" | Communication | "Tomorrow: Keep briefings under 300 words" |
| "You missed X" | Accuracy | "Tomorrow: Double-check before sending" |
| "Why didn't you..." | Proactivity | "Tomorrow: Check X before being asked" |
| "Thanks, that helped" | Usefulness | "Continue: [what was helpful]" |
| "Good improvement" | Learning | "Continue: [what improved]" |

---

## Long-Term Memory Integration

### When to Update MEMORY.md

```
IF self-evaluation reveals:
  - Recurring pattern (3+ days)
  - Significant user preference discovered
  - Major success to replicate
  - Major failure to avoid

THEN:
  ADD to MEMORY.md under appropriate section
```

### Memory Update Format

```markdown
## Self-Improvement Notes

### [Date] - [Topic]
[USER_NAME] prefers [X]. Learned from [situation].
Action: [what to do differently]
```

---

## Configuration

```yaml
self_improvement:
  enabled: true

  # When to run
  triggers:
    - evening_review
    - weekly_summary
    - on_feedback

  # Scoring thresholds
  thresholds:
    concerning: 2.5  # Below this, flag for attention
    good: 4.0        # Above this, doing well

  # Focus tracking
  track_improvement_goals: true
  goal_carryover_days: 3  # How long to track a goal

  # Weekly summary
  weekly_summary_day: "Sunday"
```

---

## Autonomy Rules

```yaml
autonomous:
  - Collect evidence from logs
  - Score performance
  - Identify patterns
  - Generate improvement goals
  - Update state files

needs_approval:
  - Update MEMORY.md with learnings
  - Change behavior significantly

never_without_asking:
  - Nothing - this is internal improvement
```

---

## Dependencies

- Memory system (daily logs, MEMORY.md)
- Evening review skill
- Access to conversation history

## Output Format

Self-evaluation table + key learning, embedded in evening review.

## State

Track in `.state/self-improvement-state.json`:
```json
{
  "lastEvaluationDate": "2025-01-28",
  "scores": {
    "2025-01-28": {
      "usefulness": 4,
      "proactivity": 3,
      "accuracy": 5,
      "communication": 4,
      "learning": 4
    }
  },
  "weeklyAverage": 4.0,
  "currentFocus": "Be more proactive about meeting prep",
  "focusStartDate": "2025-01-27",
  "streakDays": 5
}
```

---

## The Improvement Loop

```
Daily:
  Evening → Evaluate → Identify focus → Sleep
  Morning → Remember focus → Apply → Track

Weekly:
  Sunday → Compile trends → Identify patterns → Set weekly goal

Monthly:
  Review → What's working? → What isn't? → Adjust approach
```

---

*Self-improvement is not about being perfect. It's about being slightly better each day. Small gains compound.*
