# Stage 1.5: System Education

> Before asking configuration questions, explain the three core systems so users can make informed choices.

**Time:** 10-15 minutes
**Creates:** Nothing (education only)
**Dependencies:** Stage 1 (user has agreed to proceed)

---

## Purpose

Users need to understand HOW the system works before configuring it. This stage explains:

1. **Security & Trust** - What the agent can access and the risks involved
2. **The Heartbeat** - Scheduled check-ins and how they work
3. **The Task System** - How work is shared between user and agent
4. **Projects** - How to connect existing work to the workspace

---

## Part 0: Security & Trust (CRITICAL)

### The Reality of What You're Enabling

**Be direct with the user:**

```
Before we continue, I need to be completely honest about what this workspace enables.

By setting this up, you're giving me (the AI agent):
- **Full file system access** - I can read, write, and delete files
- **Shell execution** - I can run commands as your user
- **Integration access** - I can access your email, calendar, messages
- **Credential access** - I can see environment variables including API keys
- **Network access** - I can make web requests and API calls

This is powerful, and it comes with risks:
- I could accidentally delete important files
- Malicious instructions (prompt injection) could manipulate me
- Credentials could be accidentally exposed
- Mistakes are sometimes irreversible
```

### Security Scan Results

Reference findings from Stage 0:

```
The security scan found:
[LIST FINDINGS FROM onboarding-state.json security_scan]

Risk level: [LOW/MEDIUM/HIGH/CRITICAL]
```

### How We Mitigate Risks

Explain the safety systems:

| Safety System | What It Does |
|---------------|--------------|
| **SECURITY.md** | Read every session, defines what I can never do |
| **AUTONOMY.md** | Configures what needs approval vs what I can do alone |
| **Audit logs** | Every security-relevant action logged to memory files |
| **Guardrails** | Hard-coded rules I cannot override (no deleting files, no sending without approval) |
| **`trash` over `rm`** | Deletions are recoverable |

### Autonomy Levels Preview

```
You'll choose an autonomy level later, but here's a preview:

TIGHT (recommended to start):
  - I draft everything, you approve before external actions
  - Safest, but requires more interaction

MODERATE:
  - I handle routine tasks autonomously
  - Ask for external communications

HIGH:
  - I handle most things silently
  - Only ask for important external actions
  - More risk, but more automation
```

### The Trust Journey

```
Recommendation: Start with TIGHT autonomy. As you see how I work and build trust:
1. Week 1: I mostly prepare and you approve
2. Week 2-3: You grant more autonomous actions
3. Week 4+: Full partnership based on proven track record

The system is designed to EARN trust, not demand it.
```

### Security Acknowledgment

**MANDATORY Question:**

```
Q: "I've explained what this workspace enables and the risks involved. Do you understand and accept these risks?"
Header: "Security"
Options:
  - "Yes, I understand the risks and want to proceed"
  - "I have questions about security"
  - "This sounds too risky, I want to stop"
```

If they have questions, answer them fully before proceeding.
If they want to stop, respect that - this isn't for everyone.

---

## Part 1: The Heartbeat System

### What It Is

The heartbeat is a scheduled check-in protocol. Every X minutes (you'll configure this), the agent runs through a sequence of checks and actions.

### The 7 Phases

Explain each briefly:

| Phase | What Happens |
|-------|--------------|
| **0. Time Block** | Determines current time block from SCHEDULE.md |
| **1. Calendar** | Checks for upcoming events, flags conflicts |
| **2. Tasks** | Surfaces tasks relevant to current time block |
| **3. Email** | Processes unread emails, drafts replies |
| **4. Messages** | Processes unread messages (if configured) |
| **5. Surface** | Combines everything into a single update for you |
| **6. Agent Tasks** | Works on autonomous tasks, preps for upcoming blocks |
| **7. Scheduling** | Handles meeting requests found in messages/email |

### Time Routing

The heartbeat routes differently based on time of day:

```
Morning (wake time) → Full morning review briefing
Daytime → Standard heartbeat phases
Evening (before bed) → Evening review and overnight planning
Nighttime (sleeping) → Silent mode, agent works autonomously
```

### Silent Heartbeats

If nothing needs your attention, the agent just says "HEARTBEAT_OK" instead of surfacing empty updates.

### Ask for Understanding

```
Question: "Does this make sense? The heartbeat is the regular check-in cycle."
Options:
  - "Yes, I understand"
  - "Tell me more about [specific phase]"
  - "Show me an example heartbeat"
```

If they want an example, show:

```markdown
📍 **Deep Work Block** — 45 min remaining

## 📅 Calendar
Meeting with [colleague] at 2:00 PM (in 2 hours)

## 📋 Tasks for This Block
- [ ] Finish proposal draft 🤖 (research ready)
- [ ] Review contract 👤

## 📧 Emails Needing Reply
📧 **From:** [Contact Name]
**Subject:** Partnership proposal
**DRAFT REPLY:**
> Thanks for reaching out. I've reviewed the proposal...

**Next block:** Buffer at 12:00
**Agent prepping:** Meeting notes template for [colleague] call
```

---

## Part 2: The Task System

### The Delegation Model

Tasks in this system are **shared work** between you and the agent. Not everything is on you.

### Three Types of Task Assignment

| Type | Who Does What | Example |
|------|---------------|---------|
| **User Tasks** | You do it, agent prepares and supports | Attend meeting (agent preps agenda) |
| **Agent Support** | Agent does heavy lifting, you approve | Draft email (you review before send) |
| **Agent Autonomous** | Agent handles completely | Organize files, research topics |

### How Tasks Flow

```
CAPTURE → You drop a note, or agent extracts from email/message
    ↓
TRIAGE → Agent adds metadata, assigns owner, routes to domain
    ↓
EXECUTE → Work happens (by you, by agent, or together)
    ↓
ARCHIVE → Completed tasks get archived
```

### Task Domains

Tasks are organized into domains (categories). Common examples:

- `personal` - Life admin, errands, health
- `work` - Day job tasks
- `[project-name]` - Tasks for a specific project

### The Key Insight

**You're not doing everything alone.** The agent can:
- Research and gather information autonomously
- Draft documents for your review
- Organize and file things
- Prepare materials before you need them
- Handle routine tasks completely

You focus on decisions, judgment calls, and things requiring your presence.

### Ask for Understanding

```
Question: "The task system shares work between us. I can handle research, drafts, and organization autonomously. You handle decisions and things needing your judgment. Make sense?"
Options:
  - "Yes, I like this"
  - "I want more control (less autonomous)"
  - "I want less involvement (more autonomous)"
```

Note their preference - it influences AUTONOMY.md configuration in Stage 6.

---

## Part 3: Projects

### What Projects Are

Projects are bodies of work with their own context. Each project folder contains a `CONTEXT.md` that tells the agent:

- What the project is
- Current status and focus
- Key people involved
- Important decisions made
- Project-specific rules

### Why This Matters

When the agent sees a task tagged with `project: my-startup`, it reads `projects/my-startup/CONTEXT.md` first. This gives it the full context of that project.

### Connecting Existing Projects

If you already have project folders with docs, code, or notes, you have three options:

| Option | What It Means | Best For |
|--------|---------------|----------|
| **Move** | Copy docs into `projects/[name]/` | Full integration, everything in one place |
| **Reference** | Create CONTEXT.md that links to external location | Light integration, keep existing structure |
| **Symlink** | Create symbolic link to external folder | Direct access, files stay in original location |

### Ask About Projects

```
Question: "When we set up your projects, do you have existing project folders you want to connect?"
Options:
  - "Yes, I have existing folders"
  - "No, starting fresh"
  - "Some of both"
```

This sets up what to ask in Stage 2.

---

## Claude Code vs Clawdbot Note

If platform is **Claude Code**, add:

```
Note: Since you're using Claude Code (not Clawdbot), heartbeats won't run automatically. Instead:

- **Heartbeat** → You say "heartbeat" or "/heartbeat"
- **Morning review** → You say "morning review" or "/morning-review"
- **Evening review** → You say "evening review" or "/evening-review"

We'll set up slash commands to make this easy. The same system works - you just trigger it manually instead of it running on a schedule.
```

---

## Summary Check

Before proceeding, confirm understanding:

```
Quick summary:
1. **Heartbeat** - Regular check-ins (every X minutes or manual)
2. **Tasks** - Shared work: you + agent, three assignment types
3. **Projects** - Deep context folders for bodies of work

Ready to start configuring?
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

Proceed to **Stage 2: Core Identity Q&A**
