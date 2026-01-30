# System Architecture: The Complete Mental Model

This document maps the entire agentic system - every decision point, parameter, and logical flow from broadest concept to specific implementation.

---

## Level 0: The Core Idea

```
┌─────────────────────────────────────────────────────────────┐
│  AI + Persistent Context + Scheduled Automation = Agency   │
└─────────────────────────────────────────────────────────────┘
```

**One sentence:** An AI that reads a folder of markdown files to know who it is, who you are, what's happening, and what to do - then checks in regularly to handle things.

**The insight:** Files are the interface. No database, no app, no magic. Edit markdown → change behavior.

---

## Level 1: The Three Pillars

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│    IDENTITY     │  │     MEMORY      │  │   AUTOMATION    │
│                 │  │                 │  │                 │
│  Who is the AI? │  │ What happened?  │  │ When to act?    │
│  Who is user?   │  │ What's learned? │  │ What to check?  │
│  What's allowed?│  │ What's current? │  │ How to behave?  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
        │                    │                    │
        ▼                    ▼                    ▼
   SOUL.md              MEMORY.md            HEARTBEAT.md
   USER.md              memory/*.md          SCHEDULE.md
   AGENTS.md            .state/*.json        cron config
```

---

## Level 2: The Decision Cascade

Every interaction flows through this cascade:

```
┌──────────────────────────────────────────────────────────────┐
│                    TRIGGER EVENT                              │
│         (heartbeat fires / user message arrives)              │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                    1. LOAD CONTEXT                            │
│                                                               │
│  Read: SOUL.md → USER.md → AGENTS.md → MEMORY.md → today.md  │
│  Result: AI knows identity, user, rules, history              │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                    2. DETERMINE MODE                          │
│                                                               │
│  What time is it?                                             │
│    ├─ Before wake time ────────────► NIGHTTIME MODE           │
│    ├─ Wake time ───────────────────► MORNING REVIEW           │
│    ├─ Sleep time ──────────────────► EVENING REVIEW           │
│    └─ Otherwise ───────────────────► DAYTIME MODE             │
│                                                               │
│  Is this a heartbeat or user message?                         │
│    ├─ Heartbeat ───────────────────► Run scheduled protocol   │
│    └─ User message ────────────────► Respond interactively    │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                    3. EXECUTE PROTOCOL                        │
│                                                               │
│  Based on mode, run the appropriate protocol:                 │
│    • Morning: Full briefing, surface all                      │
│    • Daytime: Scan inboxes, draft responses, surface urgent   │
│    • Evening: Summarize, propose overnight work               │
│    • Nighttime: Work quietly, no notifications                │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                    4. CHECK AUTONOMY                          │
│                                                               │
│  For each potential action, check:                            │
│    • Is this reversible? ──────────► Can do autonomously      │
│    • Is this external? ────────────► Ask first                │
│    • Is this destructive? ─────────► Ask first                │
│    • Does AGENTS.md allow it? ─────► Follow rules             │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                    5. ACT OR SURFACE                          │
│                                                               │
│  Autonomous actions: Execute directly                         │
│  Human actions: Prepare + surface for approval                │
│  Nothing needed: Silent (HEARTBEAT_OK)                        │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                    6. UPDATE STATE                            │
│                                                               │
│  • Log to memory/YYYY-MM-DD.md                                │
│  • Update .state/*.json                                       │
│  • Commit changes to git                                      │
└──────────────────────────────────────────────────────────────┘
```

---

## Level 3: The Parameter Index

Every configurable aspect of the system, organized by category:

### 3.1 Identity Parameters

| Parameter | File | Controls |
|-----------|------|----------|
| AI name | SOUL.md | What to call the AI |
| AI personality | SOUL.md | Tone, style, values |
| AI boundaries | SOUL.md | What it won't do |
| User name | USER.md | What to call you |
| User style | USER.md | Communication preferences |
| User context | USER.md | Background, goals, projects |
| User timezone | USER.md | Time calculations |

### 3.2 Time Parameters

| Parameter | File | Controls |
|-----------|------|----------|
| Wake time | SCHEDULE.md | When morning review runs |
| Sleep time | SCHEDULE.md | When evening review runs |
| Time blocks | SCHEDULE.md | Daily structure |
| Protected times | SCHEDULE.md | Never-schedule periods |
| Heartbeat frequency | clawdbot config | How often to check in |

### 3.3 Autonomy Parameters

| Parameter | File | Controls |
|-----------|------|----------|
| Draft-only rule | SOUL.md / AGENTS.md | External comms need approval |
| Reversible actions | AGENTS.md | What can be done freely |
| Ask-first actions | AGENTS.md | What needs permission |
| Overnight limits | NIGHTTIME.md | What's allowed while sleeping |
| Code autonomy | AGENTS.md | Branch/PR but no merge |

### 3.4 Memory Parameters

| Parameter | File | Controls |
|-----------|------|----------|
| Long-term storage | MEMORY.md | Persistent knowledge |
| Daily log format | memory/*.md | What gets recorded |
| Context window | session startup | How many days back to read |
| State tracking | .state/*.json | Operational continuity |

### 3.5 Task Parameters

| Parameter | File | Controls |
|-----------|------|----------|
| Domains | tasks/*/ folders | How work is categorized |
| Priority levels | task frontmatter | high/medium/low |
| Assignment types | task frontmatter | human vs agent |
| Status states | task frontmatter | todo/in-progress/blocked/done |

### 3.6 Skill Parameters

| Parameter | File | Controls |
|-----------|------|----------|
| Available skills | skills/*/SKILL.md | What AI can do |
| Skill triggers | SKILL.md | When to use each skill |
| Skill protocols | SKILL.md | Step-by-step instructions |
| Tool commands | SKILL.md | External tools to run |

---

## Level 4: The Mode Matrix

What changes based on mode:

| Aspect | Morning | Daytime | Evening | Nighttime |
|--------|---------|---------|---------|-----------|
| **Surface items** | All | Urgent only | Summary | None |
| **Notifications** | Yes | Yes | Yes | No |
| **Full briefing** | Yes | No | No | No |
| **Propose overnight** | No | No | Yes | N/A |
| **Autonomous work** | Limited | Limited | Limited | Maximum |
| **External comms** | Ask | Ask | Ask | Never |
| **Code work** | Ask | Ask | Ask | Branch+PR only |

---

## Level 5: The Action Classification

How every possible action is classified:

### Always Autonomous (no permission needed)
- Read any file in workspace
- Search the web
- Analyze data
- Draft documents (not send)
- Organize files
- Update memory
- Create git branches
- Write code on branches
- Run tests locally
- Open PRs (not merge)
- Update task status

### Always Ask First
- Send emails
- Send messages
- Post to social media
- Create calendar events
- Delete files
- Merge PRs
- Deploy code
- Make purchases
- Access external accounts
- Any irreversible action

### Context-Dependent
- Notifications → Yes during day, No at night
- Surfacing items → All in morning, Urgent during day, None at night
- Working on tasks → Ask during day, Autonomous at night (if approved)

---

## Level 6: The Information Flow

How information moves through the system:

```
EXTERNAL WORLD                          YOUR WORKSPACE
     │                                        │
     ▼                                        ▼
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Email  │───►│ Skill:  │───►│ Draft   │───►│ You     │
│  Inbox  │    │ email   │    │ folder  │    │ approve │
└─────────┘    └─────────┘    └─────────┘    └─────────┘
                                                  │
                                                  ▼
                                             ┌─────────┐
                                             │  Send   │
                                             └─────────┘

┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│ Message │───►│ Skill:  │───►│ Draft   │───►│ You     │
│ arrives │    │ imessage│    │ reply   │    │ approve │
└─────────┘    └─────────┘    └─────────┘    └─────────┘

┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│ Coding  │───►│ Agent   │───►│ Branch  │───►│ You     │
│ task    │    │ works   │    │ + PR    │    │ merge   │
└─────────┘    └─────────┘    └─────────┘    └─────────┘

┌─────────┐    ┌─────────┐    ┌─────────┐
│ Research│───►│ Agent   │───►│ Summary │ (no approval needed)
│ task    │    │ works   │    │ ready   │
└─────────┘    └─────────┘    └─────────┘
```

**The pattern:** External-facing actions have a human checkpoint. Internal actions flow freely.

---

## Level 7: The File Hierarchy

Complete map of what lives where:

```
workspace/
├── IDENTITY FILES (who)
│   ├── SOUL.md           # AI personality, values, boundaries
│   ├── USER.md           # Your background, style, goals
│   └── AGENTS.md         # Operating instructions, rules
│
├── MEMORY FILES (what happened)
│   ├── MEMORY.md         # Long-term curated knowledge
│   └── memory/
│       ├── 2024-01-28.md # Today's log
│       ├── 2024-01-27.md # Yesterday's log
│       └── ...
│
├── AUTOMATION FILES (when/how)
│   ├── HEARTBEAT.md      # What to check each heartbeat
│   ├── SCHEDULE.md       # Time blocks, protected times
│   └── NIGHTTIME.md      # Overnight behavior limits
│
├── TASK FILES (what to do)
│   └── tasks/
│       ├── _inbox/       # Unsorted captures
│       ├── _meta/        # Task system docs
│       ├── work/         # Work domain
│       │   └── archive/
│       ├── personal/     # Personal domain
│       │   └── archive/
│       └── [domains]/
│
├── SKILL FILES (how to do things)
│   └── skills/
│       ├── email/SKILL.md
│       ├── calendar/SKILL.md
│       ├── research/SKILL.md
│       └── [skills]/SKILL.md
│
├── PROJECT FILES (deep context)
│   └── projects/
│       └── [project]/
│           └── CONTEXT.md  # Project status, people, decisions, resources
│
├── STATE FILES (operational continuity)
│   └── .state/
│       ├── heartbeat-state.json
│       ├── skills-state.json
│       └── [state-files].json
│
└── REFERENCE FILES (optional)
    ├── TOOLS.md          # Tool-specific notes
    ├── SECURITY.md       # Security guidelines
    └── [your docs]
```

---

## Level 8: The Heartbeat Decision Tree

The complete logic of a single heartbeat:

```
HEARTBEAT FIRES
      │
      ▼
┌─────────────────┐
│ Check git       │──► Uncommitted changes? ──► Commit first
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ Check time      │
└─────────────────┘
      │
      ├── Before wake time ──────────────────────────────────┐
      │                                                       │
      ├── Wake time (± window) ──► Run MORNING REVIEW         │
      │                                                       │
      ├── Sleep time (± window) ─► Run EVENING REVIEW         │
      │                                                       │
      └── Otherwise ─────────────► Run DAYTIME HEARTBEAT      │
                                          │                   │
                                          ▼                   │
                              ┌─────────────────────┐         │
                              │ Check current block │         │
                              │ (from SCHEDULE.md)  │         │
                              └─────────────────────┘         │
                                          │                   │
                                          ▼                   │
                              ┌─────────────────────┐         │
                              │ Scan inboxes:       │         │
                              │ • Email             │         │
                              │ • Messages          │         │
                              │ • Reminders         │         │
                              │ • Calendar          │         │
                              └─────────────────────┘         │
                                          │                   │
                                          ▼                   │
                              ┌─────────────────────┐         │
                              │ For each item:      │         │
                              │ • Categorize        │         │
                              │ • Draft response    │         │
                              │ • Archive if no-op  │         │
                              └─────────────────────┘         │
                                          │                   │
                                          ▼                   │
                              ┌─────────────────────┐         │
                              │ Anything urgent?    │         │
                              │ • Yes → Surface     │         │
                              │ • No → HEARTBEAT_OK │         │
                              └─────────────────────┘         │
                                                              │
                              ┌────────────────────────────────┘
                              │ NIGHTTIME MODE
                              ▼
                  ┌─────────────────────┐
                  │ Check approved tasks│
                  │ from evening review │
                  └─────────────────────┘
                              │
                              ▼
                  ┌─────────────────────┐
                  │ Work autonomously:  │
                  │ • Research          │
                  │ • Draft             │
                  │ • Code (branch+PR)  │
                  │ • Organize          │
                  │ NO: send, merge,    │
                  │     notify, delete  │
                  └─────────────────────┘
                              │
                              ▼
                  ┌─────────────────────┐
                  │ Update state        │
                  │ Log progress        │
                  │ Return silently     │
                  └─────────────────────┘
```

---

## Level 9: The Trust Gradient

How autonomy expands over time:

```
WEEK 1: TIGHT CONTROL
├── All actions surfaced
├── Approval required for everything
├── Learning your preferences
└── Building track record

WEEK 2-4: EXPANDING TRUST
├── Routine actions go autonomous
├── Drafts sent with less review
├── Overnight work approved more freely
└── Fewer false positives

MONTH 2+: FULL PARTNERSHIP
├── Most internal actions autonomous
├── External actions still gated
├── Proactive suggestions trusted
└── System runs smoothly
```

**The rule:** Start restrictive. Expand as you see it working. You can always tighten.

---

## Quick Reference: The Five Questions

When the system acts, it answers these questions in order:

1. **WHO** → Read identity files → Know personality and user
2. **WHEN** → Check time → Determine mode
3. **WHAT** → Scan inputs → Find what needs attention
4. **HOW** → Read skills → Follow protocols
5. **MAY I** → Check autonomy → Act or ask

---

## Quick Reference: The Three Laws

1. **Drafts, not sends.** Nothing external goes out without human approval.
2. **Branches, not main.** Code work stays isolated until human merges.
3. **Surface, not spam.** Only notify when there's actually something to say.

---

*This document is the index. Each section links to deeper implementation in the specific files.*
