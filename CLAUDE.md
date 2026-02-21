# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Repository Overview

**Status:** Newly initialized repository — no source code has been committed yet.

This CLAUDE.md will be updated as the project evolves. When code is added, document:
- Project purpose and high-level architecture
- Key dependencies and why they were chosen
- Any non-obvious design decisions

---

## Repository Structure

```
test1/
└── CLAUDE.md          # This file
```

As the project grows, update this section to reflect the actual layout, for example:

```
src/                   # Application source code
tests/                 # Test suite
docs/                  # Additional documentation
.github/workflows/     # CI/CD pipelines
```

---

## Development Workflow

### Branching Convention

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-generated work: `claude/<task-id>`

### Commit Messages

Use the imperative mood and keep the subject line under 72 characters:

```
Add user authentication endpoint
Fix null-pointer error in payment processor
Refactor database connection pooling
```

For larger changes, add a body after a blank line explaining *why*, not *what*.

### Pull Requests

- PRs should target `main` (or `develop` if one exists)
- Include a summary of changes and a testing checklist in the PR description
- Ensure CI passes before requesting review

---

## Commands

> **Note:** No build system has been configured yet. Add commands here as tooling is set up.

Common commands to document once configured:

| Purpose | Command |
|---------|---------|
| Install dependencies | `<to be defined>` |
| Run tests | `<to be defined>` |
| Lint / format | `<to be defined>` |
| Build | `<to be defined>` |
| Start dev server | `<to be defined>` |

---

## Coding Conventions

Document language- and framework-specific conventions here as code is added. Typical topics:

- **Formatting:** enforce via a tool (Prettier, Black, gofmt, rustfmt, etc.) — prefer formatter defaults over hand-rolled style rules
- **Linting:** configure a linter and treat warnings as errors in CI
- **Testing:** unit tests live next to source files *or* in a dedicated `tests/` directory — pick one and be consistent
- **Naming:** follow the idioms of the chosen language (snake_case for Python, camelCase for JS/TS, PascalCase for exported Go identifiers, etc.)
- **Error handling:** document the project's error-propagation strategy (exceptions, Result types, error codes, etc.)

---

## AI Assistant Guidelines

When working in this repository:

1. **Read before editing.** Always read a file before modifying it.
2. **Minimal changes.** Make only the changes required to complete the task. Do not refactor surrounding code unless asked.
3. **No speculative features.** Do not add error handling, abstractions, or future-proofing that was not requested.
4. **Test your work.** Run the test suite (once configured) after making changes and fix any failures before committing.
5. **Commit hygiene.** Stage specific files; never use `git add -A` blindly. Write a clear commit message.
6. **Branch discipline.** Always develop on the branch specified in the task. Never push to `main` directly.
7. **Security.** Do not introduce OWASP Top 10 vulnerabilities (SQLi, XSS, command injection, etc.). Do not commit secrets or credentials.
8. **Ask when uncertain.** If requirements are ambiguous or a decision has significant architectural impact, surface it rather than guessing.

---

## CI/CD

No CI/CD pipelines have been configured yet. When added, document:

- What triggers each workflow (push, PR, schedule)
- Required secrets / environment variables
- How to run CI checks locally before pushing

---

*Last updated: 2026-02-21*
