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
   himalaya envelope list -w 120
   # or: GOG_ACCOUNT=[PRIMARY_EMAIL] gog gmail search "is:unread" --max 50
   ```

2. **For Each Unread Email:**
   - Read subject and sender
   - Categorize (see categories below)
   - Take appropriate action

3. **Update State**
   - Note what was processed
   - Track any pending drafts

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

## Configuration

```yaml
primary_email: [PRIMARY_EMAIL]
email_tool: himalaya + gog

commands:
  unread_check: "himalaya envelope list -w 120"
  send: "GOG_ACCOUNT=[PRIMARY_EMAIL] gog gmail send"
  archive: "GOG_ACCOUNT=[PRIMARY_EMAIL] gog gmail archive [ID]"
  draft: "GOG_ACCOUNT=[PRIMARY_EMAIL] gog gmail draft create"

# VIP senders
vip_senders:
  # From people/important-contacts.json

# Auto-archive senders
auto_archive_senders:
  - notifications@github.com
  - calendar-notification@google.com
  - noreply@
  - no-reply@

# Processing rules
processing:
  style: inbox-zero  # aggressive archiving
  check_frequency: 30m
  morning_backlog_limit: 50

# Limits
limits:
  max_draft_length: 2000
  length_exceeded: warn
```

---

## Archive Strategy (Inbox Zero)

**Archive immediately (no notification):**
- GitHub notifications
- Calendar invites (already on calendar)
- Shipping updates
- Read receipts
- Marketing from subscribed services

**Archive but note:**
- Financial statements (note: "statement received")
- Important confirmations (note: "booking confirmed")

**Keep in inbox:**
- Anything needing reply
- Anything awaiting action

---

## Draft Reply Format

When drafting replies:

```
[Casual greeting]

[Acknowledge what they wrote - 1 sentence]

[Response to their question/request]

[Next step if applicable]

[Casual closing]
```

Example:
```
Hey [Name],

Thanks for sending this over.

[Response here]

Let me know if you need anything else.

[USER_NAME]
```

---

## Output Format

**Heartbeat Summary:**
```
Email: [X] new
- [Sender]: [Subject] -> [Action taken]
- [Sender]: [Subject] -> Draft ready for review
```

**Morning Review Summary:**
```
Email Backlog Processed:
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
  "lastChecked": "2026-01-29T10:00:00Z",
  "unreadAtLastCheck": 5,
  "pendingDrafts": []
}
```

---

*This skill processes email into actionable categories while respecting the rule: agent DRAFTS, human SENDS.*
