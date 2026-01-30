# Stage 8: Finalization & Validation

> Comprehensive validation of all files, references, and configuration. Ensure workspace is complete and internally consistent.

**Time:** 10-15 minutes
**Creates:** CLAUDE.md (entry point), remaining state files, .gitignore, git initialization, today's memory log
**Dependencies:** All previous stages completed

---

## ⚠️⚠️⚠️ CRITICAL: COMPREHENSIVE VALIDATION (MANDATORY) ⚠️⚠️⚠️

**STOP. DO NOT PROCEED until you complete ALL validations.**

This stage has THREE mandatory validation phases:
1. **Question Audit** - Verify ALL questions were asked
2. **File Validation** - Verify all files exist and are complete
3. **Consistency Check** - Verify all internal references match

**If ANY validation fails, GO BACK and fix it before proceeding.**

---

## PHASE 1: FULL QUESTION AUDIT

**You MUST verify EVERY mandatory question was asked across ALL stages.**

### Stage 1.75: Context Extraction
| ID | Question | Was Asked? |
|----|----------|------------|
| Q1.75.1 | "Which AI assistant do you use most often?" | ☐ CONFIRM |
| Q1.75.2 | (If skip) "Are you sure you want to skip?" | ☐ CONFIRM or N/A |
| Q1.75.3 | "Please paste the context dump from your AI" | ☐ CONFIRM or N/A |

### Stage 2: Core Identity
| ID | Question | Was Asked? |
|----|----------|------------|
| Q2.1 | "What's your name?" | ☐ CONFIRM |
| Q2.2 | "What are your pronouns?" | ☐ CONFIRM |
| Q2.3 | "What's your timezone?" | ☐ CONFIRM |
| Q2.4 | "Where are you located?" | ☐ CONFIRM |
| Q2.5 | "Tell me a bit about yourself" | ☐ CONFIRM |
| Q2.6 | "What's your technical level?" | ☐ CONFIRM |
| Q2.7 | "What projects are you working on?" | ☐ CONFIRM |
| Q2.8 | "For [PROJECT]: Give me a one-sentence description" (EACH) | ☐ CONFIRM |
| Q2.9 | "What's your primary goal?" | ☐ CONFIRM |
| Q2.10 | "What's your biggest current challenge?" | ☐ CONFIRM |
| Q2.11 | "What kind of help do you want from your AI agent?" | ☐ CONFIRM |
| Q2.12 | "How would you describe your communication style?" | ☐ CONFIRM |
| Q2.13 | "Any communication pet peeves I should avoid?" | ☐ CONFIRM |
| Q2.14 | "What personality should your AI agent have?" | ☐ CONFIRM |
| Q2.15 | "Who are the key people in your life?" | ☐ CONFIRM |
| Q2.16 | "For [PERSON]: What's their relationship?" (EACH) | ☐ CONFIRM |

### Stage 2.5: Tasks & Projects Deep Dive
| ID | Question | Was Asked? |
|----|----------|------------|
| Q2.5.1 | "Does this task delegation model make sense?" | ☐ CONFIRM |
| Q2.5.2 | "Does this make sense? Projects are context containers..." | ☐ CONFIRM |
| Q2.5.3-Q2.5.11 | Project and task questions | ☐ CONFIRM |

### Stage 3: Schedule & Availability
| ID | Question | Was Asked? |
|----|----------|------------|
| Q3.1 | "What time do you typically wake up?" | ☐ CONFIRM |
| Q3.2 | "What time do you typically go to sleep?" | ☐ CONFIRM |
| Q3.3 | "When would you like your morning review?" | ☐ CONFIRM |
| Q3.4 | "When would you like your evening review?" | ☐ CONFIRM |
| Q3.5-Q3.9 | Protected times and time blocks | ☐ CONFIRM |

### Stage 4: Integrations
| ID | Question | Was Asked? |
|----|----------|------------|
| Q4.1-Q4.10 | Integration-specific questions | ☐ CONFIRM applicable |

### Stage 5: Skills (MANDATORY Brand Voice Questions)
| ID | Question | Was Asked? |
|----|----------|------------|
| Q5.1 | Personal communication style | ☐ MUST CONFIRM |
| Q5.2 | Professional communication style | ☐ MUST CONFIRM |
| Q5.3 | Greeting style | ☐ MUST CONFIRM |
| Q5.4 | Sign-off style | ☐ MUST CONFIRM |
| Q5.5 | Review detail preference | ☐ MUST CONFIRM |
| Q5.6 | Email processing style (if email enabled) | ☐ CONFIRM or N/A |
| Q5.7 | Meeting prep level (if calendar enabled) | ☐ CONFIRM or N/A |
| Q5.8 | Add more skills? | ☐ CONFIRM |

### Stage 6: Autonomy
| ID | Question | Was Asked? |
|----|----------|------------|
| Q6.1-Q6.8 | Autonomy and security questions | ☐ CONFIRM |

### Stage 7: Workflows
| ID | Question | Was Asked? |
|----|----------|------------|
| Q7.1-Q7.5 | Heartbeat and workflow questions | ☐ CONFIRM |

**If ANY questions were missed: STOP and go ask them NOW.**

---

## PHASE 2: FILE VALIDATION

### 2A: Core Files Exist

```bash
# Check all core files exist
echo "=== Core Files ==="
for file in CLAUDE.md AGENTS.md SOUL.md USER.md MEMORY.md SCHEDULE.md \
            HEARTBEAT.md NIGHTTIME.md AUTONOMY.md SECURITY.md TOOLS.md; do
  if [ -f "$file" ]; then
    echo "✅ $file exists"
  else
    echo "❌ MISSING: $file"
  fi
done
```

### 2B: Skills in Correct Location

**CRITICAL: Verify skills are in the correct runtime location for the platform.**

**Architecture:**
- Skill TEMPLATES are stored in `skills/` at workspace root
- For Claude Code: Templates are COPIED to `.claude/skills/` during onboarding
- For ClawdBot: Skills stay in `skills/` (templates ARE the runtime files)

```bash
# Determine correct skill location
PLATFORM=$(cat .state/onboarding-state.json | jq -r '.platform_specific.is_claude_code // false')

echo "=== Skills Location Check ==="
echo "Platform: $([ "$PLATFORM" = "true" ] && echo "Claude Code" || echo "ClawdBot")"

if [ "$PLATFORM" = "true" ]; then
  # Claude Code: Skills should be in .claude/skills/
  RUNTIME_DIR=".claude/skills"

  echo "Runtime location: $RUNTIME_DIR"

  # Check required skills exist in runtime location
  for skill in brand-voice morning-review evening-review; do
    if [ -f "$RUNTIME_DIR/$skill/SKILL.md" ]; then
      echo "✅ $skill in correct runtime location"
    else
      echo "❌ MISSING: $RUNTIME_DIR/$skill/SKILL.md"
    fi
  done

  # Template folder should still exist (but we don't validate its contents)
  if [ -d "skills" ]; then
    echo "✅ Template folder (skills/) exists"
  fi

else
  # ClawdBot: Skills stay in skills/
  RUNTIME_DIR="skills"

  echo "Runtime location: $RUNTIME_DIR"

  for skill in brand-voice morning-review evening-review; do
    if [ -f "$RUNTIME_DIR/$skill/SKILL.md" ]; then
      echo "✅ $skill exists"
    else
      echo "❌ MISSING: $RUNTIME_DIR/$skill/SKILL.md"
    fi
  done
fi

# CRITICAL: Check NO .claude/commands folder exists (for any platform)
if [ -d ".claude/commands" ]; then
  echo "❌ ERROR: .claude/commands/ folder exists - this should NOT exist"
  echo "   Skills with YAML frontmatter automatically become commands"
  echo "   Delete this folder and ensure skills are in .claude/skills/"
fi
```

### 2C: Directory Structure

```bash
echo "=== Directory Structure ==="
for dir in memory tasks tasks/_inbox tasks/_meta people projects .state; do
  if [ -d "$dir" ]; then
    echo "✅ $dir/ exists"
  else
    echo "❌ MISSING: $dir/"
  fi
done
```

### 2D: State Files

```bash
echo "=== State Files ==="
for file in onboarding-state.json skills-state.json morning-review-state.json \
            evening-state.json nighttime-state.json delegation-state.json; do
  if [ -f ".state/$file" ]; then
    echo "✅ .state/$file exists"
  else
    echo "❌ MISSING: .state/$file"
  fi
done
```

---

## PHASE 3: CONSISTENCY CHECK

### 3A: Placeholder Audit

**Verify NO unfilled placeholders remain in core files.**

```bash
echo "=== Placeholder Check ==="
for file in USER.md SOUL.md SCHEDULE.md AGENTS.md MEMORY.md TOOLS.md; do
  PLACEHOLDERS=$(grep -c '\[.*\]' "$file" 2>/dev/null || echo "0")
  if [ "$PLACEHOLDERS" -gt 0 ]; then
    echo "⚠️ $file has $PLACEHOLDERS potential placeholders"
    grep -n '\[.*\]' "$file" | head -5
  else
    echo "✅ $file - no placeholders"
  fi
done
```

**Review each flagged placeholder:**
- If it's `[USER_NAME]`, `[TIMEZONE]`, etc. → Must be replaced with actual value
- If it's in an example block or template section → OK to keep

### 3B: Name Consistency

**Verify user's name is consistent across all files.**

```bash
# Get user name from onboarding state
USER_NAME=$(cat .state/onboarding-state.json | jq -r '.user_profile.name // "UNKNOWN"')
echo "User name: $USER_NAME"

echo "=== Name Consistency ==="
for file in USER.md SOUL.md AGENTS.md MEMORY.md; do
  if grep -q "$USER_NAME" "$file"; then
    echo "✅ $file contains $USER_NAME"
  else
    echo "⚠️ $file may not contain $USER_NAME"
  fi
done
```

### 3C: Time Consistency

**Verify schedule times match across files.**

```bash
echo "=== Time Consistency ==="
PLATFORM=$(cat .state/onboarding-state.json | jq -r '.platform_specific.is_claude_code // false')
SKILL_DIR=$([ "$PLATFORM" = "true" ] && echo ".claude/skills" || echo "skills")

# These should match between SCHEDULE.md, AGENTS.md, and skill files
echo "Check that wake time, sleep time, morning review, evening review times match in:"
echo "  - SCHEDULE.md"
echo "  - AGENTS.md (Operating Modes section)"
echo "  - $SKILL_DIR/morning-review/SKILL.md"
echo "  - $SKILL_DIR/evening-review/SKILL.md"
```

### 3D: Skill YAML Frontmatter

**Verify all skills have proper YAML frontmatter.**

```bash
echo "=== Skill Frontmatter Check ==="
PLATFORM=$(cat .state/onboarding-state.json | jq -r '.platform_specific.is_claude_code // false')
SKILL_DIR=$([ "$PLATFORM" = "true" ] && echo ".claude/skills" || echo "skills")

# Check mandatory skills first
for skill in brand-voice morning-review evening-review; do
  skill_file="$SKILL_DIR/$skill/SKILL.md"
  if [ -f "$skill_file" ]; then
    if head -1 "$skill_file" | grep -q "^---"; then
      echo "✅ $skill has YAML frontmatter"
    else
      echo "❌ $skill MISSING YAML frontmatter (MANDATORY)"
    fi
  else
    echo "❌ $skill skill file not found (MANDATORY)"
  fi
done

# Check optional skills
for skill_dir in $SKILL_DIR/*/; do
  skill=$(basename "$skill_dir")
  if [[ "$skill" != "brand-voice" && "$skill" != "morning-review" && "$skill" != "evening-review" ]]; then
    skill_file="$skill_dir/SKILL.md"
    if [ -f "$skill_file" ]; then
      if head -1 "$skill_file" | grep -q "^---"; then
        echo "✅ $skill has YAML frontmatter"
      else
        echo "⚠️ $skill missing YAML frontmatter"
      fi
    fi
  fi
done
```

---

## PHASE 4: FIX ANY ISSUES

**If ANY validation failed above:**

1. **Missing Questions:** Go back to that stage and ask the question
2. **Missing Files:** Go back to that stage and create the file
3. **Wrong Skill Location:** Move skills to correct location
4. **Unfilled Placeholders:** Replace with actual user values
5. **Inconsistent Data:** Update files to match

**DO NOT PROCEED until ALL validations pass.**

---

## Create Remaining Files

### CLAUDE.md (Entry Point)

Use template: `templates/workspace/CLAUDE.md`

Replace:
- `[USER_NAME]` → User's name
- `[PRIMARY_GOAL]` → From Stage 2

### State Files

Create any missing state files from templates or with empty schemas:

```bash
mkdir -p .state

# Create missing state files with empty JSON
for file in evening-state.json overnight-tasks.json nighttime-state.json \
            tasks-in-progress.json delegation-state.json morning-review-state.json; do
  if [ ! -f ".state/$file" ]; then
    echo '{}' > ".state/$file"
  fi
done
```

### .gitignore

```
.DS_Store
Thumbs.db
.state/
*.credentials
*.secret
*_secret*
```

---

## Git Initialization

```bash
if [ ! -d .git ]; then
  git init
fi

git add -A
git commit -m "Complete workspace onboarding

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

## Create Today's Memory Log

Create `memory/[YYYY-MM-DD].md` with onboarding summary.

---

## Final Validation Summary

Before completing, display:

```markdown
## ✅ ONBOARDING VALIDATION SUMMARY

### Questions
- Total mandatory questions: [COUNT]
- Questions asked: [COUNT]
- Questions skipped (with reason): [COUNT]

### Files Created
- Core files: [COUNT]/11
- Skill files: [COUNT]
- State files: [COUNT]
- Project contexts: [COUNT]

### Consistency
- All placeholders replaced: ☐
- Names consistent across files: ☐
- Times consistent across files: ☐
- Skills in correct location: ☐

### Integration Status
- Email: [Working/Not configured]
- Calendar: [Working/Not configured]
- Messages: [Working/Not configured]
- GitHub: [Working/Not configured]

### Ready for Daily Use: [YES/NO]
```

---

## Mark Onboarding Complete

Update `.state/onboarding-state.json`:

```json
{
  "current_stage": "completed",
  "onboarding_complete": true,
  "completed_at": "[TIMESTAMP]",
  "stages_completed": ["0", "1", "1.5", "1.75", "2", "2.5", "3", "4", "5", "6", "7", "8"],
  "validation_passed": true
}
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

Proceed to **Stage 9: Workspace Cleanup** to archive setup documents and prepare for daily use.
