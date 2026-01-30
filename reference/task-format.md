# Task Format Reference

Complete specification for task files in your agentic workspace.

---

## File Location

```
workspace/
└── tasks/
    ├── _inbox/              # Quick captures, unsorted
    │   └── *.md             # Minimal format OK
    ├── [domain]/            # Organized by domain
    │   ├── task-name.md     # Full YAML format
    │   └── archive/         # Completed tasks
    └── _meta/               # Task system docs
```

---

## YAML Frontmatter Structure

Every task file outside `_inbox/` should have complete YAML frontmatter:

```yaml
---
title: "Clear, actionable task title"
status: pending          # pending | in_progress | blocked | done
priority: 3              # 1 (highest) to 5 (lowest)
assigned: user           # user | agent-support | agent-autonomous
domain: work             # work | personal | business | etc.
due: 2026-02-15          # Optional: YYYY-MM-DD format
project: project-name    # Optional: links to projects/[name]/
skill: skill-name        # Optional: links to skills/[name]/
tags: [research, urgent] # Optional: for filtering
created: 2026-01-28      # When task was created
updated: 2026-01-28      # Last modification date
blocked_by: other-task   # Optional: what's blocking this
---
```

### Field Definitions

| Field | Required | Values | Description |
|-------|----------|--------|-------------|
| `title` | Yes | String | Clear, actionable description |
| `status` | Yes | `pending`, `in_progress`, `blocked`, `done` | Current state |
| `priority` | Yes | 1-5 | 1 = critical, 5 = someday |
| `assigned` | Yes | `user`, `agent-support`, `agent-autonomous` | Who handles this |
| `domain` | Yes | String | Task category (work, personal, etc.) |
| `due` | No | YYYY-MM-DD | Deadline if applicable |
| `project` | No | String | Related project folder name |
| `skill` | No | String | Skill to use for execution |
| `tags` | No | Array | Additional labels for filtering |
| `created` | Yes | YYYY-MM-DD | Creation date |
| `updated` | Yes | YYYY-MM-DD | Last update date |
| `blocked_by` | No | String | Task or reason blocking progress |

---

## Task Sections

After the YAML frontmatter, include these sections:

### Description

What needs to be done and why.

```markdown
## Description

[Clear explanation of the task. Include:
- What outcome you want
- Why it matters
- Any relevant background]
```

### Acceptance Criteria

How do we know it's done?

```markdown
## Acceptance Criteria

- [ ] First measurable outcome
- [ ] Second measurable outcome
- [ ] Final verification step
```

### Context

Additional information the agent needs.

```markdown
## Context

**Related files:**
- `path/to/relevant/file.md`
- `projects/[project]/`

**Previous attempts:**
- What was tried before
- Why it didn't work

**Constraints:**
- Any limitations or requirements
- Budget, time, or resource limits
```

### Progress Log

Running log of work done.

```markdown
## Progress Log

### [DATE]
- What was accomplished
- Decisions made
- Next steps identified

### [EARLIER_DATE]
- Previous work entries
```

---

## Three-Stage Task Classification

Tasks are classified by who handles them and how:

### 1. User Tasks (`assigned: user`)

**Definition:** Tasks the user must do themselves. Agent prepares context, reminds, and follows up.

**Agent's Role:**
- Prepare materials before user needs them
- Send reminders at appropriate times
- Have context ready when user starts
- Follow up after completion

**Examples:**
- Attend meeting (agent preps agenda, takes notes after)
- Make phone call (agent preps talking points, logs outcome)
- Review and approve document (agent drafts, user finalizes)
- Record video (agent preps script, handles post-production)
- Make final business decision (agent provides options + analysis)

**Trigger Phrases:**
- "I need to..."
- "Remind me to..."
- "I have to personally..."

### 2. Agent Support Tasks (`assigned: agent-support`)

**Definition:** Collaborative tasks where agent does heavy lifting, user provides input or approval at key points.

**Agent's Role:**
- Do research, drafting, and preparation
- Present options or drafts for user review
- Execute based on user feedback
- Handle follow-up autonomously

**Examples:**
- Draft important email (agent writes, user approves before send)
- Research options (agent researches, user decides)
- Plan trip (agent plans, user confirms bookings)
- Prepare presentation (agent creates, user refines)
- Schedule meetings (agent finds times, user confirms)

**Trigger Phrases:**
- "Help me with..."
- "Draft a..."
- "Figure out options for..."
- "Prepare..."

### 3. Agent Autonomous Tasks (`assigned: agent-autonomous`)

**Definition:** Tasks the agent handles completely without user involvement. Must be reversible or low-risk.

**Agent's Role:**
- Execute start to finish
- Log what was done
- Report completion in daily summary
- Handle any issues independently

**Examples:**
- Organize files (logged, reversible)
- Process routine emails (categorize, draft responses for review)
- Update documentation (versioned in git)
- Gather daily metrics (read-only operations)
- Research background information (no external actions)
- Archive completed tasks (reversible)

**Trigger Phrases:**
- "Just handle..."
- "Take care of..."
- "Automatically..."
- Agent identifies during planning

**Hard Requirements:**
- Action must be reversible OR
- Action is read-only OR
- Explicit pre-approval exists

---

## Assignment Rules

| If the task... | Assign to | Rationale |
|----------------|-----------|-----------|
| Requires user's presence | `user` | Physical or synchronous requirement |
| Requires user's judgment | `user` | Decisions only user can make |
| Has external consequences | `agent-support` | Needs approval before action |
| Sends communication externally | `agent-support` | User reviews before send |
| Involves money/transactions | `agent-support` | Financial decisions need approval |
| Is purely internal/organizational | `agent-autonomous` | Safe to do independently |
| Is reversible and low-risk | `agent-autonomous` | Can be undone if wrong |
| Is research/information gathering | `agent-autonomous` | Read-only, no consequences |

---

## Task Flow Between Categories

Tasks can move between assignment types:

```
agent-autonomous → agent-support → user
        ↑                              |
        └──────────────────────────────┘
```

**Promotion (requires more user involvement):**
- Autonomous task hits a decision point → becomes support task
- Support task needs user presence → becomes user task

**Delegation (requires less user involvement):**
- User task is well-defined → can become support task
- Support task has clear criteria → can become autonomous task
- Completed user task has follow-ups → agent handles autonomously

### Example Flow

```
1. User captures: "Figure out health insurance options"
   → Initially: agent-support (research phase)

2. Agent researches, presents 3 options
   → User reviews, asks follow-up questions

3. User picks option, says "handle the enrollment"
   → Becomes: agent-autonomous (execute chosen option)

4. Agent encounters form requiring user's SSN
   → Promotes to: user (needs personal info)

5. User completes sensitive fields
   → Remaining steps: agent-autonomous
```

---

## Full Example Task File

```markdown
---
title: "Research competitor pricing models"
status: in_progress
priority: 2
assigned: agent-autonomous
domain: business
due: 2026-02-01
project: product-launch
skill: research
tags: [competitive-analysis, pricing]
created: 2026-01-25
updated: 2026-01-28
blocked_by: null
---

## Description

Research how our top 5 competitors price their products. We need this to inform our own pricing strategy before the February launch.

Focus on:
- Pricing tiers and what's included
- Free trial / freemium offerings
- Annual vs monthly pricing differences
- Any recent pricing changes

## Acceptance Criteria

- [ ] All 5 competitors documented
- [ ] Pricing screenshots saved to projects/product-launch/research/
- [ ] Summary table comparing all options
- [ ] Recommendations drafted for user review

## Context

**Competitors to research:**
1. CompetitorA.com
2. CompetitorB.io
3. CompetitorC.app
4. CompetitorD.com
5. CompetitorE.io

**Related files:**
- `projects/product-launch/`
- `projects/product-launch/research/market-analysis.md`

**Constraints:**
- Use only publicly available information
- Don't create accounts or sign up for trials

## Progress Log

### 2026-01-28
- Completed research on CompetitorA and CompetitorB
- Both use 3-tier pricing model
- Screenshots saved to research folder
- Next: CompetitorC, D, E

### 2026-01-25
- Task created
- Identified 5 main competitors from market analysis
```

---

## Quick Reference

### Status Values
- `pending` - Not started
- `in_progress` - Currently being worked on
- `blocked` - Waiting on something
- `done` - Completed

### Priority Scale
- **1** - Critical / Today
- **2** - High / This Week
- **3** - Medium / This Month
- **4** - Low / When Possible
- **5** - Someday / Backlog

### Assignment Types
- `user` - User does it, agent supports
- `agent-support` - Agent does it, user approves
- `agent-autonomous` - Agent handles completely

---

## Inbox vs Organized Tasks

### Inbox Tasks (`tasks/_inbox/`)

Quick captures - minimal format OK:

```markdown
Call dentist to reschedule

---

Research best practices for newsletter growth
```

### Triaged Tasks (`tasks/[domain]/`)

Full format required after triage:
- YAML frontmatter with all required fields
- Description section
- Acceptance criteria
- Appropriate assignment type

### Triage Process

When moving from inbox to organized:
1. Add complete YAML frontmatter
2. Determine assignment type
3. Add acceptance criteria
4. Move to appropriate domain folder
5. Delete from inbox
