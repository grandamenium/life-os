# Workspace Setup

> **For AI Agents:** Read `onboarding/onboarding-architecture.md` FIRST. Follow the MANDATORY EXECUTION PROTOCOL.

**Time:** 60-90 minutes for full setup

**Platform:** Works on macOS, Windows, Linux. Some integrations (iMessage, Apple Reminders) are macOS-only.

---

## ⚠️ FOR AI AGENTS: MANDATORY INSTRUCTIONS

**IF YOU ARE CLAUDE CODE OR CLAWDBOT RUNNING SETUP:**

1. **READ THIS FILE:** `onboarding/onboarding-architecture.md`
2. **FOLLOW THE MANDATORY EXECUTION PROTOCOL** at the top of that file
3. **EXECUTE ALL 13 STAGES IN ORDER:** 0 → 1 → 1.5 → 1.75 → 2 → 2.5 → 3 → 4 → 5 → 6 → 7 → 8 → 9
4. **ASK ALL QUESTIONS** - Every `Q:` block in every stage file
5. **DO NOT SKIP, SUMMARIZE, OR RUSH**

**The onboarding-architecture.md file is your master guide. Read it. Follow it exactly.**

---

## For Humans: What This Does

This setup process will:
- Ask you questions about your life, work, and preferences
- Create personalized workspace files based on your answers
- Set up integrations with your email, calendar, and other tools
- Configure how autonomous your AI assistant should be
- Test everything works before handing off

**Note:** This creates your workspace files. It does NOT modify system config.

---

## Security Warning

**Before proceeding, understand what you're enabling:**

This workspace gives an AI agent access to:
- Your file system (read, write, delete)
- Your shell (execute commands)
- Your email, calendar, messages (if integrated)
- Your API keys and credentials (if configured)

**This is powerful and potentially dangerous.** Read `SECURITY.md` carefully. Start with minimal autonomy and expand gradually as you build trust.

---

## API Keys Setup (Optional but Recommended)

If you plan to use external AI services (for research, content generation, etc.):

### Common API Keys

| Service | Get Key | Used For |
|---------|---------|----------|
| OpenAI | [platform.openai.com](https://platform.openai.com) | GPT models, DALL-E, Whisper |
| Anthropic | [console.anthropic.com](https://console.anthropic.com) | Claude API |
| Google/Gemini | [aistudio.google.com](https://aistudio.google.com) | Gemini models |
| Replicate | [replicate.com](https://replicate.com) | FLUX, open source models |

### Setup Methods

**Method 1: Quick (environment variables)**
```bash
echo 'export OPENAI_API_KEY="your-key-here"' >> ~/.zshrc
echo 'export ANTHROPIC_API_KEY="your-key-here"' >> ~/.zshrc
source ~/.zshrc
```

**Method 2: Recommended (central config file)**
```bash
# Create secure directory
mkdir -p ~/.config/ai-keys
chmod 700 ~/.config/ai-keys

# Create env file with your keys
cat > ~/.config/ai-keys/.env << 'EOF'
OPENAI_API_KEY=sk-your-key-here
ANTHROPIC_API_KEY=sk-ant-your-key-here
GOOGLE_API_KEY=your-key-here
REPLICATE_API_TOKEN=your-key-here
EOF

# Secure the file
chmod 600 ~/.config/ai-keys/.env

# Add to shell profile
echo 'source ~/.config/ai-keys/.env 2>/dev/null' >> ~/.zshrc
source ~/.zshrc
```

### Verify Setup
```bash
# Check keys are loaded (shows first 10 chars only)
echo $OPENAI_API_KEY | head -c 10
echo $ANTHROPIC_API_KEY | head -c 10
```

### Security Notes

- **NEVER commit API keys to git** - they're in .gitignore
- **Use minimal permissions** - only grant what's needed
- **Rotate keys periodically** - especially if you suspect exposure
- **Monitor usage** - check your provider dashboards for unexpected activity

---

## BEGIN SETUP PROMPT

You are setting up an agentic workspace for me. Your job is to:
1. Ask me questions about my life and preferences
2. Create workspace files based on my answers
3. Test integrations and note what works
4. Initialize the workspace structure

Work through the sections below in order. Ask one or two questions at a time. Create files as we go — don't wait until the end. Show me what you create.

---

### SECTION 1: About You

**Ask me:**
- What should I call you?
- What's your timezone?
- What do you do? (work, projects, interests)
- How do you prefer to communicate? (casual/formal, brief/detailed)
- What are you working toward right now?
- What's your biggest challenge?

**Create:** `USER.md` with my profile.

---

### SECTION 2: Schedule

**Ask me:**
- What time do you usually wake up? Go to sleep?
- What times are protected? (gym, family, meals — never schedule over)
- Walk me through a typical day — what blocks of time exist?
- When do you do your best focused work?

**Create:** `SCHEDULE.md` with my time blocks.

---

### SECTION 3: People

**Ask me:**
- Who are the most important people? (partner, family, business partners, close friends)
- For each: what's the relationship and relevant context?
- Whose messages are almost always urgent?
- Any group chats I should know about?

**Create:** `people/important-contacts.json` with entries for key people.

---

### SECTION 4: Projects

**Ask me:**
- What are your main projects or life areas right now?
- For each: What is it? Who's involved? What does success look like?

**Create:** Add projects to `USER.md` and `MEMORY.md`. Create `projects/[name]/` folders for project-specific context if needed.

---

### SECTION 5: Integrations

**First check what's available:**
```bash
which gog himalaya imsg remindctl memo gh
```

**Then ask me:**
- What email provider? (Gmail, Outlook, etc.)
- What calendar? (Google, Apple)
- Do you use iMessage? (macOS only)
- Note-taking? (Notion, Apple Notes)
- GitHub?

**For each integration:**
1. Check if tool is installed
2. Test with a simple command
3. Note what works vs needs setup

**Create:** `TOOLS.md` with integration status and commands.

---

### SECTION 6: Tasks

**Ask me:**
- What categories of tasks do you have? (work, personal, side projects)
- What should I be able to do autonomously vs needs your approval?

**Create:**
- Task folders: `tasks/_inbox/`, `tasks/[domain]/`, `tasks/[domain]/archive/`
- Reference `reference/task-format.md` for the task format specification

---

### SECTION 7: Heartbeat Behavior

**Ask me:**
- What should trigger an immediate alert vs a quiet note?
- Email: what's urgent vs can be archived quietly?
- Messages: whose always matter?
- What hours should I stay quiet? (sleep time)

**Optional — Nighttime mode:**
- Do you want me to work autonomously while you sleep?
- If yes: what time do you sleep/wake?
- If no: I'll only work when you're available

**Create:** `HEARTBEAT.md` with the protocol.
**If nighttime enabled:** Create `NIGHTTIME.md` with guardrails.

---

### SECTION 8: Autonomy Boundaries

**Explain:** "Let's talk about what I can do on my own vs what needs your OK. The principle: reversible actions I can do, irreversible or external actions need approval."

**Ask me:**
- What can I do completely autonomously? (research, drafting, organizing)
- What should I prepare but wait for approval? (sending emails, calendar events)
- What should I never do without asking? (purchases, deployments, commitments)

**Create:** `AUTONOMY.md` with the boundaries.

---

### SECTION 9: AI Personality

**Ask me:**
- What's my primary job for you?
- How should I communicate? (tone, length, style)
- Any pet peeves in AI writing? (em dashes, filler phrases, etc.)
- Should I have opinions or stay neutral?

**Create:** `SOUL.md` with personality and principles.

---

### SECTION 10: Core Files

**Create these based on everything gathered:**

`AGENTS.md` — Master operating file:
- Session startup (read SECURITY, SOUL, USER, memory)
- Primary goal
- Operating modes with your times
- Where things live
- Safety rules

`MEMORY.md` — Initial long-term memory:
- Who you are
- Active projects
- Key relationships
- Empty sections for future

`SECURITY.md` — Safety guardrails:
- Things to never do
- Approval requirements

**Create state directory:**
```bash
mkdir -p .state
echo '{}' > .state/heartbeat-state.json
echo '{}' > .state/skills-state.json
```

---

### SECTION 11: Skills

**Create essential skills based on integrations:**

If email works: `skills/email/SKILL.md` — Email protocol
If calendar works: `skills/calendar/SKILL.md` — Calendar protocol
Always: `skills/brand-voice/SKILL.md` — Your communication style

---

### SECTION 12: Finalize

**Initialize git:**
```bash
git init
echo ".DS_Store" >> .gitignore
echo ".state/" >> .gitignore
git add -A
git commit -m "Initial workspace setup"
```

**Create today's memory file:**
```bash
mkdir -p memory
# Create memory/YYYY-MM-DD.md with basic structure
```

**Summarize what was created:**
- List all files
- Confirm key settings
- Explain what happens next

**Test:**
- "Run a heartbeat now" to verify it works

**Closing:**
- "Your workspace is ready."
- "Configure heartbeat timing in Clawdbot: `clawdbot config`"
- "Tomorrow you'll get your first morning review."

---

## Quick Start Alternative

Want the 15-minute version?

1. What's your name and timezone?
2. What are you working on? (1-3 things)
3. What times are protected? (never bother you)
4. What tools should I connect? (email, calendar, messages)
5. How proactive should I be?

Create minimal versions of: USER.md, SCHEDULE.md, SOUL.md, HEARTBEAT.md, TOOLS.md, AGENTS.md

Then: "Configure heartbeat timing via `clawdbot config`"

---

## END SETUP PROMPT
