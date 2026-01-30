---
name: browser-automation
description: Browser control for web tasks using snapshot-action pattern. Use when task requires website interaction and no API is available.
---

# Browser Automation Skill

> When and how to use browser control for tasks. Snapshot → action pattern for reliable automation.

## Trigger

- Task requires interaction with a website
- No API available for the action needed
- Manual: "go to [site] and do X"
- Login-required actions

## Entry Point Checklist

1. **Evaluate: Browser vs API**
   - Is there an API? Use API first.
   - Is browser the only option?

2. **Open/Navigate to Target**
   - Use appropriate profile
   - Navigate to URL

3. **Snapshot → Understand → Act**
   - Take snapshot to see current state
   - Identify elements needed
   - Perform actions

4. **Verify Result**
   - Snapshot after action
   - Confirm expected outcome

---

## When to Use Browser vs API

```
PREFER API when:
  - Official API exists
  - API is documented
  - API provides needed data/actions
  - More reliable than scraping
  
USE BROWSER when:
  - No API available
  - Action requires visual interaction
  - Site blocks API access
  - One-off task not worth API setup
  - Login-protected content
```

**Examples:**

| Task | Method | Why |
|------|--------|-----|
| Get GitHub issues | API (`gh`) | Official CLI exists |
| Check bank balance | Browser | No API, login required |
| Post to Twitter/X | Browser | API limited/paid |
| Read documentation | `web_fetch` | Just reading, no interaction |
| Fill web form | Browser | Interactive elements |
| Search Google | `web_search` | Dedicated tool exists |

---

## Browser Profiles

Configure profiles for different use cases:

```yaml
profiles:
  [PROFILE_1]:
    purpose: [Description]
    login_state: [What's logged in]
    notes: [Any special handling]
    
  [PROFILE_2]:
    purpose: [Description]
    login_state: [What's logged in]
```

**Example:**
```yaml
profiles:
  clawd:
    purpose: Managed browser for automation
    login_state: None by default
    notes: Agent-controlled, isolated
    
  chrome:
    purpose: User's actual Chrome via extension
    login_state: All user accounts
    notes: Use for sites requiring user's login
```

---

## The Snapshot → Action Pattern

This is the core pattern for reliable browser automation:

```
1. SNAPSHOT
   - See what's on screen
   - Get element references
   
2. UNDERSTAND
   - Parse the snapshot
   - Identify target elements
   - Plan action sequence
   
3. ACT
   - Perform single action
   - Use element references from snapshot
   
4. VERIFY
   - Snapshot again
   - Confirm action succeeded
   - Decide next step
```

### Why This Pattern?

- Web pages change dynamically
- Elements may not be where expected
- Verifying each step catches errors early
- References from snapshot are accurate

### Example Flow

```
Task: Log into example.com

1. browser:open → example.com
2. browser:snapshot → See login form
3. browser:act → type email in email field
4. browser:act → type password in password field
5. browser:act → click login button
6. browser:snapshot → Verify logged in (look for dashboard/profile)
```

---

## Browser Commands

### Opening & Navigation

```
# Open a URL
browser action=open targetUrl="[URL]" profile="[PROFILE]"

# Navigate existing tab
browser action=navigate targetUrl="[URL]"

# Take snapshot to see page
browser action=snapshot
```

### Actions

```
# Click an element
browser action=act request='{"kind": "click", "ref": "[ELEMENT_REF]"}'

# Type text
browser action=act request='{"kind": "type", "ref": "[ELEMENT_REF]", "text": "[TEXT]"}'

# Press key
browser action=act request='{"kind": "press", "key": "Enter"}'

# Fill form field
browser action=act request='{"kind": "fill", "ref": "[ELEMENT_REF]", "text": "[TEXT]"}'
```

### Element References

From snapshots, elements have references like:
- `e12` - Element reference by number
- Use the reference from the snapshot output

---

## Login Handling

### Sites Already Logged In (via chrome profile)

```
IF user needs their authenticated session:
  USE profile="chrome"
  User must have Chrome extension attached
  Their login state is available
```

### Sites Needing Fresh Login

```
IF agent needs to log in:
  CHECK for stored credentials (securely)
  OR ask user for credentials
  NEVER store passwords in plain text
  
  HANDLE 2FA:
    Alert user: "2FA required, please complete on your device"
    Wait for user confirmation
```

### Session Persistence

```
FOR managed profile (clawd):
  Sessions persist in profile
  May need re-login periodically
  
FOR chrome relay:
  Uses user's existing sessions
  No login needed if user logged in
```

---

## Site-Specific Configurations

```yaml
# Configure commonly automated sites

sites:
  [SITE_1]:
    url: [URL]
    profile: [which profile to use]
    login_required: [yes/no]
    login_url: [login page if needed]
    notes: [any quirks]
    
  [SITE_2]:
    url: [URL]
    # etc.
```

**Example:**
```yaml
sites:
  bank:
    url: https://bank.example.com
    profile: chrome
    login_required: yes
    notes: Always triggers 2FA
    
  analytics:
    url: https://analytics.example.com
    profile: clawd
    login_required: yes
    login_url: https://analytics.example.com/login
```

---

## Error Handling

```
IF page doesn't load:
  CHECK network status
  RETRY once
  IF still fails: report to user
  
IF element not found:
  RE-SNAPSHOT to get current state
  LOOK for alternative element
  IF still not found: report to user
  
IF action fails:
  SNAPSHOT to see current state
  ASSESS what went wrong
  DECIDE: retry, alternative approach, or report
  
IF CAPTCHA appears:
  ALERT user: "CAPTCHA required"
  WAIT for manual completion
  CONTINUE after user confirms
```

---

## Autonomy Boundaries

### Agent Can Do Autonomously

```
□ Navigate to public pages
□ Read information from pages
□ Fill forms (without submitting critical ones)
□ Search within sites
□ Gather data for research
```

### Requires Human Approval

```
□ Submit forms that make commitments
□ Make purchases
□ Send messages/communications
□ Delete content
□ Change account settings
□ Any financial actions
```

---

## Dependencies

- Browser control capability (Clawdbot browser tool)
- Profiles configured
- Chrome extension for relay profile (if using)

## Output Format

**After Browser Task:**
```
🌐 Browser Task Complete

Site: [site name]
Action: [what was done]
Result: [success/failure]
Screenshot: [if relevant]

[Any data extracted or confirmation of action]
```

---

## Configuration

```yaml
# Browser Automation Configuration

# Timeouts
timeouts:
  action_timeout: [ACTION_TIMEOUT]  # seconds, default: 30
  page_load_timeout: [PAGE_LOAD_TIMEOUT]  # seconds, default: 60
```

---

## State

Generally no persistent state needed. Each automation is independent.

If tracking multi-step workflows, use task files.

---

*Browser automation is powerful but fragile. Prefer APIs when available. When using browser, follow snapshot → action pattern for reliability.*
