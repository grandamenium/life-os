---
name: calendar
description: Manage calendar operations, check schedules, identify conflicts, and support time-block routing. Use when user asks about schedule, availability, or needs calendar operations.
---

# Calendar Skill

> Manage calendar operations, check schedules, identify conflicts, and support time-block routing.

## Trigger

- Heartbeat phase 1 (calendar check)
- Morning review (today's schedule)
- Evening review (tomorrow preview)
- User asks about schedule or availability
- Scheduling requests from emails/messages

## Entry Point Checklist

1. **Get Events**
   - Fetch events for relevant time range
   - Parse attendees, locations, links

2. **Analyze Schedule**
   - Identify conflicts with protected blocks
   - Note prep needed for meetings
   - Flag early morning commitments

3. **Surface Relevant Info**
   - Upcoming events (within 2 hours during heartbeat)
   - Full day during morning review
   - Tomorrow's schedule during evening review

4. **Handle Scheduling Requests**
   - Check availability
   - Respect protected blocks
   - Propose options

---

## Phase 1: Event Retrieval

### Google Calendar (via gog CLI)

```bash
# Set account
export GOG_ACCOUNT=[CALENDAR_EMAIL]

# Get today's events
gog calendar events "[CALENDAR_ID]" \
  --from "$(date +%Y-%m-%d)" \
  --to "$(date -v+1d +%Y-%m-%d)"

# Get tomorrow's events
gog calendar events "[CALENDAR_ID]" \
  --from "$(date -v+1d +%Y-%m-%d)" \
  --to "$(date -v+2d +%Y-%m-%d)"

# Check specific date range
gog calendar events "[CALENDAR_ID]" \
  --from "2025-01-28" \
  --to "2025-01-30"
```

### Apple Calendar (via icalBuddy)

```bash
# Today's events
icalBuddy -f eventsToday

# Today and tomorrow
icalBuddy -f eventsToday+1

# Specific calendar
icalBuddy -ic "[CALENDAR_NAME]" eventsToday
```

### Other Calendar APIs

```bash
# Outlook via CLI (if configured)
# Calendly via API
# Custom integrations
```

---

## Phase 2: Schedule Analysis

### Protected Blocks Check

Reference `SCHEDULE.md` for protected times.

```
FOR EACH event:
  IF event.time OVERLAPS protected_block:
    FLAG as conflict
    NOTE which protected block

  IF event.time WITHIN schedulable_block:
    NOTE which block it's in
```

### Meeting Prep Identification

```
FOR EACH meeting:
  IF has_external_attendees:
    FLAG needs prep
    CREATE prep task

  IF has_agenda OR has_documents:
    NOTE materials to review

  IF is_recurring:
    CHECK last occurrence for context
```

### Conflict Detection

```
FOR EACH pair of events:
  IF times_overlap:
    FLAG conflict

  IF back_to_back with no travel_time:
    IF different_locations:
      WARN about travel
```

---

## Phase 3: Output Formats

### Heartbeat Calendar Output

```
## [Emoji] Calendar

[If events within 2 hours:]
**Upcoming:**
- [TIME] - [Event] with [who] @ [where]
  [Prep: (what's needed)]

[If no upcoming events:]
Clear for next 2 hours.

**Next event:** [TIME] - [Event]
```

### Morning Review Calendar Output

```
## [Day emoji] Today's Calendar

| Time | Event | With | Prep |
|------|-------|------|------|
| [TIME] | [Event] | [Attendees] | [Needed?] |
| [TIME] | [Event] | [Attendees] | [Done] |

**Conflicts:** [None or list]
**Protected blocks today:** [List from SCHEDULE.md]
```

### Evening Review Tomorrow Preview

```
## Tomorrow Preview

| Time | Event | Prep Needed |
|------|-------|-------------|
| [TIME] | [Event] | [Yes/No - what] |

**Note:** [Early start? Heavy day? Light day?]
**Prep to complete tonight:** [List]
```

---

## Phase 4: Scheduling Requests

### When Someone Asks to Meet

```
EXTRACT:
  - who: [person/people]
  - what: [purpose]
  - when_suggested: [their preference if given]
  - duration: [estimated length]
  - location: [in-person/video/phone]
```

### Availability Check

```
1. GET events for requested timeframe
2. CHECK SCHEDULE.md for:
   - Protected blocks (NEVER schedule over)
   - Schedulable blocks (where meetings CAN go)
3. IDENTIFY open windows
4. FILTER by:
   - Minimum duration needed
   - Buffer time preferences
   - Time of day preferences
```

### Suggest Options

```
[Emoji] **Scheduling Request**

[Name] wants to [what].

**Their suggestion:** [if given]

**Your availability:**
- [Day] [time range] ([which block])
- [Day] [time range] ([which block])

**Conflicts with their suggestion:** [if any]

Want me to:
1. Suggest [best option] to them?
2. Create the event directly?
3. Show more options?
```

---

## Phase 5: Event Creation

### When Authorized

```
ONLY create events when:
- [USER_NAME] explicitly asks
- [USER_NAME] confirms after suggestion
- Meeting is confirmed by other party
```

### Event Creation (Google Calendar)

```bash
gog calendar create "[CALENDAR_ID]" \
  --title "[Event Title]" \
  --start "2025-01-28T14:00:00" \
  --end "2025-01-28T15:00:00" \
  --description "[Notes]" \
  --location "[Location or video link]"
```

### Event Format

```yaml
title: [Clear, descriptive title]
time: [Start] - [End]
calendar: [Which calendar]
location: [Physical or video link]
attendees: [If inviting others]
description: |
  Purpose: [Why meeting]
  Agenda: [If known]
  Prep: [What to prepare]
```

---

## Configuration

```yaml
calendar:
  primary_id: [CALENDAR_ID]
  email: [CALENDAR_EMAIL]

  # Tool commands
  commands:
    today: "[CALENDAR_TOOL_TODAY]"
    create: "[CALENDAR_TOOL_CREATE]"
    freebusy: "[CALENDAR_TOOL_FREEBUSY]"

  # Protected times (from SCHEDULE.md)
  protected_blocks:
    - name: "Gym"
      time: "[START]-[END]"
      days: ["Mon", "Tue", "Wed", "Thu", "Fri"]
    - name: "Deep Work"
      time: "[START]-[END]"
      days: ["Mon", "Tue", "Wed", "Thu", "Fri"]

  # Scheduling preferences
  preferences:
    buffer_between_meetings: 15  # minutes
    preferred_meeting_times: ["10:00-12:00", "14:00-16:00"]
    avoid_times: ["before 9:00", "after 18:00"]
    default_duration: 30  # minutes

  # Alert thresholds
  alerts:
    upcoming_event_threshold: 120  # minutes (2 hours)
    prep_reminder_threshold: 60    # minutes before meeting

  # Advanced settings
  advanced:
    meeting_buffer: [MEETING_BUFFER]  # minutes, default: 15
    default_duration: [DEFAULT_DURATION]  # minutes, default: 30
```

---

## Autonomy Rules

```yaml
autonomous:
  - Read calendar
  - Check for conflicts
  - Identify prep needed
  - Suggest availability

needs_approval:
  - Create events
  - Modify events
  - Accept/decline invitations
  - Send availability to others

never_without_asking:
  - Delete events with attendees
  - Cancel meetings
  - Double-book protected time
```

---

## Dependencies

- Calendar CLI tool (gog, icalBuddy, or equivalent)
- `SCHEDULE.md` for protected blocks
- Task system for prep task creation
- Messaging integration for scheduling communications

## Output Format

Contextual based on trigger (heartbeat, morning, evening, request).

## State

Track in `.state/calendar-state.json`:
```json
{
  "lastChecked": "2025-01-28T10:30:00",
  "upcomingAlerted": ["event-id-1"],
  "prepTasksCreated": ["meeting-xyz"]
}
```

---

## Quick Reference

| Scenario | Action |
|----------|--------|
| Heartbeat | Check events within 2 hours, alert if needed |
| Morning review | Full day schedule with prep notes |
| Evening review | Tomorrow preview, identify overnight prep |
| Scheduling request | Check availability, respect protected blocks, suggest options |
| Create event | Only with explicit approval |

---

*Calendar awareness enables time-block routing and ensures [USER_NAME] is never surprised by their schedule.*
