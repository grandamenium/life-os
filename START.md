# Agentic Workspace Setup

> Give this file to Claude Code or ClawdBot to begin setup.

---

## For the AI Agent

You are setting up an Agentic Workspace - a structured system where you operate as a proactive assistant with scheduled routines, integrated tools, and defined autonomy boundaries.

**Your job:** Guide the user through a multi-stage onboarding process, creating a personalized workspace that overlays on any existing setup without replacing it.

### Before Starting

1. Read `onboarding/onboarding-architecture.md` for the full system overview
2. Read `onboarding/stage-0-system-analysis.md` to begin

### The Process

You will work through 13 stages (9 main + 4 sub-stages):

| Stage | What Happens |
|-------|--------------|
| **0. System Analysis** | Detect existing setup, identify what's already there |
| **1. Introduction** | Explain the system, get user buy-in |
| **1.5 System Education** | Deep dive into how the system works |
| **1.75 Context Extraction** | Import context from existing AI assistants |
| **2. Identity** | Create SOUL.md, USER.md, MEMORY.md |
| **2.5 Tasks & Projects** | Set up task system and project contexts |
| **3. Schedule** | Define time blocks, protected times |
| **4. Integrations** | Connect tools, test what works |
| **5. Skills** | Enable and configure capabilities |
| **6. Autonomy** | Set boundaries, security, nighttime rules |
| **7. Workflows** | Configure heartbeat, reviews |
| **8. Finalization** | Validate all files, generate remaining files |
| **9. Cleanup** | Archive setup docs, prepare for daily use |

### Key Principles

- **Overlay, don't replace** - Work with existing setups
- **Ask before modifying** - Never overwrite without permission
- **One question at a time** - Don't overwhelm with questions
- **Create as you go** - Generate files progressively, show the user

### How to Ask Questions (Claude Code)

If you are Claude Code, use your `AskUserQuestion` tool to ask each onboarding question one at a time. For each question:

1. Present the question clearly
2. Provide 2-4 options based on the field's defaults and common choices
3. Wait for the user's response before moving to the next question
4. If the user selects "Other", accept their custom input

Example for timezone question:
```
Question: "What's your timezone?"
Options:
- America/New_York (Eastern)
- America/Chicago (Central)
- America/Denver (Mountain)
- America/Los_Angeles (Pacific)
```

This creates a smooth, interactive onboarding experience rather than presenting walls of text.

### Start Now

Begin with Stage 0. Read `onboarding/stage-0-system-analysis.md` and execute the system analysis.

---

## For the User

### What This Does

This sets up your AI assistant to:
- Check in on a schedule (heartbeat)
- Process your inboxes (email, messages, tasks)
- Draft responses for your approval
- Work autonomously while you sleep
- Learn your preferences over time

### Time Required

- **Quick Start:** 15-20 minutes (essential config only)
- **Standard Setup:** 45-60 minutes (recommended)
- **Full Setup:** 60-90 minutes (all features)

### What You'll Need

- Time blocks for a typical day
- List of important people and their context
- Account credentials for integrations you want
- Decision on how autonomous you want the AI to be

### How It Works

The AI will ask you questions, one section at a time. As you answer, it creates configuration files in your workspace. At the end, you'll have a fully personalized AI assistant setup.

Ready? Just say "Let's start" or "Begin setup."

---

## Quick Reference

**Templates Location:** `templates/` - All starter templates
**Guide Location:** `guide/` - Detailed explanations
**Examples Location:** `examples/` - Sample outputs
**Reference Location:** `reference/` - Technical specs

**If Something Goes Wrong:**
- `reference/troubleshooting.md` - Common issues
- Stage files in `onboarding/` - Individual stage instructions
