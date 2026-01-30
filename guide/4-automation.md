# 4. Automation: Heartbeats, Modes, and Reviews

## The Heartbeat

The heartbeat is the engine that makes everything work. It's a scheduled check-in that runs throughout the day.

### What Happens

Every 30 minutes (or your chosen interval):

1. **Safety check** — Commit any uncommitted changes
2. **Time check** — What mode should we be in?
3. **If nighttime** — Skip to autonomous work, don't surface
4. **If morning review time** — Run full briefing
5. **If evening review time** — Run summary
6. **Otherwise** — Quick scan, draft responses, progress tasks

### The Sequence

```
Check git status → commit if needed
↓
Check current time
↓
Route to appropriate mode:
  - Nighttime → work quietly
  - Morning → full briefing
  - Evening → summary + handoff
  - Regular → scan + draft + surface
```

### Silent Heartbeats

Most heartbeats produce nothing. That's good.

If there's nothing urgent, nothing new needing response, no tasks to surface — the heartbeat returns silently. You only hear from your AI when there's actually something to tell you.

---

## Morning Review

The morning review is your daily briefing. Runs once when you wake up.

### What It Covers

- **Weather** — Current conditions, high/low
- **Calendar** — What's scheduled today
- **Email** — Unread processed, drafts ready
- **Messages** — Important ones surfaced with drafts
- **Tasks** — Surfaced by time block
- **Overnight summary** — What AI did while you slept

### The Output

You wake up to something like:

```
☀️ Morning Briefing - Tuesday, Jan 28

🌤️ Weather: 45°F, cloudy

📅 Calendar:
- 10:00 AM - Call with [colleague]
- 2:00 PM - Gym (protected)

📧 Email: 12 processed
- 8 archived
- 2 converted to tasks
- 2 need your reply (drafts ready)

📋 Tasks by Block:
- 10:30-12:00 Deep Work: Review dashboard, prep for [colleague] call
- 4:00-6:00 Buffer: Dentist appointment, errands

⚡ Quick approvals needed:
1. Send reply to [contact] about deadline
2. Add meeting with investor to calendar
```

---

## Evening Review

The evening review closes out the day. Runs before you sleep.

### What It Covers

- **Day summary** — What got accomplished
- **What didn't happen** — And why
- **Memory update** — Important things logged
- **Overnight proposals** — Tasks agent can do while you sleep

### The Approval Flow

Agent proposes overnight work:
```
🌙 Overnight task proposals:
1. Research competitor pricing
2. Draft blog post outline
3. Organize project files

Reply with numbers to approve, or "all" / "none"
```

You approve what you want. Agent works on those overnight.

---

## Time Blocks

Your schedule is divided into blocks. Each block has a type:

**Protected** — Never schedule over
- Gym, meals, family time
- Agent knows not to suggest meetings here

**Recurring** — Same activity daily
- Email time, social media time
- Agent surfaces relevant tasks

**Schedulable** — Available for work
- Deep work, meetings, buffer time
- Tasks get assigned here

### How It Works

During morning review, tasks get mapped to blocks:
- Deep work block → substantial tasks
- Buffer block → quick tasks, errands
- Content block → creative tasks

Agent respects capacity — doesn't overload blocks.

---

## Autonomy Boundaries

What your AI can do without asking:

**Do autonomously:**
- Research, read, analyze
- Draft (not send)
- Organize files
- Update tasks and memory
- Git commits to branches
- Create PRs (not merge)

**Ask first:**
- Send emails or messages
- Add calendar events
- Delete files
- Merge PRs or deploy code
- Push to main/production
- Any external action

This is configurable. Start tight, expand as you trust the system.

---

## Overnight Coding

One of the most powerful overnight capabilities: your AI can write code while you sleep.

**The workflow:**

1. Evening review surfaces coding tasks
2. You approve which ones agent can work on
3. Overnight, agent:
   - Creates a new branch
   - Writes code, runs tests
   - Opens a PR with clear description
   - Does NOT push to main or merge
4. Morning review shows PRs ready for your review
5. You review, request changes, or merge

**Why this works:**

- All work is on branches (isolated, reversible)
- PRs require your explicit merge
- You review code fresh in the morning
- Agent can do the tedious work, you make the decisions

**What agent can do:**
- Create branches
- Write and modify code
- Run tests locally
- Open PRs with descriptions
- Respond to your review comments

**What requires you:**
- Merging to main
- Deploying to production
- Architectural decisions
- Anything touching live systems

---

## State Tracking

The system tracks operational state in `.state/` files:

- When was the last heartbeat?
- What emails have been processed?
- What tasks are in progress?
- What's approved for overnight?

This prevents reprocessing and enables continuity.

---

## Configuration

Heartbeat frequency and timing are configured in Clawdbot's config (`~/.clawdbot/clawdbot.json`), not in your workspace files.

Your workspace defines WHAT happens during heartbeats (HEARTBEAT.md).
Clawdbot's config defines WHEN heartbeats run.

To change frequency: `clawdbot config` or edit the config file.

---

You now understand the core concepts. Ready to set up your workspace?

Go to [SETUP.md](../SETUP.md) and copy the prompt into Clawdbot.
