# Integration Setup Guide

> Step-by-step setup for each integration with verification commands.

---

## Overview

Integrations connect your workspace to external services. More integrations = more capabilities.

**Priority order:**
1. Calendar - See what's coming up
2. Email - Process inbox, draft replies
3. Messaging - iMessage, Slack, etc.
4. GitHub - Code and notifications
5. Browser - Web automation (Playwright)

---

## 1. Google Calendar (via gog CLI)

### Installation

```bash
# Install gog (Google CLI tool)
brew install gog

# Or via go
go install github.com/KevinGimbel/gog@latest
```

### Authentication

```bash
# Authenticate with Google
gog auth login

# For multiple accounts
gog auth login --account [WORK_EMAIL]
gog auth login --account [PERSONAL_EMAIL]
```

### Verification

```bash
# Test calendar access
gog calendar events --days 1

# List available calendars
gog calendar list

# Get specific calendar
gog calendar events "primary" --from "$(date +%Y-%m-%d)"
```

### Configuration in TOOLS.md

```markdown
## Calendar

**Tool:** gog
**Account:** [EMAIL]

### Commands
- Today's events: `gog calendar events --days 1`
- Create event: `gog calendar events create`
- Week view: `gog calendar events --days 7`

### Calendars
- Primary: `primary`
- Work: `[CALENDAR_ID]`
```

### Troubleshooting

**"No events found"**
→ Check calendar ID is correct
→ Verify date range syntax
→ Run `gog calendar list` to see available calendars

**"Authentication failed"**
→ Run `gog auth login` again
→ Check Google account permissions

---

## 2. Gmail (via gog CLI)

### Prerequisites

Same `gog` tool as calendar.

### Verification

```bash
# Test email access
gog gmail search "is:unread" --max 5

# Search specific
gog gmail search "from:important@email.com"

# Get message
gog gmail get [MESSAGE_ID]
```

### Configuration in TOOLS.md

```markdown
## Email

**Tool:** gog
**Account:** [EMAIL]

### Commands
- Unread check: `gog gmail search "is:unread" --max 20`
- Send: `gog gmail send`
- Archive: `gog gmail archive [ID]`
- Draft: `gog gmail draft create`
- Search: `gog gmail search "[QUERY]"`
```

### Troubleshooting

**"No messages found"**
→ Check search query syntax
→ Verify Gmail API is enabled in Google Cloud Console

---

## 3. Apple Calendar (via icalBuddy)

### Installation

```bash
brew install ical-buddy
```

### Verification

```bash
# Today's events
icalBuddy eventsToday

# Next 7 days
icalBuddy eventsFrom:today to:today+7

# Specific calendar
icalBuddy -ic "Work" eventsToday
```

### Configuration in TOOLS.md

```markdown
## Calendar (Apple)

**Tool:** icalBuddy

### Commands
- Today: `icalBuddy eventsToday`
- Week: `icalBuddy eventsFrom:today to:today+7`
- Filtered: `icalBuddy -ic "[CALENDAR_NAME]" eventsToday`

Note: icalBuddy is read-only. Use AppleScript for creating events.
```

---

## 4. iMessage

### Option A: imsg CLI

```bash
# Install imsg
brew install imsg

# Read recent messages
imsg read

# Send message
imsg send "+1234567890" "Hello"
```

### Option B: SQLite Direct (Read-Only)

```bash
# Read recent messages (macOS)
sqlite3 ~/Library/Messages/chat.db "SELECT text FROM message ORDER BY date DESC LIMIT 10"
```

### Option C: Python Script

Create `skills/imessage/recent.py`:

```python
#!/usr/bin/env python3
import sqlite3
import os
from datetime import datetime

db_path = os.path.expanduser("~/Library/Messages/chat.db")
conn = sqlite3.connect(db_path)
cursor = conn.cursor()

cursor.execute("""
    SELECT
        h.id as contact,
        m.text,
        datetime(m.date/1000000000 + 978307200, 'unixepoch', 'localtime') as date
    FROM message m
    JOIN handle h ON m.handle_id = h.ROWID
    WHERE m.text IS NOT NULL
    ORDER BY m.date DESC
    LIMIT 20
""")

for row in cursor.fetchall():
    print(f"{row[2]} - {row[0]}: {row[1][:100]}")

conn.close()
```

### Configuration in TOOLS.md

```markdown
## Messaging - iMessage

**Tool:** [imsg / sqlite / python]

### Commands
- Recent: `python3 skills/imessage/recent.py`
- Send: `osascript -e 'tell application "Messages" to send "[MSG]" to buddy "[CONTACT]"'`
```

### Troubleshooting

**"Database locked"**
→ Close Messages app
→ Grant Full Disk Access to Terminal in System Preferences

---

## 5. GitHub (via gh CLI)

### Installation

```bash
brew install gh
```

### Authentication

```bash
gh auth login
```

### Verification

```bash
# Check auth status
gh auth status

# Get user info
gh api user --jq '.login'

# List notifications
gh api notifications

# List PRs
gh pr list
```

### Configuration in TOOLS.md

```markdown
## GitHub

**Tool:** gh CLI
**Username:** [USERNAME]

### Commands
- Auth status: `gh auth status`
- Notifications: `gh api notifications`
- PRs: `gh pr list`
- Issues: `gh issue list`
- Create PR: `gh pr create`
```

---

## 6. Browser Automation (Playwright MCP)

### For Claude Code

```bash
# Install Playwright MCP server
npm install -g @anthropic/mcp-playwright
```

### Configuration

Add to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@anthropic/mcp-playwright"]
    }
  }
}
```

### Verification

In Claude Code, try:
- "Navigate to example.com"
- "Take a screenshot"

### Configuration in TOOLS.md

```markdown
## Browser

**Tool:** Playwright MCP
**Status:** Configured

### Capabilities
- Navigate to URLs
- Take screenshots
- Click elements
- Fill forms
- Read page content
```

---

## 7. Notion (via MCP)

### Installation

```bash
npm install -g @anthropic/mcp-notion
```

### Authentication

1. Create Notion integration at https://www.notion.so/my-integrations
2. Get the API key
3. Share databases/pages with integration

### Configuration

Add to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["@anthropic/mcp-notion"],
      "env": {
        "NOTION_API_KEY": "secret_..."
      }
    }
  }
}
```

### Verification

In Claude Code:
- "Search my Notion for [topic]"
- "List my Notion databases"

---

## 8. Slack

### Option A: slack-cli

```bash
# Install
pip install slack-cli

# Authenticate (requires Slack token)
export SLACK_TOKEN=xoxb-...

# List channels
slack-cli channels

# Send message
slack-cli send -c general "Hello"
```

### Option B: Slack MCP

Similar to Notion setup with MCP server.

---

## Integration Status Template

After setup, update TOOLS.md with status:

```markdown
## Integration Status

| Service | Tool | Status | Last Tested |
|---------|------|--------|-------------|
| Calendar | gog | ✅ Working | [DATE] |
| Email | gog | ✅ Working | [DATE] |
| iMessage | python | ✅ Working | [DATE] |
| GitHub | gh | ✅ Working | [DATE] |
| Browser | Playwright | ✅ Working | [DATE] |
| Notion | MCP | ⚠️ Limited | [DATE] |
| Slack | - | ❌ Not configured | - |
```

---

## Testing All Integrations

Run this checklist after setup:

```bash
# Calendar
gog calendar events --days 1

# Email
gog gmail search "is:unread" --max 5

# GitHub
gh auth status

# iMessage (if configured)
python3 skills/imessage/recent.py

# Browser (in Claude Code)
# "Navigate to example.com and take a screenshot"
```

---

## Common Issues

### "Command not found"

```bash
# Check if installed
which [command]

# Check PATH
echo $PATH

# Reinstall
brew reinstall [package]
```

### "Permission denied"

```bash
# Make script executable
chmod +x [script.py]

# Grant Full Disk Access (macOS)
# System Preferences > Security > Privacy > Full Disk Access
```

### "Authentication expired"

```bash
# Re-authenticate
gog auth login
gh auth login
```

---

*Start with calendar and email. Add more integrations as you need them.*
