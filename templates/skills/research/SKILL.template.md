---
name: research
description: Systematic protocol for conducting research to support tasks. Use when user asks to research a topic or task requires information gathering.
---

# Research Skill

> Systematic protocol for conducting research to support tasks. Gather, synthesize, and present information efficiently.

## Trigger

- Task requires research component
- User asks "research X" or "find out about Y"
- Prep work for meetings or decisions
- Autonomous exploration during nighttime

## Entry Point Checklist

1. **Define Research Scope**
   - What question are we answering?
   - What decisions will this inform?
   - How deep should we go?

2. **Gather Information**
   - Web search for current info
   - Read relevant docs/files
   - Check existing knowledge base

3. **Synthesize Findings**
   - Summarize key points
   - Note sources
   - Identify gaps

4. **Output Research Notes**
   - Save to appropriate location
   - Present to user or link to task

---

## Research Decision: When to Research vs Ask

```
BEFORE starting research:

  IF user_already_knows_answer:
    ASK_USER() instead of researching
    
  IF answer is in workspace files:
    SEARCH_FILES() first
    
  IF question requires human judgment:
    ASK_USER() for their preference
    
  IF factual question needing current data:
    DO_RESEARCH()
    
  IF understanding domain/context:
    DO_RESEARCH()
```

**Research IS appropriate for:**
- Facts, statistics, current events
- How-to information
- Competitor/market analysis
- Technical documentation
- Background on people/companies
- Historical context

**Research is NOT appropriate for:**
- User's personal preferences
- Decisions requiring judgment
- Internal company knowledge
- Things already in workspace files

---

## Research Protocol

### Phase 1: Scope Definition

Before searching, clarify:
```
Research Question: [Specific question to answer]
Purpose: [What decision/task this supports]
Depth: [Quick check | Standard | Deep dive]
Time Budget: [X minutes]
```

### Phase 2: Information Gathering

**Web Search:**
```bash
# Use web_search tool
web_search "[query]" --count 10
```

**Search strategies:**
- Start broad, then narrow
- Use specific terms for specific answers
- Include dates for current information
- Try multiple phrasings

**Document Reading:**
```bash
# Fetch and read web pages
web_fetch "[url]" --extractMode markdown
```

**File Search:**
```bash
# Search workspace for existing knowledge
grep -r "[term]" [relevant_folder]
```

### Phase 3: Synthesis

As you gather information:
- Note the source for each fact
- Identify consensus vs conflicting info
- Flag uncertain or dated information
- Connect to user's specific context

### Phase 4: Output

Create research notes following the format below.

---

## Research Notes Format

Save to: `[project_folder]/research/[topic]-[date].md` or present inline.

```markdown
# Research: [Topic]

**Date:** [YYYY-MM-DD]
**Purpose:** [Why this research was conducted]
**Status:** [Complete | Needs more | Blocked]

## Summary

[2-3 sentence executive summary of findings]

## Key Findings

1. **[Finding 1]**
   - [Detail]
   - Source: [URL or reference]

2. **[Finding 2]**
   - [Detail]
   - Source: [URL or reference]

3. **[Finding 3]**
   - [Detail]
   - Source: [URL or reference]

## Recommendations

Based on this research:
- [Actionable recommendation 1]
- [Actionable recommendation 2]

## Open Questions

- [Question that couldn't be answered]
- [Area needing human input]

## Sources

1. [URL] - [Brief description of what was found]
2. [URL] - [Brief description]
```

---

## Research Depth Levels

### Quick Check (5-10 min)
- Answer a simple factual question
- Verify a single claim
- Get a current price/status/date

**Output:** Inline answer with source

### Standard Research (15-30 min)
- Understand a topic for a task
- Prepare for a meeting
- Compare 2-3 options

**Output:** Research notes document

### Deep Dive (1+ hours)
- Comprehensive market analysis
- Technical deep-dive
- Multi-faceted exploration

**Output:** Detailed research document with sections

---

## When to Stop Researching

```
STOP when:
  - Question is sufficiently answered
  - Time budget exhausted
  - Same information repeating
  - Blocking issue requiring human input
  - Good enough for the decision at hand
  
DON'T stop because:
  - First result seems okay (verify)
  - You found one source (find corroboration)
```

---

## Research Categories

### Competitive Research
- Who are the competitors?
- What are they doing?
- Market positioning

### Technical Research
- How does X work?
- Best practices
- Implementation approaches

### People Research
- Background on meeting attendees
- Potential partners/investors
- Key decision makers

### Market Research
- Industry trends
- Pricing information
- Market size/opportunity

### How-To Research
- Step-by-step processes
- Tool usage
- Problem solving

---

## Handling Uncertainty

When information is:

**Conflicting:** Note both perspectives and sources
```
Note: Sources disagree on this. [Source A] says X, while [Source B] says Y.
```

**Dated:** Flag the age of information
```
Note: This information is from [date]. Current status may differ.
```

**Unverifiable:** Mark as uncertain
```
Note: Could not independently verify. Single source.
```

**Missing:** Acknowledge gaps
```
Note: Could not find information on [specific aspect].
```

---

## Integration with Tasks

When research supports a task:

```yaml
# In the task file
---
title: Decide on email provider
research:
  status: complete
  doc: projects/infrastructure/research/email-providers-2025-01-28.md
  summary: "Recommend [X] based on [reasons]"
---
```

---

## Configuration

```yaml
# Research Skill Configuration

# Limits
limits:
  max_research_time: [MAX_RESEARCH_TIME]  # minutes, default: 10
  max_sources: [MAX_SOURCES]  # default: 10

# Advanced settings
advanced:
  always_web_search: [ALWAYS_WEB_SEARCH]  # default: false
```

---

## Dependencies

- `web_search` tool for searching
- `web_fetch` tool for reading pages
- File system access for saving notes
- Project folders for organizing research

## Output Locations

| Research Type | Save Location |
|---------------|---------------|
| Project-related | `projects/[project]/research/` |
| Task-related | Inline in task or linked |
| General/exploratory | `research/` or present directly |
| Recurring topics | `knowledge/[topic].md` |

---

## State

Track in research notes themselves. No separate state file needed.

---

*Research should inform action. Every research task should connect to a decision or deliverable.*
