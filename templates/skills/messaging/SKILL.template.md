---
name: messaging
description: Unified protocol for managing direct messages across platforms. Use when user says "check messages" or needs to manage conversations.
---

# Messaging Skill

> Unified protocol for managing direct messages across any platform. Check, read, draft, and track messages from one skill.

## Trigger

- Heartbeat checks (periodic message monitoring)
- Morning review (message backlog processing)
- Manual: "check messages" or "check [PLATFORM]"
- Notification of new message received

## Entry Point Checklist

1. **Check Enabled Platforms**
   - Which platforms are configured?
   - What tools/APIs are available?

2. **Retrieve New Messages**
   - Run platform-specific retrieval
   - Note unread counts

3. **Prioritize by Sender**
   - VIP contacts first
   - Time-sensitive items
   - Regular contacts

4. **Draft Responses (if appropriate)**
   - Apply brand-voice skill
   - Follow autonomy rules

5. **Update State**
   - Mark as processed
   - Track pending drafts

---

## Platform Configuration

### Supported Platforms

This skill is platform-agnostic. Configure your specific platforms:

```yaml
platforms:
  [PLATFORM_1]:  # e.g., imessage, telegram, slack, whatsapp, signal
    enabled: true
    tool: "[TOOL_OR_MCP_SERVER]"  # e.g., "mcp__imessage", "telegram-cli"
    check_command: "[COMMAND_TO_CHECK]"
    read_command: "[COMMAND_TO_READ]"
    send_command: "[COMMAND_TO_SEND]"
    autonomy_level: "[draft_only | alert_only | autonomous]"

  [PLATFORM_2]:
    enabled: true
    tool: "[TOOL_OR_MCP_SERVER]"
    check_command: "[COMMAND]"
    read_command: "[COMMAND]"
    send_command: "[COMMAND]"
    autonomy_level: "[LEVEL]"
```

### Platform Tool Reference

Replace placeholders with your actual commands:

| Platform | Check Unread | Read Message | Send Message |
|----------|--------------|--------------|--------------|
| iMessage | `[IMESSAGE_CHECK]` | `[IMESSAGE_READ]` | `[IMESSAGE_SEND]` |
| Telegram | `[TELEGRAM_CHECK]` | `[TELEGRAM_READ]` | `[TELEGRAM_SEND]` |
| WhatsApp | `[WHATSAPP_CHECK]` | `[WHATSAPP_READ]` | `[WHATSAPP_SEND]` |
| Signal | `[SIGNAL_CHECK]` | `[SIGNAL_READ]` | `[SIGNAL_SEND]` |
| Slack DMs | `[SLACK_CHECK]` | `[SLACK_READ]` | `[SLACK_SEND]` |
| SMS | `[SMS_CHECK]` | `[SMS_READ]` | `[SMS_SEND]` |

---

## Message Retrieval Protocol

### Quick Check (Heartbeat)

```
FOR EACH enabled_platform:
  count = RUN check_command

  IF count > 0:
    ADD to unread_summary

RETURN unread_summary
```

**Output format:**
```
Messages: [PLATFORM_1]: [X] new | [PLATFORM_2]: [X] new
```

### Full Retrieval (Morning/Manual)

```
FOR EACH enabled_platform:
  messages = RUN read_command (last [TIME_WINDOW])

  FOR EACH message:
    sender = EXTRACT_SENDER(message)
    content = EXTRACT_CONTENT(message)
    timestamp = EXTRACT_TIME(message)

    CATEGORIZE by:
      - Priority (VIP vs regular)
      - Action needed (reply vs FYI)
      - Urgency (time-sensitive markers)

  SORT by priority, then timestamp

RETURN categorized_messages
```

---

## Priority Contacts

### VIP Routing

Messages from these contacts get immediate attention:

```yaml
priority_contacts:
  tier_1_immediate:  # Alert immediately, always draft reply
    - "[CONTACT_1]"
    - "[CONTACT_2]"

  tier_2_high:  # Include in every check, draft if actionable
    - "[CONTACT_3]"
    - "[CONTACT_4]"

  tier_3_normal:  # Standard processing
    - "[default for unlisted contacts]"

  tier_4_low:  # Batch process, no rush
    - "[CONTACT_5]"
    - "[PATTERN_MATCH]"
```

### Contact Lookup

```
WHEN processing message:
  sender = GET_SENDER(message)

  IF sender IN priority_contacts:
    priority = GET_TIER(sender)
  ELSE:
    priority = tier_3_normal

  APPLY priority to processing order
```

---

## Draft Response Protocol

### When to Draft

```
DECISION TREE:

New message received
→ Is sender in priority_contacts tier_1?
  → YES: Always draft, surface immediately
  → NO: Continue

→ Does message contain a question?
  → YES: Draft response
  → NO: Continue

→ Does message require acknowledgment?
  → YES: Draft brief acknowledgment
  → NO: Mark as FYI only

→ Is message time-sensitive?
  → YES: Draft and surface with urgency flag
  → NO: Standard processing
```

### Draft Format

```markdown
---
platform: [PLATFORM]
to: [RECIPIENT]
in_reply_to: [ORIGINAL_MESSAGE_PREVIEW]
drafted_at: [TIMESTAMP]
---

[DRAFT_CONTENT]

---
Commands: "send" to send as-is | "edit: [changes]" | "skip"
```

### Applying Brand Voice

```
BEFORE creating draft:
  1. GET relationship_type(sender)
  2. GET platform_defaults(platform)
  3. APPLY brand-voice skill
  4. VALIDATE tone and formality
```

---

## Read/Unread Tracking

### State Management

```yaml
tracking:
  method: "[native | manual | hybrid]"

  # Native: Platform tracks read/unread (preferred)
  # Manual: Agent tracks in state file
  # Hybrid: Use native when available, manual fallback
```

### Manual Tracking State

```json
{
  "platforms": {
    "[PLATFORM]": {
      "lastChecked": "[TIMESTAMP]",
      "lastMessageId": "[ID]",
      "unreadCount": 0,
      "pendingDrafts": []
    }
  }
}
```

### Marking as Processed

```
AFTER processing message:
  IF platform supports mark_read:
    RUN mark_read_command
  ELSE:
    UPDATE state.lastMessageId
    UPDATE state.lastChecked
```

---

## Autonomy Rules

### Autonomy Levels

| Level | Description | When to Use |
|-------|-------------|-------------|
| **autonomous** | Send without asking | [CONTEXTS_FOR_AUTONOMOUS] |
| **draft_only** | Draft, wait for approval | [CONTEXTS_FOR_DRAFT] |
| **alert_only** | Notify, no draft | [CONTEXTS_FOR_ALERT] |
| **silent** | Log only, no notification | [CONTEXTS_FOR_SILENT] |

### Default Configuration

```yaml
autonomy_defaults:
  tier_1_contacts: draft_only  # Always want human approval for VIPs
  tier_2_contacts: draft_only
  tier_3_contacts: draft_only
  tier_4_contacts: alert_only

  # Never send autonomously without explicit configuration
  autonomous_allowed: false

  # Override for specific scenarios
  overrides:
    "[SPECIFIC_CONTACT]": autonomous  # e.g., automated replies
    "[GROUP_CHAT]": silent  # Just monitor, don't respond
```

### Safety Constraints

```yaml
never_autonomous:
  - First message to new contact
  - Messages containing sensitive topics
  - Messages to tier_1 or tier_2 contacts
  - Group messages where you're not admin
  - Anything flagged as uncertain

always_draft_first:
  - Responses longer than [MAX_CHARS] characters
  - Messages containing commitments or promises
  - Messages with potential business implications
```

---

## Processing Flow

### Heartbeat Check

```
1. RUN quick_check on all platforms
2. IF total_unread > 0:
     SURFACE summary: "[X] messages across [platforms]"
3. IF tier_1_message:
     SURFACE immediately with draft
4. UPDATE state
```

### Full Processing

```
1. FOR EACH platform:
     messages = RETRIEVE_NEW()

2. SORT all messages by priority

3. FOR EACH message:
     IF needs_response:
       draft = CREATE_DRAFT()
       VALIDATE with brand-voice
       ADD to pending_drafts
     ELSE:
       MARK as processed

4. SURFACE summary with drafts

5. UPDATE state
```

---

## Output Formats

### Heartbeat Summary

```
Messages: [X] new
- [PLATFORM]: [Sender] - [Preview] → [draft ready | needs attention | FYI]
```

### Full Check Summary

```
# Messages Summary

## Needs Response ([X])
1. **[Sender]** via [Platform] - [Time]
   > [Message preview]

   Draft ready: [yes/no]
   [Draft content if available]

## FYI Only ([X])
- [Sender]: [Preview]
- [Sender]: [Preview]

## Processed ([X])
- [Count] messages archived/marked read
```

---

## Configuration

```yaml
# Messaging Skill Configuration

user_name: [USER_NAME]

# Platform configurations
platforms:
  [PLATFORM_NAME]:
    enabled: true
    tool: "[TOOL_NAME]"
    commands:
      read: "[PLATFORM_READ_COMMAND]"
      send: "[PLATFORM_SEND_COMMAND]"
      mark_read: "[PLATFORM_MARK_READ_COMMAND]"
    autonomy_level: "[LEVEL]"

check_intervals:
  heartbeat: [MINUTES]
  full_check: "[SCHEDULE]"  # e.g., "morning, evening"

priority_contacts:
  tier_1:
    - "[CONTACT]"
  tier_2:
    - "[CONTACT]"

response_defaults:
  max_response_time: "[TIMEFRAME]"  # e.g., "4 hours for tier_1"
  draft_style: "[REFERENCE_TO_BRAND_VOICE]"

notifications:
  tier_1: immediate
  tier_2: next_check
  tier_3: batch
  tier_4: silent

# Limits
limits:
  max_message_length: [MAX_MESSAGE_LENGTH]  # Default: 1000
  length_exceeded: [LENGTH_EXCEEDED_ACTION]  # warn, truncate, ask
```

---

## Dependencies

- Platform-specific tools (MCP servers, CLIs, APIs)
- Brand-voice skill for draft validation
- Contact database for priority routing
- State file for tracking

## State

Track in `.state/messaging-state.json`:
```json
{
  "lastFullCheck": "[TIMESTAMP]",
  "platforms": {
    "[PLATFORM]": {
      "lastChecked": "[TIMESTAMP]",
      "unreadCount": 0,
      "lastMessageId": "[ID]"
    }
  },
  "pendingDrafts": [
    {
      "platform": "[PLATFORM]",
      "to": "[RECIPIENT]",
      "draft": "[CONTENT]",
      "createdAt": "[TIMESTAMP]"
    }
  ],
  "recentlySent": [
    {
      "platform": "[PLATFORM]",
      "to": "[RECIPIENT]",
      "sentAt": "[TIMESTAMP]"
    }
  ]
}
```

---

## Platform-Specific Notes

### iMessage
```yaml
notes:
  - Requires macOS
  - Use AppleScript or MCP server
  - Group chats have different handling
```

### Telegram
```yaml
notes:
  - Bot API vs user client
  - Consider tdlib for user account
  - Rate limits apply
```

### WhatsApp
```yaml
notes:
  - Business API vs personal
  - Webhook-based typically
  - Compliance considerations
```

### Slack DMs
```yaml
notes:
  - Different from channel messages
  - Use Slack MCP or API
  - Workspace-specific
```

---

## Error Handling

```
IF platform unavailable:
  LOG error
  SKIP platform
  CONTINUE with others
  SURFACE: "[Platform] check failed - [reason]"

IF message retrieval fails:
  RETRY once
  IF still fails:
    LOG and surface error

IF send fails:
  DO NOT retry automatically
  SURFACE error to user
  KEEP draft for manual retry
```

---

*Messages are where relationships live. Handle them with care, respond with your voice, and never miss the important ones.*
