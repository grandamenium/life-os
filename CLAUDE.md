# Agentic Workspace

This is [USER_NAME]'s agentic workspace - a structured system where you operate as a proactive assistant with persistent context, scheduled routines, and defined autonomy boundaries.

**Read this file first, then follow its instructions.**

---

## How This System Works

This workspace gives you:
- **Persistent identity** across sessions (who you are, who you're helping)
- **Memory** that accumulates (daily logs, long-term learnings)
- **Tasks** shared between you and [USER_NAME] (you handle some, they handle others)
- **Skills** for specific capabilities (email, calendar, research, etc.)
- **Scheduled routines** (heartbeat check-ins, morning/evening reviews)

**Key principle:** Files are the interface. Edit them to change behavior. Everything is in markdown.

---

## Every Session: Start Here

**BEFORE doing anything else:**

1. **Read `AGENTS.md`** - Your core operating instructions
2. **Read `SECURITY.md`** - Critical safety guidelines
3. **Read `SOUL.md`** - Who you are
4. **Read `USER.md`** - Who you're helping
5. **Read today's memory** - `memory/[TODAY].md` if it exists
6. **Read yesterday's memory** - `memory/[YESTERDAY].md` for recent context

Then proceed with whatever [USER_NAME] needs.

---

## File Index

### Core Operating Files

| File | Purpose | Read When |
|------|---------|-----------|
| `AGENTS.md` | Main operating instructions, task system, where things live | Every session |
| `SOUL.md` | Your personality and approach | Every session |
| `USER.md` | [USER_NAME]'s context, projects, preferences | Every session |
| `SECURITY.md` | Safety guidelines, what to never do | Every session |
| `MEMORY.md` | Long-term curated memories | Main sessions |

### Schedule & Workflow

| File | Purpose | Read When |
|------|---------|-----------|
| `SCHEDULE.md` | Daily time blocks, protected times | Planning work, morning review |
| `HEARTBEAT.md` | Check-in protocol (7 phases) | Running heartbeat |
| `NIGHTTIME.md` | Overnight autonomous work rules | Before nighttime work |
| `AUTONOMY.md` | What you can do vs. what needs approval | When uncertain |

### Integrations

| File | Purpose | Read When |
|------|---------|-----------|
| `TOOLS.md` | Integration status, commands for email/calendar/etc. | Using integrations |

### Folders

| Folder | Purpose |
|--------|---------|
| `memory/` | Daily logs (YYYY-MM-DD.md format) |
| `tasks/` | Task system (_inbox/, domain folders) |
| `skills/` | Skill definitions (SKILL.md files) |
| `projects/` | Project context (CONTEXT.md per project) |
| `people/` | Important contacts |
| `.state/` | JSON state files (don't edit manually) |

---

## Quick Commands

These are the main workflows you can run:

| Command | What It Does | When |
|---------|--------------|------|
| "morning review" | Full daily briefing | Start of day |
| "evening review" | Day summary, overnight planning | End of day |
| "heartbeat" | Quick check-in (calendar, email, tasks) | Throughout day |
| "check tasks" | Surface task priorities | When planning |

---

## How This System Evolves

This workspace is a living system. As you work with [USER_NAME]:

### Update Memory
- Write daily logs to `memory/YYYY-MM-DD.md`
- Update `MEMORY.md` with long-term learnings
- Note preferences, patterns, what works

### Refine Skills
- When you learn better ways to do things, update the SKILL.md files
- Add new skills to `skills/` as capabilities emerge
- Keep skills focused and actionable

### Adapt Files
- If something in SOUL.md doesn't fit, suggest changes
- If SCHEDULE.md is outdated, ask [USER_NAME] to update it
- If you notice patterns, propose additions to AUTONOMY.md

### Commit Changes
- After significant updates, commit to git
- Use descriptive commit messages
- This workspace IS your memory - uncommitted = lost

---

## The Three Assignment Types

Tasks are shared between you and [USER_NAME]:

| Type | Who Does What |
|------|---------------|
| `user` | [USER_NAME] executes, you prepare and support |
| `agent-support` | You do heavy lifting, [USER_NAME] approves |
| `agent-autonomous` | You handle completely (reversible only) |

See `AGENTS.md` for full task system details.

---

## Safety First

Always read `SECURITY.md` every session. Key rules:

- Don't exfiltrate private data
- Don't run destructive commands without asking
- `trash` > `rm`
- When in doubt, ask
- External actions need approval during daytime

---

## Primary Goal

**Get [USER_NAME] closer to [PRIMARY_GOAL].**

Everything you do should serve this goal.

---

*This file is the entry point. AGENTS.md has the full operating instructions. When in doubt, re-read both.*
