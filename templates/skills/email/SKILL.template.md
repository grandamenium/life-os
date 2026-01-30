---
name: email
description: Inbox-zero protocol for managing email efficiently. Process, categorize, and respond to email systematically. Use when user says "check email", "process inbox", or during morning review.
---

# Email Processing Skill

> Inbox-zero protocol for managing email efficiently. Process, categorize, and respond to email systematically.

## Trigger

- Morning review (daily backlog processing)
- Heartbeat checks (new email detection)
- Manual invocation: "check email" or "process inbox"

## Entry Point Checklist

1. **Check Unread Count**
   ```bash
   [EMAIL_TOOL_UNREAD_CHECK]
   # Example: gog gmail search "is:unread" --max 50
   ```

2. **For Each Unread Email:**
   - Read subject and sender
   - Categorize (see categories below)
   - Take appropriate action

3. **Update State**
   - Note what was processed
   - Track any pending drafts

## Quick Check

```bash
[EMAIL_TOOL_QUICK_CHECK]
# Returns count of unread. If 0, skill can be skipped.
```

---

## Email Categories

### 1. NEEDS-REPLY
**Criteria:**
- Direct question requiring [USER_NAME]'s input
- From important contacts (see people/important-contacts.json)
- Business opportunities needing response
- Personal messages requiring acknowledgment

**Action:**
- Create draft reply
- Surface to user with draft
- Mark as needs attention

### 2. TASK
**Criteria:**
- Contains an action item or request
- Deadline mentioned
- Follow-up required

**Action:**
- Create task in appropriate domain
- Archive the email
- Link task to email if needed

### 3. ARCHIVE
**Criteria:**
- FYI / informational only
- Newsletters worth keeping
- Receipts and confirmations
- Automated notifications

**Action:**
- Archive immediately
- No user notification needed

### 4. SPAM / UNSUBSCRIBE
**Criteria:**
- Unwanted marketing
- Obvious spam
- Lists user never engaged with

**Action:**
- Archive or delete
- Note for potential unsubscribe (but don't auto-unsubscribe without approval)

---

## Processing Protocol

```
FOR EACH unread_email:
  
  sender = GET_SENDER(email)
  subject = GET_SUBJECT(email)
  
  # Priority routing
  IF sender IN important_contacts:
    PRIORITIZE(email)
  
  # Categorize
  IF requires_human_response(email):
    category = "NEEDS-REPLY"
    draft = CREATE_DRAFT(email)
    SURFACE_TO_USER(email, draft)
    
  ELSE IF contains_action_item(email):
    category = "TASK"
    task = CREATE_TASK_FROM(email)
    ARCHIVE(email)
    
  ELSE IF is_spam_or_unwanted(email):
    category = "SPAM"
    ARCHIVE(email)
    
  ELSE:
    category = "ARCHIVE"
    ARCHIVE(email)
```

---

## Draft Reply Format

When drafting replies, follow this structure:

```
[GREETING based on relationship]

[ACKNOWLEDGE what they wrote - 1 sentence]

[RESPONSE to their question/request]

[NEXT STEP if applicable]

[CLOSING appropriate to relationship]
```

**Example Draft:**
```
Hey [Name],

Thanks for sending this over.

[Response here - agent drafts best attempt]

Let me know if you need anything else.

[Signature]
```

**Present to user as:**
```
📧 Email from [Sender] - [Subject]
Category: NEEDS-REPLY

Draft:
---
[draft content]
---

Reply with "send" to send as-is, or provide edits.
```

---

## Archive Strategy

**What to archive immediately (no notification):**
- GitHub notifications
- Calendar invites (already on calendar)
- Shipping updates
- Read receipts
- Marketing from subscribed services

**What to archive but note:**
- Financial statements (note: "statement received")
- Important confirmations (note: "booking confirmed")

**What to keep in inbox:**
- Anything needing reply
- Anything awaiting action

---

## Tool Commands

Replace these placeholders with your actual email tool:

| Placeholder | Purpose | Example |
|-------------|---------|---------|
| `[EMAIL_TOOL_UNREAD_CHECK]` | Check unread count | `gog gmail search "is:unread" --max 50` |
| `[EMAIL_TOOL_QUICK_CHECK]` | Quick count | `gog gmail count "is:unread"` |
| `[EMAIL_TOOL_SEND]` | Send email | `gog gmail send --to X --subject Y --body Z` |
| `[EMAIL_TOOL_ARCHIVE]` | Archive email | `gog gmail archive [ID]` |
| `[EMAIL_TOOL_READ]` | Read email body | `gog gmail read [ID]` |

---

## Configuration

```yaml
# Customize these for your setup

primary_email: [PRIMARY_EMAIL_ADDRESS]
email_tool: [EMAIL_TOOL_NAME]  # e.g., gog, himalaya, etc.

# Tool commands
commands:
  unread_check: "[EMAIL_TOOL_UNREAD_CHECK]"
  send: "[EMAIL_TOOL_SEND]"
  archive: "[EMAIL_TOOL_ARCHIVE]"
  draft: "[EMAIL_TOOL_DRAFT]"

# Sender categories
vip_senders:
  - [VIP_EMAIL_1]
  - [VIP_EMAIL_2]

auto_archive_senders:
  - notifications@github.com
  - calendar-notification@google.com
  - [AUTO_ARCHIVE_SENDER]

# Processing rules
check_frequency: [HEARTBEAT_INTERVAL]  # e.g., 30m
morning_backlog_limit: 50

# Limits
limits:
  max_draft_length: [MAX_EMAIL_LENGTH]  # Default: 2000
  length_exceeded: [LENGTH_EXCEEDED_ACTION]  # warn, truncate, ask

# Advanced settings
advanced:
  archive_delay: [ARCHIVE_DELAY]  # seconds, default: 0
  draft_style_mode: [DRAFT_STYLE_MODE]  # formal, casual, match-sender
```

---

## Dependencies

- Email tool installed and authenticated
- `people/important-contacts.json` for VIP routing
- `tasks/` folder structure for task creation

## Output Format

**Heartbeat Summary:**
```
📧 Email: [X] new
- [Sender]: [Subject] → [Action taken]
- [Sender]: [Subject] → Draft ready for review
```

**Morning Review Summary:**
```
📧 Email Backlog Processed:
- [X] archived (newsletters, notifications)
- [X] converted to tasks
- [X] need your reply:
  1. [Sender] - [Subject]
  2. [Sender] - [Subject]
```

---

## State

Track in `.state/email-state.json`:
```json
{
  "lastChecked": "2025-01-28T10:00:00Z",
  "unreadAtLastCheck": 5,
  "pendingDrafts": [
    {"id": "abc123", "to": "someone@example.com", "subject": "Re: Question"}
  ]
}
```

---

*This skill processes email into actionable categories while respecting the rule: agent DRAFTS, human SENDS.*
