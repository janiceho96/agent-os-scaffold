# Agent OS

Agent OS is a control center for creating, understanding, running, supervising, evaluating, and
improving AI agents.

This repository contains the completed Agent OS MVP milestones:

- `apps/web`: Next.js, React, TypeScript, and Tailwind frontend
- `apps/api`: FastAPI control-plane service with Alembic migration wiring
- `packages/shared`: shared TypeScript contracts and tests
- `docker-compose.yml`: production-like local PostgreSQL, Redis, API, worker, and web stack
- `Dockerfile.api`, `Dockerfile.worker`, `Dockerfile.web`: reproducible release images
- `.github/workflows/ci.yml`: formatting, lint, typecheck, migration, test, E2E, and image checks

The API now includes the registry, immutable versions, durable run/event lifecycle, bounded runtime
adapter, SSE stream, approvals, artifacts, context snapshots, evaluations, replay, health metrics,
and workflow/team endpoints. The web app includes catalog, identity, run timeline, approval inbox,
and workflow registry surfaces.

## Prerequisites

- Node.js 20+
- pnpm 10+
- Python 3.11–3.13 (the LangGraph/Pydantic compatibility layer does not support Python 3.14 yet)
- Docker Desktop, with the Docker daemon running for PostgreSQL migrations

## Quick start

```powershell
pnpm install
python -m pip install -r apps/api/requirements-dev.txt
Copy-Item .env.example .env
docker compose up -d postgres
pnpm db:migrate
pnpm dev
```

The API and worker runtime dependencies are pinned with hashes in
`apps/api/requirements.lock`; the development requirements include that lock. Regenerate it
after intentionally changing `apps/api/requirements.txt` with:

```powershell
uv pip compile apps/api/requirements.txt --python-version 3.12 --universal --generate-hashes --output-file apps/api/requirements.lock
```

The production Dockerfiles install the lock with `pip --require-hashes`; CI performs the same
hash verification before installing development tools.

After building the production-like images, generate local CycloneDX supply-chain evidence with
the pinned Trivy container:

```powershell
pnpm sbom:generate
```

The command writes workspace and API/worker/web image SBOMs under `artifacts/sbom/` (which is
excluded from the filesystem scan). Do not treat a local SBOM as a substitute for hosted license,
dependency-policy, or provenance review.

The web app runs at `http://localhost:3000` and the API health endpoint is
`http://localhost:8000/health`.

For a production-like local stack, run:

```powershell
docker compose build api worker web
docker compose up -d postgres redis api worker web
Invoke-WebRequest http://localhost:8000/ready
```

`/health` is process liveness; `/ready` and `/health/ready` verify PostgreSQL and Redis. The
operations and backup/restore runbook is in [`docs/OPERATIONS.md`](./docs/OPERATIONS.md), and the
evidence-backed release score is maintained in [`14-PRODUCTION-READINESS.md`](./14-PRODUCTION-READINESS.md).
`pnpm readiness:check` parses that ledger and fails closed unless the score reaches 95/100 and
every hard gate is marked Pass or Verified; use `--report-only` while local/hosted evidence is
still incomplete.

Useful operator pages are `/agents`, `/research`, `/runs`, `/approvals`, and `/workflows`.

The `/research` page bootstraps five published specialist agents and runs them as a bounded team:
Research Lead, Source Scout, Research Analyst, Fact Checker, and Report Writer. Enter a topic to
watch durable handoffs and receive a cited Markdown report. Public source access is read-only and
passes through the runtime policy check; if live retrieval is unavailable, the demo reports the
fallback and searches relevant local Agent OS documents.

For a local migration check without PostgreSQL, set `DATABASE_URL` to a SQLite URL for the
command only:

```powershell
$env:DATABASE_URL = 'sqlite+pysqlite:///./agent-os-milestone-0.db'
pnpm db:migrate
Remove-Item Env:DATABASE_URL
```

## Checks

```powershell
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm readiness:check -- --report-only
pnpm worker:restart:smoke
pnpm sse:proxy:smoke
pnpm otel:receipt:smoke
pnpm backup:restore:smoke
```

Build scope follows [`12-TASKS.md`](./12-TASKS.md) one milestone at a time. Agent registry and
runtime features intentionally begin in Milestone 1 and Milestone 2.
