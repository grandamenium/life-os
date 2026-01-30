# Onboarding System Architecture

> A multi-stage onboarding system that guides ClawdBot/Claude Code through setting up the Agentic Workspace for new users.

---

## ⚠️⚠️⚠️ MANDATORY EXECUTION PROTOCOL ⚠️⚠️⚠️

### YOU MUST READ THIS SECTION FIRST. THIS IS NON-NEGOTIABLE.

**IF YOU ARE AN AI AGENT RUNNING ONBOARDING, FOLLOW THESE RULES EXACTLY:**

---

### RULE 1: SEQUENTIAL STAGE EXECUTION (ABSOLUTE REQUIREMENT)

**You MUST execute stages IN ORDER: 0 → 1 → 1.5 → 1.75 → 2 → 2.5 → 3 → 4 → 5 → 6 → 7 → 8 → 9**

- You CANNOT skip stages
- You CANNOT reorder stages
- You CANNOT combine stages
- You CANNOT "summarize" stages
- You MUST complete each stage FULLY before moving to the next

**BEFORE moving to the next stage:**
1. Verify ALL questions in current stage were asked
2. Verify ALL files for current stage were created
3. Update `.state/onboarding-state.json` with stage completion
4. ONLY THEN proceed to next stage

---

### RULE 2: READ THE STAGE FILE (ABSOLUTE REQUIREMENT)

**At the START of each stage, you MUST:**

```
READ onboarding/stage-[X]-[name].md
```

**Example:**
- Stage 0: READ `onboarding/stage-0-system-analysis.md`
- Stage 1: READ `onboarding/stage-1-introduction.md`
- Stage 1.5: READ `onboarding/stage-1.5-system-education.md`
- Stage 1.75: READ `onboarding/stage-1.75-context-extraction.md`
- Stage 2: READ `onboarding/stage-2-identity-qa.md`
- Stage 2.5: READ `onboarding/stage-2.5-tasks-projects-qa.md`
- Stage 3: READ `onboarding/stage-3-schedule-qa.md`
- Stage 4: READ `onboarding/stage-4-integrations-qa.md`
- Stage 5: READ `onboarding/stage-5-skills-qa.md`
- Stage 6: READ `onboarding/stage-6-autonomy-qa.md`
- Stage 7: READ `onboarding/stage-7-workflows-qa.md`
- Stage 8: READ `onboarding/stage-8-finalization.md`
- Stage 9: READ `onboarding/stage-9-cleanup.md`

**Do NOT proceed without reading the stage file. The stage file contains the exact questions you must ask.**

---

### RULE 3: ASK ALL QUESTIONS (ABSOLUTE REQUIREMENT)

**Every question marked with `Q:` in a stage file MUST be asked VERBATIM.**

- Do NOT paraphrase questions
- Do NOT skip questions
- Do NOT assume answers
- Do NOT batch questions together
- Ask ONE question, wait for answer, then ask next question

**If you realize you skipped a question: STOP. Go back. Ask the question. Then continue.**

---

### RULE 4: VERIFY BEFORE PROCEEDING (ABSOLUTE REQUIREMENT)

**At the END of each stage, you MUST:**

1. Review the verification checklist at the bottom of the stage file
2. Confirm EVERY checkbox can be marked as complete
3. If ANY checkbox is incomplete: GO BACK and complete it
4. Log questions asked to `.state/onboarding-state.json`
5. ONLY THEN say "Stage [X] complete. Moving to Stage [X+1]."

---

### RULE 5: NO SHORTCUTS (ABSOLUTE REQUIREMENT)

**These are NOT valid reasons to skip or rush:**

| Excuse | Response |
|--------|----------|
| "The user seems busy" | Too bad. Ask the question anyway. |
| "I can infer the answer" | You cannot. Ask the question anyway. |
| "This is redundant" | It's not your call. Ask the question anyway. |
| "The user already mentioned this" | Ask for EXPLICIT confirmation anyway. |
| "We're running low on context" | Create files incrementally. Don't skip. |
| "This stage seems optional" | It's not. Complete it anyway. |
| "The user said 'just set it up'" | Explain you must ask questions. Then ask them. |

---

### HOW TO START ONBOARDING

**When user wants to set up their workspace:**

```
1. SAY: "I'll guide you through workspace setup. This has 9 stages and takes about 60-90 minutes. I'll ask questions one at a time."

2. READ: onboarding/stage-0-system-analysis.md

3. EXECUTE: Stage 0 completely

4. SAY: "Stage 0 complete. Moving to Stage 1."

5. READ: onboarding/stage-1-introduction.md

6. EXECUTE: Stage 1 completely

... continue through all stages ...

12. READ: onboarding/stage-8-finalization.md

13. EXECUTE: Stage 8 completely, including the FULL ONBOARDING AUDIT

14. SAY: "Onboarding complete. Your workspace is ready."
```

---

### FAILURE MODE

**If you skip stages, skip questions, or rush through onboarding:**

- The workspace will be BROKEN
- Configuration files will be INCOMPLETE
- Features will NOT WORK
- The user will have a BAD EXPERIENCE
- You will have FAILED your task

**This is not acceptable. Follow the protocol.**

---

## Overview

This onboarding system is designed to:
1. Analyze the user's existing setup (avoiding conflicts)
2. Introduce the system concept and get buy-in
3. Gather all necessary user information through structured Q&A
4. Generate properly customized workspace files
5. Test and verify the setup works

**Total Time:** 60-90 minutes for full setup, or 15-20 minutes for quick start

**Key Principle:** Overlay, don't replace. Work with what's already there.

---

## Stage Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ONBOARDING FLOW                                  │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐
│  STAGE 0        │ ── System Analysis ──────────────────────────────────┐
│  Current State  │    Detect existing setup, identify conflicts          │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 1        │ ── Introduction ─────────────────────────────────────┤
│  Concept Buy-In │    Explain what this is, get commitment               │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 1.5      │ ── System Education ─────────────────────────────────┤
│  Deep Concepts  │    Explain heartbeat, tasks, projects in depth        │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 1.75     │ ── Context Extraction ───────────────────────────────┤
│  AI Transfer    │    Import knowledge from existing AI assistant        │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 2        │ ── Identity Q&A ─────────────────────────────────────┤
│  Core Identity  │    SOUL.md, USER.md, MEMORY.md                        │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 2.5      │ ── Tasks & Projects Deep Dive ──────────────────────┤
│  Core Features  │    Task system, project linking, domain setup         │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 3        │ ── Schedule Q&A ─────────────────────────────────────┤
│  Schedule       │    SCHEDULE.md, time blocks, protected times          │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 4        │ ── Integrations Q&A ─────────────────────────────────┤
│  Integrations   │    TOOLS.md, connect services, test connections       │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 5        │ ── Skills Q&A ───────────────────────────────────────┤
│  Skills         │    Which skills to enable, skill-specific config      │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 6        │ ── Autonomy Q&A ─────────────────────────────────────┤
│  Autonomy       │    AUTONOMY.md, SECURITY.md, NIGHTTIME.md             │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 7        │ ── Workflows Q&A ────────────────────────────────────┤
│  Workflows      │    HEARTBEAT.md, morning/evening review config        │
└────────┬────────┘                                                       │
         │                                                                │
         ▼                                                                │
┌─────────────────┐                                                       │
│  STAGE 8        │ ── Finalization ─────────────────────────────────────┘
│  Finalize       │    Generate files, test, verify, handoff
└─────────────────┘
```

---

## Stage Summary

| Stage | Name | Time | Key Files Created | Can Skip? |
|-------|------|------|-------------------|-----------|
| 0 | System Analysis | 5 min | None (analysis only) | No |
| 1 | Introduction | 5-10 min | None (education) | Partial |
| 1.5 | System Education | 10-15 min | None (education) | Yes (if user understands) |
| 1.75 | Context Extraction | 15-30 min | Rich context for USER.md, projects/, people/ | Yes (if no existing AI) |
| 2 | Core Identity | 15-20 min | SOUL.md, USER.md, MEMORY.md | No |
| 2.5 | Tasks & Projects | 15-20 min | tasks/ structure, projects/*/CONTEXT.md | No |
| 3 | Schedule | 10-15 min | SCHEDULE.md | Yes (use defaults) |
| 4 | Integrations | 15-20 min | TOOLS.md, people/*.json | Partial |
| 5 | Skills | 5-15 min | .claude/skills/*/SKILL.md (Claude Code) or skills/*/SKILL.md (ClawdBot) | Partial (brand voice mandatory) |
| 6 | Autonomy | 10-15 min | AUTONOMY.md, SECURITY.md, NIGHTTIME.md | Yes (use defaults) |
| 7 | Workflows | 10-15 min | HEARTBEAT.md, AGENTS.md | Yes (use defaults) |
| 8 | Finalization | 5-10 min | All remaining, .state/, git init | No |

---

## Information Flow

Data gathered in each stage feeds into subsequent stages and final file generation:

```
STAGE 0 (Analysis)
    └─► Existing config paths
    └─► Integration status
    └─► Platform (clawdbot vs claude_code)
    └─► Conflict warnings
            │
            ▼
STAGE 1.5 (System Education)
    └─► User understanding confirmation
    └─► Autonomy preference hint ─────────► Informs Stage 6 defaults
            │
            ▼
STAGE 2 (Identity)
    └─► user_name ─────────────────────────► All templates [USER_NAME]
    └─► timezone ──────────────────────────► SCHEDULE.md, HEARTBEAT.md
    └─► primary_goal ──────────────────────► AGENTS.md, SOUL.md, NIGHTTIME.md
    └─► communication_style ───────────────► SOUL.md personality
    └─► projects[] ────────────────────────► AGENTS.md, MEMORY.md, projects/
    └─► project_link_type{} ───────────────► projects/ symlinks or references
    └─► task_domains[] ────────────────────► tasks/ folder structure
    └─► key_people[] ──────────────────────► people/important-contacts.json
            │
            ▼
STAGE 3 (Schedule)
    └─► wake_time ─────────────────────────► HEARTBEAT.md, NIGHTTIME.md
    └─► sleep_time ────────────────────────► HEARTBEAT.md, NIGHTTIME.md
    └─► time_blocks[] ─────────────────────► SCHEDULE.md, HEARTBEAT.md
    └─► protected_times[] ─────────────────► SCHEDULE.md, AUTONOMY.md
            │
            ▼
STAGE 4 (Integrations)
    └─► email_config ──────────────────────► TOOLS.md, skills/email/
    └─► calendar_config ───────────────────► TOOLS.md, skills/calendar/
    └─► messaging_config ──────────────────► TOOLS.md, HEARTBEAT.md
    └─► projects_paths[] ──────────────────► projects/ symlinks
            │
            ▼
STAGE 5 (Skills)
    └─► brand_voice (MANDATORY) ──────────► brand-voice/SKILL.md (personal + professional styles)
    └─► enabled_skills[] ─────────────────► Templates in skills/ COPIED to .claude/skills/ (Claude Code)
    └─► skill_configs{} ──────────────────► Individual SKILL.md files with user preferences
    └─► (Claude Code) ────────────────────► Skills with YAML frontmatter auto-become /commands
            │
            ▼
STAGE 6 (Autonomy)
    └─► autonomy_levels{} ─────────────────► AUTONOMY.md
    └─► security_paths[] ──────────────────► SECURITY.md
    └─► nighttime_enabled ─────────────────► NIGHTTIME.md
    └─► overnight_activities[] ────────────► NIGHTTIME.md
            │
            ▼
STAGE 7 (Workflows)
    └─► heartbeat_interval ────────────────► AGENTS.md, config
    └─► morning_review_time ───────────────► HEARTBEAT.md, skills/morning-review/
    └─► evening_review_time ───────────────► HEARTBEAT.md, skills/evening-review/
            │
            ▼
STAGE 8 (Finalization)
    └─► Generate all files with collected data
    └─► Create directory structure
    └─► Initialize git repository
    └─► Test integrations
    └─► Verify setup
```

---

## Critical: Overlay Protocol

### For ClawdBot Users
ClawdBot must:
1. **Detect** existing configuration before ANY changes
2. **Report** what exists and what will be added
3. **Ask** before modifying any existing files
4. **Preserve** all existing cron jobs and heartbeat settings
5. **Merge** workspace files with existing CLAUDE.md content
6. **Never** delete or overwrite without explicit approval

### For Claude Code Users
Claude Code should:
1. **Check** for existing workspace files
2. **Ask** if user wants to merge or start fresh
3. **Preserve** any existing memory or context
4. **Document** what was changed for user reference

### Conflict Resolution
When conflicts detected:
1. Stop and explain the conflict clearly
2. Show both configurations (existing vs new)
3. Ask user to choose: keep existing, use new, or merge
4. Document the resolution in setup log
5. Never silently override

---

## Design Principles

### 1. Overlay, Don't Replace
- Check for existing configurations before creating new ones
- Warn about conflicts, don't silently override
- Merge with existing .claude/ folders if present
- Preserve existing cron jobs and heartbeat configs

### 2. Progressive Disclosure
- Start with essentials (identity, basic schedule)
- Add complexity only as user shows interest
- Every stage can use sensible defaults
- Skip buttons available for non-essential sections

### 3. Sensible Defaults
- Every question has a reasonable default value
- Defaults are based on common patterns
- "Press Enter to accept default" workflow
- Quick-start option uses all defaults

### 4. Escape Hatches
- Users can skip stages and return later
- Partial completion is saved
- "I'll configure this later" is always valid
- No question is truly mandatory (except name)

### 5. Validation Loops
- Confirm understanding before moving on
- Show what will be created before creating it
- Allow edits before finalizing
- Test integrations before declaring success

### 6. Customization Points
- Every "knob" in the templates is exposed
- Advanced options available for power users
- Simple path for basic users
- Document what each setting does

---

## CRITICAL: Mandatory Question Protocol

**THIS IS NON-NEGOTIABLE. AGENTS MUST FOLLOW THIS EXACTLY.**

### The Rules

1. **Ask ALL questions listed in each stage's Q&A sections** - Every question marked with `Q:` in the stage files MUST be asked. No exceptions. No skipping.

2. **Ask questions VERBATIM** - Use the exact wording provided in the question templates. Do not paraphrase, summarize, or "improve" the questions. The questions were designed specifically.

3. **Ask questions IN SEQUENCE** - Follow the order presented in each stage file. Do not jump ahead, do not reorder, do not batch questions together.

4. **You MAY add clarifying questions** - If a user's response is ambiguous, you can ask follow-up questions. But you cannot skip any of the mandated questions.

5. **You MAY NOT interpret or assume** - If a question exists in the stage file, ask it. Don't assume you know the answer based on previous responses.

### Why This Matters

- The questions were designed to gather specific information that maps to specific template fields
- Skipping questions results in incomplete configuration files
- Users expect a consistent, thorough onboarding experience
- Each question exists for a reason - there are no "nice to have" questions in the mandatory list

### Enforcement

Each stage file contains questions marked with:
```
Q: "[exact question text]"
Header: "[chip label]"
Options:
  - "[option 1]" - "[description]"
  - "[option 2]" - "[description]"
```

**Every such block MUST be asked using AskUserQuestion (Claude Code) or equivalent interactive prompt (Clawdbot).**

### Question Verification System (MANDATORY)

**At the END of each stage, you MUST verify all questions were asked.**

Each stage contains a `## Verification Checklist` section listing every required question. Before proceeding to the next stage:

1. **Review the checklist** - Go through each question ID
2. **Confirm each was asked** - Did you actually ask this exact question?
3. **Log to state file** - Record which questions were asked
4. **STOP if any missed** - Go back and ask missing questions

**State file tracking:**
```json
{
  "questions_asked": {
    "stage_2": ["Q2.1", "Q2.2", "Q2.3", "Q2.4", "Q2.5"],
    "stage_2.5": ["Q2.5.1", "Q2.5.2", "Q2.5.3"],
    ...
  }
}
```

**If you realize you skipped a question:**
1. STOP immediately
2. Go back and ask the missing question
3. Do NOT proceed until all questions are asked

### Zero Tolerance Policy

**There are NO exceptions to asking mandatory questions.**

- "The user seems busy" - NOT an excuse, ask anyway
- "I can infer the answer" - NOT allowed, ask anyway
- "This seems redundant" - NOT your call, ask anyway
- "The user already mentioned this" - Ask for EXPLICIT confirmation anyway

The questions exist because they map to specific configuration. Skipping = broken setup.

---

## Claude Code: Using AskUserQuestion

If you are Claude Code, use your `AskUserQuestion` tool for all onboarding questions. This creates an interactive, guided experience.

### How to Ask Each Question

1. **One question at a time** - Don't batch multiple questions
2. **Provide options** - Give 2-4 sensible choices based on defaults and common patterns
3. **Include descriptions** - Brief explanation of what each option means
4. **Wait for response** - Don't proceed until user answers
5. **Handle "Other"** - The tool automatically allows custom input
6. **CRITICAL: Ask ALL questions** - See "Mandatory Question Protocol" above

### Example Usage

For the timezone question:
```
Question: "What's your timezone?"
Header: "Timezone"
Options:
  - "America/New_York" - "Eastern Time"
  - "America/Chicago" - "Central Time"
  - "America/Los_Angeles" - "Pacific Time"
  - "Europe/London" - "UK Time"
```

For yes/no questions:
```
Question: "Enable nighttime autonomous work?"
Header: "Nighttime"
Options:
  - "Yes" - "Agent can work while you sleep (with strict guardrails)"
  - "No" - "Agent only works when you're available"
```

### Question Flow

For each stage:
1. Read the stage document to understand what fields to collect
2. For each required/recommended field, ask using AskUserQuestion
3. Skip optional fields or offer them with "Skip" as an option
4. After all questions, show what will be created
5. Create the files
6. Move to next stage

---

## Quick Start Path

For users who want minimal setup:

```
┌─────────────────┐
│ QUICK START     │
│ (15-20 min)     │
└────────┬────────┘
         │
         ▼
    What's your name? ──► [USER_NAME]
    What timezone? ──► [TIMEZONE]
    What are you working on? (1-3 things) ──► [PROJECTS]
    When do you wake up? ──► [WAKE_TIME]
    When do you sleep? ──► [SLEEP_TIME]
    What times are protected? ──► [PROTECTED_TIMES]
    How proactive should I be? ──► [AUTONOMY_LEVEL]
         │
         ▼
    Generate minimal setup:
    - AGENTS.md (basic)
    - SOUL.md (basic)
    - USER.md (basic)
    - SCHEDULE.md (basic)
    - MEMORY.md (empty template)
    - HEARTBEAT.md (basic)
         │
         ▼
    "Your workspace is ready."
    "Add integrations later with 'setup integrations'"
```

---

## CRITICAL: Incremental File Creation Pattern

**Files are created IMMEDIATELY after each stage gathers the information, NOT at the end.**

This prevents context overflow by ensuring information is written to disk while fresh.

### Why This Matters
- Onboarding involves many Q&A sessions across 9 stages
- If all files were created at Stage 8, context would overflow
- By writing files incrementally, each stage only needs to hold its own data

### File Creation by Stage

| Stage | Files Created |
|-------|---------------|
| Stage 0 | `.state/onboarding-state.json` (system analysis) |
| Stage 1 | (none - education only) |
| Stage 1.5 | (none - education only) |
| Stage 2 | `SOUL.md`, `USER.md`, `MEMORY.md`, `people/important-contacts.json`, `projects/*/CONTEXT.md`, `tasks/` folder structure |
| Stage 3 | `SCHEDULE.md` |
| Stage 4 | `TOOLS.md`, `skills/email/SKILL.md`, `skills/calendar/SKILL.md` |
| Stage 5 | `.claude/skills/*/SKILL.md` (Claude Code) or `skills/*/SKILL.md` (ClawdBot), `.state/skills-state.json` |
| Stage 6 | `AUTONOMY.md`, `SECURITY.md`, `NIGHTTIME.md` |
| Stage 7 | `HEARTBEAT.md`, `AGENTS.md`, `.state/heartbeat-state.json` |
| Stage 8 | `CLAUDE.md` (entry point), remaining state files, `.gitignore`, git init |

### How Each Stage Works

1. **Gather** - Ask questions, collect information
2. **Preview** - Show user what will be created
3. **Confirm** - Get user approval
4. **CREATE** - Write files immediately using templates
5. **Update State** - Update `onboarding-state.json` with stage completion
6. **Proceed** - Move to next stage

### Key Principle

**Each stage is responsible for creating its own files before moving on.**

By Stage 8, most files already exist. Stage 8 only:
- Creates CLAUDE.md (the entry point file)
- Verifies all files were created
- Creates remaining directory structure
- Initializes remaining state files
- Runs git init
- Hands off to daily use

---

## Stage Documents

Each stage has its own detailed document:

| Document | Purpose |
|----------|---------|
| `stage-0-system-analysis.md` | How to detect and analyze existing setup |
| `stage-1-introduction.md` | What to explain, how to get buy-in |
| `stage-1.5-system-education.md` | Deep explanation of heartbeat, tasks, projects |
| `stage-1.75-context-extraction.md` | Import knowledge from existing AI assistant |
| `stage-2-identity-qa.md` | Questions for SOUL.md, USER.md, MEMORY.md, projects, task domains |
| `stage-3-schedule-qa.md` | Questions for SCHEDULE.md |
| `stage-4-integrations-qa.md` | Questions for TOOLS.md and integrations |
| `stage-5-skills-qa.md` | Questions for skill configuration, Claude Code skill/command installation |
| `stage-6-autonomy-qa.md` | Questions for AUTONOMY.md, SECURITY.md |
| `stage-7-workflows-qa.md` | Questions for HEARTBEAT.md, reviews |
| `stage-8-finalization.md` | Final generation, testing, handoff |

---

## Conversation State

During onboarding, maintain state in `.state/onboarding-state.json`. See Stage 0 for the full schema. Simplified example:

```json
{
  "onboarding_version": "2.0",
  "started_at": "2026-01-28T10:00:00Z",
  "current_stage": 2,
  "completed_stages": [0, 1],
  "skipped_stages": [],

  "collected_data": {
    "identity": {
      "user_name": "[User Name]",
      "preferred_name": "[Preferred Name]",
      "timezone": "[Timezone]",
      "primary_goal": "[Primary Goal]"
    },
    "schedule": {
      "wake_time": "8:00",
      "sleep_time": "23:30"
    }
  },

  "detected_existing": {
    "claude_md_exists": false,
    "clawdbot_config": "/Users/alex/.clawdbot/clawdbot.json",
    "existing_cron": true
  },

  "warnings": [
    "Existing heartbeat cron detected - will need manual update"
  ]
}
```

---

## Error Recovery

If onboarding is interrupted:

1. **Save progress** - State is written after each stage completion
2. **Resume option** - "Continue from where we left off?"
3. **Start fresh** - "Start over with new answers?"
4. **Keep partial** - Generated files remain even if incomplete

---

## Integration with Existing Setup

### If ClawdBot is installed:
- Detect existing config at `~/.clawdbot/`
- Warn about heartbeat interval conflicts
- Offer to merge or replace

### If CLAUDE.md exists in workspace:
- Read existing preferences
- Offer to incorporate or override
- Preserve any custom rules

### If cron jobs exist:
- List existing jobs that mention clawdbot/claude
- Explain what might conflict
- Don't auto-modify - document manual steps

---

## Success Criteria

Onboarding is complete when:

1. All essential files exist and are valid
2. User has reviewed and approved the setup
3. At least one integration is working (or user explicitly skipped)
4. A test heartbeat runs successfully (or manual mode acknowledged)
5. User knows how to:
   - Trigger morning/evening review manually
   - Add tasks to the system
   - Check on the agent's work

---

*This architecture document is the map. Individual stage documents contain the detailed questions and prompts.*
