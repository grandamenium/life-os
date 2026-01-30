# Stage 9: Workspace Cleanup

> Archive setup documents and prepare workspace for daily use.

**Time:** 2-5 minutes
**Creates:** `archive/` folder with setup documentation moved there
**Dependencies:** Stage 8 complete with all validations passed

---

## Purpose

Once onboarding is complete, the workspace should be **clean and focused** on daily operation. Setup documents, templates, and guides are no longer needed in the main workspace - they clutter the file tree and can confuse the agent.

This stage:
1. Creates an `archive/` folder for completed setup materials
2. Moves setup-related files there
3. Leaves only operational files in the workspace root

---

## What Gets Archived

### ARCHIVE (Move to `archive/`)

| Folder/File | Reason |
|-------------|--------|
| `onboarding/` | Setup complete, stages no longer needed |
| `templates/` | Templates have been used to create actual files |
| `guide/` | Setup guides complete, user is onboarded |
| `reference/` | Reference docs (optional - user preference) |
| `SETUP.md` | Setup instructions no longer needed |
| `START.md` | Getting started doc no longer needed |

### KEEP (Stay in Root)

| File/Folder | Purpose |
|-------------|---------|
| `CLAUDE.md` | Entry point for Claude Code |
| `AGENTS.md` | Core operating instructions |
| `SOUL.md` | Agent personality |
| `USER.md` | User context |
| `MEMORY.md` | Long-term memory |
| `SCHEDULE.md` | Daily schedule |
| `HEARTBEAT.md` | Check-in protocol |
| `NIGHTTIME.md` | Overnight operations |
| `AUTONOMY.md` | Autonomy boundaries |
| `SECURITY.md` | Safety guidelines |
| `TOOLS.md` | Integration status |
| `.claude/skills/` | Skills (Claude Code) |
| `skills/` | Skills (ClawdBot) |
| `memory/` | Daily logs |
| `tasks/` | Task system |
| `projects/` | Project contexts |
| `people/` | Contacts |
| `.state/` | Operational state |

---

## Before Archiving: User Confirmation

**Ask the user:**

```
Q9.1: "Onboarding is complete. I'd like to clean up by moving setup
documents to an archive folder. This includes:

- onboarding/ (setup stage documents)
- templates/ (file templates - already used)
- guide/ (setup guides)
- SETUP.md, START.md (getting started docs)

Optionally:
- reference/ (troubleshooting, workflows, file structures)

Should I:
1. Archive all setup docs (recommended)
2. Archive setup docs but keep reference/
3. Keep everything in place (skip cleanup)

Which would you prefer?"
```

---

## Execution

### Step 1: Create Archive Folder

```bash
mkdir -p archive
```

### Step 2: Move Setup Documents

```bash
# Core setup materials (always archive)
mv onboarding/ archive/onboarding/ 2>/dev/null || true
mv templates/ archive/templates/ 2>/dev/null || true
mv guide/ archive/guide/ 2>/dev/null || true
mv SETUP.md archive/SETUP.md 2>/dev/null || true
mv START.md archive/START.md 2>/dev/null || true

# Optional: reference docs
# mv reference/ archive/reference/ 2>/dev/null || true
```

### Step 3: Remove Deprecated Items

**For Claude Code:** If `skills/` folder exists at root (deprecated location), remove it:

```bash
PLATFORM=$(cat .state/onboarding-state.json | jq -r '.platform_specific.is_claude_code // false')

if [ "$PLATFORM" = "true" ]; then
  # Skills should be in .claude/skills/, not skills/
  if [ -d "skills" ] && [ -d ".claude/skills" ]; then
    echo "Removing deprecated skills/ folder (skills are in .claude/skills/)"
    rm -rf skills/
  fi
fi
```

### Step 4: Create Archive README

```bash
cat > archive/README.md << 'EOF'
# Archive

This folder contains setup and onboarding materials that are no longer
needed for daily operation.

## Contents

- `onboarding/` - Onboarding stage documents
- `templates/` - File templates used during setup
- `guide/` - Setup and configuration guides
- `SETUP.md` - Original setup instructions
- `START.md` - Getting started document

## When to Reference

- **Troubleshooting:** If something isn't working, check `reference/`
- **Re-running setup:** If you need to re-configure, reference `onboarding/`
- **Creating new files:** Templates are in `templates/`

## Restoring

To restore any archived item to the root:
```bash
mv archive/[item] ./
```
EOF
```

### Step 5: Update .gitignore (if needed)

Ensure archive is tracked (it should be):

```bash
# Archive should be tracked in git, so no changes needed
# The .state/ folder is already in .gitignore
```

### Step 6: Git Commit

```bash
git add -A
git commit -m "Archive setup documents - workspace ready for daily use

Moved to archive/:
- onboarding/ (setup stages)
- templates/ (file templates)
- guide/ (setup guides)
- SETUP.md, START.md

Workspace is now clean and focused on daily operation.

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

## Final Workspace Structure

After cleanup, the workspace root should contain ONLY:

```
.
├── CLAUDE.md              # Entry point
├── AGENTS.md              # Operating instructions
├── SOUL.md                # Agent personality
├── USER.md                # User context
├── MEMORY.md              # Long-term memory
├── SCHEDULE.md            # Daily schedule
├── HEARTBEAT.md           # Check-in protocol
├── NIGHTTIME.md           # Overnight operations
├── AUTONOMY.md            # Autonomy boundaries
├── SECURITY.md            # Safety guidelines
├── TOOLS.md               # Integrations
│
├── .claude/
│   └── skills/            # Skills (Claude Code only)
│
├── memory/                # Daily logs
├── tasks/                 # Task system
├── projects/              # Project contexts
├── people/                # Contacts
├── .state/                # Operational state (gitignored)
│
├── archive/               # Setup docs (for reference)
│   ├── onboarding/
│   ├── templates/
│   ├── guide/
│   ├── SETUP.md
│   ├── START.md
│   └── README.md
│
└── reference/             # Optional: kept or archived
```

---

## Handoff Message

After cleanup, display:

```markdown
## 🎉 Workspace Ready!

Your agentic workspace is set up and ready for daily use.

### Quick Start Commands

| Command | What It Does |
|---------|--------------|
| "morning review" | Daily briefing |
| "evening review" | End of day summary |
| "heartbeat" | Quick check-in |
| "check tasks" | Task overview |

### What's Next

1. **Tomorrow morning:** Your first morning review
2. **This week:** Calibration period - give feedback to tune behavior
3. **Ongoing:** I'll learn your preferences and improve

### Files Reference

- Main instructions: `AGENTS.md`
- Your profile: `USER.md`
- Schedule: `SCHEDULE.md`
- Memory: `memory/[date].md`

### Setup Docs (Archived)

If you need to reference setup materials later, they're in `archive/`.

---

**Your workspace is ready. What would you like to do first?**
```

---

## Update Onboarding State

Final update to `.state/onboarding-state.json`:

```json
{
  "current_stage": "completed",
  "onboarding_complete": true,
  "cleanup_complete": true,
  "completed_at": "[TIMESTAMP]",
  "stages_completed": ["0", "1", "1.5", "1.75", "2", "2.5", "3", "4", "5", "6", "7", "8", "9"],
  "archived_items": ["onboarding", "templates", "guide", "SETUP.md", "START.md"]
}
```

---

## 🛑🛑🛑 MANDATORY STAGE COMPLETION ENFORCEMENT 🛑🛑🛑

**BEFORE MARKING ONBOARDING COMPLETE, YOU MUST:**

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

**DO NOT MARK ONBOARDING COMPLETE UNTIL ALL VERIFICATIONS PASS.**

---

## Onboarding Complete

The workspace is now fully operational and ready for daily use.
