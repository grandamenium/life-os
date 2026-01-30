# Stage 1.75: Context Extraction (AI Knowledge Transfer)

> Extract rich context from your existing AI assistant to bootstrap this workspace with deep knowledge about you.

**Time:** 15-30 minutes
**Creates:** Rich context data for USER.md, MEMORY.md, projects/, people/
**Dependencies:** Stage 1.5 (user understands the system)

---

## ⚠️ CRITICAL: This Stage is MANDATORY (unless explicitly skipped)

**DO NOT skip this stage without asking the user first.**

This is the #1 shortcut to a "smart" agent. Without context extraction, the workspace starts nearly empty and takes weeks to become useful.

**You MUST ask the context extraction questions below. Do not assume the user wants to skip.**

---

## Purpose

Your existing AI assistant (ChatGPT, Claude.ai, Gemini, etc.) likely knows a lot about you from past conversations. Instead of starting from zero, let's extract that knowledge and bring it into this workspace.

**This is the biggest shortcut to a "smart" agent.** The more context we import, the faster your new workspace becomes useful.

---

## The Context Extraction Process

### Step 1: Identify Your Primary AI

**MANDATORY Question:**

```
Q: "This is a key step: Which AI assistant do you use most often? We'll extract what it knows about you to bootstrap this workspace."
Header: "Primary AI"
Options:
  - "ChatGPT" - "I use OpenAI's assistant"
  - "Claude.ai" - "I use Anthropic's web interface"
  - "Gemini" - "I use Google's assistant"
  - "None/Skip" - "I don't use AI assistants or want to skip this"
```

**If they select "None/Skip", ask:**

```
Q: "Context extraction makes your agent much smarter from day one. Are you sure you want to skip?"
Header: "Confirm Skip"
Options:
  - "Yes, skip - I'll build context manually" - "Proceed without extraction"
  - "Actually, let me try it" - "Go back to extraction"
```

Only skip if they explicitly confirm twice.

### Step 2: Give User the Extraction Prompt

Provide this prompt for them to paste into their existing AI:

---

**CONTEXT EXTRACTION PROMPT (give this to user to copy):**

```
I'm setting up a new AI assistant workspace and need to transfer what you know about me. Please provide a comprehensive summary covering:

## ABOUT ME
- My name and how I prefer to be addressed
- My timezone and location (city/region)
- My current life situation (job, lifestyle, living situation)
- My personality and communication style
- Things that are important to me

## MY PROJECTS & WORK
For each major project or area of work:
- Project name
- What it is (1-2 sentences)
- Current status/phase
- My goals with it
- Key challenges or blockers

## KEY PEOPLE IN MY LIFE
For each important person:
- Name and relationship
- How we typically communicate
- Relevant context about them
- Topics we usually discuss

## MY SCHEDULE & PREFERENCES
- When I typically work/am active
- Protected times or routines
- How I prefer to communicate
- Things I don't like (pet peeves)

## MY GOALS
- Short-term goals (this month/quarter)
- Long-term goals (this year and beyond)
- What success looks like for me

## THINGS YOU'VE LEARNED ABOUT ME
- Preferences you've noticed
- Patterns in how I work
- What I've told you I want from an AI assistant
- Corrections or feedback I've given you

Be as specific as possible. Include names, details, and context. This will be used to configure a new AI assistant.
```

---

### Step 3: User Pastes Response Back

After user gets the response from their existing AI, they paste it back here.

**MANDATORY Question:**

```
Q: "Please paste the context dump from your AI below. I'll use this to pre-populate your workspace files. (Paste everything your AI generated)"
Header: "Context Dump"
Options:
  - [Free text input - user pastes the full response]
```

**Wait for the user to paste the response before proceeding.**

### Step 4: Parse and Organize the Context

From the pasted response, extract and organize:

**For USER.md:**
- Name, timezone, location
- Life situation, occupation
- Personality and communication style
- Preferences and pet peeves
- Goals (short and long-term)

**For MEMORY.md:**
- Key things the AI learned
- Patterns and preferences
- Important context that should persist

**For projects/:**
- Each project mentioned → create projects/[name]/CONTEXT.md
- Include status, goals, challenges

**For people/important-contacts.json:**
- Each person mentioned → add to contacts
- Include relationship, communication style, context

**For task domains:**
- Identify domains from projects/work areas
- Suggest task folder structure

---

## Context Parsing Guide

### Extracting Projects

Look for:
- "I'm working on..."
- "My business/company..."
- "My project..."
- "I'm building..."

For each, create:
```markdown
# projects/[project-name]/CONTEXT.md

## Overview
[What the AI said about it]

## Current Status
[Status mentioned]

## Goals
[Goals mentioned]

## Challenges
[Challenges mentioned]

## Key Context
[Any other relevant info]
```

### Extracting People

Look for:
- Names mentioned with relationship context
- "My [relationship]..."
- "I work with..."
- "My friend/partner/colleague..."

For each, add to people/important-contacts.json:
```json
{
  "name": "[NAME]",
  "relationship": "[RELATIONSHIP]",
  "context": "[WHAT AI SAID]",
  "communication": "[HOW THEY COMMUNICATE]",
  "priority": "high|medium|low"
}
```

### Extracting Schedule Hints

Look for:
- Time preferences
- Work hours
- Protected times
- Routines mentioned

Note these for Stage 3 (Schedule).

### Extracting Communication Style

Look for:
- "I prefer..."
- "I don't like..."
- Tone preferences
- Pet peeves

Use for USER.md and brand-voice skill.

---

## What If Context Is Thin?

If the AI's response is sparse:

1. **Ask follow-up questions** directly to the user:
   - "What are your 2-3 main projects right now?"
   - "Who are the key people you communicate with?"
   - "What does a typical week look like for you?"

2. **Offer to skip** and build context over time:
   - "We can gather this information manually in the next stages"
   - "Your workspace will learn about you as you use it"

3. **Check other sources:**
   - "Do you have notes, a personal wiki, or other documentation?"
   - "Any recent planning documents I could review?"

---

## Privacy Note

Remind the user:

```
Everything stays local in your workspace files. Nothing is sent to external services.
You can review and edit any extracted information before we proceed.
```

---

## Output of This Stage

After context extraction, you should have:

- [ ] Rich notes for USER.md population
- [ ] Project list with context for each
- [ ] People list with relationships
- [ ] Schedule hints for Stage 3
- [ ] Communication preferences for brand-voice
- [ ] Goals for AGENTS.md optimization function

**Store extracted data in `.state/onboarding-state.json` under `collected_data.context_extraction`**

---

## Skip Conditions

- User doesn't use AI assistants regularly
- User prefers to build context manually
- User is privacy-conscious about transferring data

If skipped, note in state: `context_extraction: "skipped"`

---

---

## ✅ VERIFICATION CHECKLIST (MANDATORY)

**STOP. Before proceeding to Stage 2, verify ALL questions were asked:**

| ID | Question | Asked? |
|----|----------|--------|
| Q1.75.1 | "Which AI assistant do you use most often?" | ☐ |
| Q1.75.2 | (If skip selected) "Context extraction makes your agent much smarter... Are you sure?" | ☐ or N/A |
| Q1.75.3 | "Please paste the context dump from your AI below" | ☐ or N/A |

**If ANY checkbox is unchecked (and applicable), GO BACK and ask that question NOW.**

**Log to state:**
```json
{
  "questions_asked": {
    "stage_1.75": ["Q1.75.1", "Q1.75.2", "Q1.75.3"]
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

Proceed to **Stage 2: Core Identity Q&A** with the extracted context pre-loaded.

When asking Stage 2 questions, pre-fill answers from extracted context and ask user to confirm/edit.
