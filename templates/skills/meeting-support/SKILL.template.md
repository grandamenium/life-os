---
name: meeting-support
description: Complete meeting lifecycle management. Prep before, capture during, follow up after. Use when user says "prep for meeting" or needs meeting notes/action items.
---

# Meeting Support Skill

> Complete meeting lifecycle management. Prep before, capture during, follow up after.

## Trigger

- Calendar event approaching (configurable lead time)
- Transcript received/available
- Manual: "prep for [meeting]" or "summarize [meeting]"
- Post-meeting: "what are the action items from [meeting]"

## Entry Point Checklist

1. **Identify Meeting Phase**
   - Pre-meeting (prep needed)?
   - During meeting (notes/capture)?
   - Post-meeting (summary/follow-up)?

2. **Gather Context**
   - Meeting details from calendar
   - Attendee information
   - Previous meeting notes if recurring

3. **Execute Phase-Specific Protocol**
   - See sections below

4. **Create/Update Tasks**
   - Action items become tasks
   - Follow-ups tracked

---

## Pre-Meeting Prep

### Trigger Timing

```yaml
prep_timing:
  default_lead_time: [MINUTES]  # e.g., 30 minutes
  high_priority_lead: [MINUTES]  # e.g., 60 minutes

  trigger_conditions:
    - "[LEAD_TIME] before event start"
    - "Morning review if event is today"
    - "Manual request"
```

### Prep Protocol

```
MEETING identified for prep:

1. EXTRACT meeting details:
   - Title: [MEETING_TITLE]
   - Time: [START_TIME] - [END_TIME]
   - Attendees: [LIST]
   - Location/Link: [LOCATION]
   - Description: [IF_ANY]

2. GATHER context:
   - Previous meetings with same attendees
   - Related tasks or projects
   - Recent communications with attendees
   - Relevant documents

3. RESEARCH attendees (if needed):
   - Role/position
   - Recent news/updates
   - Relationship history
   - Any prep notes from last interaction

4. CREATE prep document
```

### Attendee Research

```yaml
research_depth:
  known_contact:
    - Check last interaction date
    - Review any notes from people/
    - Check pending tasks related to them

  new_contact:
    - [RESEARCH_SOURCE_1]  # e.g., LinkedIn
    - [RESEARCH_SOURCE_2]  # e.g., Company website
    - Note connection path (who introduced)

  vip_contact:
    - Full background refresh
    - Recent news/social media
    - Any relevant updates
```

### Prep Document Format

```markdown
# Meeting Prep: [MEETING_TITLE]

**When:** [DATE] at [TIME] ([DURATION])
**Where:** [LOCATION_OR_LINK]
**With:** [ATTENDEES]

---

## Attendees

### [ATTENDEE_1]
- Role: [ROLE]
- Last interaction: [DATE] - [CONTEXT]
- Notes: [RELEVANT_NOTES]

### [ATTENDEE_2]
- Role: [ROLE]
- Notes: [RELEVANT_NOTES]

---

## Context

[RELEVANT_BACKGROUND]
- Related project: [IF_ANY]
- Previous meetings: [SUMMARY]
- Open items: [FROM_LAST_TIME]

---

## Suggested Agenda

1. [AGENDA_ITEM_1]
2. [AGENDA_ITEM_2]
3. [AGENDA_ITEM_3]

---

## Questions to Consider

- [QUESTION_1]
- [QUESTION_2]

---

## Documents/Links

- [RELEVANT_DOC_1]
- [RELEVANT_DOC_2]

---

*Prep generated [TIMESTAMP]*
```

---

## During Meeting

### Note Capture (If Transcript Available)

```yaml
capture_methods:
  live_transcript:
    tool: "[TRANSCRIPT_TOOL]"
    format: "real-time capture"

  recording_transcript:
    tool: "[TRANSCRIPTION_SERVICE]"
    format: "post-meeting processing"

  manual_notes:
    method: "User takes notes, agent processes after"
```

### Live Capture Protocol (If Supported)

```
IF live transcript available:

  MONITOR for:
    - Action items (explicit assignments)
    - Decisions made
    - Key discussion points
    - Questions raised
    - Follow-up mentions

  TAG in real-time:
    [ACTION]: [description] - [assignee if mentioned]
    [DECISION]: [what was decided]
    [QUESTION]: [unanswered question]
    [FOLLOWUP]: [thing to follow up on]
```

### Post-Meeting Processing

```
WHEN transcript received:

1. PARSE transcript for:
   - Speaker identification
   - Topic segments
   - Action items
   - Decisions
   - Questions (answered and unanswered)

2. EXTRACT key information:
   - What was discussed (topics)
   - What was decided
   - What needs to happen next
   - Who is responsible for what

3. GENERATE meeting summary
```

---

## Post-Meeting

### Summary Generation

```markdown
# Meeting Summary: [MEETING_TITLE]

**Date:** [DATE]
**Duration:** [DURATION]
**Attendees:** [LIST]

---

## Key Discussions

### [TOPIC_1]
[SUMMARY_OF_DISCUSSION]

### [TOPIC_2]
[SUMMARY_OF_DISCUSSION]

---

## Decisions Made

1. **[DECISION_1]**
   - Context: [WHY]
   - Implication: [WHAT_IT_MEANS]

2. **[DECISION_2]**
   - Context: [WHY]

---

## Action Items

| Item | Owner | Due | Status |
|------|-------|-----|--------|
| [ACTION_1] | [PERSON] | [DATE] | [ ] |
| [ACTION_2] | [PERSON] | [DATE] | [ ] |
| [ACTION_3] | [USER_NAME] | [DATE] | [ ] |

---

## Follow-ups Needed

- [ ] [FOLLOWUP_1]
- [ ] [FOLLOWUP_2]

---

## Open Questions

- [QUESTION_1] - [STATUS: to research / waiting for X]
- [QUESTION_2]

---

## Next Meeting

[IF_SCHEDULED]: [DATE/TIME]
[IF_NOT]: Suggest scheduling? [YES/NO]

---

*Summary generated [TIMESTAMP]*
```

### Action Item Processing

```
FOR EACH action_item extracted:

  IF owner = [USER_NAME]:
    CREATE task in tasks/_inbox/:
      title: [ACTION_DESCRIPTION]
      due: [DUE_DATE_IF_MENTIONED]
      context: "From [MEETING_TITLE] on [DATE]"
      assigned: [username]  # or agent if appropriate

  IF owner = OTHER_PERSON:
    ADD to follow-up tracking:
      what: [ACTION]
      who: [PERSON]
      from_meeting: [MEETING]
      follow_up_date: [APPROPRIATE_DATE]
```

### Follow-up Task Creation

```
AFTER summary generated:

  FOR EACH [USER_NAME] action item:
    CREATE task (see above)

  FOR EACH external follow-up:
    CREATE follow-up reminder:
      - Who to follow up with
      - What about
      - When to check

  IF next meeting needed but not scheduled:
    CREATE task: "Schedule follow-up meeting for [TOPIC]"
```

---

## Calendar Integration

### Reading Calendar

```yaml
calendar_integration:
  tool: "[CALENDAR_TOOL]"

  commands:
    get_today: "[COMMAND]"
    get_tomorrow: "[COMMAND]"
    get_week: "[COMMAND]"
    get_event_details: "[COMMAND]"
```

### Meeting Detection

```
IDENTIFY meetings needing prep:

  GET calendar events for [TIMEFRAME]

  FOR EACH event:
    IF is_meeting(event):  # Has attendees, not blocked time
      IF prep_not_done(event):
        IF within_prep_window(event):
          ADD to prep_queue
```

---

## Task Creation from Meetings

### Task Format

```yaml
meeting_task_template:
  ---
  title: "[ACTION_VERB] [OBJECT]"
  status: todo
  priority: [INFERRED_FROM_CONTEXT]
  assigned: [username | agent]
  domain: [INFERRED_FROM_MEETING_TYPE]
  created: [TODAY]
  due: [FROM_MEETING_OR_INFERRED]
  source: "Meeting: [MEETING_TITLE]"
  meeting_date: [MEETING_DATE]
  ---

  ## Description

  Action item from [MEETING_TITLE] with [ATTENDEES].

  ## Context

  [RELEVANT_DISCUSSION_CONTEXT]

  ## Acceptance Criteria

  - [ ] [WHAT_DONE_LOOKS_LIKE]
```

### Auto-Create vs Queue

```yaml
task_creation:
  auto_create:
    - Clear action items with explicit ownership
    - Follow-up reminders
    - Scheduling tasks

  queue_for_review:
    - Ambiguous items
    - Large commitments
    - Items needing prioritization

  surface_to_user:
    """
    Created [X] tasks from [MEETING]:
    - [TASK_1]
    - [TASK_2]

    Needs your review:
    - [AMBIGUOUS_ITEM] - should this be a task?
    """
```

---

## Configuration

```yaml
# Meeting Support Configuration

user_name: [USER_NAME]

# Calendar settings
calendar:
  tool: "[CALENDAR_TOOL]"
  default_calendar: "[CALENDAR_NAME]"

# Prep settings
prep:
  default_lead_time: 30  # minutes
  vip_lead_time: 60
  auto_prep: true  # Auto-generate prep docs

  prep_depth:
    internal_meeting: basic
    external_meeting: detailed
    vip_meeting: comprehensive

# Transcript settings
transcript:
  tool: "[TRANSCRIPTION_TOOL]"
  auto_process: true
  summary_style: "[concise | detailed]"

# Task settings
tasks:
  auto_create: true
  task_folder: "tasks/_inbox/"
  default_domain: "[DOMAIN]"

# Follow-up settings
followup:
  default_check_days: 7
  reminder_channel: "[CHANNEL]"

# Storage
storage:
  prep_docs: "[PATH]"  # e.g., "meetings/prep/"
  summaries: "[PATH]"  # e.g., "meetings/summaries/"
  transcripts: "[PATH]"  # e.g., "meetings/transcripts/"
```

---

## Output Formats

### Prep Notification

```
Meeting Prep Ready: [MEETING_TITLE]

In [TIME_UNTIL], you have [MEETING] with [ATTENDEES].

Key points:
- [POINT_1]
- [POINT_2]

Prep doc: [LINK_OR_LOCATION]

Questions prepared:
1. [QUESTION]
2. [QUESTION]
```

### Summary Notification

```
Meeting Summary: [MEETING_TITLE]

[1-2 sentence overview]

Action items for you:
- [ ] [ITEM_1]
- [ ] [ITEM_2]

Full summary: [LINK_OR_LOCATION]
```

---

## Dependencies

- Calendar skill/tool
- Task system
- Brand-voice skill (for any outbound follow-ups)
- Contact database
- Transcription tool (optional)

## State

Track in `.state/meeting-support-state.json`:
```json
{
  "lastPrepRun": "[TIMESTAMP]",
  "preparedMeetings": [
    {
      "eventId": "[ID]",
      "title": "[TITLE]",
      "prepDocPath": "[PATH]",
      "preparedAt": "[TIMESTAMP]"
    }
  ],
  "processedMeetings": [
    {
      "eventId": "[ID]",
      "title": "[TITLE]",
      "summaryPath": "[PATH]",
      "actionItemsCreated": 3,
      "processedAt": "[TIMESTAMP]"
    }
  ],
  "pendingTranscripts": [
    {
      "meetingTitle": "[TITLE]",
      "meetingDate": "[DATE]",
      "status": "awaiting_transcript"
    }
  ]
}
```

---

## Workflow Example

```
7:00 AM - Morning Review
  Agent: "You have 3 meetings today. Prep ready for 9 AM call with [Client]."

8:30 AM - 30 min before meeting
  Agent surfaces prep document

9:00-10:00 AM - Meeting happens
  (User takes meeting, transcript records)

10:15 AM - Transcript available
  Agent processes automatically

10:20 AM - Summary surfaced
  Agent: "Meeting summary ready. 3 action items created."

10:25 AM - Tasks in system
  - Task 1: [Action] - assigned to user
  - Task 2: [Action] - assigned to agent
  - Follow-up: Check with [Person] in 1 week
```

---

## Autonomy Boundaries

```yaml
autonomous:
  - Generate prep documents
  - Process transcripts
  - Create action item tasks
  - Set follow-up reminders
  - Store summaries

needs_approval:
  - Send meeting summaries to attendees
  - Create calendar events
  - Reschedule meetings

never_without_asking:
  - Cancel meetings
  - Decline invitations
  - Commit to decisions not discussed
```

---

*Meetings are where work gets decided. Good prep means better outcomes. Good follow-up means decisions become reality.*
