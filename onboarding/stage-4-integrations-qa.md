# Stage 4: Integration Discovery & Connection

> Discover available integrations, connect services, and configure TOOLS.md.

**Time:** 15-20 minutes
**Creates:** TOOLS.md, project symlinks, skill configs for enabled integrations
**Dependencies:** Stage 0 (tool detection), Stage 2 (identity), Stage 3 (schedule)

---

## ⚠️ CRITICAL: Mandatory Questions

**You MUST ask ALL questions in this stage VERBATIM and IN SEQUENCE.**

Do not skip questions. Do not paraphrase. Do not assume answers.
Every `Q:` block below is MANDATORY. See `onboarding-architecture.md` for full protocol.

---

## Pre-Stage Check

1. Read `.state/onboarding-state.json`
2. Reference `integrations` object for detected tools
3. Check `files_to_skip`
4. Update `current_stage` to `5` when complete

---

## Command Reference Tables

### Email Tools

| Tool | Unread Check | Send | Archive | Draft | Search |
|------|--------------|------|---------|-------|--------|
| gog (Gmail) | `gog gmail search is:unread` | `gog gmail send` | `gog gmail archive [ID]` | `gog gmail draft create` | `gog gmail search "[QUERY]"` |
| himalaya | `himalaya list --new` | `himalaya send` | `himalaya move archive [ID]` | `himalaya draft save` | `himalaya search "[QUERY]"` |

### Calendar Tools

| Tool | Today Events | Create Event | Week View |
|------|--------------|--------------|-----------|
| gog (Calendar) | `gog calendar events --days 1` | `gog calendar events create` | `gog calendar events --days 7` |
| icalBuddy | `icalBuddy -n eventsToday` | N/A (use AppleScript) | `icalBuddy -n eventsFrom:today to:today+7` |
| gcalcli | `gcalcli agenda` | `gcalcli add` | `gcalcli calw` |

### Messaging Tools

| Platform | Tool | Read | Send |
|----------|------|------|------|
| iMessage | imsg | `imsg read [CONTACT]` | `imsg send [CONTACT] "[MSG]"` |
| iMessage | sqlite/python | `python3 skills/imessage/recent.py` | `osascript -e 'tell application "Messages"...'` |
| Slack | slack-cli | `slack-cli list` | `slack-cli send -c [CHANNEL] "[MSG]"` |

### Browser Tools

| Tool | Platform | Navigate | Snapshot | Click/Type |
|------|----------|----------|----------|------------|
| Playwright MCP | Claude Code | `browser_navigate` | `browser_snapshot` | `browser_click`, `browser_type` |
| Clawdbot Browser | Clawdbot | `browser open` | `browser snapshot` | `browser act` |

---

## Information to Gather

### Email

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `email_provider` | If email enabled | - | TOOLS.md |
| `email_tool` | Auto-detected | - | TOOLS.md |
| `archive_style` | No | aggressive | skills/email/SKILL.md |
| `vip_senders[]` | No | Empty | people/important-contacts.json |

Test email access:
```bash
export GOG_ACCOUNT=[EMAIL]
gog gmail search "is:unread" --max 5
```

### Calendar

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `calendar_provider` | If calendar enabled | - | TOOLS.md |
| `calendar_tool` | Auto-detected | - | TOOLS.md |
| `calendars_to_read[]` | No | Primary | TOOLS.md |
| `calendar_to_write` | No | Primary | TOOLS.md |

Test calendar access:
```bash
export GOG_ACCOUNT=[EMAIL]
gog calendar events "primary" --from "$(date +%Y-%m-%d)"
```

### Messaging (Optional)

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `messaging_platforms[]` | No | Empty | TOOLS.md |
| `message_vips[]` | No | From key_people | people/important-contacts.json |
| `message_mode` | No | draft_responses | skills/human-comms/SKILL.md |

### GitHub (Optional)

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `github_username` | If GitHub enabled | From `gh api user` | TOOLS.md, USER.md |
| `github_notifications` | No | false | TOOLS.md |
| `github_code_work` | No | false | TOOLS.md |

Test and get username:
```bash
gh auth status
gh api user --jq '.login'
```

### Browser Automation (Optional)

| Field | Required | Default | Maps To |
|-------|----------|---------|---------|
| `browser_enabled` | No | false | TOOLS.md, skills/browser-automation/ |
| `browser_tool` | If enabled | playwright | TOOLS.md |
| `browser_use_cases[]` | No | Empty | skills/browser-automation/SKILL.md |

**Detection:**

For Claude Code, check if Playwright MCP server is available:
```bash
# Check MCP config for playwright
cat ~/.claude/settings.json 2>/dev/null | grep -i playwright
```

For Clawdbot, browser tools are built-in.

**Question:**
```
Q: "Do you want browser automation capabilities?"
Header: "Browser"
Options:
  - "Yes" - "Agent can navigate websites, fill forms, gather info (Playwright MCP required)"
  - "No" - "Skip browser automation"
```

**If enabled, ask:**
```
Q: "What would you use browser automation for?"
Header: "Use Cases"
multiSelect: true
Options:
  - "Research" - "Gather info from websites without APIs"
  - "Form filling" - "Fill out web forms"
  - "Login-required sites" - "Access sites that need authentication"
  - "Screenshots" - "Capture page screenshots"
```

**Claude Code Setup Note:**

If browser enabled but Playwright MCP not detected:
```
Browser automation requires the Playwright MCP server.

To set it up:
1. Install: npm install -g @anthropic/mcp-playwright
2. Add to ~/.claude/settings.json under mcpServers:
   "playwright": {
     "command": "npx",
     "args": ["@anthropic/mcp-playwright"]
   }

Would you like to:
1. Set this up now (I can help)
2. Skip browser automation for now
3. I'll set it up myself later
```

### Project Linking

For each project from Stage 2 that has an existing folder:
```bash
mkdir -p projects/[PROJECT_NAME]
ln -s [ACTUAL_PATH] projects/[PROJECT_NAME]/workspace
```

---

## Files to Create

### TOOLS.md

Use template: `templates/workspace/TOOLS.md`

Key sections:
- Google Workspace (account, calendar IDs)
- Email (tool, commands, config)
- Calendar (tool, commands, calendars)
- Messaging (per platform: tool, commands)
- GitHub (account, status)
- Integration status summary table

Command placeholders:
- `[EMAIL_TOOL_UNREAD_CHECK]`, `[EMAIL_TOOL_SEND]`, `[EMAIL_TOOL_ARCHIVE]`, `[EMAIL_TOOL_DRAFT]`, `[EMAIL_TOOL_SEARCH]`
- `[CALENDAR_TOOL_TODAY]`, `[CALENDAR_TOOL_CREATE]`, `[CALENDAR_TOOL_WEEK]`
- `[PLATFORM_READ_COMMAND]`, `[PLATFORM_SEND_COMMAND]` per messaging platform

### Skill Configs (if integration enabled)

If email configured:
- Read `templates/skills/email/SKILL.template.md`
- Write to `./skills/email/SKILL.md`

If calendar configured:
- Read `templates/skills/calendar/SKILL.template.md`
- Write to `./skills/calendar/SKILL.md`

If browser configured:
- Read `templates/skills/browser-automation/SKILL.template.md`
- Write to `./skills/browser-automation/SKILL.md`
- For Claude Code: Also create `~/.claude/skills/browser-automation.md` with YAML front matter

### Update people/important-contacts.json

Add VIP senders and message contacts:
```json
{
  "vip_email_senders": [],
  "vip_message_senders": []
}
```

---

## Skip Conditions

- Can skip: All integrations (limits capabilities but works)
- Can skip: Individual integrations
- Recommended minimum: At least email OR calendar for heartbeat to be useful

---

---

## ✅ VERIFICATION CHECKLIST (MANDATORY)

**STOP. Before proceeding to Stage 5, verify ALL questions were asked:**

### Integration Discovery
| ID | Question | Asked? |
|----|----------|--------|
| Q4.1 | "Do you want browser automation capabilities?" | ☐ |
| Q4.2 | (If browser enabled) "What would you use browser automation for?" | ☐ or N/A |

### Email Setup (if gog/himalaya detected)
| ID | Question | Asked? |
|----|----------|--------|
| Q4.3 | Confirm email tool works with test query | ☐ or N/A |
| Q4.4 | "Who are your VIP email senders?" | ☐ or N/A |

### Calendar Setup (if calendar tool detected)
| ID | Question | Asked? |
|----|----------|--------|
| Q4.5 | Confirm calendar tool works with test query | ☐ or N/A |
| Q4.6 | "Which calendars should I read from?" | ☐ or N/A |
| Q4.7 | "Which calendar should I write to?" | ☐ or N/A |

### Messaging Setup (if messaging tools detected)
| ID | Question | Asked? |
|----|----------|--------|
| Q4.8 | "Do you want messaging integration enabled?" | ☐ or N/A |
| Q4.9 | "Who are your VIP message contacts?" | ☐ or N/A |

### GitHub Setup (if gh detected)
| ID | Question | Asked? |
|----|----------|--------|
| Q4.10 | "Do you want GitHub integration for notifications/code work?" | ☐ or N/A |

**Note:** Some questions are conditional on detected tools. Mark N/A if the tool wasn't detected.

**If ANY checkbox is unchecked (and applicable), GO BACK and ask that question NOW.**

**Log to state:**
```json
{
  "questions_asked": {
    "stage_4": ["Q4.1", "Q4.2", "Q4.3", "Q4.4", "Q4.5", "Q4.6", "Q4.7", "Q4.8", "Q4.9", "Q4.10"]
  }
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

Test each configured integration and show status table to user.

Then proceed to **Stage 5: Skills Q&A**
