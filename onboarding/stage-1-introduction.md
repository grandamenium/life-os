# Stage 1: Introduction

> Explain what the system is and let the user decide if they want to proceed.

**Time:** 5 minutes
**Creates:** Nothing (education only)

---

## What to Cover

### 1. The Core Concept

An agentic workspace is a folder of markdown files that gives your AI persistent context - who you are, your schedule, your preferences, and what's happened in past sessions.

**Key insight:** Files are the interface. Edit SOUL.md to change the AI's personality. Edit SCHEDULE.md to update your routine. No databases or apps - just text files.

### 2. The Six Components

| Component | Purpose |
|-----------|---------|
| Identity | Who the AI is, who you are |
| Memory | What's happened, what's been learned |
| Schedule | When things happen, time blocks |
| Tasks | What needs to be done |
| Skills | How to do specific things |
| Automation | Regular check-ins (heartbeat) |

### 3. What Changes

- AI remembers context across sessions
- Regular heartbeats scan for things needing attention
- Morning briefings, evening summaries
- Optional overnight autonomous work (research, drafts, organization)

### 4. What It Requires

| Phase | Time |
|-------|------|
| Full setup | 60-90 minutes |
| Quick setup | 15-20 minutes |
| Daily use | 5-10 minutes (review briefings, approve actions) |

---

## Decision Point

Present two options:

**Full Setup** - Complete configuration of identity, schedule, integrations, skills, and automation. Best if user wants the full system.

**Quick Start** - Essential files only (identity + schedule), default settings, add more later. Best for trying it out first.

If user has questions about privacy: everything stays local, external actions require approval, SECURITY.md defines boundaries.

---

## Skip Conditions

Skip this stage if user:
- Has already read the guide documentation
- Is returning to complete a partial setup
- Says they understand the concept and want to proceed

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

Once user chooses a path, proceed to **Stage 2: Core Identity Q&A**
