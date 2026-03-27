# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Is Paperclip

Paperclip is an open-source control plane for AI-agent companies. It orchestrates agent teams, task workflows, budgets, and organizational governance. The current build target is V1, defined in `doc/SPEC-implementation.md`.

## Tech Stack

- **Backend**: Node.js 20+ / Express 5 / TypeScript
- **Frontend**: React 19 / Vite 6 / Tailwind CSS 4 / shadcn/ui (Radix)
- **Database**: PostgreSQL 17 via Drizzle ORM (embedded PGlite in dev)
- **Auth**: better-auth (local_trusted mode for dev, authenticated mode for prod)
- **Package manager**: pnpm 9+ with workspaces
- **Testing**: Vitest 3 (unit/integration), Playwright (E2E)

## Common Commands

```sh
pnpm install              # Install all dependencies
pnpm dev                  # Watch mode: API at :3100, UI served on same origin
pnpm dev:once             # Single run without watching
pnpm build                # Build all packages
pnpm -r typecheck         # Full monorepo typecheck
pnpm test                 # Vitest watch mode
pnpm test:run             # Vitest single run (CI)
pnpm test:e2e             # Playwright E2E (headless)
pnpm test:e2e:headed      # Playwright E2E (visible browser)
```

### Database

```sh
pnpm db:generate          # Generate migration from schema changes
pnpm db:migrate           # Apply pending migrations
```

### Verification (run before claiming done)

```sh
pnpm -r typecheck && pnpm test:run && pnpm build
```

## Monorepo Structure

```
server/              Express REST API and orchestration services
ui/                  React + Vite board UI
cli/                 CLI tool (esbuild-bundled)
packages/db/         Drizzle schema, migrations, DB client
packages/shared/     Shared types, constants, validators, API path constants
packages/adapter-utils/  Adapter utilities
packages/adapters/   Agent adapters (claude-local, codex-local, cursor-local, gemini-local, openclaw-gateway, opencode-local, pi-local)
packages/plugins/    Plugin SDK, creator, examples
skills/              AI agent skill definitions
doc/                 Product specs and operational docs
tests/e2e/           Playwright E2E tests
scripts/             Dev runner, build, release, smoke tests
```

Workspace config: `pnpm-workspace.yaml`. Vitest projects: `packages/db`, `packages/adapters/opencode-local`, `server`, `ui`, `cli`.

## Architecture Essentials

**Company-scoped multi-tenancy**: Every domain entity belongs to a company. All routes/services enforce company boundaries.

**Actor model**: Two actor types — `board` (human operator, full control) and `agent` (AI agent with bearer API key, company-scoped). Agent keys are hashed at rest in `agent_api_keys`.

**Heartbeat orchestration**: The core execution loop in `server/src/services/heartbeat.ts` drives agent task assignment, status tracking, and cancellation.

**Adapter pattern**: Each agent type (Claude, Codex, Cursor, etc.) has a pluggable adapter in `packages/adapters/` exporting `.` (main), `./server`, `./ui`, and `./cli` entry points.

**Plugin system**: SDK at `packages/plugins/sdk/` (v1.0 stable). Server-side runtime manages lifecycle, worker pool, job scheduling, event bus, and tool dispatch. Plugin UI runs same-origin (not sandboxed).

**Contract sync requirement**: Changes to schema/API must propagate across all layers: `packages/db` → `packages/shared` → `server` → `ui`.

**Control-plane invariants to preserve**:
- Single-assignee task model
- Atomic issue checkout semantics
- Approval gates for governed actions
- Budget hard-stop auto-pause
- Activity logging for all mutations

## Database Change Workflow

1. Edit `packages/db/src/schema/*.ts`
2. Ensure new tables exported from `packages/db/src/schema/index.ts`
3. `pnpm db:generate` (compiles db package first, reads `dist/schema/*.js`)
4. `pnpm -r typecheck` to validate

Dev DB reset: `rm -rf data/pglite && pnpm dev`

## API Conventions

- Base path: `/api`
- Apply company access checks on all endpoints
- Enforce actor permissions (board vs agent)
- Write activity log entries for mutations
- Return consistent HTTP errors: 400/401/403/404/409/422/500

## Lockfile Policy

Do **not** commit `pnpm-lock.yaml` in PRs. CI owns the lockfile — pushes to master regenerate it automatically.

## Key Documentation

Read in order for full context:
1. `doc/GOAL.md` — Vision/mission
2. `doc/PRODUCT.md` — Product spec
3. `doc/SPEC-implementation.md` — V1 build contract
4. `doc/DEVELOPING.md` — Dev setup details
5. `doc/DATABASE.md` — Database guide
