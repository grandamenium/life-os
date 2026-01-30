# Stage 2: Core Identity Setup

> Gather information about who the user is and who the AI should be. Creates SOUL.md, USER.md, and initial MEMORY.md.

**Time:** 15-20 minutes
**Creates:** SOUL.md, USER.md, MEMORY.md, people/important-contacts.json, projects/*/CONTEXT.md, tasks/ domain folders
**Dependencies:** Stage 0 completed, Stage 1.5 (user understands heartbeat, tasks, projects)

---

## ⚠️ CRITICAL: Mandatory Questions

**You MUST ask ALL questions in this stage VERBATIM and IN SEQUENCE.**

Do not skip questions. Do not paraphrase. Do not assume answers.
Every `Q:` block below is MANDATORY. See `onboarding-architecture.md` for full protocol.

---

## Pre-Stage Check

1. Read `.state/onboarding-state.json`
2. Check `files_to_skip` - skip creating files that already exist
3. Update `current_stage` to `3` when complete

---

## Information to Gather

### Basic Identity

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `preferred_name` | Yes | - | `[USER_NAME]` in all templates |
| `pronouns` | No | they/them | USER.md |
| `timezone` | Yes | System timezone | USER.md, SCHEDULE.md |
| `location` | No | - | USER.md |

### Background Context

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `life_stage` | No | - | USER.md |
| `occupation` | No | - | USER.md |
| `technical_level` | No | Moderate | USER.md, communication calibration |

**MANDATORY Questions:**

```
Q: "What's your name? (What should I call you?)"
Header: "Name"
Options:
  - [Free text input - no predefined options]
```

```
Q: "What are your pronouns?"
Header: "Pronouns"
Options:
  - "he/him"
  - "she/her"
  - "they/them"
```

```
Q: "What's your timezone?"
Header: "Timezone"
Options:
  - "America/New_York" - "Eastern Time"
  - "America/Chicago" - "Central Time"
  - "America/Los_Angeles" - "Pacific Time"
  - "Europe/London" - "UK Time"
```

```
Q: "Where are you located? (City/region, optional)"
Header: "Location"
Options:
  - [Free text input - can skip]
```

```
Q: "Tell me a bit about yourself - what's your current situation? (age/life stage, background, what you're doing now)"
Header: "Bio"
Options:
  - [Free text input]
```

```
Q: "What's your technical level?"
Header: "Tech Level"
Options:
  - "Non-technical" - "I don't code, prefer simple explanations"
  - "Somewhat technical" - "I understand basics, can follow along"
  - "Technical" - "I code regularly, comfortable with technical details"
  - "Very technical" - "I'm a developer/engineer"
```

### Projects & Goals

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `projects[]` | At least one | - | USER.md, MEMORY.md, projects/ folders |
| `primary_goal` | Recommended | "Help [name] be more productive" | AGENTS.md, SOUL.md, NIGHTTIME.md |
| `current_challenge` | No | - | USER.md |
| `expected_help[]` | No | - | USER.md |

For each project, gather: name, brief description, what success looks like.

**MANDATORY Questions:**

```
Q: "What projects are you working on? (List 1-5 things you're actively focused on)"
Header: "Projects"
Options:
  - [Free text input - user lists their projects]
```

```
Q: "For [PROJECT_NAME]: Give me a one-sentence description."
Header: "Description"
Options:
  - [Free text input - ask for EACH project listed]
```

```
Q: "What's your primary goal? What would success look like for you overall?"
Header: "Goal"
Options:
  - [Free text input]
```

```
Q: "What's your biggest current challenge right now?"
Header: "Challenge"
Options:
  - "Too many priorities, hard to focus"
  - "Staying organized and on top of things"
  - "Following through on tasks"
  - "Balancing multiple projects"
```

```
Q: "What kind of help do you want from your AI agent?"
Header: "Help Type"
multiSelect: true
Options:
  - "Stay organized" - "Track tasks, deadlines, priorities"
  - "Drafting communications" - "Emails, messages, content"
  - "Research and information gathering"
  - "Calendar and scheduling"
```

### Project Linking (For Each Project)

For projects with existing folders elsewhere on the filesystem:

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `project_has_existing_folder` | Per project | No | Determines linking approach |
| `project_existing_path` | If yes above | - | Source path for link/reference |
| `project_link_type` | If yes above | reference | How to connect |

**Link Type Options:**

| Type | What Happens | Best For |
|------|--------------|----------|
| `move` | Copy contents into `projects/[name]/` | Full integration, single location |
| `reference` | CONTEXT.md links to external path | Light touch, keep existing structure |
| `symlink` | Symbolic link to external folder | Direct access, files stay in place |

**Questions to Ask:**

```
Q: "Does [PROJECT_NAME] have an existing folder with docs/code?"
Options:
  - "Yes" → Ask for path and link type
  - "No" → Create fresh CONTEXT.md only
```

```
Q: "How should we connect to [PATH]?"
Options:
  - "Reference it (light - just add link to CONTEXT.md)" (Recommended)
  - "Symlink it (direct access, files stay where they are)"
  - "Move it into workspace (full integration)"
```

### Task Domains

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `task_domains[]` | Yes | personal, work | AGENTS.md, tasks/ folder structure |

**Question:**

```
Q: "What task domains do you want? These are categories for organizing tasks."
Header: "Domains"
Options:
  - "personal, work" - Standard setup
  - "personal, work, + each project" - Adds project-specific domains
  - "Custom" - Define your own

Suggestions if custom: personal, work, health, finances, creative, [project-names]
```

**Action:** Create `tasks/[domain]/` folder for each domain plus `tasks/_inbox/` and `tasks/_meta/`.

### Communication Style

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `communication_style[]` | No | Direct, concise, casual | USER.md |
| `pet_peeves[]` | No | - | USER.md, brand-voice skill |
| `ai_personality` | No | Sharp, proactive, direct | SOUL.md |

**MANDATORY Questions:**

```
Q: "How would you describe your communication style?"
Header: "Style"
multiSelect: true
Options:
  - "Direct" - "Get to the point, no fluff"
  - "Casual" - "Conversational, informal"
  - "Detailed" - "Thorough explanations"
  - "Formal" - "Professional, structured"
```

```
Q: "Any communication pet peeves I should avoid?"
Header: "Pet Peeves"
multiSelect: true
Options:
  - "Excessive exclamation marks"
  - "Corporate buzzwords (synergy, leverage, etc.)"
  - "Overly long messages"
  - "Too many emojis"
```

```
Q: "What personality should your AI agent have?"
Header: "AI Personality"
Options:
  - "Sharp and proactive (Recommended)" - "Anticipates needs, direct communication"
  - "Friendly and supportive" - "Warm, encouraging tone"
  - "Professional and formal" - "Business-like, structured"
  - "Minimal and efficient" - "Just the facts, no personality"
```

### Key People

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `key_people[]` | No | Empty | USER.md, people/important-contacts.json |

For each person: name, relationship, context, priority level.

**MANDATORY Questions:**

```
Q: "Who are the key people in your life I should know about? (Partners, family, co-founders, close colleagues, etc.)"
Header: "Key People"
Options:
  - [Free text input - user lists names and relationships]
```

```
Q: "For [PERSON_NAME]: What's their relationship to you and any context I should know?"
Header: "Context"
Options:
  - [Free text input - ask for EACH person listed]
```

---

## Files to Create

### SOUL.md

Use template: `templates/workspace/SOUL.md`

Key placeholders:
- `[USER_NAME]` → preferred_name
- `[PRIMARY_GOAL]` → primary_goal
- `[PERSONALITY_DESCRIPTION]` → ai_personality

### USER.md

Use template: `templates/workspace/USER.md`

Key placeholders:
- `[USER_NAME]`, `[PRONOUNS]`
- `[TIMEZONE]`, `[CITY_STATE_COUNTRY]`
- `[AGE_OR_LIFE_STAGE]`, `[EDUCATION_OR_BACKGROUND]`, `[CURRENT_ROLE_OR_SITUATION]`
- `[PROJECT_X_NAME]`, `[PROJECT_X_DESCRIPTION]`
- `[STYLE_X]`, `[PET_PEEVE]`
- `[CURRENT_CHALLENGE_X]`, `[WHAT_HELP_LOOKS_LIKE]`, `[EXPECTATION_X]`

### MEMORY.md

Use template: `templates/workspace/MEMORY.md`

Key placeholders:
- `[USER_NAME]`
- `[PRIMARY_GOAL]`
- `[PROJECT_X]`, `[PROJECT_X_DESCRIPTION]`
- `[DATE]` → today's date

### people/important-contacts.json

```bash
mkdir -p people
```

Use template: `templates/people/important-contacts.template.json`

### projects/[PROJECT]/CONTEXT.md

For each project collected, create a project folder with CONTEXT.md:

```bash
mkdir -p projects/[project-name]
```

Use template: `templates/projects/CONTEXT.template.md`

Key placeholders per project:
- `[PROJECT_NAME]`, `[ONE_LINE_DESCRIPTION]`
- `[PRIMARY_GOAL_FOR_THIS_PROJECT]`
- `[CURRENT_PRIORITY_X]`

**Project Linking Logic:**

```bash
# If link_type = "reference" (default)
# Just add the external path to CONTEXT.md under Resources section
# No file system changes needed

# If link_type = "symlink"
ln -s [EXISTING_PATH] projects/[project-name]/workspace

# If link_type = "move"
cp -r [EXISTING_PATH]/* projects/[project-name]/
```

**Note:** Can create minimal CONTEXT.md during onboarding (just overview and current focus), expand later.

### tasks/ Folder Structure

Create the task folder structure based on collected domains:

```bash
mkdir -p tasks/_inbox
mkdir -p tasks/_meta
mkdir -p tasks/[domain1]
mkdir -p tasks/[domain2]
# ... for each domain
```

**Always create:**
- `tasks/_inbox/` - Where new captures go
- `tasks/_meta/` - Task system docs and scripts

**Create per domain:**
- `tasks/personal/`
- `tasks/work/`
- `tasks/[project-name]/` (if project domains selected)
- Any custom domains

---

## Skip Conditions

- Can skip: Communication style details (use defaults)
- Can skip: AI personality customization (use default)
- Can skip: Key people (add later)
- Cannot skip: Name, timezone (essential)
- Cannot skip: At least one project/goal

---

---

## ✅ VERIFICATION CHECKLIST (MANDATORY)

**STOP. Before proceeding to Stage 2.5, verify ALL questions were asked:**

### Basic Identity Questions
| ID | Question | Asked? |
|----|----------|--------|
| Q2.1 | "What's your name? (What should I call you?)" | ☐ |
| Q2.2 | "What are your pronouns?" | ☐ |
| Q2.3 | "What's your timezone?" | ☐ |
| Q2.4 | "Where are you located? (City/region, optional)" | ☐ |
| Q2.5 | "Tell me a bit about yourself..." | ☐ |
| Q2.6 | "What's your technical level?" | ☐ |

### Projects & Goals Questions
| ID | Question | Asked? |
|----|----------|--------|
| Q2.7 | "What projects are you working on?" | ☐ |
| Q2.8 | "For [PROJECT_NAME]: Give me a one-sentence description." (for EACH project) | ☐ |
| Q2.9 | "What's your primary goal?" | ☐ |
| Q2.10 | "What's your biggest current challenge right now?" | ☐ |
| Q2.11 | "What kind of help do you want from your AI agent?" | ☐ |

### Communication Style Questions
| ID | Question | Asked? |
|----|----------|--------|
| Q2.12 | "How would you describe your communication style?" | ☐ |
| Q2.13 | "Any communication pet peeves I should avoid?" | ☐ |
| Q2.14 | "What personality should your AI agent have?" | ☐ |

### Key People Questions
| ID | Question | Asked? |
|----|----------|--------|
| Q2.15 | "Who are the key people in your life I should know about?" | ☐ |
| Q2.16 | "For [PERSON_NAME]: What's their relationship..." (for EACH person) | ☐ |

**If ANY checkbox is unchecked, GO BACK and ask that question NOW.**

**Log to state:**
```json
{
  "questions_asked": {
    "stage_2": ["Q2.1", "Q2.2", "Q2.3", "Q2.4", "Q2.5", "Q2.6", "Q2.7", "Q2.8", "Q2.9", "Q2.10", "Q2.11", "Q2.12", "Q2.13", "Q2.14", "Q2.15", "Q2.16"]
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

Before proceeding, confirm gathered information with user and show what files will be created.

Then proceed to **Stage 2.5: Tasks & Projects Deep Dive**
