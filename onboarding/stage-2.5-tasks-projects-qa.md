# Stage 2.5: Tasks & Projects Deep Dive

> Core feature education and setup. Tasks and Projects are the backbone of the shared work system.

**Time:** 15-20 minutes
**Creates:** `tasks/` folder structure, `projects/*/CONTEXT.md` files
**Dependencies:** Stage 2 (identity complete)

---

## ⚠️ CRITICAL: Mandatory Questions

**You MUST ask ALL questions in this stage VERBATIM and IN SEQUENCE.**

Do not skip questions. Do not paraphrase. Do not assume answers.
Every `Q:` block below is MANDATORY. See `onboarding-architecture.md` for full protocol.

---

## Part 1: Explain Tasks (MANDATORY)

**Read this explanation to the user:**

```
Let me explain how the Task System works.

Tasks in this system are SHARED WORK between you and me. Not everything is on you.

THE THREE TYPES:

1. USER TASKS
   - You do it, I prepare and support
   - Examples: Attend meetings, make decisions, external calls
   - I'll prep agendas, gather context, draft talking points

2. AGENT-SUPPORT TASKS
   - I do the heavy lifting, you approve the result
   - Examples: Draft emails, research topics, create documents
   - I work, you review and approve before it goes out

3. AGENT-AUTONOMOUS TASKS
   - I handle completely on my own
   - Examples: Organize files, gather research, prep materials
   - Internal only - nothing external without your approval

THE KEY INSIGHT:
You're not doing everything alone. I handle research, drafts, organization, and prep work.
You focus on decisions, judgment calls, and things requiring your presence.
```

**MANDATORY Question:**

```
Q: "Does this task delegation model make sense? Any questions about how it works?"
Header: "Tasks"
Options:
  - "Yes, I understand - let's set it up"
  - "I want MORE agent autonomy"
  - "I want LESS agent autonomy (tighter control)"
  - "I have questions about this"
```

---

## Part 2: Explain Projects (MANDATORY)

**Read this explanation to the user:**

```
Now let me explain Projects.

Projects are BODIES OF WORK with their own context. Each project gets a folder with a CONTEXT.md file that tells me:
- What the project is
- Current status and focus
- Key people involved
- Important decisions made
- Project-specific rules

WHY THIS MATTERS:
When I see a task tagged with a project, I read its CONTEXT.md first. This gives me the full picture.

More context = better outputs
The richer your project context, the smarter my help becomes.

SECURITY NOTE:
More context also means more data exposure. Only include information you're comfortable with an AI having access to.
```

**MANDATORY Question:**

```
Q: "Does this make sense? Projects are context containers that make me smarter about specific work."
Header: "Projects"
Options:
  - "Yes, I understand"
  - "Show me an example CONTEXT.md"
  - "I have concerns about data exposure"
```

If they want an example, show:

```markdown
# [Project Name] - Project Context

## What It Is
[Industry] software startup. B2C SaaS product helping individuals [solve problem].

## Current Focus
- Q1 2026: Launch MVP
- Key features: [Feature 1], [Feature 2], [Feature 3]

## Key People
- [Name] (co-founder, handles product)
- [Name] (contractor, frontend dev)

## Tech Stack
- Next.js frontend
- Python backend
- PostgreSQL database

## Recent Decisions
- 2026-01-15: Decided to focus on US market first
- 2026-01-20: Chose Stripe for payments

## Rules for This Project
- Always create PRs, never push directly to main
- All customer-facing copy needs my review
```

---

## Part 3: Project Linking Questions (MANDATORY)

**MANDATORY Question:**

```
Q: "Do you have existing project folders on your computer that you want to connect to this workspace?"
Header: "Existing Projects"
Options:
  - "Yes, I have folders I want to link"
  - "No, I'll create projects from scratch"
  - "Some of both"
```

**If they have existing folders, ask:**

```
Q: "For existing project folders, how do you want to connect them?"
Header: "Link Method"
Options:
  - "Reference only" - "Create CONTEXT.md that points to external folder (recommended)"
  - "Symlink" - "Create symbolic link so files appear in both places"
  - "Copy" - "Move/copy files into the workspace projects/ folder"
```

**For EACH project they listed in Stage 2, ask:**

```
Q: "For [PROJECT_NAME]: Where is this project's folder on your computer? (full path, or 'new' if creating fresh)"
Header: "Path"
Options:
  - [Free text input]
```

```
Q: "For [PROJECT_NAME]: What's the current status/focus right now?"
Header: "Status"
Options:
  - [Free text input]
```

---

## Part 4: Task Domain Setup (MANDATORY)

**MANDATORY Question:**

```
Q: "Let's set up your task domains. These are categories for organizing tasks. What domains make sense for you?"
Header: "Domains"
multiSelect: true
Options:
  - "personal" - "Life admin, errands, health, etc."
  - "work" - "Day job or main business tasks"
  - "[project names from earlier]" - "Project-specific tasks"
```

**MANDATORY Question:**

```
Q: "Do you have existing tasks or todos you want to import into this system?"
Header: "Import Tasks"
Options:
  - "Yes, I have tasks to add now"
  - "No, I'll add tasks as I go"
  - "Yes, from another app (Todoist, Things, Reminders, etc.)"
```

**If they have tasks to import:**

```
Q: "Tell me your current tasks/todos. I'll help organize them into the system."
Header: "Tasks"
Options:
  - [Free text input - user dumps their task list]
```

---

## Part 5: Task Preferences (MANDATORY)

**MANDATORY Question:**

```
Q: "How should tasks be prioritized by default?"
Header: "Priority"
Options:
  - "By project importance" - "Follow project priority order"
  - "By due date" - "Soonest deadlines first"
  - "By energy level" - "Match task difficulty to time blocks"
  - "Manual only" - "I'll set priority explicitly"
```

**MANDATORY Question:**

```
Q: "When I complete a task autonomously, how should I notify you?"
Header: "Notifications"
Options:
  - "Surface in next heartbeat" - "Batch updates with regular check-ins"
  - "Immediate notification" - "Tell me right away when done"
  - "Only in reviews" - "Include in morning/evening reviews only"
```

---

## Files to Create

### Task Folders

Create the folder structure based on domains selected:

```bash
mkdir -p tasks/_inbox
mkdir -p tasks/_meta
mkdir -p tasks/personal
mkdir -p tasks/work
# For each project:
mkdir -p tasks/[project-name]
```

### Project CONTEXT.md Files

For each project, create `projects/[name]/CONTEXT.md`:

```markdown
# [PROJECT_NAME] - Project Context

## What It Is
[Description from user]

## Current Focus
[Status from user]

## Location
[If reference/symlink: "Files at: /path/to/folder"]

## Key People
[To be filled in]

## Tech Stack
[If applicable]

## Recent Decisions
[Empty - will accumulate]

## Rules for This Project
[To be filled in]
```

### Task System Reference

Copy `tasks/_meta/TASK_SYSTEM.md` if not already present.

---

## State Update

Update `.state/onboarding-state.json`:

```json
{
  "collected_data": {
    "task_preferences": {
      "priority_method": "[selected]",
      "notification_preference": "[selected]"
    },
    "task_domains": ["personal", "work", "[projects]"],
    "project_linking": {
      "[project_name]": {
        "path": "[path or 'new']",
        "link_method": "[reference/symlink/copy]",
        "status": "[current status]"
      }
    },
    "imported_tasks": [
      // Tasks they mentioned, to be created as files
    ]
  }
}
```

---

---

## ✅ VERIFICATION CHECKLIST (MANDATORY)

**STOP. Before proceeding to Stage 3, verify ALL questions were asked:**

### Task System Education
| ID | Question | Asked? |
|----|----------|--------|
| Q2.5.1 | "Does this task delegation model make sense?" | ☐ |

### Project Education
| ID | Question | Asked? |
|----|----------|--------|
| Q2.5.2 | "Does this make sense? Projects are context containers..." | ☐ |

### Project Linking
| ID | Question | Asked? |
|----|----------|--------|
| Q2.5.3 | "Do you have existing project folders... you want to connect?" | ☐ |
| Q2.5.4 | (If yes) "For existing project folders, how do you want to connect them?" | ☐ or N/A |
| Q2.5.5 | "For [PROJECT_NAME]: Where is this project's folder?" (for EACH project) | ☐ |
| Q2.5.6 | "For [PROJECT_NAME]: What's the current status/focus?" (for EACH project) | ☐ |

### Task Domain Setup
| ID | Question | Asked? |
|----|----------|--------|
| Q2.5.7 | "Let's set up your task domains..." | ☐ |
| Q2.5.8 | "Do you have existing tasks or todos you want to import?" | ☐ |
| Q2.5.9 | (If importing) "Tell me your current tasks/todos..." | ☐ or N/A |

### Task Preferences
| ID | Question | Asked? |
|----|----------|--------|
| Q2.5.10 | "How should tasks be prioritized by default?" | ☐ |
| Q2.5.11 | "When I complete a task autonomously, how should I notify you?" | ☐ |

**If ANY checkbox is unchecked (and applicable), GO BACK and ask that question NOW.**

**Log to state:**
```json
{
  "questions_asked": {
    "stage_2.5": ["Q2.5.1", "Q2.5.2", "Q2.5.3", "Q2.5.4", "Q2.5.5", "Q2.5.6", "Q2.5.7", "Q2.5.8", "Q2.5.9", "Q2.5.10", "Q2.5.11"]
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

Show user:
- Task folder structure created
- Project CONTEXT.md files created
- Any imported tasks

Then proceed to **Stage 3: Schedule Q&A**
