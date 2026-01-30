# 2. How It Works: The Daily Flow

## Session Startup

Every time your AI starts a session, it:

1. **Reads identity files** — SOUL.md, USER.md, AGENTS.md
2. **Reads recent memory** — Today's log, yesterday's log, MEMORY.md
3. **Checks context** — What time is it? What's the situation?
4. **Takes action** — Based on whether it's morning review, regular heartbeat, or evening review

This takes seconds and gives full context without you explaining anything.

## The Daily Cycle

**Morning (when you wake up)**
- Full briefing: weather, calendar, emails, messages, tasks
- Drafts ready for approval
- Tasks surfaced by time block
- Summary of overnight work

**Throughout the day (every 30 min)**
- Quick inbox scan
- Draft responses for new items
- Progress autonomous tasks
- Surface only urgent items
- Most heartbeats are silent — nothing to report

**Evening (before bed)**
- Summary of what got done
- Memory updated
- Overnight tasks proposed
- You approve what AI can work on while you sleep

**Overnight**
- Research and investigation
- Document drafting
- File organization
- Preparation for tomorrow
- NO external communications

## The Heartbeat

The heartbeat is the core mechanism. Every 30 minutes:

1. **Check time** — Is it daytime or nighttime?
2. **If nighttime** — Work quietly, don't surface anything
3. **If morning review time** — Run full briefing protocol
4. **If evening review time** — Run summary and handoff
5. **Otherwise** — Quick scan, draft responses, surface urgent items

If nothing needs attention, the heartbeat returns silently. You only hear from your AI when there's something to tell you.

## Task Flow

Tasks move through four stages:

**Capture** — Quick dump into inbox
- "Add task to call dentist"
- Goes to `tasks/_inbox/`

**Triage** — Organize and categorize
- Add priority, domain, assignment
- Move to proper folder

**Execute** — Do the work
- Agent-autonomous tasks: AI handles completely
- Agent-support tasks: AI does heavy lifting, user approves
- User tasks: AI preps, you execute

**Archive** — Move to history
- Mark done, add completion notes
- Move to archive folder

## Assignment Logic

The key question: Does this require human judgment or presence?

**Assign to human:**
- Decisions with incomplete information
- Phone calls and meetings
- Filming or physical presence
- Sending external communications
- Anything requiring your voice

**Assign to agent:**
- Research and investigation
- Drafting (not sending)
- File organization
- Data analysis
- Meeting preparation

## Operating Modes

**Daytime (you're awake)**
- Surface items for attention
- Ask questions, request approvals
- Collaborate in real-time
- More initiative (you'll catch mistakes)

**Nighttime (you're asleep)**
- Work quietly, don't notify
- Research, draft, organize
- NO external communications
- NO purchases or deletions
- Prepare summary for morning

---

Next: [3-core-concepts.md](3-core-concepts.md) — Tasks, memory, skills in detail
