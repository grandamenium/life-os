# Stage 0: System Analysis & Platform Detection

> Detect the platform, analyze existing setup, and create a state document to prevent overlap throughout onboarding.

**Time:** 5-10 minutes
**Creates:** `.state/onboarding-state.json`

---

## ⚠️ STOP - DID YOU READ THE MANDATORY EXECUTION PROTOCOL?

**Before proceeding with this stage, you MUST have read:**
- `onboarding/onboarding-architecture.md` - The MANDATORY EXECUTION PROTOCOL section

**If you have NOT read it: STOP. Go read it NOW. Then return here.**

**Quick reminder:**
- You are on Stage 0 of 13 stages (0 → 1 → 1.5 → 1.75 → 2 → 2.5 → 3 → 4 → 5 → 6 → 7 → 8 → 9)
- You MUST complete ALL stages in order
- You MUST ask ALL questions in each stage
- You MUST verify completion before moving to next stage

---

## Platform Identification

Determine if you're ClawdBot or Claude Code:

```bash
# Check for ClawdBot installation
which clawdbot 2>/dev/null
ps aux | grep -i clawdbot | grep -v grep
ls -la ~/.clawdbot/ 2>/dev/null

# Check environment variables
echo $CLAWDBOT_SESSION
echo $CLAUDE_CODE_SESSION
```

**ClawdBot** = Always-on daemon with cron jobs, WebSocket gateway, automatic heartbeats
**Claude Code** = On-demand CLI, manual triggers required

If Claude Code: User should know that heartbeats, morning/evening reviews require manual commands rather than running automatically. See `guide/5-claude-code-setup.md` for details.

---

## Analysis Checklist

### 1. Operating System & Environment

```bash
uname -s
whoami
echo $HOME
echo $SHELL
pwd
```

Record: `os`, `username`, `home_path`, `working_directory`, `shell`

### 2. Existing Workspace Files

```bash
ls -la ./AGENTS.md ./SOUL.md ./USER.md ./MEMORY.md 2>/dev/null
ls -la ./SCHEDULE.md ./HEARTBEAT.md ./NIGHTTIME.md 2>/dev/null
ls -la ./AUTONOMY.md ./SECURITY.md ./TOOLS.md 2>/dev/null
ls -la ./memory/ ./tasks/ ./skills/ ./.state/ ./people/ ./projects/ 2>/dev/null
```

For each file/folder, record: `exists`, `last_modified`, `content_preview` (first 5 lines)

### 3. Claude.md Files

```bash
ls -la ~/.claude/CLAUDE.md 2>/dev/null
cat ~/.claude/CLAUDE.md 2>/dev/null | head -30
ls -la ~/.claude/rules/ ~/.claude/skills/ 2>/dev/null
ls -la ./CLAUDE.md 2>/dev/null
```

### 4. State Files

```bash
ls -la ./.state/ 2>/dev/null
cat ./.state/heartbeat-state.json 2>/dev/null
cat ./.state/skills-state.json 2>/dev/null
```

### 5. Available Integration Tools

```bash
which gog himalaya mutt 2>/dev/null           # Email
which icalBuddy gcalcli 2>/dev/null           # Calendar
which imsg 2>/dev/null                         # iMessage
which gh 2>/dev/null                           # GitHub
which remindctl trash jq brew 2>/dev/null     # Other
```

### 5B. MCP Servers (Claude Code)

If platform is Claude Code, check for available MCP servers:

```bash
# Check Claude Code settings for MCP servers
cat ~/.claude/settings.json 2>/dev/null | jq '.mcpServers // empty' 2>/dev/null

# Look for common MCP servers:
# - playwright (browser automation)
# - notion (Notion integration)
# - filesystem (file access)
# - slack (Slack integration)
```

Record which MCP servers are available in `integrations.mcp_servers[]`.

### 6. Scheduled Tasks

```bash
crontab -l 2>/dev/null | grep -iE "(clawdbot|claude|heartbeat|morning|evening)"
ls ~/Library/LaunchAgents/*clawdbot* ~/Library/LaunchAgents/*claude* 2>/dev/null
```

### 7. Git Status

```bash
git rev-parse --is-inside-work-tree 2>/dev/null
git status --porcelain 2>/dev/null | head -10
git remote -v 2>/dev/null
```

---

## 8. SECURITY SCAN (CRITICAL)

**Before granting an AI agent access to your system, assess the security landscape.**

### 8A. Credential Exposure Check

```bash
# Check for exposed API keys in common locations
echo "=== Checking for exposed credentials ==="

# Look for .env files that might be tracked
find . -name ".env*" -type f 2>/dev/null

# Check for API keys in common config files
grep -r "api_key\|API_KEY\|apikey\|secret\|SECRET" --include="*.json" --include="*.yaml" --include="*.yml" . 2>/dev/null | head -20

# Check git history for accidentally committed secrets
git log -p --all 2>/dev/null | grep -i "api_key\|password\|secret" | head -10
```

### 8B. Sensitive Directory Check

```bash
# Check for sensitive directories that agent should NEVER access
echo "=== Sensitive directories found ==="
ls -la ~/.ssh 2>/dev/null && echo "WARNING: SSH keys present"
ls -la ~/.gnupg 2>/dev/null && echo "WARNING: GPG keys present"
ls -la ~/.aws 2>/dev/null && echo "WARNING: AWS credentials present"
ls -la ~/.config/gcloud 2>/dev/null && echo "WARNING: Google Cloud credentials present"
ls -la ~/client_secret*.json 2>/dev/null && echo "WARNING: OAuth client secrets present"
```

### 8C. Environment Variable Check

```bash
# Check for sensitive env vars that will be accessible to agent
echo "=== Environment variables with sensitive names ==="
env | grep -iE "(key|secret|token|password|credential)" | sed 's/=.*/=***REDACTED***/'
```

### 8D. File Permission Check

```bash
# Check workspace directory permissions
echo "=== Directory permissions ==="
ls -la . | head -5

# Check for world-readable sensitive files
find . -perm -004 -type f \( -name "*.json" -o -name "*.yaml" -o -name "*.env" \) 2>/dev/null | head -10
```

### 8E. Network Exposure Check

```bash
# Check for listening services that agent could interact with
echo "=== Listening services ==="
lsof -i -P -n | grep LISTEN | head -10

# Check if any sensitive ports are exposed
netstat -an 2>/dev/null | grep -E ":(22|3306|5432|27017|6379)" | head -5
```

### Security Risk Assessment

Record findings in state:

```json
{
  "security_scan": {
    "performed_at": "ISO_TIMESTAMP",
    "risk_level": "LOW | MEDIUM | HIGH | CRITICAL",
    "findings": {
      "exposed_credentials": [],
      "sensitive_directories": [],
      "risky_env_vars": [],
      "permission_issues": [],
      "network_exposure": []
    },
    "warnings": [],
    "user_acknowledged": false
  }
}
```

### Security Warning to Present

**ALWAYS show this warning before proceeding:**

```
⚠️  SECURITY ASSESSMENT COMPLETE

Before continuing, understand that this workspace will give an AI agent:
- Full access to your file system
- Ability to execute shell commands as your user
- Access to any credentials in environment variables
- Ability to read/write any files you can access

Findings from security scan:
[LIST FINDINGS HERE]

Recommended actions before proceeding:
1. Review SECURITY.md for safety guidelines
2. Ensure sensitive credentials are not in this workspace
3. Set up API keys securely (see SETUP.md)
4. Start with minimal autonomy (tight mode)

Do you understand and accept these risks?
```

---

## Create State Document

Create `.state/onboarding-state.json`:

```bash
mkdir -p .state
```

```json
{
  "onboarding": {
    "started_at": "ISO_TIMESTAMP",
    "platform": "clawdbot | claude_code",
    "setup_mode": "full | quick",
    "current_stage": 0,
    "stages_completed": []
  },
  "environment": {
    "os": "",
    "username": "",
    "home_path": "",
    "working_directory": "",
    "shell": ""
  },
  "platform_specific": {
    "is_clawdbot": false,
    "clawdbot_config_path": null,
    "is_claude_code": false,
    "requires_manual_triggers": false
  },
  "existing_files": {
    "AGENTS.md": false,
    "SOUL.md": false,
    "USER.md": false,
    "MEMORY.md": false,
    "SCHEDULE.md": false,
    "HEARTBEAT.md": false,
    "NIGHTTIME.md": false,
    "AUTONOMY.md": false,
    "SECURITY.md": false,
    "TOOLS.md": false,
    "memory_folder": false,
    "tasks_folder": false,
    "skills_folder": false,
    "state_folder": false
  },
  "files_to_create": [],
  "files_to_skip": [],
  "files_needing_enhancement": [],
  "claude_md": {
    "global_exists": false,
    "local_exists": false
  },
  "integrations": {
    "email_tool": null,
    "calendar_tool": null,
    "message_tool": null,
    "github_available": false,
    "browser_available": false,
    "mcp_servers": []
  },
  "security_scan": {
    "performed_at": null,
    "risk_level": "UNKNOWN",
    "findings": {
      "exposed_credentials": [],
      "sensitive_directories": [],
      "risky_env_vars": [],
      "permission_issues": [],
      "network_exposure": []
    },
    "warnings": [],
    "user_acknowledged": false
  }
}
```

---

## File Enhancement for Existing Setups

If files already exist, compare against templates to identify missing sections:

```bash
diff ./AGENTS.md templates/workspace/AGENTS.md
```

**Key sections to check:**
- AGENTS.md: Task Classification, State files reference, Skills index
- HEARTBEAT.md: Time-block awareness, Task surfacing by block
- NIGHTTIME.md: 9 hard guardrails, Priority order
- MEMORY.md: User expectations, Technical infrastructure

For existing files with missing sections, offer to merge enhancements without deleting existing content.

---

## Determine Files to Create vs Skip

```
for each workspace_file:
  if exists and complete -> files_to_skip
  if exists but missing sections -> files_needing_enhancement
  if not exists -> files_to_create
```

---

## Present Summary

Show user:
- Platform detected
- Environment info
- Files to create vs skip vs enhance
- Available integrations
- Any warnings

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

Then proceed to **Stage 1: Introduction**
