# CLAUDE.md — AI Assistant Guide for `usstock`

This file provides context and conventions for AI assistants (Claude Code and similar) working in this repository.

---

## Project Overview

**Repository:** `cheerwang-ai/usstock`
**Status:** Freshly initialized — no source files exist yet.

This repository is intended for a US stock market-related application. The name `usstock` suggests functionality around US equities data, analysis, or trading workflows. Once the project is bootstrapped, this file should be updated to reflect the actual architecture and conventions.

---

## Repository State

As of the initial creation of this file, the repository contains:

- `.git/` — Git metadata only
- `CLAUDE.md` — This file

No source code, dependencies, tests, or configuration files have been committed yet.

---

## Development Branch

Active development happens on branches prefixed with `claude/`. The primary feature branch follows the pattern:

```
claude/claude-md-<session-id>
```

**Never push directly to `main` or `master`.** Open pull requests for review.

---

## Git Workflow

```bash
# Clone the repository
git clone http://<host>/git/cheerwang-ai/usstock

# Create a feature branch
git checkout -b claude/<feature-name>

# Stage and commit changes
git add <files>
git commit -m "feat: describe what was changed and why"

# Push to remote
git push -u origin claude/<feature-name>
```

### Commit Message Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Use case |
|--------|----------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `refactor:` | Code restructuring (no behavior change) |
| `docs:` | Documentation changes |
| `test:` | Adding or updating tests |
| `chore:` | Tooling, config, dependency updates |
| `perf:` | Performance improvements |

---

## Expected Project Structure (To Be Created)

Once the project is initialized, the layout will be documented here. A typical structure for a stock data application might look like:

```
usstock/
├── CLAUDE.md               # This file
├── README.md               # Human-facing project overview
├── .env.example            # Template for required environment variables
├── .gitignore
│
├── src/                    # Source code
│   ├── main.*              # Application entry point
│   ├── api/                # API routes / handlers
│   ├── models/             # Data models / schemas
│   ├── services/           # Business logic
│   └── utils/              # Shared utilities
│
├── tests/                  # Test suite
│   ├── unit/
│   └── integration/
│
├── scripts/                # Build, migration, and automation scripts
└── docs/                   # Additional documentation
```

Update this section once the actual structure is established.

---

## Environment Variables

Create a `.env` file from `.env.example` before running the project. **Never commit `.env` files** — only commit `.env.example` with placeholder values.

Expected variables (to be defined when project is bootstrapped):

```env
# Example — update as actual variables are known
DATABASE_URL=
API_KEY=
PORT=
```

---

## Running the Project

> **These sections are placeholders.** Update them once the tech stack is chosen and the project is initialized.

### Install Dependencies

```bash
# Node.js
npm install

# Python
pip install -r requirements.txt

# Go
go mod download
```

### Start Development Server

```bash
npm run dev        # Node/JS projects
python main.py     # Python projects
go run .           # Go projects
```

### Run Tests

```bash
npm test           # Node/JS
pytest             # Python
go test ./...      # Go
```

### Build for Production

```bash
npm run build      # Node/JS
go build -o app .  # Go
```

---

## Code Conventions

Until a linter/formatter config is committed, follow these general conventions:

- **Indentation:** 2 spaces for JS/TS/JSON/YAML; 4 spaces for Python/Go
- **Line length:** Max 100 characters
- **Naming:** `camelCase` for JS/TS, `snake_case` for Python, `CamelCase` for Go exported names
- **No commented-out code** in committed files — use git history instead
- **No secrets or API keys** committed to the repository

---

## AI Assistant Guidelines

When working in this repository, follow these rules:

1. **Read before editing.** Always read a file before modifying it.
2. **Minimal changes.** Only change what is necessary for the task. Do not refactor unrelated code.
3. **No speculative additions.** Do not add error handling, logging, or abstractions unless explicitly asked.
4. **Security first.** Never introduce SQL injection, XSS, command injection, or hardcoded credentials.
5. **Test coverage.** Add or update tests whenever new behavior is introduced.
6. **Keep this file updated.** When the project structure, stack, or workflows change, update `CLAUDE.md` to reflect the current state.
7. **Branching.** All work goes on a `claude/` prefixed branch. Never push to `main` directly.
8. **Commit often.** Make small, focused commits with descriptive messages.

---

## Updating This File

This file should be updated whenever:

- The tech stack or language is decided
- New dependencies are added
- The directory structure changes significantly
- New scripts or build steps are introduced
- Testing or linting conventions are established

---

*Last updated: 2026-03-09 — Initial creation for empty repository.*
