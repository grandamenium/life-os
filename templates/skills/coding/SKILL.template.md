---
name: coding
description: Git workflow, testing, and code change protocols. Safe development practices with human approval for production. Use when user asks to write, review, debug, or refactor code.
---

# Coding Skill

> Git workflow, testing, and code change protocols. Safe development practices with human approval for production.

## Trigger

- Task involves code changes
- Bug fix needed
- Feature development
- Refactoring work
- Manual: "implement X" or "fix Y"

## Entry Point Checklist

1. **Understand the Change**
   - What needs to be built/fixed?
   - Which repository?
   - What's the scope?

2. **Branch and Implement**
   - Create feature branch
   - Make changes
   - Test locally

3. **Commit and Push**
   - Clear commit messages
   - Push branch

4. **Request Review**
   - Create PR or notify human
   - Never merge to main/production without approval

---

## Git Workflow

### Standard Flow

```bash
# 1. Start from updated main
git checkout main
git pull origin main

# 2. Create feature branch
git checkout -b [BRANCH_PREFIX]/[description]
# Example: feature/add-user-auth

# 3. Make changes
# [edit files]

# 4. Commit with clear message
git add -A
git commit -m "[type]: [description]"

# 5. Push branch
git push origin [branch-name]

# 6. Create PR (or notify for review)
gh pr create --title "[description]" --body "[details]"
```

### Branch Naming

```
[BRANCH_PREFIX]/[description]

Prefixes:
  feature/  - New functionality
  fix/      - Bug fixes
  refactor/ - Code restructuring
  docs/     - Documentation only
  chore/    - Maintenance, dependencies
```

### Commit Messages

```
[type]: [brief description]

[optional body with details]

Types:
  feat:     New feature
  fix:      Bug fix
  refactor: Code change that neither fixes nor adds
  docs:     Documentation only
  style:    Formatting, no code change
  test:     Adding tests
  chore:    Maintenance
```

**Examples:**
```
feat: add email notification on signup
fix: resolve crash when user has no avatar
refactor: extract validation logic to separate module
docs: update API documentation for /users endpoint
```

---

## Testing Protocol

```
BEFORE creating PR:

  1. RUN unit tests
     [TEST_COMMAND]
     # Example: npm test, pytest, cargo test
     
  2. RUN linting
     [LINT_COMMAND]
     # Example: npm run lint, ruff check
     
  3. TEST manually
     - Does the change work as expected?
     - Edge cases handled?
     - No obvious regressions?
     
  4. CHECK types (if applicable)
     [TYPE_CHECK_COMMAND]
     # Example: tsc --noEmit, mypy
```

### If Tests Fail

```
IF tests fail:
  FIX the issue
  RE-RUN tests
  DO NOT proceed until green
  
IF test is flaky/unrelated:
  NOTE in PR description
  DO NOT skip without documenting
```

---

## Human Approval Requirements

### Always Requires Human Approval

```
CRITICAL - Never do without explicit approval:

  □ Merge to main/master branch
  □ Deploy to production
  □ Database migrations
  □ Delete data or resources
  □ Change authentication/security
  □ Modify payment processing
  □ Update production environment variables
  □ Changes affecting user data
```

### Agent Can Do Autonomously

```
SAFE - Agent can proceed:

  □ Create feature branches
  □ Write and commit code
  □ Push to feature branches
  □ Create draft PRs
  □ Run tests
  □ Fix linting issues
  □ Update documentation
  □ Refactor internal code
  □ Add tests
```

### Request Approval Format

```
🔧 Code Change Ready for Review

**Repo:** [REPOSITORY_NAME]
**Branch:** [branch-name]
**PR:** [link if created]

**What Changed:**
- [Summary of changes]

**Testing:**
- ✅ Unit tests pass
- ✅ Lint checks pass
- ✅ Manual testing done

**To merge:** Reply "merge" or review PR directly

**Changes I WON'T make without your approval:**
- Merge to main
- Deploy to production
```

---

## Repository Configuration

```yaml
# Configure these for each repo you work in

repositories:
  [REPO_1_NAME]:
    path: [PATH_TO_REPO]
    main_branch: main
    test_command: [TEST_COMMAND]
    lint_command: [LINT_COMMAND]
    type_check: [TYPE_CHECK_COMMAND]
    language: [LANGUAGE]
    conventions:
      - [CONVENTION_1]
      - [CONVENTION_2]
      
  [REPO_2_NAME]:
    path: [PATH_TO_REPO]
    main_branch: master
    # etc.
```

**Example:**
```yaml
repositories:
  webapp:
    path: ~/code/webapp
    main_branch: main
    test_command: npm test
    lint_command: npm run lint
    type_check: tsc --noEmit
    language: TypeScript
    conventions:
      - Use functional components
      - Prefer named exports
      - Tailwind for styling
```

---

## Code Style Guidelines

Follow existing patterns in the codebase:

```
WHEN writing code:
  
  1. MATCH existing style in the file/project
  2. FOLLOW language conventions
  3. KEEP changes minimal and focused
  4. ADD comments for non-obvious logic
  5. HANDLE errors appropriately
  6. CONSIDER edge cases
```

### Language-Specific Notes

**[LANGUAGE_1]:**
- [Convention]
- [Convention]

**[LANGUAGE_2]:**
- [Convention]
- [Convention]

---

## Pull Request Template

```markdown
## Description
[What does this PR do?]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring
- [ ] Documentation

## Testing
- [ ] Unit tests added/updated
- [ ] Manual testing completed
- [ ] All tests passing

## Checklist
- [ ] Code follows project style
- [ ] Self-reviewed the changes
- [ ] No sensitive data exposed
- [ ] Documentation updated if needed

## Screenshots (if UI change)
[Add screenshots]

## Notes for Reviewer
[Any context helpful for review]
```

---

## Handling Production Issues

```
IF production issue detected:

  1. ASSESS severity
     - Users affected?
     - Data at risk?
     - Service down?
     
  2. ALERT human immediately (if severe)
     
  3. INVESTIGATE
     - Check logs
     - Reproduce if possible
     - Identify root cause
     
  4. PROPOSE fix
     - Create branch
     - Implement fix
     - Test
     
  5. REQUEST urgent review
     - Flag as production issue
     - Wait for approval before merge/deploy
     
  NEVER hotfix production without human approval
```

---

## Dependencies

- Git installed and configured
- GitHub CLI (`gh`) for PR creation (optional)
- Project-specific tools installed
- Repository access configured

## Output Format

**Task Completion:**
```
✅ Code change complete

Branch: feature/add-user-validation
Commits: 3
Files changed: 5

Tests: All passing
Lint: Clean

Awaiting review: [PR link or "notify when ready to review"]
```

---

## State

Track coding work in task files and git history. No separate state file needed.

---

*The rule: Agent writes code, human approves merges and deploys.*
