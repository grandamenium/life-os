# Claude Code Setup Guide

> How to use the Agentic Workspace with vanilla Claude Code (no Clawdbot required).

---

## Overview

This system was designed with automation in mind (Clawdbot, cron jobs, scheduled tasks). But everything works with regular Claude Code too - you just trigger workflows manually instead of automatically.

**The difference:**
- **With Clawdbot:** Workflows run automatically (cron jobs, heartbeats, always-on)
- **With Claude Code:** You trigger workflows manually (slash commands, prompts, on-demand)

Both approaches use the same workspace files, same skills, same principles.

---

## Quick Start: Minimal Setup

If you want the lightest possible setup:

### Essential Files Only

```
your-workspace/
├── CLAUDE.md        # Points to AGENTS.md
├── AGENTS.md        # Core operating instructions
├── SOUL.md          # Agent personality
├── USER.md          # Your context
├── MEMORY.md        # Long-term memory
└── memory/          # Daily logs
```

**That's it.** These 5 files give you:
- Persistent identity across sessions
- Memory that accumulates
- Consistent behavior

### What You Skip

With minimal setup, you skip:
- Automated heartbeats (you manually check in)
- Scheduled reviews (you manually trigger)
- Overnight autonomous work (you close Claude at night)
- Complex time-block routing

**This is fine!** Start simple, add complexity as needed.

---

## Full Setup: Manual Automation

If you want the full system without Clawdbot:

### Complete File Structure

```
your-workspace/
├── CLAUDE.md             # Entry point
├── AGENTS.md             # Operating instructions
├── SOUL.md               # Personality
├── USER.md               # Your context
├── MEMORY.md             # Long-term memory
├── SCHEDULE.md           # Time blocks (for manual reference)
├── HEARTBEAT.md          # Check-in protocol
├── NIGHTTIME.md          # Autonomous rules (if doing overnight)
├── AUTONOMY.md           # Permission boundaries
├── SECURITY.md           # Safety guidelines
├── memory/               # Daily logs
├── tasks/                # Task system
│   ├── _inbox/
│   ├── _meta/
│   └── [domains]/
├── .claude/
│   └── skills/           # Skill definitions (Claude Code location)
│       ├── morning-review/
│       ├── evening-review/
│       ├── research/
│       ├── email/
│       └── [others]/
└── .state/               # State files
```

---

## Manual Workflow Triggers

Instead of cron jobs, use these prompts or create slash commands:

### Morning Review

**When:** Start of your work day

**Trigger options:**
```
# Option 1: Direct prompt
"Let's do morning review"

# Option 2: Slash command (if you set one up)
/morning-review

# Option 3: Reference the skill
"Read and execute skills/morning-review/SKILL.md"
```

**What happens:**
1. Agent reads morning-review skill
2. Fetches weather, calendar, emails (based on your integrations)
3. Surfaces tasks for the day
4. Presents briefing for your approval

### Evening Review

**When:** End of your work day

**Trigger options:**
```
"Let's wrap up the day"
"Evening review"
/evening-review
```

**What happens:**
1. Summarizes what was completed
2. Self-evaluates performance
3. Previews tomorrow
4. Proposes overnight work (if enabled)

### Heartbeat (Check-In)

**When:** Periodically throughout the day

**Trigger options:**
```
"Check in"
"Heartbeat"
"What needs my attention?"
```

**What happens:**
1. Checks calendar for upcoming events
2. Processes email inbox
3. Surfaces items needing response
4. Updates on agent tasks in progress

---

## Skills as Slash Commands

Claude Code automatically discovers skills in `.claude/skills/` and makes them available as slash commands.

### How It Works

When you place a skill file with YAML frontmatter in `.claude/skills/`, Claude Code:
1. Reads the `name` and `description` from the frontmatter
2. Makes it available as `/[name]` command
3. Auto-triggers when the description conditions match

**No separate command files needed.** Skills ARE commands.

### Skill File Format

Each skill in `.claude/skills/[skill-name]/SKILL.md`:

```yaml
---
name: morning-review
description: Daily briefing protocol. Use when user says "morning review" or at scheduled morning time.
---

# Morning Review Skill

[Full skill content...]
```

### Quick Reference Card

| Skill/Command | What It Does | When to Use |
|---------------|--------------|-------------|
| `/morning-review` | Full daily briefing | Start of day |
| `/evening-review` | Day summary + overnight proposals | End of day |
| `/heartbeat` | Quick check-in | Every few hours |
| `/email` | Process inbox | When you want email handled |
| `/tasks` | Show task priorities | When planning work |
| `/research [topic]` | Deep research on topic | When you need information |

### Skills Location

**During Onboarding:**
- Skill templates are stored in `skills/` at workspace root
- For Claude Code users, skills are COPIED to `.claude/skills/` during onboarding
- The template folder remains as a reference

**After Onboarding (Claude Code):** Skills live in `.claude/skills/`:

```
your-workspace/
├── skills/                    # Templates (reference)
│   └── [templates...]
├── .claude/
│   └── skills/                # Runtime skills (used by Claude Code)
│       ├── brand-voice/
│       │   └── SKILL.md
│       ├── morning-review/
│       │   └── SKILL.md
│       ├── evening-review/
│       │   └── SKILL.md
│       └── ...
```

**Important:** Do NOT create a `.claude/commands/` folder. Skills with proper YAML frontmatter automatically become slash commands.

---

## Scheduling Without Cron

Since Claude Code doesn't run in the background, use external reminders:

### Phone Reminders

Set recurring reminders:
- **8:00 AM** - "Morning review with Claude"
- **12:00 PM** - "Mid-day check-in"
- **6:00 PM** - "Afternoon check-in"
- **10:00 PM** - "Evening review"

### Calendar Blocks

Add recurring calendar events for:
- Morning review (15-30 min)
- Evening review (15 min)
- Optional: hourly quick check-ins

### Manual Habit

Simply get in the habit of:
1. Open Claude Code when you start work
2. Say "morning review"
3. Check in periodically
4. End with "evening review"

---

## Overnight Work (Optional)

You can still do overnight work without Clawdbot:

### Option 1: Leave Claude Running

1. Do evening review, approve overnight tasks
2. Leave Claude Code session open
3. Agent works through approved tasks
4. Check results in morning

**Caution:** Session may timeout or disconnect. This is less reliable than Clawdbot.

### Option 2: No Overnight Work

Simply skip overnight automation:
- Evening review just summarizes the day
- Morning review picks up fresh
- No autonomous work while you sleep

**This is perfectly fine.** Many users prefer this simpler approach.

---

## Integration Differences

### With Clawdbot

Clawdbot provides built-in integrations:
- Telegram/WhatsApp messaging
- Persistent sessions
- Native cron scheduling
- Multi-device sync

### With Claude Code

You use CLI tools and MCP servers:

**Email (Gmail):**
```bash
# Using gog CLI or himalaya
gog gmail search "is:unread" --max 10
```

**Calendar (Google):**
```bash
gog calendar events "primary" --from today --to tomorrow
```

**Notion:**
- MCP server: `mcp-notion`
- Direct API calls

**Other integrations:**
- Set up MCP servers for services you use
- Or use CLI tools the agent can call

### MCP Server Setup

For best Claude Code experience, configure MCP servers:

```json
// In Claude Code settings
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["@anthropic/mcp-notion"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["@anthropic/mcp-filesystem", "/path/to/workspace"]
    }
  }
}
```

---

## Simplified Mode

For users who want minimal complexity:

### The 80/20 Setup

Get 80% of the value with 20% of the setup:

1. **AGENTS.md** - Basic instructions
2. **SOUL.md** - Personality
3. **USER.md** - Your context
4. **MEMORY.md** - What to remember

### Daily Routine

```
Morning:
  Open Claude Code
  "Good morning, let's plan the day"
  Review what it surfaces
  Get to work

During Day:
  Ask for help as needed
  "Draft a reply to this email"
  "Research X for me"

End of Day:
  "Let's wrap up"
  Close Claude Code
```

### What You Get

- Consistent AI personality
- Context that persists
- Someone to delegate to
- Meeting prep and research support

### What You Don't Get

- Automatic inbox monitoring
- Scheduled briefings
- Overnight autonomous work
- Real-time notifications

**And that's okay!** The core value is the persistent context and skill library.

---

## Migration Path

Start simple, add complexity as you see value:

### Level 1: Basic (Week 1)
- AGENTS.md, SOUL.md, USER.md, MEMORY.md
- Manual prompts

### Level 2: Skills (Week 2-3)
- Add skill folders
- Use /morning-review, /evening-review
- Add task system

### Level 3: Full System (Week 4+)
- Complete file structure
- State tracking
- Integrations configured

### Level 4: Automation (When Ready)
- Consider Clawdbot for always-on
- Or stay with manual - both work!

---

## Troubleshooting

### "Agent doesn't remember things"

Check:
1. Is MEMORY.md being read each session?
2. Are daily logs being created?
3. Is AGENTS.md telling agent to read memory?

### "Skills aren't working"

Check:
1. Does the skill file exist?
2. Is the path correct in your command?
3. Are dependencies (CLI tools) installed?

### "No calendar/email access"

Check:
1. Are CLI tools (gog, etc.) installed?
2. Are credentials configured?
3. Can you run the commands manually?

### "Context seems lost"

Check:
1. Are you in the right directory?
2. Is CLAUDE.md at the root?
3. Is the workspace structure correct?

---

## Summary

| Aspect | Clawdbot | Claude Code |
|--------|----------|-------------|
| **Scheduling** | Automatic cron | Manual triggers |
| **Persistence** | Always-on | Per-session |
| **Messaging** | Built-in Telegram | Via MCP or CLI |
| **Complexity** | Higher setup, lower daily | Lower setup, higher daily |
| **Best for** | Power users, automation | Simplicity, occasional use |

Both approaches use the **same workspace files** and **same principles**. Choose based on your needs.

---

*You don't need always-on automation to benefit from an agentic workspace. Start with manual triggers, see the value, then decide if automation is worth the setup.*
