---
name: human-comms
description: Master protocol for all outbound human communication. Decides when to draft vs ask, routes to correct channel, manages approval. Use when needing to reach out to someone or respond to messages.
---

# Human Communications Skill

> Master protocol for all outbound human communication. Decides when to draft vs ask, routes to correct channel, manages approval.

## Trigger

- Any need to communicate externally
- Task requires contacting someone
- Follow-up reminder triggered
- Manual: "reach out to [person]" or "contact [person] about [topic]"

---

## When to Draft vs When to Ask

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

### Decision Tree

```
COMMUNICATION NEED identified

-> Is this a REPLY to existing thread?
   -> YES: Draft response (context exists)

-> Is recipient in known contacts?
   -> YES: Draft allowed

-> Is this ROUTINE communication?
   (scheduling, confirming, thanking)
   -> YES: Draft allowed

-> Does this involve:
   - Commitment or promise?
   - Sensitive topic?
   - New relationship/first contact?
   - Negotiation?
   -> YES: ASK before drafting

-> Uncertain?
   -> ASK: "I think I should [action]. Should I draft something?"
```

---

## Channel Routing

### Available Channels

1. **Email** (himalaya/gog) - Default for professional, formal, detailed
2. **iMessage** (imsg) - Quick, casual, known contacts

### Channel Selection

| Message Type | Primary Channel |
|--------------|-----------------|
| Quick question to friend/family | iMessage |
| Professional communication | Email |
| Detailed discussion | Email |
| Time-sensitive to known contact | iMessage |

---

## Approval Workflow

### Approval Levels

```yaml
draft_review:
  # Agent drafts, user approves before sending
  # This is the DEFAULT for almost everything
  criteria:
    - Most replies
    - Routine communications
    - Known contacts

ask_first:
  # Agent asks before even drafting
  criteria:
    - New contacts
    - Sensitive topics
    - Commitments

never_autonomous:
  # Agent does NOT send without explicit approval
  # ALL communications require approval to send
```

### Draft Review Format

```
Draft for [RECIPIENT] via [CHANNEL]:

---
[DRAFT_CONTENT]
---

Context: [WHY_THIS_MESSAGE]

Commands:
- "send" - send as-is
- "edit: [your changes]" - modify
- "skip" - cancel
```

---

## Configuration

```yaml
user_name: [USER_NAME]

defaults:
  new_contact_approval: ask_first
  routine_reply_approval: draft_review
  all_sends: require_approval

channels:
  available:
    - email
    - imessage

  default_by_type:
    quick_question: imessage
    formal: email

contact_preferences:
  # Add your contact preferences during onboarding
  # "[CONTACT_NAME]":
  #   preferred_channel: imessage
  # Example:
  # "[Example Contact]":
  #   preferred_channel: email

brand_voice:
  skill_path: "skills/brand-voice"
  always_validate: true
```

---

## Autonomy Boundaries

```yaml
autonomous:
  - Draft for review
  - Suggest channels
  - Apply brand voice

needs_approval:
  - Send any communication
  - Contact new person

never_without_asking:
  - Send to group/list
  - Make commitments
  - Communicate sensitive topics
```

---

*Communication is trust made visible. Every message represents [USER_NAME]. Handle with appropriate care and always err on the side of asking.*
