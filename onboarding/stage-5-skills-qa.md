# Stage 5: Skill Configuration

> Configure agent skills - how the agent executes specific capabilities.

**Time:** 5-15 minutes
**Creates:** Skill files in `.claude/skills/` (Claude Code) or `skills/` (ClawdBot)
**Dependencies:** Stage 4 (integrations determine which skills are relevant)

---

## ⚠️ CRITICAL: Mandatory Questions

**You MUST ask ALL mandatory questions in this stage.**

Do not skip mandatory questions. Do not assume answers.
See `onboarding-architecture.md` for full protocol.

---

## 🚨🚨🚨 CRITICAL: WRITE EACH SKILL IMMEDIATELY 🚨🚨🚨

**THIS IS NON-NEGOTIABLE:**

After configuring EACH skill with the user, you MUST:
1. **IMMEDIATELY** create the skill folder in the target location
2. **IMMEDIATELY** copy the template from `skills/[name]/SKILL.md`
3. **IMMEDIATELY** replace ALL placeholders with the user's answers
4. **IMMEDIATELY** verify the file was written correctly
5. **ONLY THEN** move on to the next skill

**DO NOT batch skill creation. DO NOT wait until the end. WRITE EACH SKILL AS SOON AS IT'S CONFIGURED.**

---

## Pre-Stage Check

1. Read `.state/onboarding-state.json` to get platform
2. Determine skill output location:
   - **Claude Code:** `.claude/skills/[skill-name]/SKILL.md`
   - **ClawdBot:** `skills/[skill-name]/SKILL.md`
3. Create the output directory: `mkdir -p .claude/skills` (for Claude Code)

---

## Skill Philosophy

**Tell the user:**

> "This workspace supports ANY skill you want to add. Skills are just markdown files that teach me how to do specific things. We'll set up the core ones now, and you can always add more later."

---

## SKILL 1: Brand Voice (MANDATORY)

**Brand voice is REQUIRED.** This skill ensures all agent communications sound like the user.

### Q5.1 (MANDATORY): Personal Communication Style

```
Q: "Let's set up your brand voice - how you communicate. First, for PERSONAL communications (texts to friends, casual emails):

How would you describe your style?"
```

**Options:**
1. Casual and brief - text message style
2. Friendly but complete sentences
3. Warm and expressive
4. Other (let them describe)

**STORE ANSWER AS:** `personal_style`

### Q5.2 (MANDATORY): Professional Communication Style

```
Q: "Now for PROFESSIONAL communications (work emails, business messages):

How would you describe your style?"
```

**Options:**
1. Direct and concise - get to the point
2. Professional but approachable
3. Formal and thorough
4. Other (let them describe)

**STORE ANSWER AS:** `professional_style`

### Q5.3 (MANDATORY): Greeting Style

```
Q: "What's your typical greeting style?"
```

**Options:**
1. "Hey [name]" - casual
2. "Hi [name]" - friendly
3. "[Name]," - direct, no greeting word
4. Other (let them specify)

**STORE ANSWER AS:** `greeting_style`

### Q5.4 (MANDATORY): Sign-off Style

```
Q: "How do you usually sign off messages?"
```

**Options:**
1. Just my name / initials
2. "Thanks, [name]"
3. "Best, [name]"
4. Other (let them specify)

**STORE ANSWER AS:** `signoff_style`

### 🔴 IMMEDIATELY WRITE BRAND-VOICE SKILL 🔴

**RIGHT NOW, before asking any more questions:**

1. Create directory: `mkdir -p .claude/skills/brand-voice`
2. Read template: `skills/brand-voice/SKILL.md`
3. Replace ALL placeholders:
   - `[USER_NAME]` → user's actual name (from Stage 2)
   - `[PERSONAL_STYLE]` → answer from Q5.1
   - `[PROFESSIONAL_STYLE]` → answer from Q5.2
   - `[GREETING_STYLE]` → answer from Q5.3
   - `[SIGNOFF_STYLE]` → answer from Q5.4
   - `[WRITING_DONTS]` → pet peeves from Stage 2 (if any)
4. Write to: `.claude/skills/brand-voice/SKILL.md`
5. Verify file exists and contains user's actual values

**DO NOT PROCEED until brand-voice skill is written.**

---

## SKILL 2: Morning Review (MANDATORY)

### Q5.5 (MANDATORY): Review Preferences

```
Q: "For your daily reviews (morning briefing & evening wrap-up), what level of detail do you want?"
```

**Options:**
1. Quick summary - just the essentials
2. Moderate - key items with some context
3. Comprehensive - full details and analysis
4. Other (let them specify)

**STORE ANSWER AS:** `review_detail_level`

### 🔴 IMMEDIATELY WRITE MORNING-REVIEW SKILL 🔴

**RIGHT NOW:**

1. Create directory: `mkdir -p .claude/skills/morning-review`
2. Read template: `skills/morning-review/SKILL.md`
3. Replace ALL placeholders:
   - `[USER_NAME]` → user's actual name
   - `[TIMEZONE]` → user's timezone (from Stage 2)
   - `[MORNING_REVIEW_TIME]` → from Stage 3
   - `[REVIEW_DETAIL_LEVEL]` → answer from Q5.5
   - All other placeholders with actual values
4. Write to: `.claude/skills/morning-review/SKILL.md`
5. Verify file exists

---

## SKILL 3: Evening Review (MANDATORY)

Uses same `review_detail_level` from Q5.5.

### 🔴 IMMEDIATELY WRITE EVENING-REVIEW SKILL 🔴

**RIGHT NOW:**

1. Create directory: `mkdir -p .claude/skills/evening-review`
2. Read template: `skills/evening-review/SKILL.md`
3. Replace ALL placeholders with actual values
4. Write to: `.claude/skills/evening-review/SKILL.md`
5. Verify file exists

---

## SKILL 4: Email (If Email Integration Enabled)

### Q5.6 (Conditional): Email Processing Style

```
Q: "For email processing, what's your approach?"
```

**Options:**
1. Inbox zero - aggressive archiving
2. Organized folders - keep sorted
3. Minimal touch - only flag important
4. Other (describe your system)

**STORE ANSWER AS:** `email_style`

### 🔴 IMMEDIATELY WRITE EMAIL SKILL 🔴

1. Create directory: `mkdir -p .claude/skills/email`
2. Read template: `skills/email/SKILL.md`
3. Replace ALL placeholders including `[EMAIL_STYLE]`
4. Write to: `.claude/skills/email/SKILL.md`
5. Verify file exists

---

## SKILL 5: Calendar (If Calendar Integration Enabled)

### Q5.7 (Conditional): Meeting Preparation

```
Q: "How much meeting prep do you want me to do?"
```

**Options:**
1. None - just remind me of meetings
2. Basic - gather context on attendees
3. Full prep - research, notes, agenda review
4. Other (specify)

**STORE ANSWER AS:** `meeting_prep_level`

### 🔴 IMMEDIATELY WRITE CALENDAR SKILL 🔴

1. Create directory: `mkdir -p .claude/skills/calendar`
2. Read template: `skills/calendar/SKILL.md`
3. Replace ALL placeholders including `[MEETING_PREP_LEVEL]`
4. Write to: `.claude/skills/calendar/SKILL.md`
5. Verify file exists

---

## ADDITIONAL SKILLS (Modular Loop)

### Q5.8: Add More Skills?

```
Q: "Core skills are set up. Want to configure additional skills?

Available:
- Research (how I gather information)
- Coding (development workflow)
- Human Comms (outbound messaging protocol)
- Custom (describe any workflow you want)"
```

**Options:**
1. Yes, let's configure more
2. No, this is good for now

### If Yes - Loop Through Each Skill

**For EACH skill the user wants:**

#### Research Skill

```
Q: "For research tasks, what's your default depth preference?"
```
Options: Quick overview | Moderate depth | Deep dive | Depends on topic

**STORE AS:** `research_depth`

**🔴 IMMEDIATELY WRITE:**
1. `mkdir -p .claude/skills/research`
2. Copy and customize `skills/research/SKILL.md`
3. Write to `.claude/skills/research/SKILL.md`

#### Coding Skill

```
Q: "For coding work, what's your preference?"
```
Options: Follow existing patterns | Suggest improvements | Minimal changes only | Other

**STORE AS:** `coding_style`

**🔴 IMMEDIATELY WRITE:**
1. `mkdir -p .claude/skills/coding`
2. Copy and customize `skills/coding/SKILL.md`
3. Write to `.claude/skills/coding/SKILL.md`

#### Human Comms Skill

```
Q: "For outbound communications, should I draft messages or ask first?"
```
Options: Draft and show me | Ask before drafting | Depends on urgency | Other

**STORE AS:** `human_comms_style`

**🔴 IMMEDIATELY WRITE:**
1. `mkdir -p .claude/skills/human-comms`
2. Copy and customize `skills/human-comms/SKILL.md`
3. Write to `.claude/skills/human-comms/SKILL.md`

### After Each Skill, Ask:

```
Q: "Want to configure another skill?"
```

Keep looping until user says no.

---

## Update State File

After ALL skills are written, create/update `.state/skills-state.json`:

```json
{
  "version": 1,
  "skill_location": ".claude/skills",
  "skills_configured": {
    "brand-voice": { "enabled": true, "mandatory": true },
    "morning-review": { "enabled": true, "mandatory": true },
    "evening-review": { "enabled": true, "mandatory": true },
    "email": { "enabled": [true/false based on config], "mandatory": false },
    "calendar": { "enabled": [true/false based on config], "mandatory": false },
    "research": { "enabled": [true/false based on config], "mandatory": false },
    "coding": { "enabled": [true/false based on config], "mandatory": false },
    "human-comms": { "enabled": [true/false based on config], "mandatory": false }
  },
  "brand_voice": {
    "personal_style": "[ACTUAL VALUE from Q5.1]",
    "professional_style": "[ACTUAL VALUE from Q5.2]",
    "greeting": "[ACTUAL VALUE from Q5.3]",
    "signoff": "[ACTUAL VALUE from Q5.4]"
  },
  "review_detail_level": "[ACTUAL VALUE from Q5.5]",
  "email_style": "[ACTUAL VALUE from Q5.6 or null]",
  "meeting_prep": "[ACTUAL VALUE from Q5.7 or null]",
  "research_depth": "[ACTUAL VALUE or null]",
  "coding_style": "[ACTUAL VALUE or null]",
  "human_comms_style": "[ACTUAL VALUE or null]"
}
```

---

## 🛑🛑🛑 MANDATORY STAGE COMPLETION ENFORCEMENT 🛑🛑🛑

**BEFORE PROCEEDING TO STAGE 6, YOU MUST COMPLETE THIS ENTIRE CHECKLIST:**

### 1. REVIEW ALL ANSWERS COLLECTED

Go back through EVERY question you asked in this stage. List out:
- Q5.1 answer: _______________
- Q5.2 answer: _______________
- Q5.3 answer: _______________
- Q5.4 answer: _______________
- Q5.5 answer: _______________
- Q5.6 answer (if applicable): _______________
- Q5.7 answer (if applicable): _______________
- Additional skills configured: _______________

### 2. VERIFY ALL SKILL FILES WERE WRITTEN

**For EACH skill the user configured, verify:**

```bash
# Run these checks - ALL must pass
ls -la .claude/skills/brand-voice/SKILL.md
ls -la .claude/skills/morning-review/SKILL.md
ls -la .claude/skills/evening-review/SKILL.md
# Plus any additional skills configured
```

### 3. VERIFY ALL PLACEHOLDERS WERE REPLACED

**Read EACH skill file you created and confirm:**
- NO `[USER_NAME]` placeholders remain (should be actual name)
- NO `[TIMEZONE]` placeholders remain (should be actual timezone)
- NO `[PERSONAL_STYLE]` placeholders remain
- NO `[PROFESSIONAL_STYLE]` placeholders remain
- NO `[GREETING_STYLE]` placeholders remain
- NO `[SIGNOFF_STYLE]` placeholders remain
- ALL configuration values are the user's ACTUAL answers

### 4. VERIFY STATE FILE IS COMPLETE

Read `.state/skills-state.json` and confirm:
- ALL configured skills are listed
- ALL user answers are recorded with ACTUAL values (not placeholders)
- skill_location is correct for platform

### 5. FIX ANY ISSUES FOUND

If ANY verification fails:
1. Identify what's missing
2. Fix it NOW
3. Re-verify

**DO NOT PROCEED TO STAGE 6 UNTIL ALL VERIFICATIONS PASS.**

---

## Verification Checklist

| Check | Status |
|-------|--------|
| ☐ Brand voice skill written with user's actual styles |
| ☐ Morning review skill written |
| ☐ Evening review skill written |
| ☐ Email skill written (if enabled) |
| ☐ Calendar skill written (if enabled) |
| ☐ All additional skills written |
| ☐ ALL placeholders replaced with actual values |
| ☐ .state/skills-state.json contains all actual values |
| ☐ All skill files verified to exist |

---

## Next

Show user summary of configured skills, then proceed to **Stage 6: Autonomy Q&A**
