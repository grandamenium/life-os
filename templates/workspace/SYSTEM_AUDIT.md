# System Audit

<!--
USAGE GUIDE:
This file provides a comprehensive view of your workspace system state.
Run through this audit periodically (weekly recommended) to ensure system health.
Update status fields after each check.
-->

Comprehensive view of the workspace system state.

## Quick Status

| Component | Status | Last Updated |
|-----------|--------|--------------|
| Core Files | [OK/NEEDS ATTENTION] | [DATE] |
| Skills | [X] active | [DATE] |
| Integrations | [Y] connected | [DATE] |
| State Files | [OK/NEEDS ATTENTION] | [DATE] |

---

## System Architecture

```mermaid
graph TB
    subgraph "Entry Points"
        AGENTS[AGENTS.md<br/>Main Entry]
        SOUL[SOUL.md<br/>Agent Identity]
        USER[USER.md<br/>User Context]
    end

    subgraph "Operational Files"
        SCHEDULE[SCHEDULE.md]
        HEARTBEAT[HEARTBEAT.md]
        NIGHTTIME[NIGHTTIME.md]
        SECURITY[SECURITY.md]
    end

    subgraph "Memory System"
        MEMORY[MEMORY.md<br/>Long-term]
        DAILY[memory/YYYY-MM-DD.md<br/>Daily Logs]
        STATE[.state/*.json<br/>State Files]
    end

    subgraph "Task System"
        INBOX[tasks/_inbox/]
        DOMAINS[tasks/[DOMAINS]/]
        META[tasks/_meta/]
    end

    subgraph "Skills"
        SKILLS[skills/*/SKILL.md]
        TOOLS[TOOLS.md]
    end

    AGENTS --> SOUL
    AGENTS --> USER
    AGENTS --> SCHEDULE
    AGENTS --> HEARTBEAT
    AGENTS --> NIGHTTIME
    AGENTS --> SECURITY
    AGENTS --> MEMORY
    AGENTS --> SKILLS
    HEARTBEAT --> INBOX
    HEARTBEAT --> STATE
    SKILLS --> TOOLS
```

---

## File Inventory

### Core Workspace Files

| File | Status | Last Verified | Notes |
|------|--------|---------------|-------|
| `AGENTS.md` | [OK/MISSING/OUTDATED] | [DATE] | Main entry point |
| `SOUL.md` | [OK/MISSING/OUTDATED] | [DATE] | Agent identity |
| `USER.md` | [OK/MISSING/OUTDATED] | [DATE] | User context |
| `MEMORY.md` | [OK/MISSING/OUTDATED] | [DATE] | Long-term memory |
| `SCHEDULE.md` | [OK/MISSING/OUTDATED] | [DATE] | Time blocks |
| `HEARTBEAT.md` | [OK/MISSING/OUTDATED] | [DATE] | Heartbeat protocol |
| `NIGHTTIME.md` | [OK/MISSING/OUTDATED] | [DATE] | Night mode rules |
| `SECURITY.md` | [OK/MISSING/OUTDATED] | [DATE] | Security guardrails |
| `TOOLS.md` | [OK/MISSING/OUTDATED] | [DATE] | Available tools |

### State Files (.state/)

| File | Status | Last Modified | Notes |
|------|--------|---------------|-------|
| `heartbeat-state.json` | [OK/CORRUPT/MISSING] | [DATE] | |
| `skills-state.json` | [OK/CORRUPT/MISSING] | [DATE] | |
| `tasks-in-progress.json` | [OK/CORRUPT/MISSING] | [DATE] | |
| `delegation-state.json` | [OK/CORRUPT/MISSING] | [DATE] | |
| `evening-state.json` | [OK/CORRUPT/MISSING] | [DATE] | |
| `nighttime-state.json` | [OK/CORRUPT/MISSING] | [DATE] | |

---

## Active Skills

| Skill | Status | Last Used | Notes |
|-------|--------|-----------|-------|
| `email` | [Enabled/Disabled] | [DATE] | |
| `calendar` | [Enabled/Disabled] | [DATE] | |
| `morning-review` | [Enabled/Disabled] | [DATE] | |
| `evening-review` | [Enabled/Disabled] | [DATE] | |
| `brand-voice` | [Enabled/Disabled] | [DATE] | |
| [SKILL_NAME] | [Enabled/Disabled] | [DATE] | |

<!--
ADD MORE SKILLS AS YOU CREATE THEM
-->

---

## Integration Status

| Integration | Tool/Method | Connected | Last Tested | Notes |
|-------------|-------------|-----------|-------------|-------|
| Email (Gmail) | MCP/API | [Yes/No/Partial] | [DATE] | |
| Calendar | MCP/API | [Yes/No/Partial] | [DATE] | |
| Notion | MCP | [Yes/No/Partial] | [DATE] | |
| Messaging | [TOOL] | [Yes/No/Partial] | [DATE] | |
| [INTEGRATION] | [TOOL] | [Yes/No/Partial] | [DATE] | |

<!--
ADD MORE INTEGRATIONS AS YOU CONNECT THEM
See TOOLS.md for detailed setup status
-->

---

## Validation Checklist

Run through this checklist periodically to ensure system health:

### File System Health
- [ ] All core files exist and are valid markdown
- [ ] State files are valid JSON (run `jq . .state/*.json`)
- [ ] Memory directory has recent daily logs
- [ ] No orphaned files in unexpected locations

### Git Health
- [ ] Git is tracking changes (`git status`)
- [ ] No uncommitted changes older than 24h
- [ ] Remote is configured and reachable
- [ ] Recent commits exist (within last week)

### Integration Health
- [ ] Each integration responds to test commands
- [ ] API keys/tokens are not expired
- [ ] MCP servers start without errors
- [ ] No authentication failures in logs

### Operational Health
- [ ] Heartbeat can run without errors
- [ ] Morning review completes successfully
- [ ] Evening review completes successfully
- [ ] Task inbox is processed (not overflowing)

### Security Health
- [ ] No sensitive data in committed files
- [ ] API keys stored securely (not in plaintext)
- [ ] SECURITY.md guidelines are current
- [ ] No unauthorized access patterns in logs

---

## Known Issues

| Issue | Severity | Workaround | Status | Logged |
|-------|----------|------------|--------|--------|
| [ISSUE_DESCRIPTION] | [Low/Medium/High/Critical] | [WORKAROUND_IF_ANY] | [Open/In Progress/Resolved] | [DATE] |

<!--
EXAMPLES:
| Gmail rate limiting during bulk processing | Medium | Batch in smaller groups | Open | 2026-01-15 |
| Notion sync occasionally misses updates | Low | Manual refresh | In Progress | 2026-01-10 |
-->

---

## Improvement Opportunities

Things to consider improving or adding:

### Short-term (This Week)
- [ ] [IMPROVEMENT_1]
- [ ] [IMPROVEMENT_2]

### Medium-term (This Month)
- [ ] [IMPROVEMENT_3]
- [ ] [IMPROVEMENT_4]

### Long-term (Future)
- [ ] [IMPROVEMENT_5]
- [ ] [IMPROVEMENT_6]

<!--
EXAMPLE IMPROVEMENTS:
- Add automated daily backup script
- Create skill for [NEW_CAPABILITY]
- Improve heartbeat to check [NEW_SOURCE]
- Document [UNDOCUMENTED_PROCESS]
-->

---

## Audit Commands

Quick commands to check system state:

```bash
# Check all core files exist
ls -la AGENTS.md SOUL.md USER.md MEMORY.md SCHEDULE.md HEARTBEAT.md NIGHTTIME.md SECURITY.md

# Validate state files are valid JSON
for f in .state/*.json; do echo "Checking $f..."; jq . "$f" > /dev/null && echo "OK" || echo "INVALID"; done

# Check git status
git status --short

# Count pending tasks
find tasks -name "*.md" -path "*/pending/*" 2>/dev/null | wc -l

# List recent memory logs
ls -la memory/ | tail -10

# Check skill status
ls skills/*/SKILL.md 2>/dev/null
```

---

## Audit History

| Date | Auditor | Overall Status | Notes |
|------|---------|----------------|-------|
| [DATE] | [USER/AGENT] | [Healthy/Needs Attention/Critical] | [NOTES] |

<!--
Keep a rolling history of audits (last 10 or so)
-->

---

*Last audit: [DATE]*
*Auditor: [USER/AGENT]*
*Next scheduled: [DATE]*
