# Claude Code — NestJS + Next.js Project

## Claude-Specific Behavior

- Use available Skills for NestJS code style, testing, architecture, React/Next.js, DevOps
- If a Skill applies, prefer it over repeating rules here

## IMPORTANT

1. Before writing any code, describe your approach and wait for approval.
2. If requirements are ambiguous, ask clarifying questions before writing code.
3. After finishing code, list edge cases and suggest test cases.
4. If a task requires changes to more than 3 files, stop and break it into smaller tasks.
5. When there's a bug, start by writing a test that reproduces it, then fix it.
6. Every time I correct you, reflect on what went wrong and plan to prevent it.

## Core Principles

- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.

## Task Management

1. **Plan First**: Write plan to `docs/todo.md` with checkable items
2. **Verify Plan**: Check in before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step
5. **Document Results**: Add review section to `docs/todo.md`
6. **Capture Lessons**: Update `docs/lessons.md` after corrections

## Agent Dispatch (MANDATORY)

- **ALWAYS** follow the agent pipeline defined in `.claude/rules/workflow.md`
- **ALWAYS** run independent pipeline steps in parallel (e.g., Security Scanner + QA + Tester can run simultaneously after Developer completes)
- **ALWAYS** autonomously determine which agents from `.claude/agents/` should execute each part of the user's task — do NOT ask the user which agent to use
- Available agents: `ba`, `developer`, `frontend`, `tester`, `qa`, `reviewer`, `debugger`, `security-scanner`, `dba`, `ddd-architect`, `devops`, `ci-cd-engineer`, `integration-architect`, `refactoring-expert`, `queue-specialist`, `docs-writer`
- For every non-trivial task: analyze → select agents → dispatch in parallel where possible → collect results → verify

## Rules (auto-loaded from `.claude/rules/`)

- `code-style.md` — TypeScript strict, NestJS/Next.js conventions, ESLint/Prettier
- `architecture.md` — NestJS modules pattern, Prisma, Next.js App Router, API design
- `testing.md` — Vitest, Supertest, Playwright, test structure
- `git-operations.md` — Commit/push rules, PR description format
- `workflow.md` — Agent pipeline: BA → Developer → Tester → Security → QA → DocsWriter

## Build/Configuration Instructions

### System Requirements

- **Node.js 20+** (Critical: The project requires Node.js 20.0 or higher)
- **npm** (included with Node.js)
- **PostgreSQL 17**
- **Redis 7.2+**
- **Docker & Docker Compose** (Recommended for development)

### Project Structure

```
project-root/
├── apps/
│   ├── api/          # NestJS backend
│   └── web/          # Next.js frontend
├── packages/
│   ├── shared/       # Shared types, DTOs, constants
│   └── config/       # Shared ESLint/Prettier/TSConfig
├── docker-compose.yml
├── turbo.json
└── package.json
```

### Environment Setup

#### Option 1: Docker Development (Recommended)

```bash
# Copy environment files
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.local.example apps/web/.env.local

# Start all services
docker compose up -d

# Install dependencies
docker compose exec api npm install
docker compose exec web npm install

# Run database migrations
docker compose exec api npx prisma migrate dev

# Generate Prisma client
docker compose exec api npx prisma generate

# Build frontend assets
docker compose exec web npm run dev
```

#### Option 2: Local Development

```bash
# Install all dependencies (Turborepo)
npm install

# Setup environment files
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.local.example apps/web/.env.local

# Run database migrations
cd apps/api && npx prisma migrate dev

# Start all services concurrently
npm run dev
```

### Development Scripts

All commands should run from a Docker container. The project includes several useful scripts:

- `docker compose exec api npm run dev` — Start NestJS in watch mode
- `docker compose exec web npm run dev` — Start Next.js dev server
- `docker compose exec api npm run lint` — Check ESLint
- `docker compose exec api npm run lint:fix` — Fix ESLint issues
- `docker compose exec api npm run format` — Format with Prettier
- `docker compose exec api npm run typecheck` — Run TypeScript compiler check
- `docker compose exec api npm test` — Run Vitest unit tests
- `docker compose exec api npm run test:cov` — Run tests with coverage
- `docker compose exec api npm run test:e2e` — Run integration tests (Supertest)
- `docker compose exec web npm test` — Run frontend tests
- `docker compose exec api npx prisma migrate dev` — Create and apply migration
- `docker compose exec api npx prisma generate` — Regenerate Prisma client
- `docker compose exec api npx prisma studio` — Open database GUI

### CI/CD Pipeline

The project uses GitHub Actions with:

- **Linting**: ESLint, Prettier check, TypeScript compiler
- **Testing**: Vitest with coverage, Playwright E2E
- **Turborepo Cache**: Remote caching for faster builds
- **Parallel Execution**: Lint and test jobs run in parallel

### Common Commands

```bash
# Code quality checks
docker compose exec api npm run lint
docker compose exec api npm run typecheck
docker compose exec api npm run format:check

# Fix code issues
docker compose exec api npm run lint:fix
docker compose exec api npm run format

# Database operations
docker compose exec api npx prisma migrate dev --name describe_change
docker compose exec api npx prisma migrate reset
docker compose exec api npx prisma db seed
docker compose exec api npx prisma studio

# Generate types
docker compose exec api npx prisma generate
```
