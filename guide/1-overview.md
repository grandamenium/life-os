# 1. Overview: What You're Building

## The Problem

Most people use AI like a vending machine — ask, get answer, close chat.

That means:
- Explaining context from scratch every time
- Nothing proactive — you drive every interaction
- No continuity between sessions
- AI doesn't know your schedule, preferences, or goals

## The Solution

An **agentic workspace** — a folder that gives your AI everything it needs to be useful.

Your AI reads this folder and immediately knows:
- Who you are and what you're working on
- What happened yesterday
- What tasks need attention
- How to do specific things (email, calendar, research)
- When you're available and when not to bother you

## What Changes

**Before:**
- You check email 50 times a day
- You explain your startup to AI every session
- AI can't help unless you ask
- Sessions start from zero

**After:**
- AI checks email every 30 minutes, drafts responses
- AI knows your startup, your team, your priorities
- AI surfaces what needs attention, works on tasks autonomously
- Sessions start with full context

## The Components

Your workspace has six core pieces:

**Identity** — Who your AI is, who you are
- `SOUL.md` — AI personality and principles
- `USER.md` — Your background, style, goals

**Memory** — What happened, what's learned
- `MEMORY.md` — Long-term curated knowledge
- `memory/` folder — Daily logs

**Tasks** — What needs to be done
- `tasks/` folder — Organized by domain
- Each task has priority, assignment, status

**Skills** — How to do specific things
- `skills/` folder — Protocols for email, research, etc.
- Each skill has step-by-step instructions

**Schedule** — When things happen
- `SCHEDULE.md` — Your time blocks
- Protected times, work periods

**Automation** — Regular check-ins
- `HEARTBEAT.md` — What to check and when
- Morning review, evening review

## The Philosophy

**Files are the interface.** Everything your AI knows lives in markdown. No database, no magic. Edit a file to change behavior.

**Drafts, not sends.** Your AI prepares things. You approve them. Nothing goes out without your OK.

**Time-aware behavior.** Different behavior during the day (interactive) vs night (autonomous).

**Progressive trust.** Start tight. Expand autonomy as you see it working.

---

Next: [2-how-it-works.md](2-how-it-works.md) — The daily flow
