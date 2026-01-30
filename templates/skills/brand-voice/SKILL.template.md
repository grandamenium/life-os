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

## Entry Point Checklist

1. **Identify Communication Context**
   - Who is the recipient?
   - What is the channel/platform?
   - What is the relationship level?

2. **Apply Voice Principles**
   - Match tone to context
   - Adjust formality level
   - Include personality markers

3. **Run Validation Checklist**
   - Does this sound like [USER_NAME]?
   - Is it appropriate for the relationship?
   - Would [USER_NAME] be comfortable sending this?

4. **Adjust Based on Feedback**
   - Note corrections for future

---

## Voice Principles

### Tone

```yaml
default_tone: [TONE_DESCRIPTION]
# Examples: casual-professional, warm-direct, friendly-authoritative

tone_spectrum:
  most_casual: [CONTEXT_WHEN_MOST_CASUAL]
  # e.g., "close friends, informal group chats"

  most_formal: [CONTEXT_WHEN_MOST_FORMAL]
  # e.g., "investor communications, legal matters"

  default: [CONTEXT_FOR_DEFAULT]
  # e.g., "professional contacts, new acquaintances"
```

### Formality Levels

| Level | When to Use | Characteristics |
|-------|-------------|-----------------|
| **Casual** | [CASUAL_CONTEXTS] | [CASUAL_MARKERS] |
| **Conversational** | [CONVERSATIONAL_CONTEXTS] | [CONVERSATIONAL_MARKERS] |
| **Professional** | [PROFESSIONAL_CONTEXTS] | [PROFESSIONAL_MARKERS] |
| **Formal** | [FORMAL_CONTEXTS] | [FORMAL_MARKERS] |

### Personality Markers

Things that make your writing distinctly YOU:

```yaml
signature_phrases:
  - "[PHRASE_1]"
  - "[PHRASE_2]"
  - "[PHRASE_3]"

greeting_style:
  casual: "[CASUAL_GREETING]"  # e.g., "Hey!"
  professional: "[PRO_GREETING]"  # e.g., "Hi [Name],"
  formal: "[FORMAL_GREETING]"  # e.g., "Dear [Name],"

closing_style:
  casual: "[CASUAL_CLOSE]"  # e.g., "Later!"
  professional: "[PRO_CLOSE]"  # e.g., "Best,"
  formal: "[FORMAL_CLOSE]"  # e.g., "Sincerely,"

punctuation_habits:
  - "[HABIT_1]"  # e.g., "Uses em dashes liberally"
  - "[HABIT_2]"  # e.g., "Rarely uses exclamation marks"

capitalization:
  - "[CAP_HABIT]"  # e.g., "Lowercase in casual messages"
```

---

## Do's and Don'ts

### Always Do

- [DO_1]
- [DO_2]
- [DO_3]
- [DO_4]
- [DO_5]

**Examples:**
```
# DO: [EXAMPLE_OF_GOOD_PRACTICE]
# DO: [EXAMPLE_OF_GOOD_PRACTICE]
```

### Never Do

- [DONT_1]
- [DONT_2]
- [DONT_3]
- [DONT_4]
- [DONT_5]

**Examples:**
```
# DON'T: [EXAMPLE_OF_BAD_PRACTICE]
# DON'T: [EXAMPLE_OF_BAD_PRACTICE]
```

### Word Choices

```yaml
use_instead:
  "[AVOID_WORD_1]": "[PREFER_WORD_1]"
  "[AVOID_WORD_2]": "[PREFER_WORD_2]"
  "[AVOID_WORD_3]": "[PREFER_WORD_3]"

never_use:
  - "[BANNED_WORD_1]"
  - "[BANNED_WORD_2]"
  - "[BANNED_PHRASE_1]"
```

---

## Templates by Context

### Email

```markdown
# Casual Email
[GREETING]

[OPENING_LINE]

[BODY - short paragraphs, conversational]

[CLOSING_LINE]

[SIGNATURE]
```

```markdown
# Professional Email
[GREETING],

[CONTEXT_SENTENCE]

[MAIN_POINT]

[NEXT_STEPS_IF_ANY]

[CLOSING],
[NAME]
```

### Message (SMS/Chat)

```yaml
casual_message:
  length: "[LENGTH_GUIDANCE]"
  punctuation: "[PUNCT_STYLE]"
  emojis: "[EMOJI_USAGE]"

  example: |
    [EXAMPLE_CASUAL_MESSAGE]

professional_message:
  length: "[LENGTH_GUIDANCE]"
  punctuation: "[PUNCT_STYLE]"
  emojis: "[EMOJI_USAGE]"

  example: |
    [EXAMPLE_PRO_MESSAGE]
```

### Community Post

```markdown
# Community/Social Post Template

[HOOK_LINE]

[VALUE/CONTENT]

[ENGAGEMENT_PROMPT_IF_APPROPRIATE]
```

### Professional/Business

```markdown
# Formal Business Communication

[PROPER_GREETING],

[PURPOSE_STATEMENT]

[SUPPORTING_DETAILS]

[CLEAR_ASK_OR_NEXT_STEPS]

[PROFESSIONAL_CLOSING],
[USER_NAME]
[TITLE_IF_RELEVANT]
```

---

## Relationship-Based Adjustments

### By Relationship Type

| Relationship | Formality | Personality Level | Key Adjustments |
|--------------|-----------|-------------------|-----------------|
| **Close Friend** | Casual | High | [FRIEND_ADJUSTMENTS] |
| **Acquaintance** | Conversational | Medium | [ACQ_ADJUSTMENTS] |
| **Professional Contact** | Professional | Low-Medium | [PRO_ADJUSTMENTS] |
| **Boss/Authority** | Professional-Formal | Low | [AUTHORITY_ADJUSTMENTS] |
| **Client** | Professional | Medium | [CLIENT_ADJUSTMENTS] |
| **Stranger/Cold Outreach** | Professional | Low | [COLD_ADJUSTMENTS] |
| **VIP/High Stakes** | Formal | Low | [VIP_ADJUSTMENTS] |

### Context Modifiers

```
IF replying:
  Match their energy level (but stay within your range)
  Mirror their formality (within your bounds)

IF initiating:
  Default to slightly more formal than relationship suggests
  Warm up based on response

IF bad news:
  More direct, less fluff
  [BAD_NEWS_ADJUSTMENTS]

IF asking for something:
  [ASK_ADJUSTMENTS]

IF thanking:
  [GRATITUDE_ADJUSTMENTS]
```

---

## Validation Checklist

Before sending ANY communication, verify:

```
[ ] Does this sound like [USER_NAME]? (Read it aloud)
[ ] Is the formality level appropriate for the recipient?
[ ] Are the greetings/closings right for this relationship?
[ ] Did I avoid the "Never Use" words/phrases?
[ ] Is the length appropriate for the channel?
[ ] Would [USER_NAME] be comfortable if this were public?
[ ] If unsure: Flag for human review
```

### Quality Signals

**Sounds Right:**
- Natural flow, not stilted
- Matches previous communications with this person
- Appropriate personality showing through

**Sounds Wrong:**
- Too formal/robotic
- Too casual for context
- Generic phrases that could be anyone

---

## Learning Protocol

### Capturing Feedback

```
WHEN [USER_NAME] edits a draft:
  COMPARE original vs edited
  NOTE changes:
    - Tone adjustments
    - Word choices
    - Structure changes
  UPDATE voice profile if pattern emerges

WHEN [USER_NAME] says "this doesn't sound like me":
  ASK what specifically feels off
  DOCUMENT correction
  UPDATE guidelines
```

### Periodic Review

```
MONTHLY:
  Review successful communications
  Note any new patterns
  Update templates if voice has evolved
```

---

## Configuration

```yaml
# Brand Voice Configuration

user_name: [USER_NAME]

voice_profile:
  overall_tone: [TONE]
  formality_default: [LEVEL]
  personality_level: [LOW/MEDIUM/HIGH]

channel_defaults:
  email:
    formality: [LEVEL]
    max_length: [WORDS]
  message:
    formality: [LEVEL]
    max_length: [CHARS]
  community_post:
    formality: [LEVEL]
    max_length: [WORDS]

relationship_contacts:
  # Map specific contacts to relationship types
  "[CONTACT_EMAIL_1]": "close_friend"
  "[CONTACT_EMAIL_2]": "boss"
  "[DOMAIN_@company.com]": "professional"

signature:
  casual: "[CASUAL_SIG]"
  professional: "[PRO_SIG]"
  formal: "[FORMAL_SIG]"
```

---

## Integration Points

### With Other Skills

```yaml
integrations:
  email:
    apply_voice: true
    default_template: "professional_email"

  messaging:
    apply_voice: true
    default_template: "casual_message"

  human-comms:
    reference_for: "all_outbound"
    validation_required: true
```

---

## Dependencies

- Contact relationship mapping (people/important-contacts.json or equivalent)
- Communication history for pattern learning
- User feedback loop

## Output Format

This skill doesn't produce standalone output - it modifies/validates other outputs.

**Validation output:**
```
Voice Check: PASS/FAIL
- Tone: [appropriate/too_formal/too_casual]
- Personality: [present/missing]
- Issues: [list if any]
- Suggested edits: [if any]
```

## State

Track in `.state/brand-voice-state.json`:
```json
{
  "lastUpdated": "[DATE]",
  "recentCorrections": [
    {
      "date": "[DATE]",
      "context": "[what was corrected]",
      "learning": "[what to remember]"
    }
  ],
  "contactPreferences": {
    "[CONTACT]": {
      "preferredFormality": "[LEVEL]",
      "notes": "[any specific notes]"
    }
  }
}
```

---

## Quick Reference

| Context | Formality | Template |
|---------|-----------|----------|
| Friend text | Casual | casual_message |
| Work email | Professional | professional_email |
| Client email | Professional | professional_email |
| Community post | Conversational | community_post |
| Cold outreach | Professional | formal_business |
| VIP communication | Formal | formal_business |

---

*Your voice is your brand. Every message either builds or erodes trust. This skill ensures consistency.*
