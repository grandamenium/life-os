# Claude Code Skill Wrapper Template

> Template for converting workspace skills to Claude Code format with YAML front matter.

## Format

Claude Code skills use YAML front matter for discovery:

```yaml
---
name: [SKILL_NAME]
description: [DESCRIPTION]. Use when [TRIGGER_CONDITIONS].
---

[SKILL CONTENT]
```

## Example: Morning Review

```yaml
---
name: morning-review
description: Full daily briefing with calendar, email, tasks, and weather. Use when "morning review", "start the day", "daily briefing", or /morning-review.
---

# Morning Review

[Content from templates/skills/morning-review/SKILL.template.md]
```

## Example: Evening Review

```yaml
---
name: evening-review
description: End-of-day summary with accomplishments, context for tomorrow, and overnight planning. Use when "evening review", "end of day", "wrap up", or /evening-review.
---

# Evening Review

[Content from templates/skills/evening-review/SKILL.template.md]
```

## Key Fields

| Field | Purpose | Examples |
|-------|---------|----------|
| `name` | Identifier (lowercase-hyphenated) | `morning-review`, `email`, `research` |
| `description` | What it does + trigger conditions | Include common phrases that invoke it |

## Trigger Conditions to Include

For each skill, include natural language triggers:

| Skill | Trigger Phrases |
|-------|-----------------|
| morning-review | "morning review", "start the day", "daily briefing", "what's the plan" |
| evening-review | "evening review", "end of day", "wrap up", "nightly check-in" |
| email | "check email", "process inbox", "email" |
| tasks | "show tasks", "what needs doing", "priorities" |
| research | "research [topic]", "look into", "find out about" |

## Conversion Process

When converting a workspace skill to Claude Code format:

1. Read the SKILL.template.md from `templates/skills/[name]/`
2. Add YAML front matter with name and description
3. Replace placeholders (same as workspace version)
4. Write to `~/.claude/skills/[name].md`

## File Naming

- Workspace: `skills/morning-review/SKILL.md` (folder + file)
- Claude Code: `~/.claude/skills/morning-review.md` (single file)

The folder structure is flattened for Claude Code.
