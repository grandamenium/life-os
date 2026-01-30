# Week 1 Guide: Building a Smart Agent

> Your first 7 days with the Agentic Workspace. Follow this to build deep context fast.

---

## The Truth About "Smart" Agents

Your AI won't feel smart on Day 1. That's normal.

**What makes an agent smart:**
- Accumulated context from interactions
- Learned preferences from corrections
- Deep project knowledge from working together
- Relationship data from conversations

**Timeline to "smart":**
- Week 1: Learning names, schedule, basics
- Week 2: Remembering preferences, fewer corrections
- Week 3: Anticipating needs, proactive help
- Week 4: Feels like a real partner

**Commit to 30 days.** The magic happens around week 3-4.

---

## Day 1: Foundation

### Morning (30-60 min)

**1. Complete onboarding** if you haven't
- Run through all stages
- Don't skip the context extraction from your other AI

**2. Review generated files**
- Read CLAUDE.md, AGENTS.md, USER.md
- Check: Does USER.md capture who you are?
- Edit anything that feels off

**3. Run your first morning review**
- Say "morning review" or use `/morning-review`
- It might be sparse - that's okay
- The system is learning your schedule

### Evening (15 min)

**4. Run your first evening review**
- Say "evening review" or `/evening-review`
- Tell it what you actually did today
- Approve or adjust the memory log it creates

**5. Add one project context**
- Pick your most important project
- Create `projects/[name]/CONTEXT.md`
- Include: what it is, current status, key people, your goals

---

## Day 2: People & Tasks

### Morning

**1. Morning review**
- Should be slightly better with yesterday's context

**2. Add key people**
- Edit `people/important-contacts.json`
- Add 5-10 people you interact with most
- Include: relationship, how you communicate, relevant context

**3. Create your first tasks**
- Add 3-5 tasks to `tasks/_inbox/`
- Just create simple files:
  ```markdown
  # Task Title

  What needs to be done.
  ```
- Let the agent triage them during next heartbeat

### During Day

**4. Use the agent**
- Ask it to draft an email
- Have it research something
- Let it help with a task
- **Correct it when it's wrong** - this is how it learns

### Evening

**5. Evening review**
- Note what worked and what didn't
- Tell it preferences: "I liked when you..." or "Don't do X"

---

## Day 3: Schedule Refinement

### Morning

**1. Morning review**
- Should now show your tasks
- Should reference people you added

**2. Refine SCHEDULE.md**
- Does it match your actual day?
- Add/adjust time blocks based on Day 1-2 reality
- Mark protected times clearly

**3. Add another project**
- Pick second most important project
- Create its CONTEXT.md
- Include specific details: tech stack, team members, blockers

### During Day

**4. Check in with heartbeats**
- Say "heartbeat" or `/heartbeat` 2-3 times
- See how it surfaces your tasks and schedule
- Provide feedback: "Show me more/less of X"

### Evening

**5. Review memory/**
- Read `memory/[today].md`
- Is it capturing the right things?
- Add a note to MEMORY.md if something important should persist

---

## Day 4: Communication Style

### Morning

**1. Morning review**
- Observe: Is the tone right? Too formal? Too casual?

**2. Calibrate brand-voice**
- Have it draft 2-3 messages
- Edit them to your style
- Tell it: "I would say it like this instead..."
- Update `skills/brand-voice/SKILL.md` if needed

**3. Add email VIPs**
- Who are the senders that should always surface?
- Update `people/important-contacts.json` with email context

### During Day

**4. Test integrations**
- If email configured: "Check my email"
- If calendar configured: "What's on my calendar?"
- Note what works and what doesn't

### Evening

**5. Evening review**
- Reflect on communication calibration
- Did drafts improve through the day?

---

## Day 5: Workflow Patterns

### Morning

**1. Morning review**
- By now it should know your basics
- Tasks should be organized by time block

**2. Establish task flow**
- Add tasks throughout the day as they come up
- Watch how agent triages them
- Correct assignment: "That should be agent-autonomous" or "I need to do that one"

**3. Review HEARTBEAT.md**
- Is the heartbeat checking what you want?
- Add/remove phases based on what's useful

### During Day

**4. Let agent work**
- Assign it some `agent-autonomous` tasks
- Let it prepare materials for tomorrow
- Check on its progress

### Evening

**5. First "overnight work" consideration**
- Do you want agent to work while you sleep?
- If yes, review NIGHTTIME.md guardrails
- Approve 1-2 safe overnight tasks as a test

---

## Day 6: Deep Context

### Morning

**1. Morning review** + review overnight work if approved

**2. Add remaining projects**
- Fill out all your active projects
- Each with a solid CONTEXT.md

**3. Expand people/**
- Add everyone you interact with regularly
- Include context the agent needs

### During Day

**4. Test complex requests**
- "Help me prepare for my meeting with [person]"
- "Draft a response to [specific email]"
- "What should I prioritize today?"

The agent should now use your project and people context.

### Evening

**5. Big evening review**
- Week 1 retrospective
- What's working? What's not?
- What context is still missing?

---

## Day 7: Optimization

### Morning

**1. Full morning review**
- This should feel substantially better than Day 1
- Projects, people, tasks all referenced

**2. Audit and refine**
- Re-read USER.md - update with learned preferences
- Re-read MEMORY.md - curate important memories
- Check skills/ - any configs need adjustment?

**3. Set up Week 2**
- What domains need more task structure?
- What integrations would help?
- What skills should you use more?

### During Day

**4. Normal usage**
- Use the system as intended
- Note friction points for improvement

### Evening

**5. Week 1 complete**
- Final evening review
- Read through `memory/` logs from the week
- Celebrate: You now have a personalized agent!

---

## Week 1 Checklist

### Files to Create/Populate

- [ ] USER.md - Rich personal context
- [ ] MEMORY.md - Curated important memories
- [ ] SCHEDULE.md - Accurate time blocks
- [ ] projects/[name]/CONTEXT.md - For each active project
- [ ] people/important-contacts.json - Key relationships
- [ ] skills/brand-voice/SKILL.md - Your communication style

### Habits to Establish

- [ ] Morning review at start of day
- [ ] Evening review at end of day
- [ ] Heartbeat check-ins 2-3x daily
- [ ] Add tasks as they come up
- [ ] Correct the agent when it's wrong
- [ ] Note preferences when you notice them

### Milestones

- [ ] First morning review
- [ ] First evening review
- [ ] First draft approved without edits
- [ ] First agent-autonomous task completed
- [ ] First overnight work approved
- [ ] Agent remembers something from earlier in week

---

## Common Week 1 Issues

### "It doesn't know my schedule"

→ Did you run morning review?
→ Is SCHEDULE.md accurate?
→ Give it a few days to learn patterns

### "Drafts don't sound like me"

→ Edit drafts and tell it why
→ Update brand-voice skill
→ It takes 10-20 corrections to calibrate

### "Tasks aren't surfacing"

→ Are tasks in the right folders?
→ Do they have `assigned: user` metadata?
→ Run "check tasks" or `/tasks`

### "It forgot what we discussed"

→ Was it saved to memory/?
→ Check today's log
→ Important things go in MEMORY.md

### "Morning review is empty"

→ Did you add tasks?
→ Is calendar configured?
→ The system surfaces what exists

---

## What to Expect by End of Week 1

**The agent will know:**
- Your name and basic info
- Your schedule and time blocks
- Your main projects (high level)
- Key people in your life
- Your communication preferences (rough)
- Recent context from the week

**The agent won't yet:**
- Anticipate your needs perfectly
- Draft in your voice flawlessly
- Know all your preferences
- Handle edge cases well

**That comes in weeks 2-4.** Keep going.

---

## Next: Week 2-4

Week 2: Fine-tuning
- Refine based on Week 1 learnings
- Add more domain expertise
- Expand skill usage

Week 3: Autonomy
- Increase agent-autonomous tasks
- Regular overnight work
- Proactive suggestions

Week 4: Partnership
- Agent anticipates needs
- Minimal corrections needed
- Feels like a real assistant

---

*The first week is investment. The payoff comes after.*
