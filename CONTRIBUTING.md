# Contributing to SuperBenefit

Thank you for your interest in contributing! This guide covers workflows for both human and AI contributors.

## Quick Start

1. Check existing issues or create one describing your proposed change
2. Fork the repo and create a branch from `main`
3. Make your changes following our conventions
4. Submit a PR linking the relevant issue

## Specs

Specs live in the repo they belong to, as GitHub issues in that repo. Link the spec issue from your pull request.

## For Human Contributors

### Commit messages

Use imperative mood: "Add feature" not "Added feature"

```
type(scope): subject

body (optional)

Closes #123
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Code style

- Follow existing patterns in the codebase
- Run linters before committing
- Add tests for new functionality

### Pull requests

- Create PR when implementation is complete (or ready for review)
- Link the related issue with `Closes #123`
- Fill out the PR template completely
- Keep PRs focused on a single concern
- Respond to review feedback promptly

## For AI Contributors

AI agents (Claude Code, GitHub Copilot, etc.) are welcome contributors! Follow these guidelines:

### Before starting work

1. Read the issue description and any linked specs
2. Read the repo's `AGENTS.md` if it has one

### Creating PRs

1. Create branch if not already on one
2. Commit changes with descriptive messages
3. Create PR using the template
4. Link the issue

### Submitting changes

1. Ensure all tests pass
2. Fill out the PR template (AI-generated summaries are fine)
3. Reference the spec if one exists
4. Flag any deviations from the original spec

### AI-specific conventions

- Prefix AI-generated commits with `[ai]` if helpful for tracking
- Include tool/model info in PR description (optional but appreciated)
- Don't modify files outside the issue scope without discussion

## Issue Guidelines

### Bug reports

Include:
- Steps to reproduce
- Expected vs actual behavior
- Environment details
- Error messages/logs

### Feature requests

Include:
- Problem statement (what's the pain point?)
- Proposed solution
- Alternatives considered
- Who benefits

### Tasks

Include:
- Clear acceptance criteria
- Links to related specs/issues
- Estimated complexity (S/M/L)

## Getting Help

- Open a [Discussion](../../discussions) for questions
- Tag `@maintainers` for urgent issues
- Check existing issues before creating new ones

## Recognition

All contributors (human and AI) are recognized in release notes. AI contributions are attributed to the human who initiated the work.
