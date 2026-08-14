# Agent OS — Build Tasks

Codex should complete one milestone at a time.

Do not start later milestones until current acceptance criteria pass.

---

# Milestone 0 — Repository Scaffold

- [x] Create Next.js TypeScript project
- [x] Configure Tailwind
- [x] Create backend package/service
- [x] Add shared types package
- [x] Configure PostgreSQL
- [x] Add environment validation
- [x] Add linting
- [x] Add formatting
- [x] Add test runner
- [x] Add CI

Acceptance:
- [x] frontend starts
- [x] backend starts
- [x] database migration succeeds
- [x] lint/tests run

> PostgreSQL is configured through Docker Compose. In this environment the Docker daemon was not
> available, so the migration was verified with the same Alembic setup against a temporary SQLite
> URL; run `docker compose up -d postgres` and `pnpm db:migrate` to verify the default PostgreSQL
> connection locally.

---

# Milestone 1 — Agent Registry

- [x] agents table
- [x] agent_versions table
- [x] create agent
- [x] list agents
- [x] agent detail
- [x] create version
- [x] publish immutable version
- [x] Agent Catalog UI
- [x] Agent Identity UI

Acceptance:
- [x] user can create and view agent
- [x] version remains immutable after publish

---

# Milestone 2 — Run Engine

- [x] runs table
- [x] run_events table
- [x] runtime adapter
- [x] start run
- [x] basic LangGraph workflow
- [x] persist checkpoints
- [x] run status lifecycle
- [x] cancel run

Acceptance:
- [x] run survives page reload
- [x] exact agent version linked to run
- [x] events persisted

---

# Milestone 3 — Live Execution UI

- [x] SSE endpoint
- [x] execution timeline
- [x] current node indicator
- [x] human-readable activity
- [x] technical trace drawer
- [x] errors UI

Acceptance:
- [x] UI updates without refresh
- [x] completed nodes visible
- [x] failures clearly identified

---

# Milestone 4 — Approval System

- [x] approvals table
- [x] approval-request runtime interrupt
- [x] Approval Inbox UI
- [x] approve
- [x] reject
- [x] resume run after approval

Acceptance:
- [x] protected action cannot execute before approval
- [x] approval action is audited

---

# Milestone 5 — Artifacts

- [x] artifact model
- [x] text artifact
- [x] JSON artifact
- [x] file artifact metadata
- [x] output viewer
- [x] download endpoint

Acceptance:
- [x] every completed run can expose its output as artifact

---

# Milestone 6 — Context Inspector

- [x] context snapshot
- [x] prompt/config snapshot
- [x] retrieved source records
- [x] attached files list
- [x] memory records
- [x] provenance UI

Acceptance:
- [x] user can identify major context sources used by a run

---

# Milestone 7 — Evaluations

- [x] evaluation table
- [x] deterministic evaluator
- [x] optional model evaluator
- [x] scorecard UI
- [x] agent aggregated metrics

Acceptance:
- [x] completed run has evaluation result
- [x] agent page displays recent quality metrics

---

# Milestone 8 — Replay & Recovery

- [x] retry failed node
- [x] resume checkpoint
- [x] exact replay
- [x] replay with latest version
- [x] comparison UI

Acceptance:
- [x] failed run can restart without redoing successful nodes where safe

---

# Milestone 9 — Agent Health

- [x] define health rules
- [x] aggregate metrics
- [x] Healthy/Degraded/Needs Review/Broken
- [x] dashboard alerts

Acceptance:
- [x] health state derived from measurable signals

---

# Milestone 10 — Multi-Agent Teams

Post-MVP.

- [x] workflow registry
- [x] graph editor
- [x] agent-as-node
- [x] shared context
- [x] workflow run
- [x] team observability
