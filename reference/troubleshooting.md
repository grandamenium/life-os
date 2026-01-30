# Troubleshooting Guide

> Common issues and solutions when setting up and running your agentic workspace.

---

## Quick Diagnosis

Run through this checklist when something isn't working:

```
[ ] Is CLAUDE.md at the workspace root?
[ ] Does AGENTS.md exist and reference other files?
[ ] Are you running Claude Code from the workspace directory?
[ ] Have you read the relevant SKILL.md for the feature?
[ ] Are required integrations (CLI tools, APIs) configured?
[ ] Is git initialized? (git status)
[ ] Do .state/ files exist?
```

---

## Issue Categories

1. [Memory & Context Issues](#memory--context-issues)
2. [Skill Execution Issues](#skill-execution-issues)
3. [Integration Issues](#integration-issues)
4. [State & Persistence Issues](#state--persistence-issues)
5. [Workflow Issues](#workflow-issues)
6. [Git Issues](#git-issues)

---

## Memory & Context Issues

### Agent doesn't remember previous sessions

**Symptoms:**
- Agent asks questions you've already answered
- No continuity between conversations
- Agent doesn't know your preferences

**Causes & Solutions:**

| Cause | Solution |
|-------|----------|
| MEMORY.md not being read | Check AGENTS.md "Every Session" section includes `Read MEMORY.md` |
| Daily logs not created | Ensure agent logs to `memory/YYYY-MM-DD.md` |
| Wrong directory | Run Claude Code from workspace root |
| CLAUDE.md missing | Create CLAUDE.md pointing to AGENTS.md |

**Debug steps:**
```
1. Check if MEMORY.md exists and has content
2. Check if memory/ folder exists with daily logs
3. Ask agent: "What do you remember about me?"
4. If blank, MEMORY.md isn't being read
```

### Agent forgets mid-conversation

**Symptoms:**
- Agent loses context during long sessions
- Repeats itself or asks same questions

**Cause:** Context window limitations

**Solutions:**
- Use `/memory-update` to persist important discoveries
- Keep sessions focused on specific tasks
- Reference files rather than pasting large content
- Use task system to track multi-step work

### Memory file getting too large

**Symptoms:**
- MEMORY.md is thousands of lines
- Agent takes long to start
- Irrelevant old info surfacing

**Solution:** Curate MEMORY.md periodically
```markdown
# Good MEMORY.md structure

## Core Preferences (always relevant)
[Permanent preferences]

## Current Projects (update monthly)
[Active project context]

## Recent Learnings (rotate weekly)
[Last 7 days of important learnings]

## Archive (reference only)
[Move old items here or delete]
```

---

## Skill Execution Issues

### Skill doesn't run when triggered

**Symptoms:**
- Agent doesn't execute skill protocol
- Generic response instead of structured workflow

**Causes & Solutions:**

| Cause | Solution |
|-------|----------|
| Skill file doesn't exist | Create `skills/[name]/SKILL.md` |
| Wrong path | Check exact path matches what AGENTS.md references |
| Agent didn't read skill | Explicitly say "Read skills/[name]/SKILL.md then execute" |
| Dependencies missing | Check skill's dependencies section |

**Debug steps:**
```
1. Verify file exists: ls skills/[name]/SKILL.md
2. Verify content: cat skills/[name]/SKILL.md | head -20
3. Try explicit: "Read the file at skills/morning-review/SKILL.md"
4. Check if agent acknowledges reading it
```

### Skill runs but produces wrong output

**Symptoms:**
- Skill executes but output doesn't match expected format
- Missing sections or wrong structure

**Solutions:**
- Check skill's "Output Format" section is clear
- Add examples to the skill file
- Explicitly reference format: "Follow the output format in the skill"

### Skill dependencies not available

**Symptoms:**
- Skill references other skills that don't exist
- Missing integrations

**Solution:** Check skill's Dependencies section, install missing pieces

---

## Integration Issues

### Email integration not working

**Symptoms:**
- "Cannot access email"
- Empty results when checking inbox

**Diagnosis:**
```bash
# Test email CLI directly
export GOG_ACCOUNT=your@email.com
gog gmail search "is:unread" --max 5

# Or with himalaya
himalaya list --folder INBOX --new
```

**Solutions:**

| Issue | Fix |
|-------|-----|
| CLI not installed | `brew install gog` or equivalent |
| Not authenticated | Run `gog auth` to set up OAuth |
| Wrong account | Check `GOG_ACCOUNT` environment variable |
| API access disabled | Enable Gmail API in Google Cloud Console |

### Calendar integration not working

**Symptoms:**
- No events returned
- "Cannot access calendar"

**Diagnosis:**
```bash
# Test calendar CLI
gog calendar events "primary" --from today --to tomorrow

# Or with icalBuddy (macOS)
icalBuddy eventsToday
```

**Solutions:**

| Issue | Fix |
|-------|-----|
| Wrong calendar ID | Use "primary" or find ID in Google Calendar settings |
| Not authenticated | Run `gog auth` |
| No events | Verify events exist in the date range |

### MCP server not connecting

**Symptoms:**
- Tool not available
- Connection errors

**Diagnosis:**
```bash
# Check MCP server can start
npx @anthropic/mcp-notion --help
```

**Solutions:**
- Verify MCP server is in Claude Code settings
- Check API keys are configured
- Restart Claude Code after config changes

---

## State & Persistence Issues

### State files missing or empty

**Symptoms:**
- Agent doesn't remember what it did
- Workflows start from scratch

**Solution:** Initialize state files
```bash
mkdir -p .state

# Create empty state files
echo '{}' > .state/heartbeat-state.json
echo '{}' > .state/evening-state.json
echo '{}' > .state/skills-state.json
echo '{}' > .state/nighttime-state.json
echo '{"tasks":[],"completed":[]}' > .state/overnight-tasks.json
```

### State file corrupted

**Symptoms:**
- JSON parse errors
- Workflows failing at state check

**Solution:**
```bash
# Check if valid JSON
cat .state/[file].json | python -m json.tool

# If invalid, reset to empty
echo '{}' > .state/[file].json
```

### State not updating

**Symptoms:**
- State files show old timestamps
- Agent thinks tasks are still pending

**Cause:** Agent not writing to state files

**Solution:**
- Check skill explicitly says to update state
- Verify agent has write permission
- Add explicit instruction: "Update .state/[file].json after completing"

---

## Workflow Issues

### Morning review incomplete

**Symptoms:**
- Missing sections (weather, email, tasks)
- Partial briefing

**Diagnosis:** Check which phase failed

| Missing Section | Likely Cause |
|-----------------|--------------|
| Weather | Weather API/tool not configured |
| Calendar | Calendar integration issue |
| Email | Email integration issue |
| Tasks | Task system not set up |

**Solution:** Configure missing integrations or simplify skill to skip unconfigured sections

### Evening review not generating proposals

**Symptoms:**
- Summary works but no overnight proposals
- "No tasks to propose"

**Causes:**
- No tasks tagged for autonomous work
- Tasks don't match criteria (internal only)
- Feature disabled in config

**Solution:**
- Add tasks with `assigned: agent-autonomous` and `tags: [nightwork]`
- Check NIGHTTIME.md for what's allowed

### Heartbeat always silent

**Symptoms:**
- Agent returns "HEARTBEAT_OK" even when there's work

**Causes:**
- Integrations not configured
- No items in inboxes
- Thresholds not met (e.g., no events within 2 hours)

**Solution:**
- Verify integrations return data when tested manually
- Check HEARTBEAT.md thresholds

---

## Git Issues

### "Not a git repository"

**Solution:**
```bash
cd your-workspace
git init
git add -A
git commit -m "Initial commit: agentic workspace setup"
```

### Uncommitted changes piling up

**Symptoms:**
- Agent mentions "uncommitted changes" in heartbeat
- Memory might be lost

**Solution:**
```bash
# Check status
git status

# Commit if needed
git add -A
git commit -m "memory: daily updates"
```

### Merge conflicts in memory files

**Symptoms:**
- Git shows conflicts in MEMORY.md or daily logs

**Solution:**
```bash
# See conflicts
git diff

# Usually: accept both changes
# Memory files are additive

# Resolve and commit
git add MEMORY.md
git commit -m "fix: resolve memory merge conflict"
```

---

## Environment Issues

### Wrong working directory

**Symptoms:**
- Agent can't find files
- "File not found" errors

**Solution:**
```bash
# Check current directory
pwd

# Should be your workspace root
# Navigate there before starting Claude Code
cd ~/your-workspace
```

### Permission denied

**Symptoms:**
- Can't write to files
- Can't execute scripts

**Solution:**
```bash
# Check permissions
ls -la

# Fix if needed
chmod 644 *.md
chmod 755 tasks/_meta/*.sh
```

### CLI tool not found

**Symptoms:**
- "Command not found: gog"
- Integration scripts fail

**Solution:**
```bash
# Check if tool is installed
which gog

# Add to PATH if needed
export PATH="$PATH:/path/to/tool"

# Or install
brew install gog  # or appropriate method
```

---

## Debug Mode

When all else fails, try explicit debugging:

### Ask Agent to Explain

```
"Before doing anything, tell me:
1. What files are you reading at session start?
2. What do you know about me from MEMORY.md?
3. What skills do you see available?
4. What's in .state/heartbeat-state.json?"
```

### Check Each Component

```
"Let's debug step by step:
1. Read AGENTS.md and confirm you see it
2. Read SOUL.md and confirm
3. Check if skills/morning-review/SKILL.md exists
4. Check if you can access email via gog command"
```

### Verbose Skill Execution

```
"Execute morning review, but narrate every step:
- What file you're reading
- What command you're running
- What result you got
- Why you're moving to next step"
```

---

## Getting Help

If you can't resolve an issue:

1. **Check the guides** - Relevant section in `guide/` folder
2. **Check the reference** - Technical details in `reference/` folder
3. **Check skill files** - Dependencies and requirements
4. **Ask in community** - Post in Skool with:
   - What you expected
   - What happened
   - Error messages
   - Relevant config

---

## Prevention Checklist

Avoid issues by verifying setup:

```
[ ] All template placeholders replaced
[ ] CLAUDE.md points to AGENTS.md
[ ] Git repository initialized
[ ] .state/ folder exists with empty JSON files
[ ] Required CLI tools installed and authenticated
[ ] Skills folder has SKILL.md for each skill
[ ] Memory folder exists
[ ] Tested each integration manually before relying on it
```

---

*When in doubt, simplify. Start with minimal setup, verify it works, then add complexity gradually.*
