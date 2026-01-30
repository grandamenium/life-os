---
name: human-comms
description: Master protocol for all outbound human communication. Decides when to draft vs ask, routes to correct channel, manages approval. Use when needing to reach out to someone or respond to messages.
---

# Human Communications Skill

> Master protocol for all outbound human communication. Decides when to draft vs ask, routes to correct channel, manages approval, and tracks follow-ups.

## Trigger

- Any need to communicate externally
- Task requires contacting someone
- Follow-up reminder triggered
- Manual: "reach out to [person]" or "contact [person] about [topic]"

## Entry Point Checklist

1. **Identify Communication Need**
   - Who needs to be contacted?
   - What is the purpose?
   - What is the urgency?

2. **Decision: Draft vs Ask**
   - Can agent draft this autonomously?
   - Or should agent ask first?

3. **Channel Selection**
   - What's the right channel for this message?
   - Check recipient preferences

4. **Draft or Surface**
   - Create draft with brand-voice
   - Or surface decision to user

5. **Track for Follow-up**
   - Log the communication
   - Set follow-up reminder if needed

---

## When to Draft vs When to Ask

### Decision Tree

```
COMMUNICATION NEED identified

→ Is this a REPLY to existing thread?
  → YES: Draft response (context exists)
  → NO: Continue

→ Is recipient in known contacts with established relationship?
  → YES: Draft allowed
  → NO: Continue

→ Is this a ROUTINE communication?
  (scheduling, confirming, thanking, following up on clear item)
  → YES: Draft allowed
  → NO: Continue

→ Does this involve:
  - Commitment or promise?
  - Sensitive topic?
  - New relationship/first contact?
  - Negotiation or persuasion?
  - Anything with potential consequences?
  → YES: ASK before drafting
  → NO: Draft allowed

→ Uncertain?
  → ASK: "I think I should [action]. Should I draft something?"
```

### Quick Reference

| Scenario | Action |
|----------|--------|
| Reply to friend's text | Draft |
| Cold outreach to prospect | Ask first |
| Thank you note | Draft |
| Negotiating terms | Ask first |
| Scheduling meeting | Draft |
| Delivering bad news | Ask first |
| Routine follow-up | Draft |
| First contact with VIP | Ask first |
| Confirming details | Draft |
| Anything uncertain | Ask first |

---

## Channel Routing

### Channel Selection Matrix

| Message Type | Primary Channel | Fallback | Notes |
|--------------|-----------------|----------|-------|
| Quick question | [QUICK_CHANNEL] | [FALLBACK] | [NOTES] |
| Detailed discussion | [DETAILED_CHANNEL] | [FALLBACK] | [NOTES] |
| Formal communication | [FORMAL_CHANNEL] | [FALLBACK] | [NOTES] |
| Time-sensitive | [URGENT_CHANNEL] | [FALLBACK] | [NOTES] |
| Scheduling | [SCHEDULE_CHANNEL] | [FALLBACK] | [NOTES] |
| Document sharing | [DOCS_CHANNEL] | [FALLBACK] | [NOTES] |

### Recipient Preferences

```yaml
channel_preferences:
  "[CONTACT_1]":
    preferred: "[CHANNEL]"
    avoid: "[CHANNEL]"
    notes: "[Any special instructions]"

  "[CONTACT_2]":
    preferred: "[CHANNEL]"
    business_hours_only: true

  "[GROUP/CATEGORY]":
    default: "[CHANNEL]"
```

### Channel Selection Logic

```
DETERMINE channel for (recipient, message_type, urgency):

  IF recipient has explicit preference:
    USE preferred_channel

  ELSE IF urgency = high AND recipient allows urgent_channel:
    USE urgent_channel

  ELSE IF message_type has default_channel:
    USE message_type.default_channel

  ELSE:
    USE system.default_channel

  VALIDATE channel is appropriate for content
  RETURN selected_channel
```

---

## Approval Workflow

### Approval Levels

```yaml
approval_levels:
  auto_send:
    # Agent can send without approval
    criteria:
      - [CRITERIA_1]
      - [CRITERIA_2]
    examples:
      - "Calendar confirmations"
      - "Read receipts"

  draft_review:
    # Agent drafts, user approves
    criteria:
      - [CRITERIA]
    examples:
      - "Most replies"
      - "Routine communications"

  ask_first:
    # Agent asks before even drafting
    criteria:
      - [CRITERIA]
    examples:
      - "New contacts"
      - "Sensitive topics"

  user_only:
    # Agent doesn't touch this
    criteria:
      - [CRITERIA]
    examples:
      - "Legal matters"
      - "Confidential negotiations"
```

### Approval Flow

```
DRAFT created

→ CHECK approval_level required

→ IF auto_send:
    SEND via appropriate skill (email, messaging)
    LOG sent communication

→ IF draft_review:
    SURFACE draft to user:
    """
    Draft ready for [RECIPIENT] via [CHANNEL]:
    ---
    [DRAFT_CONTENT]
    ---
    "send" to send | "edit: [changes]" to modify | "skip" to cancel
    """

    WAIT for response
    PROCESS based on input

→ IF ask_first:
    SURFACE question:
    """
    I should contact [RECIPIENT] about [TOPIC].
    Suggested channel: [CHANNEL]

    Should I draft something?
    """

    WAIT for approval
    IF approved: CREATE draft, ENTER draft_review flow
```

---

## Follow-up Tracking

### When to Track

```yaml
track_followup_when:
  - Sent message expecting response
  - Made a request or ask
  - Promised to follow up
  - Time-sensitive thread
  - Important ongoing conversation
```

### Follow-up Record

```yaml
followup_record:
  id: "[UNIQUE_ID]"
  recipient: "[CONTACT]"
  channel: "[CHANNEL]"
  sent_at: "[TIMESTAMP]"
  topic: "[BRIEF_DESCRIPTION]"
  expecting_response: true
  followup_after: "[TIMEFRAME]"  # e.g., "3 days"
  followup_action: "[WHAT_TO_DO]"  # e.g., "ping again", "escalate"
  status: "awaiting_response | followed_up | resolved"
```

### Follow-up Protocol

```
DAILY (or per heartbeat):

  GET followups WHERE:
    status = "awaiting_response"
    sent_at + followup_after < NOW

  FOR EACH overdue_followup:
    SURFACE to user:
    """
    Follow-up reminder: [TOPIC]
    - Sent to [RECIPIENT] on [DATE]
    - No response received
    - Suggested action: [ACTION]

    Should I draft a follow-up?
    """
```

---

## Logging Protocol

### Communication Log

Every outbound communication should be logged:

```yaml
communication_log:
  timestamp: "[TIMESTAMP]"
  direction: "outbound"
  channel: "[CHANNEL]"
  recipient: "[CONTACT]"
  topic: "[BRIEF_TOPIC]"
  content_preview: "[FIRST_50_CHARS]..."
  status: "sent | draft | cancelled"
  approval_type: "[auto | reviewed | asked]"
  followup_needed: true/false
  thread_id: "[IF_PART_OF_THREAD]"
```

### Log Storage

```
OPTIONS:

1. Daily memory file:
   memory/[DATE].md - "Communications" section

2. Dedicated log:
   .state/communications-log.json

3. Per-contact history:
   people/[contact]/communications.json

CONFIGURE based on your preference
```

---

## Brand Voice Integration

### Mandatory Application

```
ALL outbound communications MUST:

1. REFERENCE brand-voice skill
2. APPLY appropriate formality level
3. VALIDATE against do's and don'ts
4. USE correct templates
5. PASS validation checklist

INTEGRATION:
  BEFORE finalizing any draft:
    INVOKE brand-voice.validate(draft, context)
    IF validation fails:
      ADJUST draft
      RE-VALIDATE
```

### Context Passing

```yaml
voice_context:
  recipient: "[CONTACT]"
  relationship: "[TYPE]"
  channel: "[CHANNEL]"
  message_type: "[TYPE]"
  urgency: "[LEVEL]"
  thread_context: "[IF_REPLY]"
```

---

## Output Formats

### Ask First Format

```
I need to contact [RECIPIENT] about [TOPIC].

Context: [BRIEF_CONTEXT]
Suggested channel: [CHANNEL]
Urgency: [LEVEL]

Should I draft something? Or would you prefer to handle this yourself?
```

### Draft Review Format

```
Draft for [RECIPIENT] via [CHANNEL]:

---
[DRAFT_CONTENT]
---

Context: [WHY_THIS_MESSAGE]
Tone: [FORMALITY_LEVEL]

Commands:
- "send" - send as-is
- "edit: [your changes]" - modify and show again
- "skip" - cancel this communication
```

### Follow-up Reminder Format

```
Follow-up Reminder

Conversation: [TOPIC]
With: [RECIPIENT]
Last contact: [DATE] via [CHANNEL]
Waiting for: [WHAT]

No response in [TIMEFRAME].

Options:
1. Draft follow-up message
2. Mark as resolved
3. Extend wait time to [LONGER]
4. I'll handle it myself
```

---

## Configuration

```yaml
# Human Communications Configuration

user_name: [USER_NAME]

# Decision defaults
defaults:
  new_contact_approval: ask_first
  routine_reply_approval: draft_review
  urgent_messages: draft_review

# Channel routing
channels:
  available:
    - email
    - [MESSAGING_PLATFORM]
    - [OTHER_CHANNEL]

  default_by_type:
    quick_question: [CHANNEL]
    formal: email
    urgent: [CHANNEL]

# Contact preferences (override defaults)
contact_preferences:
  "[CONTACT]":
    preferred_channel: [CHANNEL]
    approval_level: [LEVEL]

# Follow-up settings
followup:
  default_wait: "3 days"
  reminder_channel: [WHERE_TO_REMIND]
  auto_followup: false  # Never auto-send follow-ups

# Logging
logging:
  enabled: true
  location: "[LOG_PATH]"
  retention: "[TIMEFRAME]"

# Brand voice
brand_voice:
  skill_path: "skills/brand-voice"
  always_validate: true
```

---

## Dependencies

- Brand-voice skill (required)
- Messaging skill (for message channels)
- Email skill (for email channel)
- Calendar skill (for scheduling messages)
- Contact database

## State

Track in `.state/human-comms-state.json`:
```json
{
  "lastActivity": "[TIMESTAMP]",
  "pendingDrafts": [
    {
      "id": "[ID]",
      "recipient": "[CONTACT]",
      "channel": "[CHANNEL]",
      "draft": "[CONTENT]",
      "status": "awaiting_approval",
      "createdAt": "[TIMESTAMP]"
    }
  ],
  "activeFollowups": [
    {
      "id": "[ID]",
      "recipient": "[CONTACT]",
      "topic": "[TOPIC]",
      "sentAt": "[TIMESTAMP]",
      "followupAfter": "[TIMEFRAME]",
      "status": "awaiting_response"
    }
  ],
  "communicationStats": {
    "today": {
      "sent": 0,
      "drafted": 0,
      "asked": 0
    }
  }
}
```

---

## Error Handling

```
IF channel unavailable:
  SUGGEST alternative channel
  DO NOT auto-switch without approval

IF recipient unknown:
  ASK for contact information
  DO NOT guess

IF unsure about anything:
  DEFAULT to ask_first
  NEVER assume in communications

IF send fails:
  DO NOT retry automatically
  SURFACE error with options:
    - Retry
    - Switch channel
    - Save as draft
    - Cancel
```

---

## Autonomy Boundaries

```yaml
autonomous:
  - Log communications
  - Track follow-ups
  - Suggest channels
  - Draft for review
  - Apply brand voice

needs_approval:
  - Send any communication
  - Change recipient preferences
  - Mark follow-up as resolved

never_without_asking:
  - Contact new person
  - Send to group/list
  - Communicate about sensitive topics
  - Make commitments
```

---

*Communication is trust made visible. Every message represents [USER_NAME]. Handle with appropriate care and always err on the side of asking.*
