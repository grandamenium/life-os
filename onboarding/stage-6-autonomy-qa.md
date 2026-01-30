# Stage 6: Autonomy & Security Setup

> Configure what the agent can do autonomously vs what requires approval. Also security settings and nighttime rules.

**Time:** 10-15 minutes
**Creates:** AUTONOMY.md, SECURITY.md, NIGHTTIME.md
**Dependencies:** Stage 2 (identity), Stage 3 (schedule), Stage 4 (integrations)

---

## ⚠️ CRITICAL: Mandatory Questions

**You MUST ask ALL questions in this stage VERBATIM and IN SEQUENCE.**

Do not skip questions. Do not paraphrase. Do not assume answers.
Every `Q:` block below is MANDATORY. See `onboarding-architecture.md` for full protocol.

---

## Pre-Stage Check

1. Read `.state/onboarding-state.json`
2. Check `files_to_skip`
3. Update `current_stage` to `7` when complete

---

## Information to Gather

### Starting Autonomy Level

| Level | Description |
|-------|-------------|
| Tight | Draft everything, ask before any external action (recommended for new users) |
| Moderate | Handle routine tasks autonomously, ask for external communications |
| High | Handle most things silently, only ask for important external actions |

Also gather `autonomy_expansion` preference: user_driven, agent_proposes, or both.

**MANDATORY Questions:**

```
Q: "How much autonomy should your agent have to start?"
Header: "Autonomy Level"
Options:
  - "Tight (Recommended for new users)" - "Draft everything, ask before any external action"
  - "Moderate" - "Handle routine tasks autonomously, ask for external communications"
  - "High" - "Handle most things silently, only ask for important external actions"
```

```
Q: "How should autonomy expand over time?"
Header: "Expansion"
Options:
  - "I'll tell you when to do more" - "User-driven expansion"
  - "Suggest things you could do autonomously" - "Agent proposes, user approves"
  - "Both - suggest and I'll decide" - "Collaborative expansion"
```

### Action Categories

**Always Autonomous** (default all checked):
- Research and web searches
- Reading emails/messages (not sending)
- Checking calendar
- Creating/editing workspace files
- Organizing folders
- Updating memory and state
- Drafting communications
- Git commits to feature branches
- Running local tests

**Always Ask First** (default all checked):
- Sending emails/messages
- Posting to social media
- Adding calendar events
- Deleting files
- Merging code to main
- Making purchases
- External commitments

**Never Without Explicit Approval** (non-negotiable):
- Financial transactions
- Deploying to production
- Accessing sensitive accounts
- Permanent deletions
- Changing security settings
- Making commitments on user's behalf

### Skill-Specific Autonomy

For each enabled integration, define what's autonomous vs needs approval.

### Security Configuration

| Field | Default | Maps To |
|-------|---------|---------|
| `protected_paths[]` | ~/.ssh, ~/.gnupg, credentials | SECURITY.md |
| `security_level` | vigilant | SECURITY.md |
| `credential_notes` | Standard handling | SECURITY.md |

**MANDATORY Questions:**

```
Q: "Let's configure security. First: Are there any directories or files the agent should NEVER access?"
Header: "Protected Paths"
Options:
  - "Just the defaults (SSH, GPG keys, credentials)" - "Standard protection"
  - "I want to add more protected paths" - "Additional restrictions"
```

```
Q: "If you have API keys set up, where are they stored?"
Header: "API Keys"
Options:
  - "Environment variables" - "In ~/.zshrc or similar"
  - "Central config file" - "Like ~/.config/ai-keys/.env"
  - "I haven't set up API keys yet"
  - "I don't plan to use external APIs"
```

```
Q: "How vigilant should the agent be about security?"
Header: "Security Level"
Options:
  - "Very vigilant (recommended)" - "Extra confirmation for anything risky"
  - "Balanced" - "Standard security practices"
  - "Relaxed" - "Trust me to handle security myself"
```

### Nighttime Mode

| Field | Default | Maps To |
|-------|---------|---------|
| `nighttime_enabled` | full | NIGHTTIME.md |
| `nighttime_guardrails_acknowledged` | Required if enabled | NIGHTTIME.md |
| `nighttime_tasks[]` | Calendar prep, research, organization | NIGHTTIME.md |

**MANDATORY Questions:**

```
Q: "Do you want your agent to work while you sleep?"
Header: "Nighttime Mode"
Options:
  - "Yes, with strict guardrails" - "Agent can do safe, reversible tasks overnight"
  - "Limited - only read/organize" - "No external actions, just prep work"
  - "No - only work when I'm available" - "Agent pauses when you sleep"
```

```
Q: "What tasks should your agent do overnight?"
Header: "Night Tasks"
multiSelect: true
Options:
  - "Prep tomorrow's calendar/meetings" - "Review schedule, gather materials"
  - "Research and information gathering" - "Look up things you asked about"
  - "Code on new branches" - "Build features, write code (always on branches, never main)"
  - "Organize files and notes" - "Clean up, categorize, file things"
  - "Process low-priority emails (draft only)" - "Prepare drafts for morning review"
```

```
Q: "IMPORTANT: Nighttime work has hard guardrails. Your agent will NEVER do these things overnight, no exceptions:
- Send emails/messages
- Make purchases
- Delete files permanently
- Deploy to production
- Accept/decline invitations
- Make commitments on your behalf

Acknowledge you understand these guardrails?"
Header: "Guardrails"
Options:
  - "Yes, I understand"
```

**Hard guardrails (non-negotiable):**
1. No external communications
2. No purchases/transactions
3. No permanent file deletion
4. No production deployment
5. No accepting/declining invitations
6. No commitments on user's behalf
7. No system file modification
8. No destructive commands
9. No external APIs with side effects

### Urgent Handling

| Field | Default | Maps To |
|-------|---------|---------|
| `urgent_triggers[]` | Security, VIP contacts, deadlines | AUTONOMY.md, HEARTBEAT.md |
| `urgent_handling_day` | immediate | AUTONOMY.md |
| `urgent_handling_night` | queue | AUTONOMY.md |

---

## Files to Create

### AUTONOMY.md

Use template: `templates/workspace/AUTONOMY.md`

Key sections:
- Core principle: Reversible = Autonomous, Irreversible/External = Approval
- Quick reference table
- Autonomy tiers (full, review, never)
- Skill-specific rules
- Time-based autonomy (daytime vs nighttime)
- Urgent handling

### SECURITY.md

Use template: `templates/workspace/SECURITY.md`

Key sections:
- Threat model (prompt injection, destructive commands, credential exposure)
- Operating principles
- Protected files table
- Explicit prohibitions
- Recovery procedures

### NIGHTTIME.md

Use template: `templates/workspace/NIGHTTIME.md`

Key placeholders:
- `[USER_NAME]`, `[PRIMARY_GOAL]`
- `[SLEEP_TIME]`, `[WAKE_TIME]`
- `[NIGHTTIME_PRIORITIES]`
- All 9 guardrails (fixed, not configurable)

---

## Skip Conditions

- Can skip: Detailed action categorization (use defaults for trust level)
- Can skip: Skill-specific autonomy (use general rules)
- Cannot skip: Base trust level selection
- Cannot skip: Nighttime guardrail acknowledgment (if enabling nighttime)

---

---

## ✅ VERIFICATION CHECKLIST (MANDATORY)

**STOP. Before proceeding to Stage 7, verify ALL questions were asked:**

### Autonomy Level
| ID | Question | Asked? |
|----|----------|--------|
| Q6.1 | "How much autonomy should your agent have to start?" | ☐ |
| Q6.2 | "How should autonomy expand over time?" | ☐ |

### Security Configuration
| ID | Question | Asked? |
|----|----------|--------|
| Q6.3 | "Let's configure security. First: Are there any directories or files the agent should NEVER access?" | ☐ |
| Q6.4 | "If you have API keys set up, where are they stored?" | ☐ |
| Q6.5 | "How vigilant should the agent be about security?" | ☐ |

### Nighttime Mode
| ID | Question | Asked? |
|----|----------|--------|
| Q6.6 | "Do you want your agent to work while you sleep?" | ☐ |
| Q6.7 | (If nighttime enabled) "What tasks should your agent do overnight?" | ☐ or N/A |
| Q6.8 | (If nighttime enabled) "IMPORTANT: Nighttime work has hard guardrails... Acknowledge you understand these guardrails?" | ☐ or N/A |

**If ANY checkbox is unchecked (and applicable), GO BACK and ask that question NOW.**

**Log to state:**
```json
{
  "questions_asked": {
    "stage_6": ["Q6.1", "Q6.2", "Q6.3", "Q6.4", "Q6.5", "Q6.6", "Q6.7", "Q6.8"]
  }
}
```

---

## 🛑🛑🛑 MANDATORY STAGE COMPLETION ENFORCEMENT 🛑🛑🛑

**BEFORE PROCEEDING TO THE NEXT STAGE, YOU MUST:**

### 1. REVIEW ALL ANSWERS COLLECTED

List out EVERY piece of information you gathered from the user in this stage. Do not proceed until you can account for all data collected.

### 2. VERIFY ALL RELEVANT FILES WERE UPDATED

Check that you have written the collected information to ALL relevant files in the workspace, including but not limited to those explicitly listed in this stage. Think: "Where else in the codebase would this information be useful?"

### 3. VERIFY NO PLACEHOLDERS REMAIN

For any file you modified, confirm that ALL `[PLACEHOLDER]` values have been replaced with the user's ACTUAL answers. Read the files back and check.

### 4. UPDATE ONBOARDING STATE

Ensure `.state/onboarding-state.json` is updated with:
- All questions asked (by ID)
- All answers collected
- Current stage progress

### 5. FIX ANY ISSUES FOUND

If ANY verification fails:
1. Identify what's missing
2. Fix it NOW before proceeding
3. Re-verify

**DO NOT PROCEED TO THE NEXT STAGE UNTIL ALL VERIFICATIONS PASS.**

---

## Next

Show autonomy summary and confirm with user.

Then proceed to **Stage 7: Workflows Q&A**
