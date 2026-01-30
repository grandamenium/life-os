# Contributing to Agentic Workspace

Thank you for your interest in contributing to this project. This guide explains how to participate.

---

## Getting Started

### 1. Fork the Repository

Click the "Fork" button on GitHub to create your own copy of this repository.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/life-os.git
cd life-os
```

### 3. Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-description
```

---

## Types of Contributions

### Bug Fixes
- Found a broken reference? Typo? Logic error?
- Open an issue first to discuss, or submit a PR directly for small fixes

### Documentation Improvements
- Clarify confusing sections
- Add missing examples
- Fix outdated information

### New Features
- New skill templates
- Additional integrations
- Workflow improvements

### Template Enhancements
- Better placeholder organization
- Improved onboarding questions
- Enhanced examples

---

## Pull Request Process

### 1. Make Your Changes

- Keep changes focused and atomic
- Follow existing code style and formatting
- Update documentation if needed
- Test your changes with a fresh onboarding run if possible

### 2. Commit Guidelines

Use clear, descriptive commit messages:

```bash
git commit -m "Fix: Correct stage count in README.md"
git commit -m "Add: New skill template for Slack integration"
git commit -m "Docs: Clarify Docker setup instructions"
```

Prefixes:
- `Fix:` - Bug fixes
- `Add:` - New features or files
- `Docs:` - Documentation changes
- `Update:` - Modifications to existing features
- `Remove:` - Deletions

### 3. Push and Create PR

```bash
git push origin your-branch-name
```

Then open a Pull Request on GitHub with:
- Clear title describing the change
- Description of what and why
- Reference any related issues

### 4. Review Process

- Maintainers will review your PR
- Be responsive to feedback
- Make requested changes in new commits

---

## Code Style Guidelines

### Markdown Files
- Use proper heading hierarchy (# > ## > ### etc.)
- Keep lines under 120 characters when possible
- Use fenced code blocks with language identifiers
- Tables should be properly aligned

### Placeholders
- Use `[BRACKET_STYLE]` for user-configurable values
- Be consistent with existing placeholder names
- Document new placeholders in relevant files

### JSON Files
- Use 2-space indentation
- No trailing commas
- Include comments in accompanying .md files, not in JSON

### YAML Frontmatter (Skills)
- Always include `name:` and `description:` fields
- Description should include trigger conditions

---

## What Not to Submit

- Personal data or credentials (even examples)
- Changes specific to your personal setup
- Large binary files
- Unrelated changes bundled together

---

## Reporting Issues

### Bug Reports

Include:
- What you expected to happen
- What actually happened
- Steps to reproduce
- Your platform (ClawdBot/Claude Code)
- Relevant file contents or error messages

### Feature Requests

Include:
- Clear description of the feature
- Use case (why it's needed)
- Proposed implementation (if you have ideas)

---

## Development Setup

### Testing Changes

1. Run the full onboarding on a test workspace
2. Verify all stages complete without errors
3. Check that generated files match templates
4. Test with both ClawdBot and Claude Code if possible

### Validating JSON

```bash
# Check all JSON files are valid
find . -name "*.json" -exec jq . {} \; > /dev/null
```

### Checking for Placeholder Issues

```bash
# Find unfilled placeholders in non-template files
grep -r "\[.*\]" --include="*.md" . | grep -v "templates/" | grep -v "examples/"
```

---

## Questions?

- Open an issue for general questions
- Post in the Skool community for usage help
- Tag maintainers in PRs if you need guidance

---

## License

By contributing, you agree that your contributions will be licensed under the same license as this project.

---

*Thank you for helping improve this project!*
