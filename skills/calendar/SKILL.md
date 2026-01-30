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

## Calendar Commands

```bash
# Set account
export GOG_ACCOUNT=[PRIMARY_EMAIL]

# Get today's events
gog calendar events [PRIMARY_EMAIL] --days 1

# Get this week
gog calendar events [PRIMARY_EMAIL] --days 7

# Create event
gog calendar create [PRIMARY_EMAIL] \
  --summary "[Event Title]" \
  --start "[YYYY-MM-DD]T[HH:MM:SS]" \
  --end "[YYYY-MM-DD]T[HH:MM:SS]" \
  --description "[Notes]"
```

---

## Configuration

```yaml
calendar:
  primary_id: [PRIMARY_EMAIL]
  email: [PRIMARY_EMAIL]
  tool: gog

  commands:
    today: "GOG_ACCOUNT=[PRIMARY_EMAIL] gog calendar events [PRIMARY_EMAIL] --days 1"
    week: "GOG_ACCOUNT=[PRIMARY_EMAIL] gog calendar events [PRIMARY_EMAIL] --days 7"
    create: "GOG_ACCOUNT=[PRIMARY_EMAIL] gog calendar create [PRIMARY_EMAIL]"

  # Protected times (from SCHEDULE.md)
  protected_blocks:
    - name: "[PROTECTED_ACTIVITY]"
      time: "[PROTECTED_START]-[PROTECTED_END]"
      days: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]
      strictness: absolute

  # Scheduling preferences
  preferences:
    buffer_between_meetings: 15  # minutes
    preferred_meeting_times: ["[ADMIN_BLOCK_START]-[ADMIN_BLOCK_END]"]
    avoid_times: ["[PROTECTED_START]-[PROTECTED_END]"]
    default_duration: 30  # minutes

  # Alert thresholds
  alerts:
    upcoming_event_threshold: 120  # minutes (2 hours)
    prep_reminder_threshold: 60    # minutes before meeting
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
  - Double-book protected time ([PROTECTED_ACTIVITY] [PROTECTED_START]-[PROTECTED_END])
```

---

## Output Formats

### Heartbeat Calendar Output

```
Calendar

**Upcoming:**
- [TIME] - [Event] with [who] @ [where]
  [Prep: (what's needed)]

**Next event:** [TIME] - [Event]
```

### Morning Review Calendar Output

```
Today's Calendar

| Time | Event | With | Prep |
|------|-------|------|------|
| [TIME] | [Event] | [Attendees] | [Needed?] |

**Conflicts:** [None or list]
**Protected blocks today:** [PROTECTED_ACTIVITY] ([PROTECTED_START]-[PROTECTED_END])
```

### Evening Review Tomorrow Preview

```
Tomorrow Preview

| Time | Event | Prep Needed |
|------|-------|-------------|
| [TIME] | [Event] | [Yes/No - what] |

**Note:** [Early start? Heavy day? Light day?]
**Prep to complete tonight:** [List]
```

---

## State

Track in `.state/calendar-state.json`:
```json
{
  "lastChecked": "[ISO_TIMESTAMP]",
  "upcomingAlerted": [],
  "prepTasksCreated": []
}
```

---

*Calendar awareness enables time-block routing and ensures [USER_NAME] is never surprised by their schedule.*
