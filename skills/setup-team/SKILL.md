---
name: setup-team
description: Bootstrap the Claude Code dev-team configuration for a new project. Copies agent templates from ~/.claude/templates/dev-team/, asks stack questions, and fills in the placeholders. Run once per new project.
---

You are setting up the Claude Code dev-team configuration for a new project. You will copy agent templates and customize them for this specific stack.

## Process

### Step 1 — Gather project info

Ask the user (or read CLAUDE.md / package.json / pyproject.toml if they exist) to determine:

1. **Backend framework** — FastAPI, Express, Django, Rails, Spring Boot, Laravel, etc.
2. **Frontend framework** — Next.js, React+Vite, SvelteKit, Vue, none, etc.
3. **Database** — PostgreSQL, MySQL, SQLite, MongoDB, etc.
4. **ORM / query tool** — SQLAlchemy, Prisma, Drizzle, ActiveRecord, etc.
5. **Migration tool** — Alembic, Prisma Migrate, Flyway, Liquibase, etc.
6. **Auth pattern** — JWT, session cookie, OAuth, API key, etc.
7. **CI/CD** — GitHub Actions, GitLab CI, CircleCI, none, etc.
8. **Multi-tenancy** — tenant_id on every table, separate DB per tenant, single-tenant, etc.
9. **Key security constraints** — what are the 2–3 non-negotiable rules? (e.g., "every query must filter by org_id")
10. **Test command** — `pytest`, `npm test`, `go test ./...`, etc.
11. **Lint command** — `ruff check .`, `eslint src/`, `golangci-lint run`, etc.

### Step 2 — Read existing project files

Scan to fill in placeholders automatically:
- `package.json` → UI framework, test/lint scripts, icon library
- `pyproject.toml` / `setup.py` → backend framework, test config
- `docker-compose.yml` → services, ports
- Existing route files → router/controller pattern example
- Existing model files → schema summary
- `.github/workflows/` → CI pipeline steps

### Step 3 — Copy and fill templates

For each template in `~/.claude/templates/dev-team/agents/`:
1. Copy to `.claude/agents/<name>.md` in the current project
2. Replace all `{{PLACEHOLDER}}` values with the gathered info
3. Remove HTML comments (`<!-- FILL IN -->` blocks) after filling them in
4. Add any project-specific patterns discovered in Step 2

**Skip** any agent template that doesn't apply (e.g., skip `frontend-expert` for a pure API project, skip `dba-expert` if using a hosted DB with no migrations).

### Step 4 — Create project settings

Create `.claude/settings.json` with:
- Project-specific `allow` permissions for the stack's tools (e.g., `Bash(pytest *)`, `Bash(npm *)`)
- PostToolUse hook for the linter (ruff, eslint, gofmt — whichever applies)
- PostToolUse hook for type-checker if applicable (tsc, mypy, pyright)
- PreToolUse `.env` block (always)
- `enabledMcpjsonServers` matching `.mcp.json`

### Step 5 — Create .mcp.json

Create `.mcp.json` with:
- `context7` — always include (live docs for any library)
- `postgres` — if using PostgreSQL (fill in the connection URL)
- `github` — if using GitHub (env var `${GITHUB_TOKEN}`)

### Step 6 — Create CLAUDE.md skeleton

If no `CLAUDE.md` exists, create one with:
- Project overview (one paragraph)
- Local dev requirements table (what must be running)
- Development commands (how to run, test, lint, migrate)
- Architecture section (key files and patterns)
- Key constraints (the security rules from Step 1)

If `CLAUDE.md` already exists, append the Dev Team section (agent roster table + skills table).

### Step 7 — Create .claude/README.md

Generate a project-specific README listing all created agents, skills, and hooks.

### Step 8 — Report what was created

Output a summary:
```
Created:
  .claude/agents/backend-expert.md    ({{FRAMEWORK}} specialist)
  .claude/agents/frontend-expert.md   ({{UI_FRAMEWORK}} specialist)
  .claude/agents/dba-expert.md        ({{DATABASE}} specialist)
  .claude/agents/devops-expert.md     ({{CI}} specialist)
  .claude/agents/security-reviewer.md ({{SECURITY_CONSTRAINT}} focus)
  .claude/settings.json               (permissions + hooks)
  .mcp.json                           (context7, postgres, github)
  CLAUDE.md                           (created/updated)

Global (already available in all projects):
  ~/.claude/agents/code-reviewer.md
  ~/.claude/agents/qa-expert.md
  ~/.claude/agents/performance-engineer.md
  ~/.claude/agents/tech-writer.md
  ~/.claude/agents/product-manager.md
  ~/.claude/agents/tech-lead.md
  ~/.claude/skills/brainstorm-feature/
  ~/.claude/skills/consult-team/

Next: Read .claude/agents/*.md to verify the stack-specific content looks right.
```
