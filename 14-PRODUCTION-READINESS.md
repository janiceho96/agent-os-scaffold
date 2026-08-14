# Agent OS — Production Readiness

Last updated: 2026-08-14 (Asia/Kuala_Lumpur)

This document is the evidence ledger for the production-readiness goal. A checked item in
`12-TASKS.md` is not accepted here unless the implemented behavior and its verification evidence
meet the stronger production acceptance criteria.

## Status vocabulary

| Status | Meaning |
| --- | --- |
| Done | The requirement is implemented and has relevant automated or production-like evidence. |
| Partial | A scaffold or local happy path exists, but hardening or required evidence is missing. |
| Not started | No meaningful implementation was found. |
| Blocked | The implementation or verification requires unavailable infrastructure or authority. |

## Maturity and scoring method

Each category receives one evidence-backed maturity factor:

| Maturity | Factor | Meaning |
| --- | ---: | --- |
| Not started | 0.00 | No implementation. |
| Scaffolded | 0.25 | Types, routes, or a UI placeholder exist. |
| Happy path | 0.50 | Basic local use works. |
| Hardened | 0.75 | Error handling, policies, and recovery exist. |
| Verified | 1.00 | Automated tests and production-like evidence pass. |

`category score = category weight × maturity factor`

`scripts/production_readiness.py` recomputes every category score, verifies that category weights
sum to 100, verifies the total row and headline match the recomputed score, and then evaluates the
hard gates. It reports the category score separately from the effective release score; any
non-final hard gate caps the effective release score at 69. It fails closed when any scorecard math
or required section is malformed.

Any failed hard gate caps the total at 69. The local score is reported separately from the final
release decision; the 95/100 release gate is not met while external infrastructure and identity
evidence remain outstanding.

## Current phase status

| Phase | Status | Gate |
| --- | --- | --- |
| Phase 0 — Baseline audit | Done | Requirement inventory, evidence, score, risks, and later acceptance criteria are recorded below. |
| Phase 1 — Application shell and core journey | Done | Shared shell, dashboard, schema-driven editor/launcher, supervision/approval inspectors, read-only version comparison, Research Team integration, and Playwright evidence pass. |
| Phase 2 — Durable runtime | Done | LangGraph-backed bounded transitions, sequential and parallel agent-as-node parent/child orchestration, DB-backed fenced lease/heartbeat ownership, stale-worker event/terminal fencing, transactional event outbox with bounded Redis Stream delivery, startup recovery, bounded checkpoint retry, cursor SSE, and runtime durability tests pass. |
| Phase 3 — Database, API, and artifacts | Done | SQLite and real PostgreSQL migrations/API tests pass; published-version SQL trigger rejection and artifact/idempotency evidence are recorded. |
| Phase 4 — Authentication, ownership, and policy | Done locally | Workspace-scoped bearer/local auth, memberships/RBAC, centralized policy decisions, redaction, audit history, request guards, and bounded local JWKS key-rotation behavior pass API evidence; production IdP/MFA/secret-manager evidence remains. |
| Phase 5 — Testing and reliability | Done locally | Isolated fixtures, PostgreSQL/Redis integration, concurrency/idempotency/cancellation/rejection/restart tests, route-matrix axe accessibility scan, stable landmark/named-control checks, and fourteen browser tests including credentialed-session coverage and local visual baselines pass; external CI execution remains. |
| Phase 6 — Deployment and observability | In progress | Production images, hashed runtime lock, pinned vulnerability/image scans and CycloneDX SBOM artifacts, fail-closed production deployment preflight with immutable image references, one-shot migration service gated before API startup, external-service Compose template, explicit S3 server-side encryption contract, LangGraph worker execution, sequential/parallel workflow parent/child dispatch, bounded provider/evaluator adapter, transactional outbox with Redis Stream delivery, Redis-backed distributed request quotas, fail-fast production configuration validation, S3-compatible artifact storage, structured logs, Prometheus metrics, repeatable PostgreSQL restore drill, worker migration-ordering guard, Compose staging smoke, CI image builds, and runbooks pass locally; hosted staging, collector, and secret/identity gates remain. |
| Phase 7 — Final release evaluation | In progress | Local release suite and hard-gate review remain 85.00/100 after scorecard recomputation; external identity, hosted staging, managed storage, hosted security-scan evidence, and final release acceptance remain. |

## Phase 6 score: 85.00/100 — Container deployment and observability verified locally; hosted release gates remain

| Category | Weight | Maturity | Score | Evidence summary |
| --- | ---: | ---: | ---: | --- |
| Functional completeness | 25 | 0.75 | 18.75 | Generic create → configure → validate → publish → run → approval → inspect → replay journey, bounded conditional DAGs, sequential/parallel agent-as-node workflow runs, and a bounded OpenAI-compatible provider/model-evaluator path with usage reconciliation and cost provenance are verified locally; real hosted provider, billing, and quality evidence remains. |
| Runtime and reliability | 20 | 1.00 | 20.00 | LangGraph-backed bounded graph transitions with a SQL-backed `BaseCheckpointSaver` and bounded 512-snapshot retention, transactional outbox-backed run events, DB-backed leases/heartbeats with internal fencing tokens, stale-worker heartbeat/event/terminal-write rejection, lease-aware startup/periodic recovery, checkpoint retry, cancellation-aware in-flight research tools, bounded token/cost/tool budgets and node deadlines, policy-gated provider tool lifecycle, bounded cancellation/rejection semantics, idempotency concurrency on PostgreSQL, bounded resumable cursor/heartbeat SSE, and a Redis-backed separate worker boundary are tested. Managed multi-node locking and encrypted lifecycle controls remain. |
| Security and policy | 15 | 0.75 | 11.25 | Workspace-scoped local/bearer auth, memberships/RBAC, unified `authorize_tool` PolicyGateway enforcement, high-risk approval rules, recursive redaction, Redis-backed distributed request quotas with fail-closed outage behavior, bounded HTTPS/allowlisted JWKS retrieval with cache/timeout bounds and local signing-key rotation/unknown-key negatives, request guards, actor audit history, security/policy tests, and pinned local filesystem/image scans pass. Production IdP/MFA/secret-manager rotation, external policy service, threat review, and hosted scan evidence remain. |
| UI, accessibility, and core journey | 15 | 0.75 | 11.25 | Shared responsive shell, dashboard, reusable controls, loading/error/empty states, consent dialogs, schema-driven forms, read-only version comparison, structured context/provenance and evaluation scorecards, artifact downloads, keyboard-safe focus, four responsive widths, zero axe violations at every impact level, stable landmarks/named-control checks, and twelve deterministic full-page visual baselines pass locally. Assistive-technology and hosted visual execution remain. |
| Database, API, and artifacts | 10 | 1.00 | 10.00 | Ten Alembic revisions through `0010_lease_fencing`, bounded collection parameters, idempotent run and protected external-action execution, draft updates, SQL/service published immutability, checksum/size-bounded inline and S3 artifact downloads, production server-side encryption request coverage, PostgreSQL API tests, and a real PostgreSQL trigger rejection pass. |
| Automated testing | 10 | 1.00 | 10.00 | PostgreSQL API suite (112 passed), local API suite (110 passed plus two expected PostgreSQL-only skips), LangGraph compilation/branching/checkpoint recovery/retention, sequential/parallel agent-as-node orchestration with typed handoffs, bounded provider generation/model evaluation, transactional outbox delivery, distributed rate-limit behavior, cancellation-aware research tools, deterministic synthesis-fingerprint regression, structured terminal-error/retryability negatives, budget/deadline negatives, production configuration negatives, bounded worker-heartbeat readiness negatives, production generic provider-requirement and quality-gate negatives, bounded OIDC/JWKS negatives including signing-key rotation and HttpOnly session-cookie authentication, typed/adversarial tool-schema negatives, unified tool-policy negatives, quality-gated publishing, conditional cross-agent routing, Redis integration, PostgreSQL concurrency/idempotency, protected-action deduplication/fail-closed retry, bounded provider usage/cost reconciliation, bounded SSE cursor/window/reconnect coverage, token-fenced stale-worker recovery coverage, secret-safe production deployment preflight, artifact server-side-encryption request coverage, production-only HTTPS model transport negatives, fail-closed cancellation/rejection/restart, scorecard consistency negatives, strict local-vs-final hard-gate negatives, hosted-E2E workflow contract coverage, runtime web-proxy contract coverage, fourteen Playwright tests including credentialed-session and visual-baseline coverage, and route-matrix axe accessibility pass. Hosted CI execution remains to be observed. |
| Deployment and observability | 5 | 0.75 | 3.75 | Multi-stage API/worker/web images with hashed runtime dependencies, a runtime-resolved same-origin web API/SSE proxy that prevents baked developer origins, pinned Trivy vulnerability/image scans plus CycloneDX SBOM generation, fail-closed production contract preflight with immutable image digests, one-shot `migrate` service with API `service_completed_successfully` gating, external-service production Compose template, explicit S3 server-side encryption requests, PostgreSQL/Redis/MinIO Compose health checks, API/worker dependency readiness including migration ordering, fail-fast production settings validation, S3 artifact storage, API request/worker-dispatch/outbox JSON logs with request/trace IDs, Prometheus counters, repeatable local PostgreSQL dump/restore, CI image builds/artifacts, Compose staging E2E, and operations runbook pass locally; managed object storage/key policy, hosted staging, and approved collector/exporter evidence remain. |
| **Total** | **100** |  | **85.00** | **Container deployment, PostgreSQL/Redis readiness, local observability, and staging-like E2E are verified; external identity, managed infrastructure, and production runtime gates remain.** |

Readiness bands:

- 0–49: scaffold
- 50–69: MVP
- 70–84: beta
- 85–94: staging candidate
- 95–100: production candidate

## Baseline inventory

### Frontend

| Capability | Status | Evidence |
| --- | --- | --- |
| Next.js/React/Tailwind application | Partial | `apps/web/app`, `apps/web/package.json`; production build passes. The app has no shared component library or feature boundaries described by `14-REPO-STRUCTURE.md`. |
| Landing page | Done | `apps/web/app/page.tsx` is a dashboard with agent/run/approval/quality/health metrics, recent runs, and recent failures. |
| Agent catalog and creation | Hardened locally | `apps/web/app/agents/page.tsx`; create/list has bounded server-side search/status filters, visible/published/setup summary metrics, loading skeletons, retry handling, filtered empty states, and field-level duplicate-slug feedback with focus. Richer catalog analytics remain. |
| Agent detail/version publishing | Done for Phase 1 | `apps/web/app/agents/[agentId]/page.tsx` edits complete draft configuration, validates, confirms publish, and locks published fields. |
| Run history and detail | Done for Phase 1 | `apps/web/app/runs/page.tsx` and run workspace expose status filters, controls, timeline, context, output, evaluation, retry, and replay. |
| Approval inbox | Done for Phase 1 | Structured action preview, high-risk label, one-time approval/rejection confirmations, run filter, and audited receipt are browser-tested. |
| Workflow registry | Hardened locally | `apps/web/app/workflows/page.tsx` selects published agent nodes, provides accessible linear add/remove/reorder and conditional edge builders, chooses sequential or parallel orchestration, and launches parent runs; conditional edges are bounded, route-labeled, validated, and executed only for sequential graphs. |
| Research Team | Hardened locally | `apps/web/app/research/page.tsx`; five-role workflow, cited report, download, responsive layout, SSE event-driven refresh with polling fallback, structured terminal errors, bounded cancel/retry controls, stable source ordering, and deterministic-v1 synthesis fingerprints work. A repository-owned golden fixture is verified; hosted provider quality evidence and independent golden datasets remain. |
| Shared application shell/dashboard | Done | `apps/web/components/app-shell.tsx` and dashboard metrics/health/recent activity are implemented. |
| Automated browser/accessibility tests | Hardened locally | Fourteen Playwright tests cover structured context/evaluation/artifact inspection, agent quality scorecards and catalog filters, credentialed-session fetch behavior, first-error focus on run/version/workflow forms, Research Team supervision/cancellation, mobile dialog focus trapping/Escape restoration, four responsive widths, a route-matrix axe check with zero violations at every impact level, stable route landmarks/named controls, and clean-database full-page visual baselines at 1280/375px; assistive-technology and hosted visual execution remain. |

### API and persistence

| Capability | Status | Evidence |
| --- | --- | --- |
| FastAPI API boundary | Hardened locally | `apps/api/app/main.py`, `apps/api/app/routes.py`; bearer/local auth, workspace scoping, structured errors, rate/request-size guards, request IDs, and `/api/v1` routes are covered by API tests. |
| Registry models/API | Hardened locally | Registry routes include draft PATCH/validation; published updates fail at the service boundary and migration triggers reject direct SQL updates/deletes, covered by a migration-backed negative test. |
| Run/event persistence | Hardened locally | `Run`/`RunEvent` now persist attempt, worker lease/heartbeat, internal fencing tokens, cursor sequence, and optional unique event keys; stale-worker heartbeat/event/release rejection is covered by `tests/test_runtime_durability.py`. PostgreSQL concurrency remains unverified. |
| Approvals | Hardened locally | `Approval` model, runtime interrupt, resolution routes, redacted action previews, operator-role checks, and protected-action tests are integrated with the centralized policy gateway. Budget accounting and hosted policy service remain. |
| Artifacts | Hardened locally | `Artifact` records persist content type, bounded size, and SHA-256 metadata; inline and S3-compatible attachment downloads are checksum-verified and bounded, with single-range `206`/`416` semantics covered by API tests. Production uploads request AES256 or aws:kms server-side encryption; managed lifecycle/key policy and true streaming remain. |
| Context and provenance | Hardened locally | `ContextSnapshot` model and GET route; Research Team persists sources/provenance; the generic run workspace now renders prompt, source, attachment, memory, and provenance sections with counts, empty states, and bounded record details. |
| Evaluations | Hardened locally | `Evaluation` model, deterministic and optional model runtime rows, metrics route, accessible run/agent scorecards, repository-owned Research Team golden fixture, `quality:smoke` regression command, bounded opt-in version publish gates, and fail-closed provider usage/cost reconciliation are implemented. Independent golden datasets, human-review UI, and hosted provider quality evidence remain. |
| Workflows/teams | Hardened locally | `Workflow` model/routes, UI agent selection/launch, bounded conditional generic DAG execution, sequential/parallel parent-child orchestration, versioned size-bounded handoff envelopes, and `app/research.py`; provider-backed handoff content remains. |
| PostgreSQL | Done for Phase 3 | Docker PostgreSQL 16 reaches head `0010_lease_fencing`; the API suite passes against PostgreSQL and a real trigger smoke rejects direct published-version mutation. |
| SQLite migration fallback | Done | Fresh temporary SQLite databases upgrade through `0001_baseline`–`0010_lease_fencing`; local downgrade checks remain available for earlier revisions. This is not PostgreSQL evidence. |
| Pagination/filtering/sorting | Done locally | Agent, version, run, event, approval, artifact, evaluation, and workflow list routes accept bounded pagination; agent/workflow search and agent/run/status/sort filters are covered by API tests. |
| Idempotency | Done locally | Generic, Research Team, and workflow run creation accept a unique `Idempotency-Key`, return the original run on identical retry, reject conflicting reuse, and pass a PostgreSQL concurrency race test. |

### Runtime, policy, and events

| Capability | Status | Evidence |
| --- | --- | --- |
| Generic bounded runtime | Hardened locally | `apps/api/app/runtime.py` and `app/langgraph_runtime.py`; LangGraph compiles nodes-only and conditional DAG definitions with runtime/iteration bounds, while token-fenced DB lease/heartbeat ownership, stale-worker write rejection, startup recovery, node-identity checkpoint retries, approvals, resource budgets/deadlines, and terminal artifacts remain durable. In `EXECUTION_MODE=worker`, the API only enqueues durable run IDs and the separate worker owns execution. |
| Research Team runtime | Hardened locally | `apps/api/app/research.py`; fixed five-role bounded sequence, explicit handoffs, lease/recovery support, read-only source policy event, citations, evaluation, and fallback exist. It remains deterministic and in-process. |
| LangGraph | Hardened locally | `app/langgraph_runtime.py` compiles nodes-only definitions and validated conditional DAGs into bounded `StateGraph` instances, executes one transition per runtime step, and resumes checkpoints by node identity; `SQLAlchemyCheckpointSaver` persists run-scoped state with bounded retention and explicit pruning. Direct compiler/branch/recovery/retention tests and full generic runs pass. Managed locking/encryption remain. |
| Durable queue/workers | Hardened locally | Redis `RPUSH`/`BLPOP` dispatches durable run IDs to a separate worker process, with bounded socket timeouts, lease-aware periodic recovery, and a database queued-row scan as the loss-tolerant recovery fallback. Multi-node/managed queue evidence remains. |
| Restart recovery | Done locally | FastAPI lifespan and worker reconciliation requeue only unowned/lease-less/expired generic, Research, and workflow runs and resume from checkpoints; healthy leases are not stolen, and the bounded Compose worker-restart smoke completes 60 nodes with exactly one `run.recovered` event. |
| Continuous SSE | Pass locally | `run_stream` supports explicit and standard `Last-Event-ID` cursors, bounded 100-event polls, a 1,000-event connection window, JSON events, live polling, heartbeats, terminal close, reconnect hints, and no-transform/no-buffer headers; the run and Research Team workspaces leave EventSource reconnect enabled and retain polling as a fallback. The bounded local reverse-proxy smoke slows chunks, forces reconnects, and verifies contiguous unique delivery through terminal completion; hosted ingress/backpressure evidence remains. |
| Cancellation | Hardened locally | Runtime checks status between nodes; the Research Team wraps blocking reads in a bounded cancellation watcher and emits one audited `tool.cancelled` event without entering fallback or later stages. |
| Retry/replay | Hardened locally | Retry increments an attempt and resumes the failed/in-progress checkpoint only for cancelled or explicitly retryable failures; permanent failures return structured `RUN_NOT_RETRYABLE`. Replay remains a fresh run. API and browser journeys pass. |
| Central policy gateway | Hardened locally | Generic protected actions and both Research retrieval/fallback tools call `PolicyGateway.authorize_tool`, which enforces typed per-tool schemas, allow/deny lists, bounded arguments, HTTPS/host checks, risk, and approvals. Budget accounting and a hosted policy service remain. |
| Exactly-once audited transitions | Hardened locally | Every `RunEvent` is inserted with exactly one transactional `EventOutbox` row, keyed by unique event identity; duplicate event-key retries preserve one event/outbox pair, and the worker publishes bounded Redis Stream envelopes with reclaimable leases. Managed broker receipt remains. |

### Security

| Capability | Status | Evidence |
| --- | --- | --- |
| Authentication | Pass locally | Local bearer tokens remain available for development; configurable OIDC-compatible JWT signature/issuer/audience/expiry validation maps a token subject to a pre-provisioned user and workspace membership. The API also accepts the same validated token through a configured edge-issued HttpOnly session cookie, while the web API helper and run/Research SSE clients send credentials without exposing cookie values to JavaScript. Production credentialed mutations require an `Origin` matching `APP_URL`, and production CORS excludes the localhost convenience origin. JWKS endpoints require HTTPS plus an explicit host allowlist, use bounded cached PyJWT clients, refresh once for a rotated signing key, and return generic 401 errors for invalid configuration/tokens. Hosted provider provisioning, MFA, cookie/CORS/CSRF policy, secret-manager rotation, and JWKS availability evidence remain. |
| Ownership/workspaces/RBAC | Done locally | `User`, `Workspace`, `Membership` models and workspace fields scope agents/runs/workflows; viewer/operator negative tests pass. |
| Authorization negative tests | Done locally | Foreign workspace access returns 404 and viewer mutations return 403 in `tests/test_security_policy.py`. |
| Secret management/redaction | Done locally | Recursive key/value redaction covers API responses, events, approval previews, artifacts, audit metadata, and runtime errors; leakage test passes. |
| Audit history | Done locally | `AuditEvent` records actor, workspace, action, target, result, timestamp, and redacted metadata; `/audit/events` is scoped. |
| Prompt-injection/tool-argument defenses | Hardened locally | Typed schemas reject unknown tools, unexpected fields, wrong types, control characters, URL/host confusion, and out-of-range limits before policy decisions; network reads require HTTPS/host allowlists, model inference rejects the localhost HTTP development exception in production, Research writes remain disabled, redaction is applied at event/output boundaries, and adversarial negative tests pass. A generalized future-tool registry remains. |

### Testing, CI, and operations

| Capability | Status | Evidence |
| --- | --- | --- |
| Static checks | Done | `pnpm format:check`, `pnpm lint`, and `pnpm typecheck` pass. |
| Unit/API tests | Hardened locally | One shared test and 110 local API tests pass (112 against PostgreSQL; two PostgreSQL-only tests are skipped locally). Coverage includes LangGraph transitions/branching/checkpoint recovery/retention, sequential/parallel agent-as-node workflow orchestration, bounded conditional cross-agent routing, bounded provider generation/model evaluation, runtime recovery/SSE, token-fenced stale-worker rejection, worker-heartbeat readiness and bounded TTL tests, production generic provider-requirement and quality-gate negatives, secret-safe production deployment preflight and one-shot production migration contract, scorecard consistency negatives, strict local-vs-final hard-gate negatives, hosted-E2E workflow contract coverage, runtime web-proxy contract coverage, artifact server-side-encryption request and fail-closed configuration tests, production-only HTTPS model transport negatives, Redis Stream outbox delivery, distributed rate-limit behavior, cancellation-aware research tools, budget/deadline negatives, bounded OIDC/JWKS retrieval and signing-key rotation, HttpOnly session-cookie authentication, typed/adversarial tool schemas, S3 adapter behavior, unified tool policy, provider usage/cost reconciliation, run/protected-action idempotency, quality-gated publishing, fail-closed readiness evaluation, production session-cookie origin rejection, CORS-origin coverage, and outbox parity, but managed production integrations are absent. |
| Warnings | Hardened locally | FastAPI's deprecated coroutine helper is removed by the `fastapi>=0.141` floor, and the shared Vitest 3.2.4/Vite 6.4.1 toolchain no longer emits the Vite CJS API warning. The supported Python 3.11–3.13 import check passes with deprecation/user warnings promoted to errors. LangGraph's Pydantic-v1 warning is intentionally not suppressed on unsupported Python 3.14; the parent-directory Node package-type warning remains external workspace state. |
| Production web build | Done | `pnpm build` passes in isolation and produces nine routes. A running dev server can race with/replace `.next`, so build and dev must not share the output directory concurrently. |
| Smoke test | Done | With an isolated build and SQLite database URL, `pnpm smoke` returned API `/health: 200` and web `/: 200`. |
| PostgreSQL CI wiring | Partial | `.github/workflows/ci.yml` declares PostgreSQL and runs migration, but no local or retrieved CI run evidence was available for this audit. |
| Production deployment contract | Hardened locally | `scripts/production_preflight.py` validates secure production settings and the one-shot migration contract without printing values; `deploy/production.env.example` documents secret-managed inputs including required S3 server-side encryption (`AES256` or `aws:kms` with a key ID); `deploy/docker-compose.production.yml` uses immutable API/worker/web image digests, runs `migrate` once, gates API startup on successful completion, keeps backend secrets out of the web container, and references external PostgreSQL/Redis/object storage/identity/telemetry. Hosted execution and managed key-policy evidence remain unverified. |
| Production containers | Done locally | `Dockerfile.api`, `Dockerfile.worker`, and multi-stage `Dockerfile.web` build successfully; API/worker images install the committed hashed Python runtime lock; Compose starts separate API, worker, web, PostgreSQL, and Redis processes. |
| Readiness/telemetry | Pass locally | `/health`, `/ready`, `/health/ready`, request JSON logs, `X-Request-ID`/trace IDs, Prometheus counters, and opt-in API/worker OTLP spans are implemented; `pnpm otel:receipt:smoke` verifies protobuf receipt from both Compose services through a bounded local collector. Approved hosted collector receipt, retention, and alerts remain deployment gates. |
| Staging/runbooks | Hardened locally | Compose staging is documented and exercised; a repeatable dump/restore drill, rollback, and incident procedures are documented, but managed snapshots and a hosted drill are not available. |

## Misleading or premature items in `12-TASKS.md`

| Checked claim | Audit result |
| --- | --- |
| PostgreSQL configured / migration succeeds | Docker PostgreSQL 16 clean migration through `0010_lease_fencing` passes; hosted migration/rollback evidence remains. |
| Environment validation | `Settings.validate_production()` rejects unsafe production auth, origin, database, Redis, artifact, OIDC, and bounded-policy defaults before API/worker startup; managed secret distribution remains. |
| Basic LangGraph workflow | Implemented locally; generic node lists and validated conditional DAGs compile and execute through the bounded LangGraph adapter, with sequential and parallel agent-as-node orchestration and a policy-gated provider adapter; hosted provider execution remains. |
| Cancel run | Endpoint and between-node checks exist; a blocking Research Team retrieval cancellation test proves no fallback, later specialist, or artifact action occurs. |
| SSE endpoint / UI updates without refresh | API stream supports explicit/`Last-Event-ID` cursor resume, bounded polls/windows, reconnect hints, heartbeats, and no-transform response headers; the run workspace subscribes with `EventSource`, retaining bounded polling only as a fallback. |
| Technical trace drawer | Hardened locally | The run workspace now provides an accessible technical trace dialog with bounded 200-event retention, category filtering, sequence/timestamp display, structured payloads, Escape handling, focus trapping, and the existing timeline fallback. Hosted ingress/backpressure and full visual-regression coverage remain. |
| File artifact metadata / download endpoint | Metadata columns, inline downloads, and MinIO/S3-compatible audited attachment downloads are implemented with checksum/size verification and bounded single-range support (`206`/`416`). Production uploads explicitly request `AES256` or `aws:kms` encryption; managed lifecycle/key policy and true streaming remain. |
| Provenance UI | Done locally | Generic run context inspector renders immutable prompt configuration and structured sources, attachments, memories, and provenance records with bounded disclosure and empty states. |
| Optional model evaluator | Hardened locally | OpenAI-compatible model evaluator accepts strict bounded JSON, records score/feedback, emits audited tool lifecycle events, and is covered by fake-transport runtime tests; the optional version publish gate can require recent scores; hosted model quality/golden-set evidence remains. |
| Scorecard UI | Done locally | Run evaluations expose normalized score progress, evaluator, status, feedback, and timestamp; agent detail exposes average quality and recent score bars. |
| Retry failed node / resume checkpoint | Generic retry now increments the attempt and resumes from a durable running/completed checkpoint; external-tool safety remains. |
| Comparison UI | Done locally | Agent detail page provides baseline/candidate selectors, side-by-side field values, changed/unchanged badges, error handling, and a read-only comparison flow covered by Playwright plus axe. |
| Dashboard alerts | Home dashboard renders health/recent-failure summaries; dedicated alert routing and notification delivery remain. |
| Graph editor | Hardened locally | Workflow page provides accessible linear add/remove/reorder and conditional edge/branch editing; edge definitions are bounded and serialized against stable published agent IDs. |
| Agent-as-node / workflow run | Bounded sequential and parallel parent/child orchestration is implemented locally; child runs persist versioned, artifact-backed handoffs and provider-backed handoff content remains. |

## Requirement mapping by production phase

### Phase 1 — Application shell and complete core journey

| Requirement | Status | Evidence or gap |
| --- | --- | --- |
| Persistent responsive sidebar | Done | `apps/web/components/app-shell.tsx` provides desktop sidebar and mobile drawer. |
| Top navigation/header and active states | Done | Shared header and route-aware `aria-current` navigation are browser-verified. |
| Mobile navigation | Done | Mobile dialog opens at 375px, traps keyboard focus, closes on Escape with opener restoration, and all four required widths have no horizontal overflow. |
| Global loading/error/empty/not-found states | Done for Phase 1 | Route-level `loading.tsx`, `error.tsx`, `not-found.tsx`, and page-level empty/error states are implemented. |
| Reusable controls, cards, badges, dialogs, tables, toasts | Done for Phase 1 | Shared UI primitives, confirmation dialog, and toast provider are used by the journey pages. |
| Focus, keyboard, validation, responsive behavior | Partial | Research, run-launch, version-editor, and workflow pages use persistent labels, required-field/JSON validation, first-error focus, and inline API failure alerts; the mobile navigation dialog now traps focus, closes on Escape, and restores the opener; assistive-technology coverage remains. |
| Operational dashboard metrics/health/recent failures | Done | Dashboard consumes `/dashboard` and renders required metrics, health, recent runs, and failures. |
| Create agent in UI | Done for Phase 1 | Accessible labeled form validates name/slug, reports API errors, and opens the new agent workspace. |
| Configure/edit complete draft version | Done | Draft PATCH editor covers purpose, instructions, schemas, workflow, tools, model, memory, and evaluation. |
| Validate and publish immutable version | Done for Phase 1 | UI validation and confirmation publish the version; published fields are read-only. DB/SQL immutability remains Phase 3. |
| Enter input and start generic run | Done | Schema-driven `/agents/[agentId]/run` form starts exact published-version runs and captures context; invalid required/JSON input focuses the first field and server failures stay inline. |
| Watch/pause/cancel execution | Done for Phase 1 | Run workspace polls state and renders pause/resume/cancel controls with confirmation. |
| Approve/reject protected action | Done for Phase 1 | Protected runs link directly to the approval inbox and approval/rejection receipts are audited. |
| Inspect context/events/output/artifacts/evaluations | Done for Phase 1 | Run tabs expose audited timeline, a bounded/filterable technical trace inspector, structured context/provenance sections, artifact metadata/downloads, and accessible evaluation scorecards. |
| Retry/replay from UI | Done for Phase 1 | Run workspace exposes retry/replay controls with deliberate confirmation and hides Retry for non-retryable terminal errors. |
| Automated browser journey | Done for Phase 1 | Fourteen Playwright tests cover the complete journey with validation/focus, credentialed-session fetch behavior, catalog filtering, read-only version comparison, Research Team supervision/cancellation, route-matrix zero-violation axe scan, stable landmark/named-control checks, clean-database visual baselines, and required responsive widths. |

Phase 1 acceptance gate: **Passed locally 2026-08-14**

- The complete create → configure → validate → publish → run → supervise → approve → inspect →
  retry/replay journey passes through the UI without direct API/database work.
- Research Team works inside the shared shell.
- Forms have persistent labels and field-level errors.
- Protected/destructive actions have clear consent state.
- 375, 768, 1024, and desktop layouts pass.
- Keyboard/focus behavior passes.
- Automated browser coverage proves the primary journey and conditional workflow editor (`STAGING_E2E=1 pnpm --filter @agent-os/web e2e`: 13 executed passed, one clean-database visual test skipped; local visual command passes with twelve baselines; 14 tests collected, including credentialed-session fetch behavior).

### Phase 2 — Durable runtime

| Requirement | Status | Evidence or gap |
| --- | --- | --- |
| Stable RuntimeAdapter contract | Hardened locally | The DB-backed runtime wrapper delegates graph transitions to `app/langgraph_runtime.py`; persistence, policy, leases, and UI remain independent of LangGraph internals. |
| Fenced worker leases | Hardened locally | Migration `0010_lease_fencing` adds an internal per-claim token; heartbeats/releases require worker + token + active expiry, runtime events and terminal writes double-check ownership around the run foreign-key lock, recovery clears stale tokens, and the SQLite adversarial test proves the successor lease is not cleared or polluted by the predecessor. PostgreSQL migration/API execution passes; managed multi-node lock and encrypted lifecycle evidence remain. |
| LangGraph integration | Hardened locally | `langgraph>=1.2.11,<2` is pinned, generic published workflows compile into bounded `StateGraph` instances with validated conditional DAG edges, and the SQLAlchemy `BaseCheckpointSaver` persists run-scoped snapshots, metadata, parent IDs, channel versions, and writes with bounded retention. API/compiler/branch/restart/retention tests pass; managed multi-node locking and encrypted lifecycle remain. |
| Durable queue and workers | Hardened locally | `EXECUTION_MODE=worker` keeps runtime threads out of the API, enqueues run IDs through Redis, and dispatches them in the separate worker; bounded database recovery handles Redis loss. Managed multi-node queue evidence remains. |
| Persist-before-execute and restore unfinished runs | Done locally | Runs are persisted before dispatch and FastAPI lifespan requeues `running` work; checkpoint recovery is tested. |
| Continuous cursor-based SSE with heartbeat | Hardened locally | Stream polls bounded batches, resumes after explicit or `Last-Event-ID` cursors, emits JSON/heartbeats/reconnect hints, caps connection windows, and closes after terminal state. |
| Bounded runtime/node/tool/retry/cost/token policies | Hardened locally | Runtime, iteration, retry-attempt, token, cost, tool-call, total-runtime, and per-node timeout bounds are validated and audited; provider billing reconciliation remains. |
| Correct pause/cancel/retry/checkpoint/replay | Hardened locally | Operator transitions are idempotently audited; retry resumes checkpoints only when the terminal contract permits it, and cancellation is checked before subsequent nodes. |
| Exactly-once transition audit | Hardened locally | Unique per-run event keys and sequence collision retries are paired with a transactional outbox row for every run event; the separate worker publishes bounded Redis Stream envelopes with stable event IDs and reclaimable leases. Managed broker receipt remains. |
| Structured terminal errors/retryability | Hardened locally | `apps/api/app/error_contract.py` gives generic, Research Team, workflow, provider, and approval failures one versioned redacted shape; provider retryability is preserved, legacy errors normalize at the API boundary, and API/UI tests prove bounded retry decisions. |

Phase 2 acceptance gate: **Passed locally 2026-08-14; managed multi-node hardening remains**

- API startup recovery preserves and resumes generic and Research Team work from durable checkpoints.
- A stale worker cannot heartbeat, append an audited event, release a successor lease, or write terminal state after fencing; the successor continues normally.
- Cancellation is checked before subsequent nodes and produces one operator cancellation event.
- SSE is live, reconnectable, cursor-based, heartbeat-enabled, JSON-encoded, and terminal-bounded.
- Runtime/iteration/retry limits are automated and no graph is unbounded.
- Conditional DAG compiler tests prove route selection, cycle/unknown/disconnected-edge rejection,
  longest-path iteration bounds, and node-identity checkpoint persistence for generic workflows.
- Evidence: `apps/api/tests/test_runtime_durability.py`, `tests/test_langgraph_runtime.py`, `tests/test_outbox_delivery.py`, `tests/test_config.py`, `tests/test_workflow_runtime.py`, `tests/test_research_team.py`, `tests/test_reliability.py`, transactional outbox parity, and worker-queue coverage, PostgreSQL API suite (57 passed), local API suite (55 passed plus two expected skips), and Compose Playwright core suite (5 passed).

### Phase 3 — Database, API, and artifacts

| Requirement | Status | Evidence or gap |
| --- | --- | --- |
| Clean PostgreSQL migration and integration suite | Done for Phase 3 | PostgreSQL 16 zero-to-head migration through `0010_lease_fencing` and the full API suite pass; broader concurrency/load evidence remains Phase 5. |
| Pagination/filter/search/sort | Done locally | Agent, version, run, event, approval, artifact, evaluation, and workflow collections accept bounded pagination; supported search, status, and sort filters are covered by API tests. |
| Standard API errors | Hardened locally | Custom not-found/conflict/validation errors use one `error.code/message/details` envelope; framework validation is normalized by the FastAPI handler. |
| Draft-version update API | Done | PATCH updates all draft configuration fields and rejects immutable versions. |
| Service and DB published immutability | Done locally | Service guard plus SQLite/PostgreSQL migration triggers reject published update/delete attempts; isolated PostgreSQL direct-SQL trigger smoke passes. |
| Run/external-action idempotency | Done locally | Run creation endpoints persist and enforce unique idempotency keys; protected external actions persist a unique run/node/action reservation, deduplicate completed retries, and fail closed on unresolved reservations under migration `0009_external_action_idempotency`; migration `0010_lease_fencing` separately fences stale worker writes. |
| Artifact local/object storage and downloads | Hardened locally | Inline test mode and S3-compatible mode are bounded/checksum-verified; the audited attachment endpoint supports full and single-range downloads, while Compose MinIO stores no artifact body in PostgreSQL. |
| Checksums/content type/size limits | Done locally | SHA-256, content type, byte size, and a 2 MiB limit are enforced and returned. |
| Critical constraints/indexes/transactions/concurrency | Hardened locally | Unique keys/indexes and transactional writes exist; PostgreSQL idempotency race and transactional outbox parity pass. Broader load/concurrent-writer targets remain. |

Phase 3 acceptance gate: **Passed 2026-08-14**

- Published versions reject API and direct SQL mutations (service + migration-backed SQLite evidence).
- Repeated idempotent requests return the original result without duplicate execution.
- Artifacts use bounded storage/download paths with checksum metadata.
- Potentially unbounded collections accept bounded pagination/filter/sort parameters.
- PostgreSQL zero-to-head migration/integration passes on PostgreSQL 16; CI wiring remains in place.

### Phase 4 — Authentication, ownership, and policy

| Requirement | Status | Evidence or gap |
| --- | --- | --- |
| Authentication/local development mode | Done locally | Bearer-token hash validation plus `POST /auth/dev-token`; production IdP integration remains. |
| Users/workspaces/memberships/ownership | Done locally | Migrations `0005_identity_policy` and `0006_external_identity` add identity, external subject, membership tables, and workspace ownership columns; scoped API tests pass. |
| Roles and API authorization | Done locally | Viewer/operator/admin/owner role ordering protects workflow/run/approval mutations. |
| Cross-workspace isolation | Done locally | Agent/run/workflow/artifact/context/evaluation/approval reads are workspace-scoped; foreign access is hidden as not found. |
| Single tool/external-action policy gateway | Done locally | `PolicyGateway` is called by generic protected execution and Research Team external reads. |
| Risk classification and approval rules | Done locally | High-risk actions require approval and operator role; read-only hosts use explicit allowlisting. |
| Action previews/decisions | Done locally | Approval previews are redacted and tied to workspace-scoped runs and actor audit records. |
| Actor-based configuration/action audit | Done locally | Agent/version/run/workflow/approval/evaluation/artifact actions record `AuditEvent` actor/target/result metadata. |
| Secret/sensitive redaction | Done locally | Key-based and token-pattern redaction is applied at response/event/audit/error boundaries tested. |
| Rate/request-size limits | Done locally | Request middleware enforces configurable body size, shared Redis per-client/minute quotas with 61-second expiry, fail-closed outage responses, `Retry-After`, and `X-Request-ID`; production rejects the memory fallback. |

Phase 4 acceptance gate: **Passed locally 2026-08-14; hosted IdP/JWKS and external policy service evidence remains**

- Negative authorization and cross-workspace tests pass.
- No protected action can bypass the policy layer.
- High-risk actions require approval.
- Secret fixtures never appear in logs/events/errors/responses.
- Audit records identify actor, action, target, time, and result.
- Evidence: `tests/test_security_policy.py` (14 passed), `tests/test_rate_limit.py` (4 passed), cancellation-aware and deterministic-synthesis `tests/test_research_team.py` (3 passed), typed workflow handoff and conditional routing tests, SQL-backed LangGraph checkpoint recovery/retention, full API suite (112 passed on an isolated PostgreSQL database), PostgreSQL migration to `0010_lease_fencing`, token-fenced lease tests, worker-heartbeat readiness tests, production generic provider-requirement and quality-gate tests, secret-safe production preflight, scorecard consistency negatives, strict local-vs-final hard-gate negatives, hosted-E2E workflow contract coverage, runtime web-proxy contract coverage, artifact-encryption request, and production-only HTTPS model transport tests, quality-gated publishing tests, protected-action idempotency tests, resumable SSE/window tests, readiness-evaluator fixture tests, and Playwright core journey/accessibility suite (14 tests with 13 executed in Compose plus local visual baselines, including credentialed-session fetch behavior).

### Phase 5 — Testing and reliability

| Requirement | Status | Evidence or gap |
| --- | --- | --- |
| Core/research browser E2E suite | Done locally | Fourteen Playwright tests cover the supervised core journey, credentialed-session fetch behavior, read-only version comparison, catalog filtering/metrics, first-error focus on run/version/workflow forms, Research Team supervision/cancellation, conditional workflow edge creation, responsive widths, route-matrix axe scan, stable landmarks/named controls, and the Compose staging stack. Playwright now accepts explicit `E2E_BASE_URL`/`E2E_API_URL` origins plus opt-in `E2E_AUTH_TOKEN`/`E2E_WORKSPACE_ID` headers for a future hosted run; hosted identity/session evidence remains. |
| PostgreSQL/Redis integration suites | Done locally | PostgreSQL 16 runs the 111-test API suite; Redis 7 queue, readiness, worker heartbeat, distributed quota, cancellation-boundary, typed sequential/parallel handoffs, and parallel fan-out integration passes. CI service definitions are present. |
| Concurrency/idempotency/cancel/timeout/retry/rejection/restart tests | Done locally | PostgreSQL concurrent run idempotency, durable protected-action deduplication/fail-closed retry, cancellation, bounded timeout/checkpoint retry, rejected approval fail-closed, and startup recovery tests pass. |
| Invalid schema/tool failure/artifact download tests | Done locally | Standard validation envelope, policy denial/rejection, and checksum-bounded artifact download tests pass. |
| Accessibility/responsive automation | Done locally | Axe reports no serious/critical findings on the operator route matrix and version comparison; four viewport overflow/mobile checks pass. |
| Eliminate repository-owned warnings | Hardened locally | Repository-owned format, lint, and type checks are clean; FastAPI and shared-test-toolchain compatibility warnings are eliminated on their supported dependency floors. The supported Python 3.11–3.13 import check is warning-clean. Python 3.14 LangGraph/Pydantic and the parent-directory Node package-type warning remain explicitly bounded external follow-ups. |
| Performance targets | Hardened locally | `scripts/performance_smoke.py` runs bounded health/readiness samples and end-to-end run lifecycle samples with explicit p95 thresholds; latest rebuilt Compose evidence is health p95 24.83 ms, readiness p95 25.50 ms, and run p95 1105.72 ms. Sustained load and multi-replica capacity evidence remain. |
| Deterministic isolated fixtures | Hardened locally | Pytest session fixtures reset the selected database; Playwright migrates a unique SQLite database; Research retrieval is mocked in unit tests. |

Phase 5 acceptance gate: **Passed locally 2026-08-14; guarded hosted CI execution is configured but remains unobserved**

- Core E2E, PostgreSQL/Redis integration, and restart recovery pass locally and against the Compose staging stack; hosted CI execution remains unobserved.
- Accessibility has no serious/critical findings.
- Repository-owned warnings are eliminated.
- Flaky tests do not count as passing.
- Evidence: PostgreSQL `pytest -q` (112 passed on an isolated local PostgreSQL database), SQLite `pytest -q` (110 passed/2 expected PostgreSQL-only skips), `pnpm quality:smoke`, Redis integration, Stream delivery, worker-heartbeat readiness, distributed quota, cancellation-boundary, deterministic synthesis fingerprint, typed sequential/parallel workflow handoffs, conditional route selection, SQL-backed LangGraph checkpoint recovery/retention, bounded artifact range/invalid-range handling, artifact server-side-encryption and production-only HTTPS model transport request coverage, production generic provider-requirement and quality-gate validation, run and protected-action idempotency/deduplication, bounded quality-gated publishing, provider usage/cost reconciliation, resumable SSE/window handling, local reverse-proxy SSE reconnect smoke, local JWKS rotation verification, fail-closed readiness evaluator with scorecard consistency and strict local-vs-final hard-gate negatives, hosted-E2E workflow contract coverage, runtime web-proxy contract coverage, budget/deadline, provider adapter/evaluator, structured terminal-error/retryability, parallel fan-out, bounded JWKS configuration/cache tests, typed/adversarial tool-schema tests, and performance smoke tests pass, production configuration rejection and agent-as-node orchestration pass, and Playwright (14 tests: 13 Compose tests passed plus one clean-database visual test skipped there; the visual test passes locally with twelve baselines).

### Phase 6 — Deployment and observability

| Requirement | Status | Evidence or gap |
| --- | --- | --- |
| Multi-stage web/API/worker images | Done locally | `docker compose build api worker web` passes; API/worker use Python 3.12 Alpine and web uses Next 15.5.23 standalone output with npm/npx removed from the final runner. |
| PostgreSQL/Redis/object-storage production config | Done locally | Compose PostgreSQL, Redis, and health-gated MinIO run together; API and worker use the Redis rate-limit backend; managed object storage, encryption, lifecycle, and credential rotation remain. |
| Liveness and dependency readiness | Done locally | `/health` is liveness; `/ready` and `/health/ready` return 503 when PostgreSQL/Redis fail or, in worker mode, when the bounded Redis worker heartbeat expires; readiness recovers after dependencies and a worker heartbeat return. |
| Structured JSON logs | Done locally | Request middleware emits one-line JSON fields for request ID, trace ID, method, path, status, and duration. |
| OpenTelemetry traces/metrics/correlation | Pass locally | FastAPI and worker spans are instrumented; `OTEL_EXPORTER_OTLP_ENDPOINT` enables bounded OTLP HTTP export, Compose exposes the optional endpoint override, and `pnpm otel:receipt:smoke` parsed 136 spans from both API and worker through a local protobuf collector. Approved hosted collector receipt, retention, and alerting remain; available vendor collector images failed the HIGH/CRITICAL scan and are not bundled. |
| Queue/run/tool/approval/eval/cost metrics | Hardened locally | `/metrics` exposes queue depth, run totals/active/failed, tool invocation count, token and cost aggregates, approval totals/pending, and evaluation totals/passed. High-resolution tool/cost histograms and external collector receipt evidence remain. |
| CI migrations/tests/build/images | Hardened in workflow | CI declares PostgreSQL/Redis, runs migration/static/API/browser checks, builds all three production images, and adds pinned Trivy filesystem/image HIGH/CRITICAL scans; hosted run evidence remains. |
| Staging/deployment documentation | Done locally | `docs/OPERATIONS.md` documents Compose startup, health probes, environment expectations, and incident checks. |
| Backup/restore/migration/rollback/incident procedures | Pass locally | Runbook and `scripts/backup_restore_smoke.ps1` create a bounded custom-format dump, validate its archive and SHA-256, restore into an isolated PostgreSQL database, verify schema, migration head, and representative agent-row equality, and clean up temporary state; scheduled managed restore and backup evidence remain. |
| Production secret/default verification | Hardened locally | API lifespan and worker startup reject unsafe production defaults without logging credential values, including the memory rate-limit fallback and unsafe OIDC/JWKS URL, host-allowlist, timeout, or cache bounds; a Docker-backed pinned Trivy filesystem scan and all three production-image scans pass with zero HIGH/CRITICAL findings. External secret manager, identity provider, rotation, and hosted scan evidence remain. |

Phase 6 acceptance gate:

- Documented stack startup works.
- Readiness fails correctly when dependencies fail.
- Production API/worker startup rejects unsafe auth, origin, storage, identity, and bounded-policy defaults without exposing secrets.
- Staging completes the core E2E journey.
- Logs/traces follow a run across API and worker.
- Migration/rollback procedures are documented and tested.

### Phase 7 — Final release evaluation

| Requirement | Status | Evidence or gap |
| --- | --- | --- |
| Full release check suite | Done locally | Static checks, local/PostgreSQL API suites, provider adapter/evaluator tests, production configuration rejection, Compose health/readiness, Redis Stream delivery, bounded worker-restart smoke, fourteen browser tests including credentialed-session and visual-baseline coverage, and the fail-closed readiness evaluator were rerun after the latest hardening milestones. |
| Every hard gate verified | Partial | Local hard gates, including pinned filesystem and production-image security scans, pass; hosted identity/infrastructure, threat-review, and managed-operations gates remain. |
| Documentation/behavior consistency review | Hardened locally | Current capability rows and test counts were synchronized; historical phase snapshots remain labeled by their original evidence date. |
| No production mock/bypass/manual step | Hardened locally | Generic production versions must publish with a supported provider-backed model, model-backed evaluation, and a publish gate requiring recent passed evidence; deterministic provider/evaluator configurations are rejected while the explicit Research Team role template remains deterministic by design. Provider billing/reconciliation and managed infrastructure are not yet evidenced. |
| Final release report and accepted limitations | Partial | This ledger records the current local release suite, score, evidence, and explicit external blockers; final release acceptance still requires hosted gates. |
| Machine-checkable release gate | Hardened locally | `pnpm readiness:check` recomputes category weight × maturity scores, verifies the total/headline, and exits 1 at the current 85/100 score or when a hard gate is only `Hardened locally`; a manual CI release workflow enforces the same command. |

Phase 7 acceptance gate:

- Score is at least 95/100.
- Every hard gate passes with evidence.
- No critical/high security findings remain.
- Staging passes the complete core journey.
- Limitations are documented and explicitly accepted.

## Hard-gate status

| Hard gate | Status | Evidence/action required |
| --- | --- | --- |
| Published versions are genuinely immutable | Pass locally | Service plus SQLite and PostgreSQL migration triggers reject update/delete; isolated PostgreSQL direct-SQL smoke passed. |
| No unbounded runtime loops/retries | Pass for current adapters | Generic LangGraph iterations/runtime are bounded; Research Team has five fixed stages; worker recovery and retry paths are bounded and covered by tests. |
| External actions cannot bypass policy | Pass locally | Generic protected actions and both Research retrieval/fallback tools call the unified `PolicyGateway.authorize_tool`; typed schemas plus blocked, unknown, insecure, oversized, host-confusion, and unapproved calls are covered by negative tests. Durable run/node/action reservations prevent duplicate approved execution and fail closed on unresolved reservations. Hosted policy-service and distributed concurrency evidence remain. |
| Authentication/authorization negative tests | Pass locally | Workspace isolation, viewer denial, bearer token, audit scope, invalid/unknown OIDC subject, issuer/audience, workspace mismatch, unsafe JWKS endpoint, bounded-cache configuration, rotated-key refresh, and unknown-key fail-closed paths pass; hosted IdP/MFA/secret-manager rotation remains. |
| Secrets absent from logs/events | Pass locally | Redaction and protected-approval leakage tests pass; production log sink scanning remains. |
| Clean PostgreSQL migrations | Pass locally | PostgreSQL 16 zero-to-head migration through `0010_lease_fencing` and the 112-test API suite pass on an isolated database; trigger smoke rejects direct published-version mutation. |
| Run creation idempotency | Pass locally | Generic run repeats return the original run, conflicting reuse returns structured 409, and four-thread PostgreSQL race produces one result. |
| Bounded artifact downloads | Pass locally | Inline and MinIO/S3 artifact size/checksum/content-type metadata, full downloads, and single-range `206`/invalid-range `416` responses are covered by API/Compose evidence; managed lifecycle and true streaming remain. |
| Run/worker restart recovery | Pass locally | API startup reconciliation is disabled in worker mode; worker recovery selects only unowned, lease-less, or expired runs, preserves an unexpired healthy lease, and the bounded Compose 60-node restart smoke completes with exactly one `run.recovered` event. Managed multi-node scheduler/fencing evidence remains. |
| Distributed request quotas | Pass locally | Redis fixed-window counters enforce one shared quota across API processes, expire after 61 seconds, and fail closed with structured 503 on Redis outage; production startup rejects the memory backend. |
| Continuous SSE reconnect without loss/duplicates | Pass locally | API/browser tests plus `pnpm sse:proxy:smoke` verify explicit and `Last-Event-ID` cursor resume, bounded event windows, reconnect hints, heartbeat/terminal behavior, and contiguous unique delivery through a deliberately slow local reverse proxy; hosted ingress configuration, TLS, buffering, and multi-replica backpressure remain. |
| Complete create-to-run E2E journey | Pass | Playwright proves create, draft, validate, publish, run, approval, inspect, replay, and responsive shell. |
| Cancellation prevents later actions | Pass locally | Generic runtime checks cancellation before subsequent nodes; a blocking Research Team retrieval emits one `tool.cancelled` and cannot enter fallback or later specialist stages. In-flight socket cleanup remains bounded by the provider timeout. |
| Production images build | Pass locally | `docker compose build api worker web` passes after fixing container settings-path and Next public-asset issues. |
| Staging smoke passes | Pass locally | Compose API/web/worker/MinIO stack starts; `/ready` dependency failure/recovery probes pass; `STAGING_E2E=1 pnpm --filter @agent-os/web e2e` passes 13 executed tests against the rebuilt Compose stack (the clean-database visual test is intentionally skipped there), including credentialed-session fetch behavior, zero-violation axe scanning, stable landmarks/named controls, conditional workflow creation, and Research Team cancellation, and worker logs show Redis dequeue/dispatch with queue length returning to 0. Hosted staging remains. |
| No unresolved critical/high security findings | Pass locally | Docker-backed pinned Trivy filesystem scan and API/worker/web image scans pass with zero HIGH/CRITICAL findings; hosted scanner evidence and independent threat review remain release gates. |

## Reproducible Phase 0 commands and results

Run from `C:\Users\User\Downloads\agent-os-scaffold` on 2026-08-13:

| Command | Result |
| --- | --- |
| `pnpm format:check` | Pass; all matched files formatted. |
| `pnpm lint` | Pass; shared ESLint, Next ESLint, and Ruff. |
| `pnpm typecheck` | Pass; shared/web TypeScript and API mypy. |
| `pnpm test` | Pass; 1 shared + 6 API tests. 70 Python warnings plus Vite/Node warnings recorded above. |
| `pnpm build` | Pass when run without a concurrent Next dev server; nine routes built. |
| `$env:DATABASE_URL='sqlite+pysqlite:///./phase0-audit-20260813.db'; pnpm db:migrate` | Pass; fresh SQLite upgraded through both revisions. Temporary file is gitignored. |
| `pnpm db:migrate` with default PostgreSQL URL | Blocked/timed out; Docker unavailable and port 5432 absent. |
| `$env:DATABASE_URL='sqlite+pysqlite:///./agent-os.db'; pnpm smoke` | Pass after isolated build; API and web returned HTTP 200. |

Environment notes:

- Python is 3.14.3, while the CI workflow selects Python 3.12.
- Docker Desktop daemon was not running/available.
- The repository lives inside a broader dirty Git worktree. Unrelated parent/sibling changes must not
  be staged, modified, or used as project evidence.
- Running `next dev` and `next build` concurrently against the same `.next` directory is unsafe on
  Windows; the initial build hit an `EPERM` trace lock and an initial smoke run later saw a dev-written
  output without `BUILD_ID`. Isolated build followed by smoke passes.

## Known limitations and unresolved risks

1. Node execution is deterministic/local, but `EXECUTION_MODE=worker` now provides a Redis-backed separate worker boundary; managed multi-node scheduling, checkpoint locking, and encrypted lifecycle controls remain.
2. Local authentication, workspace isolation, RBAC, actor audit identity, bounded allowlisted JWKS retrieval, and deterministic rotated-key refresh are implemented; hosted IdP provisioning, MFA, and secret-manager wiring remain.
3. PolicyGateway covers current protected actions and Research reads; generalized future tool/external-action adapters and budget enforcement remain.
4. PostgreSQL migrations, trigger immutability, API behavior, and idempotency concurrency pass locally; hosted load/performance evidence remains.
5. API SSE is live, cursor-resumable, and connection-bounded; the operator page now subscribes with reconnect-enabled `EventSource`, and the bounded local reverse-proxy smoke verifies reconnect delivery while hosted ingress/backpressure evidence remains.
6. Generic retry/checkpoint recovery and in-flight Research Team cancellation are proven locally; multi-process concurrency and async cancellation of arbitrary future tools remain.
7. Artifacts support bounded/checksum-verified inline and S3-compatible full or single-range downloads; managed object-storage lifecycle, encryption, and true streaming remain.
8. The core user journey is complete in the UI, but generic multi-agent graph authoring is not.
9. Automated E2E, route-matrix accessibility, security negatives, PostgreSQL concurrency, and restart evidence pass locally; assistive technology and performance/load evidence remain.
10. Production-like containers, readiness, local telemetry wiring, Compose staging smoke, MinIO-backed artifacts, and operations runbooks now exist; managed object storage, hosted staging, approved collector receipt/retention/alerts, managed backup/restore, and production secret/identity controls remain.
11. Current deterministic research synthesis uses summary-level Wikipedia retrieval; it is useful as
    a demo but not a general high-assurance research engine.
12. The supported Python 3.11–3.13 import boundary and repository-owned shared test toolchain are
    warning-clean after the dependency floors were raised. Python 3.14 still reports LangGraph/
    Pydantic compatibility, and the parent-directory PostCSS configuration reports a Node package-
    type warning; neither is suppressed or claimed as repository support.
13. Python runtime dependencies are committed in `apps/api/requirements.lock` with universal
    platform hashes and installed with `pip --require-hashes` in the API/worker images. Pinned
    CycloneDX SBOM generation now covers the workspace and all three deployable images locally and
    in CI; license review, provenance/signing, and hosted dependency-policy evidence remain
    deployment follow-ups.

## Phase 1 evidence commands

| Command | Result |
| --- | --- |
| `apps/api/.venv/Scripts/python.exe -m pytest -q` (from `apps/api`) | Pass; 10 tests. |
| `apps/api/.venv/Scripts/python.exe -m ruff check app tests` (from `apps/api`) | Pass. |
| `apps/api/.venv/Scripts/python.exe -m mypy app` (from `apps/api`) | Pass. |
| `apps/api/.venv/Scripts/python.exe -m pytest -q` (from `apps/api`) | Pass; 10 tests, including SSE cursor, checkpoint retry, and startup recovery. |
| `$env:DATABASE_URL='sqlite+pysqlite:///./phase2-migration.db'; apps/api/.venv/Scripts/python.exe -m alembic upgrade head` | Pass; fresh SQLite upgraded through `0001`–`0003_runtime_durability`. |
| `pnpm --filter @agent-os/web e2e` with `CI=true` | Pass; 3 tests, 375/768/1024/1280 overflow checks. |
| `next lint` (from `apps/web`) | Pass; no warnings/errors. |
| `tsc --noEmit` and `next build` (from `apps/web`) | Pass; nine routes built. |
| Manual in-app browser journey | Pass; create, draft, validate, publish, run, approval, output/context/evaluation, replay. |

## Phase 2 evidence commands

| Command | Result |
| --- | --- |
| `apps/api/.venv/Scripts/python.exe -m pytest tests/test_runtime_durability.py -q` (from `apps/api`) | Pass; 3 tests for cursor SSE, checkpoint retry, and startup recovery. |
| `apps/api/.venv/Scripts/python.exe -m pytest -q` (from `apps/api`) | Pass; 10 tests. |
| `apps/api/.venv/Scripts/python.exe -m ruff check app tests` (from `apps/api`) | Pass. |
| `apps/api/.venv/Scripts/python.exe -m mypy app` (from `apps/api`) | Pass. |
| `pnpm --filter @agent-os/web e2e` with `CI=true` | Pass; 3 tests, including complete journey and responsive checks. |

## Phase 2 limitations and unresolved risks

1. The API still uses deterministic adapter nodes; production Compose runs them in a separate Redis-dispatched worker. Managed multi-node scheduling, checkpoint locking, and encrypted lifecycle controls remain.
2. Published immutability is enforced in the current service path, not yet at DB/ORM/SQL boundaries.
3. Browser tests use isolated SQLite; PostgreSQL and Redis evidence is still absent.
4. The research bootstrap lock is process-local; multi-worker deployment requires a database-level uniqueness/idempotency strategy.
5. Formal accessibility scanning and assistive-technology verification remain Phase 5 work.

## Phase 3 evidence commands

| Command | Result |
| --- | --- |
| `apps/api/.venv/Scripts/python.exe -m pytest tests/test_api_hardening.py -q` (from `apps/api`) | Pass; 5 tests for pagination, idempotency, artifact downloads, validation envelopes, and SQL immutability. |
| `apps/api/.venv/Scripts/python.exe -m pytest -q` (from `apps/api`) | Pass; 15 API tests. |
| `apps/api/.venv/Scripts/python.exe -m ruff check app tests` (from `apps/api`) | Pass. |
| `apps/api/.venv/Scripts/python.exe -m mypy app` (from `apps/api`) | Pass. |
| `$env:DATABASE_URL='sqlite+pysqlite:///./phase3-migration.db'; apps/api/.venv/Scripts/python.exe -m alembic upgrade head` | Pass; fresh SQLite upgraded through current head `0006_external_identity`. |
| `$env:DATABASE_URL='sqlite+pysqlite:///./phase3-downgrade.db'; apps/api/.venv/Scripts/python.exe -m alembic downgrade 0003_runtime_durability` | Pass; Phase 3 downgrade is reversible on SQLite. |
| `$env:DATABASE_URL='postgresql+psycopg://agent_os:agent_os@localhost:5432/agent_os_test'; apps/api/.venv/Scripts/python.exe -m alembic upgrade head` | Pass; PostgreSQL 16 migrated from zero to current head `0006_external_identity`. |
| Same PostgreSQL `DATABASE_URL`; `apps/api/.venv/Scripts/python.exe -m pytest -q` | Pass; 15 API tests. |
| Isolated `agent_os_trigger_test` PostgreSQL database with `psql` direct update | Pass; trigger rejected `published agent versions are immutable`. |
| `pnpm --filter @agent-os/web e2e` with `CI=true` | Pass; 3 browser tests after API/schema hardening. |

## Phase 3 limitations and unresolved risks

1. PostgreSQL zero-to-head migration, API suite, and trigger smoke pass locally; broader multi-process race/load evidence remains Phase 5.
2. Idempotency keys are durable and unique, but a multi-process PostgreSQL race suite is still required.
3. Artifact content supports inline and S3-compatible storage with a 2 MiB bound and bounded single-range reads; managed retention, encryption, and lifecycle policy remain deployment work.
4. Pagination retains array responses for compatibility and does not yet return total-count metadata.

## Phase 4 evidence commands

| Command | Result |
| --- | --- |
| `python -m pytest tests/test_security_policy.py -q` (from `apps/api`) | Pass; focused security tests cover workspace isolation, RBAC, policy decisions, typed/adversarial tool schemas, redaction, local token auth, audit scope, OIDC subject provisioning, and HttpOnly session-cookie authentication. |
| `$env:DATABASE_URL='postgresql+psycopg://agent_os:agent_os@localhost:5432/agent_os_test'; python -m pytest -q` | Pass; 38 API tests on PostgreSQL 16, including LangGraph transitions, unified tool-policy negatives, OIDC negative paths, outbox parity, S3 adapter coverage, worker-mode queue unit coverage, and Redis-loss durability. |
| `$env:DATABASE_URL='sqlite+pysqlite:///./phase4-migration.db'; python -m alembic upgrade head` | Pass; fresh SQLite reaches `0006_external_identity`. |
| `pnpm --filter @agent-os/web e2e` with `CI=true` | Pass; 3 browser tests after workspace/auth changes. |

## Phase 4 limitations and unresolved risks

1. OIDC-compatible validation, bounded HTTPS/allowlisted JWKS retrieval, and explicit subject
   provisioning prove the token boundary locally; provider rotation drill, refresh behavior, MFA,
   and hosted JWKS availability evidence remain.
2. PolicyGateway is centralized for current generic protected actions and Research reads; a generalized tool registry/external side-effect adapter remains.
3. Rate limiting is process-local; distributed deployments need Redis-backed quotas.
4. Current tools have typed, adversarially tested argument schemas; new future tools still require
   registry/schema additions and adversarial corpus coverage.

## Phase 5 evidence commands

| Command | Result |
| --- | --- |
| `$env:DATABASE_URL='postgresql+psycopg://agent_os:agent_os@localhost:5432/agent_os_test'; apps/api/.venv/Scripts/python.exe -m pytest -q` | Pass; 38 API tests on PostgreSQL 16, including Redis integration and PostgreSQL concurrency/idempotency. |
| `$env:DATABASE_URL='sqlite+pysqlite:///./test-agent-os.db'; apps/api/.venv/Scripts/python.exe -m pytest -q` | Pass; 22 tests and 2 expected PostgreSQL-only skips. |
| `pnpm --filter @agent-os/web e2e` with `CI=true` | Pass; 4 browser tests including axe serious/critical scan. |
| `pnpm format:check`, `pnpm lint`, `pnpm typecheck`, `pnpm test` | Static checks pass; repository-owned formatting/lint/type/test checks are green. External Python/Vite deprecation warnings remain. |
| Browser test interpreter fallback | Pass; Playwright detects an incomplete local `.venv`, reports the reason, falls back to the working `python`, and the no-override isolated 6-test suite passes. |

## Phase 5 limitations and unresolved risks

1. CI has PostgreSQL/Redis service definitions and E2E steps but has not been observed in a hosted runner from this environment.
2. API tests use a session-reset fixture rather than per-test transactions; production concurrency still needs load/performance targets.
3. Route-matrix automation now scans all operator routes for serious/critical axe findings and local full-page visual baselines cover six routes at two widths; assistive-technology and hosted visual execution remain.
4. External identity provider, hosted provider/billing evidence, and hosted production deployment remain Phase 6/7 work.

## Phase 7 local release evaluation (2026-08-14)

| Evaluation area | Result |
| --- | --- |
| Static checks | Pass: format, lint, TypeScript, and mypy. |
| Supported-runtime compatibility check | Pass; `py -3.13 -W error::DeprecationWarning -W error::UserWarning -c "from app.main import app"` imports the API without third-party compatibility warnings. FastAPI 0.141.1 removes the deprecated coroutine helper; Python 3.14 remains outside the supported range because LangGraph imports Pydantic-v1 compatibility code. |
| Shared test toolchain warning check | Pass; `pnpm --filter @agent-os/shared test` succeeds on Vitest 3.2.4/Vite 6.4.1 without the Vite CJS API warning. The only remaining Node `MODULE_TYPELESS_PACKAGE_JSON` warning resolves to `C:\Users\User\postcss.config.js`, outside this workspace. |
| API and database | Pass locally: 112 isolated PostgreSQL tests and 110 local API tests (two expected PostgreSQL-only skips), zero-to-head migration through `0010_lease_fencing`, trigger smoke, concurrent run/action idempotency, token-fenced stale-worker rejection, lease-aware worker restart recovery, worker-heartbeat readiness behavior, local JWKS rotation and HttpOnly session-cookie behavior, production session-cookie origin rejection, provider usage/cost reconciliation, resumable SSE/window behavior, fail-closed readiness evaluation and scorecard consistency, quality-gated publishing, production generic provider-requirement and quality-gate validation, conditional route selection, SQL-backed LangGraph checkpoint recovery/retention, artifact encryption and production-only HTTPS model transport request coverage, and outbox delivery/reclaim. |
| Browser and accessibility | Pass locally: 14-test Playwright suite; 13/13 executed Compose tests pass after rebuilding the runtime-proxy web image, the clean-database full-page visual test passes locally with twelve baselines, and zero-violation route-matrix axe scans, named-control/landmark checks, credentialed-session fetch behavior through same-origin `/api`, form focus, conditional workflow creation, Research Team cancellation, and the Compose staging journey are covered. |
| Runtime safety | Pass for current bounded adapters: token-fenced leases, stale-worker heartbeat/event/release rejection, lease-aware worker restart recovery, cancellation-aware in-flight research tools, bounded parallel fan-out, budget/deadline enforcement, approval rejection, durable protected-action reservation/deduplication, bounded resumable SSE, and separate worker. |
| Deployment | Pass locally: API/worker/web images build and all Compose services become healthy; the immutable web image uses the runtime-resolved same-origin API/SSE proxy with no baked loopback origin; the production template's one-shot migration contract is statically validated and API startup is gated on successful completion. |
| Security release gates | Partial: local auth/RBAC/policy/redaction, bounded allowlisted JWKS, and Redis distributed quota tests pass, and pinned Docker-backed filesystem/API/worker/web Trivy scans report zero HIGH/CRITICAL findings; external IdP, secret-manager rotation, independent threat review, and hosted ingress remain. |
| Managed operations | Partial: bounded local PostgreSQL restore integrity now passes; managed backup/restore drill, managed object storage, approved collector receipt/retention/alerts, and hosted staging remain. |
| **Score** | **85.00/100 — not a production release** |

The 95/100 hard gate is intentionally not claimed. The remaining work requires a product decision
and external authority: which identity provider and token claims to trust, a hosted staging target,
managed PostgreSQL/Redis/object storage credentials, an approved OTLP collector, and a managed
backup/restore drill. Until those are supplied, the highest reproducible evidence is the local
score above.

## Latest completed milestone

Phase 6/7 release-evidence hardening: the evaluator now recomputes category scores from weight ×
maturity, verifies the 100-point total and headline consistency, reports a structured score
breakdown, treats only exact `Pass`/`Verified` statuses as final, and caps the effective release
score at 69 while any local-only gate remains. The corrected current local score is 85.00/100 (the
prior 86.00 headline did not match the category table), with effective release score 69.00. The
guarded CI workflow now provides an opt-in hosted E2E job that requires explicit HTTPS origins and
short-lived staging secrets without using them on normal pushes. The current Phase 6 web-deployment
milestone also builds the client with an empty public API origin and routes browser `/api/*` calls
through a bounded runtime-resolved proxy using `API_URL`; the rebuilt immutable image contains no
localhost/loopback API origin, the Compose proxy contract and credentialed-session browser test pass,
and the full Compose suite remains 13/13 executed passed with one intentional visual skip. In the
preceding Phase 6 milestone,
the production Compose contract now runs Alembic in
a one-shot `migrate` service, gates API replicas on `service_completed_successfully`, and keeps
migrations out of the API command. The fail-closed production preflight and API test suite validate
the structure without exposing environment values. Local development Compose remains unchanged as
a single-instance smoke stack. The previous browser-auth milestone remains evidenced by fourteen
browser tests, with the isolated local CI run passing 14/14 and the Compose run passing 13/13 with
the clean-database visual test intentionally skipped.

## Next milestone

Phase 6 remaining gate: add a hosted staging deployment with an external identity provider and
managed PostgreSQL/Redis/object storage, run the release suite through that environment, and
capture approved OTLP collector plus managed backup/restore evidence before final Phase 7 scoring.

## Phase 6 evidence commands

| Command | Result |
| --- | --- |
| `docker compose build api worker web` | Pass; API/worker Alpine and standalone Next.js web images build locally. |
| Pinned Trivy Docker scans (`aquasec/trivy:0.59.1`) | Pass; workspace filesystem scan (generated dependency/build directories excluded) and `agent-os-scaffold-api:latest`, `agent-os-scaffold-worker:latest`, and `agent-os-scaffold-web:latest` image scans all return zero MEDIUM/HIGH/CRITICAL findings (the release gate is HIGH/CRITICAL). |
| `docker compose up -d api worker web` | Pass; PostgreSQL/Redis health-gated dependencies start, the local API migration path completes, worker stays separate, and web becomes healthy. |
| Compose worker migration ordering | Pass; `worker.depends_on.api.condition=service_healthy` prevents schema access before local API migrations; a recreated stack showed API healthy before worker start, and worker logs recorded `worker.started` with no `UndefinedTable` crash. |
| Worker queue dispatch smoke | Pass; worker logs show `worker.started` with `executionMode=worker`, Redis dequeue/dispatch for fresh generic run IDs, and `LLEN agent-os:runs` returns `0` after consumption. |
| Event outbox parity and delivery smoke | Pass; Compose PostgreSQL reports 810 `run_events`, 810 `event_outbox` rows, 0 missing handoffs, all 810 rows dispatched, and Redis `agent-os:events` contains 810 stable-ID envelopes after staging E2E. |
| Compose artifact storage smoke | Pass; MinIO bucket auto-created, PostgreSQL artifact rows have `content IS NULL` with an `s3://` URI, and the audited download returns the checksum/size headers and object bytes. |
| Artifact server-side encryption | Pass; `tests/test_artifact_storage.py` asserts AES256 and `aws:kms` upload headers (including `SSEKMSKeyId`), while `tests/test_config.py` rejects missing or contradictory production encryption settings. Managed key policy, rotation, and retention remain external gates. |
| Artifact range API tests | Pass; `tests/test_api_hardening.py` verifies explicit, open-ended, suffix, malformed, multiple, and unsatisfiable byte ranges, with checksum/size invariants and structured `206`/`416` responses. |
| Protected-action idempotency tests | Pass; `tests/test_security_policy.py` verifies one durable run/node/action record across a retry, keyed reserve/complete/deduplicate events, redacted request metadata, and fail-closed behavior for an unresolved reservation. |
| Resumable SSE API tests | Pass; `tests/test_runtime_durability.py` verifies explicit and `Last-Event-ID` cursor resume, malformed cursor rejection, bounded connection windows, reconnect hints, terminal close, and no-transform/no-buffer response headers. |
| SSE reverse-proxy/backpressure smoke | Pass; `pnpm sse:proxy:smoke` delivered 186 contiguous unique events across 7 bounded local proxy connections, completed all 60 nodes, and reached `run.completed`; hosted ingress/TLS/backpressure evidence remains. |
| Production readiness evaluator | Pass; `pnpm readiness:check -- --report-only` recomputes category score 85.00, reports effective release score 69.00 because 15 of 16 gates are local-only, and emits the score plus hard-gate blockers; inconsistent category math and local-only statuses fail closed, and the default command exits 1 until the 95/100 release threshold is met. |
| OTLP collector receipt smoke | Pass; `pnpm otel:receipt:smoke` temporarily recreated Compose API/worker with a local OTLP endpoint, parsed 136 spans across 2 collector requests from both `agent-os-api` and `agent-os-worker`, completed a bounded run, and restored the no-export configuration; hosted collector/retention/alerting evidence remains. |
| Worker restart recovery smoke | Pass; `pnpm worker:restart:smoke` rebuilt a Compose worker, restarted it during a bounded 60-node run, and verified terminal completion, 60 completed nodes, and exactly one `run.recovered` event. |
| Compose protected-action smoke | Pass; rebuilt worker-mode API completed an approved `send_email` action with exactly one `external_action.reserved` and one `external_action.completed` event on the migrated `0010_lease_fencing` schema. |
| `curl -H 'X-Request-ID: smoke-trace' http://localhost:8000/health` plus API logs | Pass; response correlation header and JSON request log include a valid OpenTelemetry trace ID. |
| `curl http://localhost:8000/ready` with Redis stopped | Pass; HTTP 503 with `redis: unavailable`. |
| `curl http://localhost:8000/health/ready` after Redis recovery | Pass; HTTP 200 with database and Redis `ok`. |
| `curl http://localhost:8000/metrics` | Pass; bounded queue/run/tool/approval/evaluation counters plus token and cost aggregates returned (`runs_total=69`, `tool_invocations_total=1`, `run_tokens_total=10242`, `run_cost_total=0.019466`). |
| `STAGING_E2E=1 pnpm --filter @agent-os/web e2e` | Pass after rebuilding the web image; 13 executed Playwright tests against the Compose stack (one clean-database visual test is intentionally skipped there) with same-origin runtime-proxy credentialed-session fetch behavior, MinIO-backed artifacts, verified artifact download filename, structured context/evaluation/artifact inspection, technical trace filtering, agent quality scorecard, keyboard tab activation, mobile focus trapping, zero-violation route-matrix axe, stable landmarks/named controls, conditional workflow edge creation, version comparison, and the complete supervised journey. The harness accepts explicit `E2E_BASE_URL`/`E2E_API_URL` plus ephemeral auth headers for the pending hosted run. |
| `docker compose build web`; image static-origin scan; `curl http://localhost:3000/api/v1/dashboard` | Pass; the production Next build includes dynamic `/api/[...path]`, the immutable client chunks contain no `localhost:8000` or `127.0.0.1:8100` origin, and the same-origin proxy reaches the Compose API after an API restart. |
| Guarded hosted E2E workflow | Configured but not executed; `.github/workflows/ci.yml` exposes `workflow_dispatch` input `run_hosted_e2e`, requires HTTPS `STAGING_WEB_URL`/`STAGING_API_URL` and short-lived staging identity secrets, and runs the same suite only when explicitly enabled. No hosted evidence is claimed until a staging run succeeds. |
| `CI=1 pnpm --filter @agent-os/web e2e -- --grep "clean dashboard"` | Pass; clean local SQLite run verifies twelve full-page visual baselines across six operator routes at 1280px and 375px widths. |
| Compose workflow smoke | Pass; live two-agent sequential and parallel workflows completed with two child runs, audited `workflow.agent.*` plus versioned `handoff.created` events, and bounded handoff envelopes; worker logs show queue dispatch. |
| `scripts/security_scan.ps1 -SkipImages` | The PowerShell wrapper remains explicitly unavailable when the Trivy binary is not installed (exit 2). Equivalent pinned Docker-backed scans completed on 2026-08-14: filesystem scan of the workspace and `agent-os-scaffold-api:latest`, `agent-os-scaffold-worker:latest`, and `agent-os-scaffold-web:latest` all returned zero MEDIUM/HIGH/CRITICAL findings. CI uses the same pinned HIGH/CRITICAL Trivy policy. |
| `pnpm format:check`, `pnpm lint`, `pnpm typecheck`, `pnpm test` | Pass after the latest hardening; static checks, shared test, and 110 local API tests + two expected PostgreSQL-only skips (warnings include LangGraph/Pydantic compatibility). |
| `uv pip compile apps/api/requirements.txt --python-version 3.12 --universal --generate-hashes --output-file apps/api/requirements.lock` | Pass; the committed 147 KB runtime lock pins the Python 3.12 dependency graph with hashes and platform markers. Windows Python 3.13 and 3.14 pip dry runs pass with `--require-hashes`; CI verifies the same lock before development installs. |
| `pnpm sbom:generate` | Pass; pinned Trivy `0.59.1` generated one workspace and three image CycloneDX 1.6 files under the ignored `artifacts/sbom/` directory (60, 118, 48, and 118 components respectively). The script also passes `-SkipImages` for the bounded workspace-only path and rejects output paths outside the workspace; CI uploads the same artifact set. |
| `pnpm production:preflight -- --env-file <contract>` | Pass; complete secure contract accepted with no secret values in output, while mutable image digests, insecure object-storage endpoints, and an invalid production migration/API dependency contract fail closed. The template is `deploy/docker-compose.production.yml`; no hosted infrastructure is claimed. |
| Fenced worker lease regression | Pass; `python -m pytest -q tests/test_runtime_durability.py::test_stale_worker_fencing_rejects_heartbeats_and_events` proves a successor token fences the predecessor's heartbeat, event append, and release, while the successor can append normally; the API response omits the internal token. SQLite and PostgreSQL migration head are `0010_lease_fencing`. |
| `pnpm --filter @agent-os/api format:check` | Pass; all 41 API application/test files are Ruff-formatted after the release-hygiene normalization, with no logic or dependency changes. |
| `pnpm quality:smoke` | Pass; repository-owned Research quality fixture v1 verifies deterministic-v1 synthesis version, stable fingerprint under source reordering/timestamp changes, expected source/finding counts, quality score, and changed-evidence fingerprint drift without database or network access. |
| PostgreSQL `python -m pytest -q` | Pass; 112 tests on an isolated local PostgreSQL database, including LangGraph branching, SQL-backed checkpoint recovery/retention, token-fenced lease recovery/non-steal behavior, sequential/parallel agent orchestration with typed handoffs, bounded conditional cross-agent routing, bounded provider generation/model evaluation, provider usage/cost reconciliation, transactional outbox delivery/reclaim, distributed rate-limit behavior, cancellation-aware research tools, resumable SSE/window behavior, local JWKS rotation/unknown-key behavior, fail-closed readiness evaluation and scorecard consistency, strict local-vs-final hard-gate evaluation, hosted-E2E workflow contract coverage, runtime web-proxy contract coverage, structured terminal-error/retryability, budget/deadline enforcement, production configuration validation, one-shot production migration contract validation, bounded OIDC/JWKS retrieval, typed/adversarial tool schemas, unified tool policy, quality-gated publishing, protected-action idempotency/deduplication, OIDC, S3 adapter encryption headers, worker queue fallback, concurrent idempotency, readiness, and metrics coverage. |
| SQL-backed LangGraph checkpoint recovery and retention | Pass; `tests/test_langgraph_runtime.py` verifies a fresh `SQLAlchemyCheckpointSaver` reads run-scoped state, enforces a small retention cap, tolerates a concurrent prune during pending writes, supports explicit deletion, and rejects unsafe caps; generic and conditional workflow tests verify persisted checkpoint rows with `run_id` metadata. Alembic `0010_lease_fencing` upgrades cleanly on SQLite/PostgreSQL. |
| Provider adapter tests | Pass; `tests/test_providers.py` and `tests/test_provider_runtime.py` verify env-only credentials, HTTPS/host policy, bounded requests, strict model-evaluator JSON, usage total/cost reconciliation, audited lifecycle events, and provider-backed artifact/evaluation output using a fake transport. |
| Provider usage reconciliation | Pass; invalid/contradictory token totals fail closed as `MODEL_USAGE_INVALID`; bounded `usage.cost_usd` takes precedence over the adapter estimate and audited completion metadata records cost provenance. Hosted invoices and price-schedule reconciliation remain. |
| `pnpm perf:smoke -- --health-count 20 --run-count 5` | Pass; rebuilt Compose health p95 24.83 ms, readiness p95 25.50 ms, and run p95 1105.72 ms, under the 500 ms/5 s thresholds. |
| `pnpm backup:restore:smoke` | Pass; bounded 693,929-byte custom-format PostgreSQL dump passed `pg_restore --list`, SHA-256 `605341887b81d1f876025dbb65d382f2e740dad8f1500df3b91a2478e80403de` was captured, 142 source/restored agents and head `0010_lease_fencing` matched, and temporary database/container/host dump cleanup completed. |
| `python -m ruff check app/auth.py app/config.py tests/test_config.py tests/test_security_policy.py` plus `python -m mypy app` | Pass; bounded JWKS client construction, HTTPS/host allowlist enforcement, production timeout/cache bounds, and auth error handling are type/lint clean. |
| `python -m pytest -q tests/test_config.py tests/test_security_policy.py` | Pass; 25 focused auth/config tests including unsafe JWKS configuration rejection, cache reuse parameters, rotated-key refresh, unknown-key rejection, generic invalid-token handling, and HttpOnly session-cookie authentication. `tests/test_health.py` additionally proves production session-cookie origin rejection. |
| JWKS rotation verification | Pass; `tests/test_security_policy.py::test_jwks_rotation_refreshes_for_a_new_signing_key_and_fails_unknown_kid` validates key A, one bounded refresh for key B, cached key-B reuse, and generic 401 rejection for unknown key C without network or credentials. |
| `python -m pytest -q tests/test_security_policy.py tests/test_providers.py` | Pass; 20 tests including typed tool schemas, unknown/extra-field rejection, control-character and host-confusion adversarial cases, provider policy, usage/cost reconciliation, and model adapter behavior. |

Reproducible Docker-backed scan commands used for the local result (PowerShell):

```powershell
$trivyCache = Join-Path $env:TEMP 'agent-os-trivy-cache'
docker run --rm -v "${PWD}:/workspace" -v "${trivyCache}:/root/.cache/trivy" aquasec/trivy:0.59.1 fs --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed=false --exit-code 1 --skip-dirs /workspace/apps/api/.venv --skip-dirs /workspace/node_modules --skip-dirs /workspace/.next --skip-dirs /workspace/.pnpm-store --skip-dirs /workspace/.mypy_cache --skip-dirs /workspace/.pytest_cache --skip-dirs /workspace/.ruff_cache --skip-dirs /workspace/.git /workspace
foreach ($image in @('agent-os-scaffold-api:latest','agent-os-scaffold-worker:latest','agent-os-scaffold-web:latest')) { docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "${trivyCache}:/root/.cache/trivy" aquasec/trivy:0.59.1 image --severity HIGH,CRITICAL --ignore-unfixed=false --exit-code 1 $image }
```

## Phase 6 limitations and unresolved risks

1. The Compose stack is a production-like local/staging boundary, not hosted staging; no external
   DNS, TLS, ingress, managed PostgreSQL/Redis/object-storage, or lifecycle/retention evidence is available here.
2. OpenTelemetry spans are instrumented and local OTLP HTTP receipt is verified through the bounded
   collector smoke; no approved hosted collector/backend, retention, alerting, or export-failure
   drill is available here.
3. OIDC-compatible JWT validation is implemented with explicit pre-provisioning; external IdP
   rotation, MFA, secret-manager wiring, and workspace-admin provisioning remain release gates.
4. A bounded local custom-format dump/restore drill now verifies archive integrity, checksum,
   isolated schema/data/head recovery, and cleanup; scheduled managed snapshots, encrypted
   retention, and a managed restore drill have not been executed.
5. Provider-backed generation/evaluation is locally bounded and policy-gated, but no hosted model,
   billing reconciliation, key-rotation, latency, or quality-regression evidence is available.
