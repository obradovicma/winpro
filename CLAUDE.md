# CLAUDE.md — winpro (Window Pro)

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**Name:** winpro (Window Pro)
**Status:** Early-stage / bootstrapping — no source code yet.

The repository was initialized with a single commit containing only a `README.md`. All information below reflects the current state of the project; update this file as the project evolves.

## Repository Structure

```
winpro/
└── README.md      # Project stub (name and tagline only)
```

As source code, tests, configuration, and tooling are added, document them in the sections below.

## Development Workflow

### Branching

- Default branch: `main` (remote) / `master` (initial local)
- Feature branches use the pattern: `<author>/<description>-<id>` (e.g., `claude/add-claude-documentation-9jfDM`)
- Create a new branch for every feature, fix, or documentation change
- Never commit directly to `main`/`master`

### Commits

- Write short, imperative commit messages (e.g., `Add CLAUDE.md`, `Fix window resize bug`)
- Keep commits focused and atomic — one logical change per commit
- Push with tracking: `git push -u origin <branch-name>`

### Pull Requests

- Open a PR against `main` for every branch
- Include a clear description of what changed and why
- CI/linting results (once configured) must be green before merging

## Build & Test Commands

> These sections are placeholders. Fill them in once the project language/framework is chosen.

### Build

```bash
# TODO: add build command (e.g., make build, cargo build, npm run build)
```

### Test

```bash
# TODO: add test command (e.g., make test, cargo test, npm test)
```

### Lint / Format

```bash
# TODO: add lint/format commands
```

## Key Conventions

### For AI Assistants

- **Read before editing.** Always read a file before proposing changes to it.
- **Stay minimal.** Only make changes that are directly requested or clearly necessary. Do not refactor, add comments, or clean up surrounding code unless asked.
- **No speculative features.** Do not add configuration flags, feature toggles, or abstractions for hypothetical future requirements.
- **No security regressions.** Do not introduce command injection, SQL injection, XSS, or other OWASP Top 10 vulnerabilities.
- **Update this file.** When the project gains a language, framework, build system, or test suite, update the relevant sections above so they remain accurate.

### Code Style

> Fill in once language/framework is decided. For example:
> - Language: (TBD)
> - Formatter: (TBD)
> - Linter: (TBD)
> - Line length: (TBD)

## Git Remote

```
origin: obradovicma/winpro
```

## Contact / Ownership

Project by **obradovicma**. See the GitHub repository for issues and pull requests.
