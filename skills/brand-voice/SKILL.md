---
name: brand-voice
description: Personal communication style guide. Ensures all agent-drafted content sounds like [USER_NAME], not a robot. Use when drafting external communications or reviewing drafts.
---

# Brand Voice Skill

> Your personal communication style guide. Ensures all agent-drafted content sounds like you, not a robot.

## Trigger

- Drafting any external communication (email, message, post)
- Before sending any response on your behalf
- Manual: "check my voice" or "review this draft"

---

## Your Communication Styles

### Personal Communications

**Style:** [PERSONAL_STYLE]

Use for: Friends, family, casual texts, personal social media

```yaml
tone: [PERSONAL_STYLE]
greeting: "[GREETING_STYLE]"
signoff: "[SIGNOFF_STYLE]"
formality: casual
```

### Professional Communications

**Style:** [PROFESSIONAL_STYLE]

Use for: Work emails, business contacts, professional networking

```yaml
tone: [PROFESSIONAL_STYLE]
greeting: "[GREETING_STYLE]"
signoff: "[SIGNOFF_STYLE]"
formality: professional
```

---

## Formality Levels

| Level | When to Use | Characteristics |
|-------|-------------|-----------------|
| **Casual** | Friends, family, close colleagues | Short, informal, greeting: [GREETING_STYLE] |
| **Conversational** | Colleagues, acquaintances | Friendly but clear, brief |
| **Professional** | New contacts, clients | Clear, concise, professional |
| **Formal** | Legal, investors, VIPs | Full sentences, proper structure |

---

## Personality Markers

```yaml
greeting_style: "[GREETING_STYLE]"
signoff_style: "[SIGNOFF_STYLE]"
signature: "[USER_NAME]"

# Context-adjusted:
casual_greeting: "[GREETING_STYLE]"
professional_greeting: "Hi [Name],"
formal_greeting: "Hello [Name],"

casual_signoff: "[SIGNOFF_STYLE]"
professional_signoff: "Best,"
formal_signoff: "Best regards,"
```

---

## Do's and Don'ts

### Always Do

- Get to the point quickly
- Keep it short
- Match the energy of who you're responding to
- Be direct about asks
- Use simple language

### Never Do

[WRITING_DONTS]

### Word Choices

```yaml
never_use:
  - "synergy"
  - "leverage"
  - "circle back"
  - "per my last email"
  - "I'd be happy to"
  - "Great question!"
```

---

## Templates by Context

### Personal Message

```
[GREETING_STYLE]

[Direct point]

[SIGNOFF_STYLE]
```

### Professional Email

```
Hi [Name],

[One sentence context if needed]

[Main point]

[Clear ask or next step]

Best,
[USER_NAME]
```

### Quick Message (iMessage, text)

- Keep it short
- Skip greetings for ongoing conversations
- Respond in kind to their style

---

## Validation Checklist

Before sending ANY communication, verify:

- [ ] Does this sound like [USER_NAME]? (Not robotic)
- [ ] Is the formality level right for this person?
- [ ] Is it short enough? (Can anything be cut?)
- [ ] No banned words/phrases?
- [ ] Would [USER_NAME] be comfortable if this were public?

---

## Configuration Summary

```yaml
user_name: "[USER_NAME]"

voice_profile:
  personal_style: "[PERSONAL_STYLE]"
  professional_style: "[PROFESSIONAL_STYLE]"
  greeting: "[GREETING_STYLE]"
  signoff: "[SIGNOFF_STYLE]"

channel_defaults:
  email:
    formality: professional
    max_length: 150 words
  message:
    formality: casual
    max_length: 500 chars
```

---

*Your voice is your brand. Every message either builds or erodes trust. This skill ensures consistency.*
