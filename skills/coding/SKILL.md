---
name: coding
description: Protocol for code-related work including development, review, debugging, and documentation. Use when user asks to write, review, or debug code.
---

# Coding Skill

> Protocol for code-related work including development, review, debugging, and documentation.

## Trigger

- User asks to write, review, or debug code
- Task involves development work
- PR review needed
- Manual: "help with [coding task]"

---

## GitHub Integration

**Account:** [GITHUB_USERNAME]
**Tool:** gh CLI

### Common Commands

```bash
# Check auth status
gh auth status

# List repos
gh repo list

# View PR
gh pr view [NUMBER]

# Create PR
gh pr create --title "Title" --body "Description"

# List issues
gh issue list

# View notifications
gh api notifications
```

---

## Code Work Protocol

### Before Writing Code

1. **Understand the task**
   - What problem are we solving?
   - What are the constraints?
   - What does success look like?

2. **Check existing code**
   - Read relevant files first
   - Understand existing patterns
   - Note conventions in use

3. **Plan the approach**
   - For non-trivial changes, outline first
   - Consider edge cases
   - Think about testing

### While Writing Code

1. **Match existing style**
   - Follow project conventions
   - Use consistent naming
   - Match indentation and formatting

2. **Keep changes focused**
   - One logical change per commit
   - Don't mix refactoring with features
   - Avoid unrelated changes

3. **Write clean code**
   - Self-documenting names
   - Comments only where non-obvious
   - Simple over clever

### After Writing Code

1. **Test the change**
   - Run existing tests
   - Test manually if needed
   - Check edge cases

2. **Review before committing**
   - Re-read the diff
   - Remove debugging code
   - Check for sensitive data

---

## PR Creation Protocol

When creating PRs:

1. Clear, descriptive title (under 70 chars)
2. Summary of what changed and why
3. Test plan or how to verify
4. Keep PRs focused and reviewable

---

## Autonomy Boundaries

```yaml
autonomous:
  - Read code
  - Research solutions
  - Write code (locally)
  - Run tests
  - Create branches

needs_approval:
  - Create PRs
  - Merge PRs
  - Push to shared branches

never_without_asking:
  - Force push
  - Delete branches
  - Deploy to production
  - Modify CI/CD
```

---

## Configuration

```yaml
github:
  account: [GITHUB_USERNAME]
  tool: gh

code_style:
  match_existing: true
  prefer_simple: true

testing:
  run_before_commit: true
  require_passing: true
```

---

*Code represents ideas made concrete. Write code that's easy to read, understand, and maintain.*
