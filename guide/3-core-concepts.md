# 3. Core Concepts: Tasks, Memory, Skills

## Tasks

Tasks are your operational queue — everything that needs to get done.

### Structure

```
tasks/
├── _inbox/         # Quick captures, unsorted
├── work/           # Work domain
│   └── archive/    # Completed work tasks
├── personal/       # Personal domain
│   └── archive/    # Completed personal tasks
└── [your domains]/ # Whatever categories make sense for you
```

### Task Metadata

Each task file has frontmatter:

- **priority** — high, medium, low
- **status** — todo, in-progress, blocked, done
- **domain** — work, personal, etc.
- **assigned** — human or agent
- **due** — optional deadline
- **project** — optional link to project context

### The Flow

1. Something comes up → capture to `_inbox/`
2. During triage → add metadata, move to domain folder
3. Work happens → update status
4. When done → move to archive

### Assignment Types

The assignment field is key:

- `assigned: agent-autonomous` — AI handles completely without user involvement
- `assigned: agent-support` — AI does heavy lifting, user provides input/approval
- `assigned: user` — User executes, AI preps and supports

Examples of agent-autonomous tasks: research, organizing, analysis, file work
Examples of agent-support tasks: drafting emails, preparing presentations
Examples of user tasks: calls, meetings, decisions, sending messages

---

## Memory

Memory gives your AI continuity across sessions.

### Two Layers

**Long-term (MEMORY.md)**
- Curated important stuff
- Key decisions and why
- Recurring patterns
- Things that don't change often

**Daily logs (memory/YYYY-MM-DD.md)**
- What happened today
- Conversations, decisions, learnings
- Gets pruned/archived over time

### What Goes Where

**Daily log:**
- Today's meetings and outcomes
- Emails processed
- Decisions made
- Temporary context

**Long-term memory:**
- Your startup is about X
- Key relationships and context
- Important preferences
- Recurring patterns learned

### Session Flow

At session start:
1. Read MEMORY.md (long-term)
2. Read today's log
3. Read yesterday's log
4. Now agent has full context

At session end:
1. Append to today's log
2. Occasionally promote things to MEMORY.md

---

## Skills

Skills are reusable protocols for specific capabilities.

### Structure

```
skills/
├── email/
│   └── SKILL.md    # Email processing protocol
├── research/
│   └── SKILL.md    # Research protocol
├── calendar/
│   └── SKILL.md    # Calendar management
└── [your skills]/
```

### What's in a SKILL.md

- **Trigger** — When to use this skill
- **Entry checklist** — Steps to follow
- **Tools/commands** — What to run
- **Output format** — What to produce
- **Examples** — Sample inputs/outputs

### The Pattern

When a task involves a specific skill:
1. Agent reads the SKILL.md
2. Follows the protocol step by step
3. Uses the specified tools
4. Produces output in the right format

### Core Skills

Most workspaces have:
- **Email** — Inbox processing, drafting, archiving
- **Calendar** — Checking schedule, creating events
- **Research** — Web search, document analysis
- **Morning review** — Daily briefing protocol
- **Evening review** — Day summary and handoff

You can add more as needed — content creation, coding, browser automation, etc.

---

## Projects

Projects provide deep context for related work. Each project folder has a `CONTEXT.md` that describes what the project is, current status and goals, key people involved, important decisions, and links to code/docs/resources.

Tasks reference projects so your AI reads project context before working on related tasks.

### Structure

```
projects/
├── startup-name/
│   └── CONTEXT.md    # Project context (required)
├── side-project/
│   └── CONTEXT.md
└── [your projects]/
```

### Linking

Tasks reference projects:
```yaml
project: startup-name
```

**Before working on a task with a project link, agent reads `projects/[project]/CONTEXT.md` first.**

### What's in CONTEXT.md

- **Overview** — What the project is and current status
- **Current focus** — What's being worked on now
- **Key people** — Who's involved and how to reach them
- **Important decisions** — Past decisions and reasoning
- **Resources** — Links to code, docs, external tools
- **Project-specific rules** — Things the AI should know when working on this project

---

Next: [4-automation.md](4-automation.md) — Heartbeats, modes, and scheduling
