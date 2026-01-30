# Agentic Workspace System

> Turn your AI into a partner that remembers you, monitors your inboxes, and works while you sleep.

---

## What Is This?

A folder structure and set of markdown files that gives your AI:
- **Memory** across sessions
- **Tasks** it can work on
- **Skills** for specific capabilities
- **Automation** via regular check-ins

**Result:** Your AI drafts emails before you open your inbox, researches overnight, and surfaces only what needs your attention.

**Works with:** ClawdBot (full automation) or vanilla Claude Code (manual triggers)

---

## Quick Start

### Automated Setup (Recommended)

**1. Give START.md to your AI**
- Open [START.md](START.md) in ClawdBot or Claude Code
- The AI will guide you through a multi-stage onboarding
- Takes 15-90 minutes depending on depth level chosen

**2. That's it**
- The AI creates all files based on your answers
- Your first morning review arrives tomorrow (ClawdBot) or on-demand (Claude Code)

### Manual Setup (Alternative)

**1. Read the Guide** (20-30 min)
- [guide/1-overview.md](guide/1-overview.md) - What you're building
- [guide/2-how-it-works.md](guide/2-how-it-works.md) - The daily flow
- [guide/3-core-concepts.md](guide/3-core-concepts.md) - Tasks, memory, skills

**2. Copy Templates** (30-60 min)
- Copy files from `templates/workspace/` to your workspace root
- Fill in placeholders with your info
- Enable skills from `templates/skills/` as needed

---

## What's Here

```
.
├── START.md              <- Entry point - give this to your AI
├── SETUP.md              <- Alternative: copy-paste onboarding prompt
├── README.md             <- You are here
│
├── onboarding/           <- 13-stage guided setup system
│   ├── onboarding-architecture.md
│   ├── stage-0-system-analysis.md
│   ├── stage-1-introduction.md
│   ├── stage-1.5-system-education.md
│   ├── stage-1.75-context-extraction.md
│   ├── stage-2-identity-qa.md
│   ├── stage-2.5-tasks-projects-qa.md
│   ├── stage-3-schedule-qa.md
│   ├── stage-4-integrations-qa.md
│   ├── stage-5-skills-qa.md
│   ├── stage-6-autonomy-qa.md
│   ├── stage-7-workflows-qa.md
│   ├── stage-8-finalization.md
│   └── stage-9-cleanup.md
│
├── guide/                <- Learn the concepts
│   ├── 0-system-architecture.md
│   ├── 1-overview.md
│   ├── 2-how-it-works.md
│   ├── 3-core-concepts.md
│   ├── 4-automation.md
│   └── 5-claude-code-setup.md
│
├── reference/            <- Technical details
│   ├── file-structures.md
│   ├── workflows.md
│   ├── state-files.md
│   ├── state-transitions.md
│   ├── task-format.md
│   └── troubleshooting.md
│
├── templates/            <- Ready-to-use files
│   ├── workspace/        <- 12 core workspace files
│   ├── skills/           <- 14 skill templates
│   ├── projects/         <- Project CONTEXT.md template
│   ├── state/            <- 8 state file templates
│   └── memory/           <- Memory templates
│
├── examples/             <- Filled-in examples
│   ├── MEMORY-example.md
│   ├── task-example.md
│   ├── morning-briefing-example.md
│   ├── evening-summary-example.md
│   └── overnight-summary-example.md
```

---

## Templates Included

### Workspace Files (12)
| File | Purpose |
|------|---------|
| CLAUDE.md | Entry point - read first every session |
| AGENTS.md | Master operating instructions |
| SOUL.md | Agent personality |
| USER.md | Your context |
| MEMORY.md | Long-term storage |
| SCHEDULE.md | Time blocks |
| HEARTBEAT.md | Check-in protocol |
| NIGHTTIME.md | Overnight rules |
| AUTONOMY.md | Permission boundaries |
| SECURITY.md | Safety guidelines |
| TOOLS.md | Integration notes |
| SYSTEM_AUDIT.md | System health check |

### Skill Templates (14)
| Skill | Purpose |
|-------|---------|
| morning-review | Daily briefing with task planning |
| evening-review | Day summary + overnight proposals |
| email | Inbox processing |
| messaging | Multi-platform message handling |
| calendar | Schedule management |
| human-comms | Draft vs send decisions |
| meeting-support | Pre/during/post meeting support |
| external-task-service | Task sync (Notion, Jira, etc.) |
| brand-voice | Writing style consistency |
| research | Information gathering |
| coding | Code changes with git workflow |
| browser-automation | Read-only web operations |
| self-improvement | Performance evaluation |
| task-delegation | Task triage and routing |

---

## Setup Time

| Mode | Time | What You Get |
|------|------|--------------|
| **Quick** | 15-20 min | Essential config only |
| **Standard** | 45-60 min | Full workspace, recommended |
| **Advanced** | 60-90 min | All features + fine-tuning |

---

## Prerequisites

**For ClawdBot users:**
- ClawdBot installed and working
- Basic comfort with markdown

**For Claude Code users:**
- Claude Code CLI installed
- Basic comfort with markdown

---

## Important Notes

### For ClawdBot Users
This creates your **workspace files** (what ClawdBot reads). It does NOT modify ClawdBot's system config (`~/.clawdbot/`). Configure heartbeat intervals separately.

### For Claude Code Users
Everything works without ClawdBot - you trigger workflows manually. See [guide/5-claude-code-setup.md](guide/5-claude-code-setup.md) for details.

### Version Control
After customizing this template with your personal data, **create your own git repository** for your workspace. This template is a starting point - your personalized workspace should be tracked in your own repo, not this one.

```bash
# After running onboarding:
git remote remove origin  # Disconnect from template repo
git remote add origin <your-new-repo-url>
git push -u origin main
```

Your workspace contains personal data (schedule, contacts, goals) - keep it private or use a private repository.

---

## Need Help?

- **Stuck on setup?** Check [reference/troubleshooting.md](reference/troubleshooting.md)
- **Want examples?** Browse the [examples/](examples/) folder
- **Need technical details?** See [reference/](reference/) docs
- **Questions?** Post in the Skool community

---

## Links

- [ClawdBot Docs](https://docs.clawd.bot)
