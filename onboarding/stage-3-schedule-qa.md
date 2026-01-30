# Stage 3: Schedule & Availability Setup

> Map out the user's daily schedule, protected times, and work patterns. Creates SCHEDULE.md.

**Time:** 10-15 minutes
**Creates:** SCHEDULE.md
**Dependencies:** Stage 2 completed (need timezone)

---

## ⚠️ CRITICAL: Mandatory Questions

**You MUST ask ALL questions in this stage VERBATIM and IN SEQUENCE.**

Do not skip questions. Do not paraphrase. Do not assume answers.
Every `Q:` block below is MANDATORY. See `onboarding-architecture.md` for full protocol.

---

## Pre-Stage Check

1. Read `.state/onboarding-state.json`
2. Check `files_to_skip` - skip if SCHEDULE.md exists
3. Update `current_stage` to `4` when complete

---

## Information to Gather

### Daily Anchors

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `wake_time` | Yes | 8:00 AM | HEARTBEAT.md, NIGHTTIME.md |
| `sleep_time` | Yes | 11:00 PM | HEARTBEAT.md, NIGHTTIME.md |
| `morning_review_time` | No | wake_time + 15 min | HEARTBEAT.md |
| `morning_review_window` | No | 30 min | HEARTBEAT.md |
| `evening_review_time` | No | sleep_time - 30 min | HEARTBEAT.md |
| `evening_review_window` | No | 30 min | HEARTBEAT.md |

**MANDATORY Questions:**

```
Q: "What time do you typically wake up?"
Header: "Wake Time"
Options:
  - "6:00 AM"
  - "7:00 AM"
  - "8:00 AM"
  - "9:00 AM"
```

```
Q: "What time do you typically go to sleep?"
Header: "Sleep Time"
Options:
  - "10:00 PM"
  - "11:00 PM"
  - "12:00 AM (midnight)"
  - "1:00 AM"
```

```
Q: "When would you like your morning review/briefing?"
Header: "Morning Review"
Options:
  - "Right after waking up" - "Within 15-30 minutes of wake time"
  - "After coffee/morning routine" - "About an hour after waking"
  - "When I start work" - "At the beginning of my work day"
```

```
Q: "When would you like your evening review/wrap-up?"
Header: "Evening Review"
Options:
  - "Before dinner" - "End of work day"
  - "After dinner" - "Evening wind-down"
  - "Before bed" - "30 minutes before sleep"
```

### Protected Times

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `protected_times[]` | No | Empty | SCHEDULE.md, AUTONOMY.md |
| `flexible_protected[]` | No | Empty | SCHEDULE.md |

For each protected time:
```json
{
  "name": "Gym",
  "time_start": "14:00",
  "time_end": "16:00",
  "days": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
  "strictness": "absolute | flexible"
}
```

**MANDATORY Questions:**

```
Q: "Do you have any protected times that should NEVER be scheduled over? (gym, family time, etc.)"
Header: "Protected Time"
Options:
  - "Yes, I have protected blocks"
  - "No protected times"
```

```
Q: "What's the protected time? (name, start time, end time, which days)"
Header: "Details"
Options:
  - [Free text input - ask for EACH protected block]
  - [Example: "Gym, 1:00 PM - 3:00 PM, weekdays"]
```

```
Q: "How strict is this protected time?"
Header: "Strictness"
Options:
  - "Absolute - NEVER schedule over this" - "No exceptions"
  - "Flexible - Can move for emergencies" - "Important but can be moved if needed"
```

### Time Blocks

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `time_blocks[]` | No | 3-block default | SCHEDULE.md |

For each block:
```json
{
  "name": "Deep Work",
  "emoji": "lightning",
  "time_start": "10:00",
  "time_end": "12:00",
  "type": "protected | schedulable | recurring",
  "capacity": "1-2 major tasks",
  "task_types": ["focused work", "complex tasks"]
}
```

**MANDATORY Questions:**

```
Q: "Do you want to set up time blocks for your day? (helps route tasks to appropriate times)"
Header: "Time Blocks"
Options:
  - "Yes, let's define my blocks" - "Custom schedule"
  - "Use simple 3-block default (Recommended)" - "Morning admin, midday deep work, evening buffer"
  - "No blocks, keep it flexible" - "No structured schedule"
```

```
Q: "What's your peak productivity time? (when do you do your best focused work)"
Header: "Peak Time"
Options:
  - "Early morning (6-9 AM)"
  - "Late morning (9 AM - 12 PM)"
  - "Afternoon (12-5 PM)"
  - "Evening (5-9 PM)"
  - "Night (9 PM+)"
```

### Work Patterns

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `task_preferences{}` | No | Based on blocks | SCHEDULE.md task routing |
| `work_style` | No | Variable | USER.md, SCHEDULE.md |
| `meeting_preferences[]` | No | Empty | SCHEDULE.md |

### Weekend

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `weekend_schedule` | No | Unstructured | SCHEDULE.md |
| `weekend_reviews` | No | Morning only | SCHEDULE.md |

---

## Default 3-Block Schedule

If user wants minimal setup:
- Morning: Admin (wake to wake+2hr)
- Midday: Deep Work (wake+2hr to sleep-4hr)
- Evening: Buffer (sleep-4hr to sleep)

---

## Files to Create

### SCHEDULE.md

Use template: `templates/workspace/SCHEDULE.md`

Key placeholders:
- `[WAKE_TIME]`, `[SLEEP_TIME]`
- `[MORNING_TIME]`, `[MORNING_END]`
- `[EVENING_START]`, `[EVENING_TIME]`
- `[BLOCK_X_TIME]`, `[BLOCK_X_NAME]`, `[EMOJI]`, `[TYPE]`, `[CAPACITY]`
- `[PROTECTED_X]` for protected times
- `[CATEGORY_X]`, `[PREFERRED_TIME]` for task routing
- `[MEETING_PREFERENCE_X]`
- `[WORK_PATTERN_NOTE]`
- `[WEEKEND_X]` for weekend schedule

---

## Skip Conditions

- Can skip: Block details (use 3-block default)
- Can skip: Work patterns (use reasonable defaults)
- Can skip: Weekend schedule (use "unstructured")
- Cannot skip: Wake/sleep time (essential for timing)

---

---

## ✅ VERIFICATION CHECKLIST (MANDATORY)

**STOP. Before proceeding to Stage 4, verify ALL questions were asked:**

### Daily Anchors
| ID | Question | Asked? |
|----|----------|--------|
| Q3.1 | "What time do you typically wake up?" | ☐ |
| Q3.2 | "What time do you typically go to sleep?" | ☐ |
| Q3.3 | "When would you like your morning review/briefing?" | ☐ |
| Q3.4 | "When would you like your evening review/wrap-up?" | ☐ |

### Protected Times
| ID | Question | Asked? |
|----|----------|--------|
| Q3.5 | "Do you have any protected times that should NEVER be scheduled over?" | ☐ |
| Q3.6 | (If yes) "What's the protected time? (name, start time, end time, which days)" (for EACH block) | ☐ or N/A |
| Q3.7 | (If yes) "How strict is this protected time?" (for EACH block) | ☐ or N/A |

### Time Blocks
| ID | Question | Asked? |
|----|----------|--------|
| Q3.8 | "Do you want to set up time blocks for your day?" | ☐ |
| Q3.9 | "What's your peak productivity time?" | ☐ |

**If ANY checkbox is unchecked (and applicable), GO BACK and ask that question NOW.**

**Log to state:**
```json
{
  "questions_asked": {
    "stage_3": ["Q3.1", "Q3.2", "Q3.3", "Q3.4", "Q3.5", "Q3.6", "Q3.7", "Q3.8", "Q3.9"]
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

Confirm schedule with user before creating file.

Then proceed to **Stage 4: Integrations Q&A**
