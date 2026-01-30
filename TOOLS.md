# TOOLS.md - Local Tool Configuration

<!-- 
CUSTOMIZATION GUIDE:
This file documents YOUR specific tool setup - account IDs, CLI commands,
integration details. Skills define HOW to use tools; this file defines
YOUR specific configuration.
Delete these comment blocks after customizing.
-->

This file contains your specific tool configurations. Skills reference this for account IDs, commands, and local setup details.

---

## Google Workspace

<!-- 
CUSTOMIZE: Your Google account(s) and how they're used.
Some people use one account for everything; others separate email from calendar.
-->

### Account Setup

| Account | Purpose | Use For |
|---------|---------|---------|
| [EMAIL_1]@gmail.com | [Purpose] | [Services] |
| [EMAIL_2]@gmail.com | [Purpose] | [Services] |

**Example:**
```
| [personal]@gmail.com | Core services | Drive, Calendar, Sheets |
| [work]@gmail.com | Email | Sending & receiving |
```

### Calendar IDs

<!-- 
CUSTOMIZE: Get your calendar IDs from Google Calendar settings.
-->

| Calendar | ID | Use |
|----------|----|----|
| [CALENDAR_NAME] | [CALENDAR_ID] | [Purpose] |

**To find Calendar ID:**
1. Go to calendar.google.com
2. Click calendar settings (three dots)
3. Scroll to "Integrate calendar"
4. Copy the Calendar ID

### Usage Examples

```bash
# Calendar operations
export GOG_ACCOUNT=[CALENDAR_ACCOUNT]
gog calendar events "[CALENDAR_ID]" --from "$(date +%Y-%m-%d)" --to "$(date -v+1d +%Y-%m-%d)"

# Email operations
export GOG_ACCOUNT=[EMAIL_ACCOUNT]
gog gmail search "is:unread" --max 10
gog gmail send --to someone@example.com --subject "Subject" --body "Message"
```

---

## Email

### Primary Email: [EMAIL_ADDRESS]

**Tool:** [gog | himalaya | native]

```bash
# List unread
[COMMAND_TO_LIST_UNREAD]

# Send email
[COMMAND_TO_SEND]

# Archive/move
[COMMAND_TO_ARCHIVE]
```

### Configuration

- **Config location:** [PATH_TO_CONFIG]
- **OAuth credentials:** [PATH_TO_CREDENTIALS]

---

## Calendar

**Tool:** [gog | icalBuddy | native]

**Primary calendar:** [CALENDAR_NAME]

```bash
# Today's events
[COMMAND_FOR_TODAY]

# Create event
[COMMAND_TO_CREATE]
```

---

## Messaging

### iMessage (macOS only)

**Status:** [✅ Working | ❌ Not set up | ⚠️ Partial]

**Tool:** [imsg | custom scripts]

```bash
# List recent chats
[COMMAND]

# Send message
[COMMAND]

# Get history
[COMMAND]
```

**Contact cache:** [PATH_TO_CACHE] ([NUMBER] contacts)

### Slack (if used)

**Workspace:** [WORKSPACE_NAME]

```bash
# Commands
[COMMANDS]
```

### Discord (if used)

**Server:** [SERVER_NAME]

```bash
# Commands
[COMMANDS]
```

---

## Notes & Tasks

### [NOTE_APP] (Apple Notes / Notion / Obsidian)

**Status:** [Status]

```bash
# Create note
[COMMAND]

# Search notes
[COMMAND]
```

### [TASK_APP] (Reminders / Things / Todoist)

**Status:** [Status]

```bash
# List tasks
[COMMAND]

# Create task
[COMMAND]

# Complete task
[COMMAND]
```

---

## Browser Automation

**Managed profile:** [PROFILE_NAME]
**Port:** [PORT_NUMBER]

```bash
# Start browser
clawdbot browser start --profile [PROFILE]

# In code, use:
profile="[PROFILE_NAME]"
```

---

## Development Tools

### GitHub

**Account:** [GITHUB_USERNAME]
**Status:** [✅ Authenticated | ❌ Need setup]

```bash
# Check status
gh auth status

# List repos
gh repo list
```

### Code Editor

**Editor:** [VS Code | Cursor | etc.]
**Workspace:** [PATH_TO_PROJECTS]

---

## Integration Status Summary

<!-- 
CUSTOMIZE: Quick reference for what's working.
-->

| Integration | Status | Tool | Notes |
|-------------|--------|------|-------|
| Email | [✅/❌/⚠️] | [tool] | [notes] |
| Calendar | [✅/❌/⚠️] | [tool] | [notes] |
| Messages | [✅/❌/⚠️] | [tool] | [notes] |
| Notes | [✅/❌/⚠️] | [tool] | [notes] |
| Tasks | [✅/❌/⚠️] | [tool] | [notes] |
| Browser | [✅/❌/⚠️] | [tool] | [notes] |
| GitHub | [✅/❌/⚠️] | [tool] | [notes] |

---

## Credentials & Config Locations

<!-- 
CUSTOMIZE: Document where sensitive files live.
These should be in SECURITY.md's protected files list.
-->

| Type | Location |
|------|----------|
| [Service] credentials | [PATH] |
| [Service] config | [PATH] |
| OAuth tokens | [PATH] |

---

## Testing Commands

Quick commands to verify integrations work:

```bash
# Email
[EMAIL_TEST_COMMAND]

# Calendar  
[CALENDAR_TEST_COMMAND]

# Messages
[MESSAGE_TEST_COMMAND]

# Notes
[NOTES_TEST_COMMAND]

# Tasks
[TASKS_TEST_COMMAND]
```

---

*Update this file when you add new integrations or change configurations.*

<!-- 
PLACEHOLDERS TO REPLACE:
- [EMAIL_X] - Your email addresses
- [CALENDAR_ID] - Google Calendar IDs
- [CALENDAR_NAME] - Calendar names
- [COMMANDS] - Actual CLI commands for your tools
- [PATH_TO_X] - File paths on your system
- [PROFILE_NAME] - Browser profile name
- [GITHUB_USERNAME] - Your GitHub username
- All status indicators - Update as you set things up

TIPS:
- Start with what you have - don't configure everything at once
- Mark integrations as "Not set up" until you actually test them
- Keep credential paths accurate for security documentation
- Test commands before documenting them
-->
