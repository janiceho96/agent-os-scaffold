# Agent OS — Architecture Decision Log

Use this file for important decisions.

## ADR-001 — Agent Versions Are Immutable

Status: Accepted

Reason:
Historical runs must remain reproducible.

Consequence:
Editing a published agent creates a new version.

---

---

## ADR-002 — Runtime Adapter

Status: Accepted

Reason:
UI/control plane should not depend directly on LangGraph internals.

Interface:
- start
- pause
- resume
- cancel
- retry
- get state
- stream events

---

## ADR-003 — Event-Driven Progress

Status: Accepted

Reason:
Fake progress percentages are unreliable.

UI shows meaningful state transitions and emitted events.

---

## ADR-006 — Shared Operator Shell and Schema-Driven Run Forms

Status: Accepted

Reason:
The core operator journey must be usable without direct API calls, while published versions remain
the source of truth for executable behavior.

Decision:
Use one responsive application shell with route-aware navigation and shared accessible controls.
Render generic run input forms from the published version's JSON schema, and keep the version editor
read-only after publication. UI state is refreshed from API responses rather than inferred from
optimistic transitions.

Consequence:
New agent types can be launched without bespoke forms. JSON schema validation and API validation
remain authoritative; the UI must show field-level errors and explicit approval previews.

---

## ADR-007 — Browser Acceptance Runs Use Isolated SQLite Fixtures

Status: Accepted

Reason:
The browser suite must be repeatable on developer machines and CI even when PostgreSQL is not
available, without touching a user's existing local database.

Decision:
Playwright creates a unique, gitignored SQLite database per run, migrates it before starting the
API web server, and runs the web app against that isolated API. PostgreSQL integration remains a
separate production hard gate and cannot be inferred from this fixture.

Consequence:
Core UI journey evidence is deterministic and portable. The readiness ledger must continue to
mark PostgreSQL/Redis integration as incomplete until those services are exercised.

---

## ADR-004 — Human-Readable + Developer Trace

Status: Accepted

Reason:
Operators and engineers need different levels of detail.

Status: Accepted
Reason:
Milestone 0 needs a small, reliable control-plane foundation while preserving a path to the
LangGraph runtime described in the architecture documents.
Decision:
Use a pnpm monorepo with Next.js/TypeScript for the web app and FastAPI/Python for the API. Use
PostgreSQL through SQLAlchemy/Alembic, with Docker Compose as the local development service.

Status: Accepted
Reason:
Agent versions must be reproducible and safe to reference from future runs.
Decision:
Persist registry and runtime domain objects with SQLAlchemy models and expose a stable `/api/v1`
control-plane API. Publishing sets `immutable=true`; published records are never edited in place.

Status: Accepted
Reason:
The first runtime needs to work locally before a queue or external worker is introduced.
Decision:
Use a bounded in-process runtime adapter for the MVP, with durable run/event rows and a replaceable
interface. Later queue workers can consume the same run lifecycle without changing the API.

---

## ADR-005 — Research Teams Use Explicit Role Handoffs

Status: Accepted

Reason:
Operators need to see which specialist produced each intermediate result and how evidence moved
through the team.

Decision:
Represent the research team as five immutable agent versions in a versioned workflow template.
Execute the roles sequentially through a bounded runtime adapter, checkpoint their shared state,
and emit agent, handoff, policy, tool, source, evaluation, artifact, and terminal run events. Public
source reads are policy-checked and external writes remain disabled.

Consequence:
The first demo is deterministic and uses summary-level public retrieval. A later model/runtime
adapter can improve synthesis without changing the run, event, artifact, or UI contracts.

---

## ADR-008 — Database-Leased Runtime Recovery and Cursor SSE

Status: Accepted

Reason:
An in-process daemon thread cannot survive an API restart, and a one-shot event replay cannot
support a live operator workspace. The MVP needs a small durable boundary before introducing an
external queue or LangGraph checkpointer.

Decision:
Persist a run attempt, worker lease, lease expiry, and heartbeat on each run. Runtime managers
claim queued/stale work atomically, update the lease at node boundaries, and release it at every
pause, approval wait, cancellation, failure, and completion. FastAPI startup requeues interrupted
generic and Research Team runs and resumes from their durable checkpoint. Run events may carry a
unique per-run event key; sequence collisions are retried before an event is accepted. The stream
endpoint accepts an `after` sequence cursor, polls for new events, emits JSON SSE records and
heartbeats, and closes after a terminal event or bounded stream lifetime.

Consequence:
Local restart recovery and reconnectable SSE are testable without Redis and preserve the existing
runtime adapter API. A production deployment still needs PostgreSQL concurrency evidence, an
external queue/worker process, a transactional outbox, proxy/backpressure testing, and a formal
LangGraph adapter.

---

## ADR-009 — Bounded API Collections, Idempotent Runs, and Inline Artifact Downloads

Status: Accepted

Reason:
The MVP returns unbounded collections, can create duplicate work when clients retry a request, and
stores artifact content without a verified download contract. Published versions also need an
invariant that cannot be bypassed by a future service or direct SQL path.

Decision:
List endpoints retain their array response shape for existing clients but accept bounded
`limit`/`offset` parameters plus endpoint-specific filter and sort parameters. Run-creation
endpoints accept an optional `Idempotency-Key`, persist it on the run, return the original run for
an identical retry, and reject reuse with a different request. Artifacts are limited to 2 MiB,
persist content type/size/SHA-256 metadata, and expose a checksum-verified attachment download.
The database migration installs update/delete triggers that reject mutations of published agent
versions; the service layer continues to fail fast with a structured 409 response.

Consequence:
Existing UI payloads remain compatible while clients can safely page and retry. Inline SQLite and
PostgreSQL artifact storage remains intentionally small and simple for this milestone; object
storage, resumable downloads, request rate limits, and richer pagination metadata remain later
deployment work.

---

## ADR-010 — Workspace-Scoped Local Auth and Central Policy Gateway

Status: Accepted

Reason:
Production Agent OS actions need an authenticated actor, workspace isolation, role checks, and a
single decision point for protected tools. The existing MVP had no principal boundary and embedded
approval/read checks inside individual runtimes.

Decision:
Add users, workspaces, memberships, and actor-based audit events. Every API route is authenticated
through a dependency; development mode bootstraps a local owner and can issue a bearer token, while
token-authenticated requests must belong to the requested workspace. Agents, runs, and workflows
carry workspace ownership and foreign objects resolve as not found. Mutating/operator actions
require the operator role. A shared PolicyGateway classifies risk and decides whether an action is
allowed or requires approval; generic execution and Research Team source retrieval call it. All
event/audit/error/output boundaries pass through recursive secret redaction, and request size,
rate, and correlation-ID guards apply at middleware.

Consequence:
The existing UI continues to work in local development without login ceremony, while production
can set `AUTH_REQUIRED=true` and use bearer tokens. A production identity provider, token rotation,
workspace-admin UI, external policy service, and distributed rate limiter remain later hardening.

---

## ADR-011 - Containerized Release Boundary and Dependency Readiness

Status: Accepted

Reason:
The API, worker, and web application must be deployable as separate, reproducible processes. A
static liveness endpoint is insufficient when PostgreSQL or Redis is unavailable, and operators
need a small, documented signal for release and incident checks.

Decision:
Provide multi-stage Dockerfiles for the Next.js web image and slim Python API/worker images. The
Compose stack starts PostgreSQL and Redis with health checks, runs migrations once in the API
entrypoint, and keeps the worker as a separate process. `/health` remains liveness; `/ready` and
`/health/ready` verify PostgreSQL and Redis. API middleware emits one-line JSON request records,
propagates `X-Request-ID`, and `/metrics` exposes bounded Prometheus counters. CI builds all three
production images after static, migration, API, and browser checks.

Consequence:
The same process boundary can be deployed to staging or a container scheduler, and dependency
failures are visible to health probes. The stack still needs a managed object store, external
identity provider, distributed rate limiting, OTLP exporter, and hosted staging evidence before a
95/100 production release.

---

## ADR-012 - S3-Compatible Artifact Storage with Explicit Inline Test Mode

Status: Accepted

Reason:
Inline artifact text in PostgreSQL is bounded and easy to test, but it couples large result
payloads to database storage and cannot provide a production retention/download boundary.

Decision:
Introduce an artifact storage adapter with two explicit modes. `inline` remains the default for
isolated unit/API tests. `s3` uploads bounded UTF-8 artifact content to an S3-compatible bucket,
stores only the `s3://` URI plus content type, size, and SHA-256 in PostgreSQL, and retrieves the
object through the existing audited download endpoint. Compose runs MinIO as a health-gated local
S3-compatible service; production supplies a managed object store and credentials through a secret
manager. Storage failures return a non-leaking 503 and never silently fall back to inline writes.

Consequence:
The same artifact contract works with MinIO, AWS S3, or another compatible provider while tests
remain deterministic without external storage. Retention, lifecycle policies, encryption keys,
range requests, and managed backup/restore remain deployment responsibilities.

---

## ADR-013 - Configurable OIDC JWT Validation with Explicit User Provisioning

Status: Accepted

Reason:
Local bearer tokens demonstrate the authorization boundary but are not a production identity
provider. Agent OS needs to validate issuer, audience, expiry, and signature without allowing an
arbitrary token subject to create workspace access.

Decision:
When `AUTH_JWKS_URL` or `AUTH_JWT_PUBLIC_KEY` is configured, bearer tokens are validated with
PyJWT using an explicit algorithm allowlist, required `sub`/`exp`, optional issuer and audience,
and bounded clock skew. The subject must match a pre-provisioned `User.external_subject`, and the
existing workspace membership/role check still applies. Unknown subjects, invalid claims, and
workspace mismatches fail closed. Development mode keeps the local token path when external JWT
settings are absent.

Consequence:
OIDC-compatible providers can be integrated without trusting arbitrary self-registration, while
workspace administrators retain control over membership provisioning. JWKS rotation, MFA, and
secret-manager wiring are deployment responsibilities and must be verified in hosted staging.

---

## ADR-014 - Redis Run Queue with Durable Database Recovery Fallback

Status: Accepted

Reason:
The API must not own runtime execution threads in a production-like deployment, while a queue
outage must not lose a run that was already durably created.

Decision:
Add an explicit `EXECUTION_MODE=worker` boundary. Run creation persists the queued run and then
pushes only its ID to Redis with bounded socket timeouts. The separate worker consumes IDs with a
bounded blocking pop and dispatches the appropriate runtime adapter. Every worker loop also scans
durable `queued` rows in a bounded batch, so Redis loss or a process restart is recoverable without
silently dropping work. Inline mode remains the deterministic default for isolated tests and local
development.

Consequence:
Compose and staging exercise the same API/worker process boundary used for deployment, with
structured dequeue/dispatch evidence and no unbounded retry loop. Redis remains an operational
dependency, and a managed queue, multi-node scheduling policy, and LangGraph checkpointer remain
future production gates.

---

## ADR-015 - LangGraph as the Bounded Generic Runtime Transition Engine

Status: Accepted

Reason:
The generic runtime previously hand-rolled node sequencing, which made graph validation and
future branching semantics difficult to reason about even though persistence and policy were
durable.

Decision:
Compile every generic published node list with LangGraph `StateGraph`. The adapter exposes a
single-step transition API: a bounded graph dispatches exactly one selected node per invocation,
then returns control to the database-backed runtime wrapper. The wrapper remains authoritative for
leases, checkpoints, cancellation, approvals, artifacts, cost accounting, and audited events.
Duplicate/empty nodes, invalid iteration limits, and graphs over 100 nodes fail closed before
execution. Research Team keeps its dedicated five-role adapter while its generic role versions
remain compatible with the same dependency.

Consequence:
LangGraph is now a real runtime dependency and graph compilation is covered by direct and API
tests without coupling the UI to LangGraph internals. Durable cross-process graph checkpointing,
conditional multi-agent branching, and provider-backed model execution remain later hardening
work; the existing SQL checkpoint is the source of truth during this milestone.

---

## ADR-016 - Transactional Outbox for Run-Event Delivery

Status: Accepted

Reason:
Run events are the audit and SSE source of truth, but a downstream publisher cannot safely infer
whether an event was committed when the event row and a delivery handoff are written separately.

Decision:
Add `event_outbox` with a unique `event_id` foreign key to `run_events`. `emit_event` flushes the
event parent, inserts exactly one pending outbox row, and commits both in the same transaction;
event-key retries return the existing event and repair a missing legacy outbox row. Migration
`0007_event_outbox` backfills all historical run events and preserves downgrade behavior.

Consequence:
Audit/event persistence has a durable, replayable handoff for a future broker publisher, and
PostgreSQL/SQLite tests prove one-to-one event/outbox parity. A managed publisher, retry scheduler,
and external broker receipt are still deployment responsibilities; pending rows are intentionally
not marked dispatched without a real consumer.

---

## ADR-017 - Unified Tool Authorization at the Policy Gateway

Status: Accepted

Reason:
Protecting the generic `execute` node and separately checking Research Team's host was not enough
to prove that future or fallback tools could not bypass policy.

Decision:
Add `PolicyGateway.authorize_tool(principal, tool_name, arguments, policy, approved)` as the
mandatory tool boundary. It enforces bounded JSON arguments, explicit workspace allow/deny lists,
HTTPS and host allowlists for network tools, and delegates risk/approval classification to the
existing decision engine. Generic external actions and both Research retrieval/fallback tools call
this method before execution; blocked or unknown tools fail closed and emit the normal audited
policy event.

Consequence:
Current external actions cannot execute around the gateway, and policy tests cover blocked,
unallowlisted, insecure, oversized, and approval-protected calls. A future tool registry can add
typed schemas and budgets behind this stable boundary; distributed policy service evaluation remains
a hosted deployment gate.

---

## ADR-018 - Bounded Conditional LangGraph Workflows

Status: Accepted

Reason:
The first LangGraph adapter preserved the MVP's linear node list, but production workflows need
deterministic branching without introducing cycles, unbounded retries, or process-local state.

Decision:
Accept an optional workflow `edges` list with `from`, `to`, and optional `when` route values, plus
an optional `entry` node. Compile the definition as an acyclic LangGraph DAG, require one connected
entry, reject ambiguous/unknown/duplicate edges, and bound the longest path by `max_iterations`.
The runtime selects a matching edge from the run input's bounded `route` value, otherwise uses the
single default edge, and persists `nodeId`, `nextNodeId`, and step count in the existing database
checkpoint. Nodes-only definitions retain their linear behavior.

Consequence:
Generic workflows can now make auditable, bounded route choices and resume by node identity after
pause, retry, or restart. This does not yet execute one published agent version as another node;
agent-as-node orchestration, durable LangGraph checkpointers, and provider-backed model execution
remain later milestones.

---

## ADR-019 - Bounded Redis Stream Delivery for the Event Outbox

Status: Accepted

Reason:
The transactional outbox guaranteed durable handoff rows but left them pending without a real
publisher, so downstream consumers had no production-like delivery boundary to observe.

Decision:
The separate worker claims a bounded batch of pending outbox rows using the existing status and
available-at columns, publishes redacted envelopes to a capped Redis Stream, and marks a row
dispatched only after `XADD` succeeds. Short `publishing` leases are reclaimed after expiry;
failures use bounded exponential backoff and become `dead` after the configured attempt limit.
Every envelope carries the stable `eventId`, so consumers deduplicate the rare crash window between
broker acknowledgement and the database status update.

Consequence:
Compose now exercises a real API/worker/outbox/Redis delivery path with zero missing handoffs and
stream evidence. Redis Streams is a local broker boundary, not proof of managed broker durability;
consumer groups, retention policy, and hosted failover remain deployment gates.

---

## ADR-020 - Fail-Fast Production Configuration Validation

Status: Accepted

Reason:
Development-safe defaults are useful for the local MVP, but allowing those defaults in a production
process can silently disable authentication, durable artifacts, or required identity validation.

Decision:
When `APP_ENV` is `production` or `prod`, API lifespan and worker startup call
`Settings.validate_production()`. The validator requires HTTPS app origin, PostgreSQL, Redis,
authentication, OIDC-compatible issuer/audience plus a JWKS URL or public key, S3-compatible
artifact configuration, and bounded request/rate/outbox settings. It reports field names only and
never includes credential values. Development and test environments keep their existing defaults.

Consequence:
Misconfigured production images fail before serving requests or consuming work, while self-hosted
staging can remain explicit about its environment. Provider-specific secret rotation and hosted
configuration distribution remain deployment responsibilities.


---

## ADR-022 - Sequential Agent-as-Node Workflow Runs

Status: Accepted

Reason:
The workflow registry stored multiple agent IDs but execution only launched the first agent, so
the advertised collaborative workflow path was not real or recoverable.

Decision:
Treat a workflow run as a durable parent run that creates at most twelve published-agent child
runs sequentially. The parent checkpoint stores `agentIndex`, `childRunId`, handoff metadata, and
phase; a worker or inline manager resumes from that checkpoint, propagates cancellation, and emits
one queued/started/completed event for each child transition. Child runs use the normal runtime,
policy, approval, artifact, and audit paths; the parent retains the first agent/version as its
stable anchor and applies a five-minute maximum workflow runtime.

Consequence:
The UI can select published agent nodes and launch a real bounded handoff workflow, and PostgreSQL
and Compose tests prove two child runs complete in order. Parallel fan-out, model-backed handoff
schemas, and a separate child-run table remain future hardening work.

---

## ADR-021 - Reproducible High/Critical Security Scans

Status: Accepted

Reason:
Passing functional tests does not establish that dependency, image, or repository-secret risks are
absent, and the release hard gate needs evidence independent of the application test suite.

Decision:
CI adds a pinned Trivy filesystem scan for dependency vulnerabilities and repository secrets, then
builds the API, worker, and web images and scans each image for HIGH/CRITICAL vulnerabilities. The
Windows-friendly `scripts/security_scan.ps1` runs the same severity policy locally, reports missing
scanner/image tooling explicitly, and only permits a skip when the operator passes `-SkipImages`.

Consequence:
Security findings fail CI instead of being hidden by a green test suite, while local environments
without Trivy produce an explicit unavailable result. This is evidence wiring, not proof that a
hosted run has passed; the first hosted result and threat-model review remain release gates.

---

## ADR-023 - Redis-Backed Distributed Request Quotas

Status: Accepted

Reason:
The in-process request counter protected one API process only. Multiple API replicas could each
accept a full quota, and a process restart discarded the counter. Production configuration needs a
shared, bounded guard that fails closed when its dependency is unavailable.

Decision:
Use a Redis `INCR` counter keyed by client and UTC minute with a 61-second expiry. The API returns
429 after the configured fixed-window quota and returns a structured 503 when Redis cannot be
reached. Development and isolated tests may explicitly use the memory backend; production startup
rejects that setting. Compose exercises the Redis backend for API and worker services.

Consequence:
Rate-limit decisions are consistent across API replicas and survive individual process restarts,
with bounded Redis socket timeouts and no unbounded retry. Fixed windows can burst at minute
boundaries; sliding-window/token-bucket behavior and managed Redis failover remain deployment
follow-ups.

---

## ADR-024 - Cancellation-Aware Research Tool Boundary

Status: Accepted

Reason:
The Research Team's Wikipedia read used a blocking socket call. Cancelling a run while that call
was in flight could wait for the socket timeout and then incorrectly enter the local fallback or
continue to later specialist stages.

Decision:
Run each bounded read-only research tool in a daemon thread with a nine-second outer deadline and
poll the durable run status every 100ms. A cancellation raises a dedicated control-flow exception,
emits one `tool.cancelled` event, and skips fallback, handoff, subsequent agents, artifacts, and
evaluation. The underlying urllib call keeps its existing eight-second timeout and has no write
side effect; the Agent OS runtime never waits for it after cancellation.

Consequence:
Cancellation now fails closed at the tool boundary and is covered by a blocking-tool integration
test. The read-only socket may finish in the background until its bounded timeout, so a future
async HTTP client or process-isolated tool runner can reduce residual resource usage; no unbounded
thread or retry is introduced.

---

## ADR-025 - Bounded Parallel Agent Fan-Out

Status: Accepted

Reason:
Sequential agent-as-node workflows provided durable handoffs but could not fan out independent
specialists. The production objective requires collaboration without introducing an unbounded
scheduler or losing parent/child auditability.

Decision:
Workflows may declare `orchestration=parallel`; the existing default remains `sequential`. The
parent creates at most twelve published-agent child runs, persists all child IDs in its checkpoint,
dispatches them through the inline or Redis worker path, and joins only after every child reaches a
terminal state. A failed, cancelled, or timed-out parent cancels unfinished siblings. Stable
`workflow.agent.queued`, `workflow.agent.started`, and `workflow.agent.completed` event keys make
recovery idempotent, and child status refreshes prevent stale identity-map reads.

Consequence:
Independent specialists can run concurrently with bounded fan-out and durable recovery. SQLite
isolated tests retain the sequential path; PostgreSQL integration proves concurrent child writers.
Provider-backed scheduling, weighted pools, and consumer-group work distribution remain future
deployment hardening.

---

## ADR-026 - Runtime Resource Budgets and Node Deadlines

Status: Accepted

Reason:
The deterministic runtime enforced iterations and total runtime but did not enforce the declared
tool-call policy or persist token/cost usage. A slow node could also consume the whole run budget
without a node-level deadline.

Decision:
Published versions may declare bounded `max_tool_calls`, `max_tokens`, `max_cost`, and
`node_timeout_seconds` values. The runtime estimates usage for each bounded node, rejects work
before execution when a token/cost/tool budget would be exceeded, records usage on `Run`, emits
`runtime.budget.updated`, and fails a node that exceeds its deadline. Existing versions without
these fields retain their prior defaults; final usage defaults remain deterministic when no node
usage was recorded.

Consequence:
Budget overruns and node timeouts are auditable, terminal, and covered by negative tests without
requiring a model provider. Usage estimates are intentionally conservative adapter accounting, not
provider billing; provider-specific token/cost reconciliation and streaming cancellation remain
deployment/runtime follow-ups.

---

## ADR-027 - Production Image Dependency Remediation

Status: Accepted

Reason:
The first pinned Trivy image scan found high/critical vulnerabilities in the Node base image's
bundled npm packages and in the Debian Python image layers. Leaving build tooling in the final web
image would preserve vulnerabilities that the standalone Next server does not need at runtime.

Decision:
Use Alpine-based Python 3.12 API and worker images with an explicit `apk upgrade` and pip 26.1.2.
Keep the web image on Node 20 Alpine with the same OS upgrade, pin Next.js and its ESLint config
to 15.5.23, pin PostCSS to 8.5.26, and remove npm/npx from the final standalone runner because
package installation is build-time only.
Run pinned Trivy filesystem and production-image scans without suppressions; the current local
Docker-backed scans report zero MEDIUM/HIGH/CRITICAL findings for all three production images.

Consequence:
The deployable images are smaller and locally pass the release severity gate while retaining the
existing React 18/Next 15 runtime contract. npm remains available in the builder through the base
image/corepack path, and hosted scanner, identity, and infrastructure evidence are still required
for a production release.

---

## ADR-028 - Bounded Provider and Model-Evaluator Adapter

Status: Accepted

Reason:
The runtime needed a real provider boundary without making deterministic local runs depend on
credentials or an external service. Direct model calls would also bypass the policy and audit
contracts required for protected actions.

Decision:
Use a small OpenAI-compatible `/chat/completions` adapter for provider-backed generation and
optional model evaluation. API keys are resolved only from an environment variable named by
`api_key_env`; raw keys are ignored if present in version configuration. External endpoints require
HTTPS and an explicit `tool_policy.allowed_hosts` entry, while HTTP is limited to localhost for
development. Requests have bounded timeout, output-token, and response-size limits. Every call is
authorized by the policy gateway and emits audited `policy.checked`, `tool.started`, and terminal
`tool.completed`/`tool.failed` events. Model evaluation accepts strict JSON, clamps scores to
`0..1`, and uses the existing pass threshold. Deterministic versions remain the default path.

Consequence:
The provider and evaluator contracts are locally testable with a fake transport and enforce
fail-closed configuration, budgets, and event ordering. Real provider credentials, billing
reconciliation, hosted key rotation, streaming, and model-quality golden datasets remain external
release work and are recorded in the readiness ledger rather than represented as completed.

---

## ADR-046 - Bounded Provider Usage Reconciliation

Status: Accepted

Reason:
The model adapter previously converted provider usage values directly to integers and always used
an internal token-price estimate. Contradictory token totals or an invalid provider-reported cost
could therefore enter durable run accounting without a clear provenance or fail-closed decision.

Decision:
Normalize provider usage at the adapter boundary. Prompt, completion, and total token values must
be non-negative integers below 10 million, and `total_tokens` must be at least prompt plus
completion usage. An optional numeric `usage.cost_usd` is accepted only within a bounded range and
becomes the run cost; otherwise the deterministic adapter estimate is used. `ModelResult` records
provider cost, estimate, and cost source, and audited `tool.completed` payloads expose those
non-secret accounting fields. Contradictory or invalid usage raises non-retryable
`MODEL_USAGE_INVALID` before run accounting is committed.

Consequence:
Local provider/runtime tests prove bounded usage reconciliation and cost provenance. Actual
provider invoices, price schedules, streaming usage, and billing reconciliation remain hosted
operations evidence and are not inferred from adapter estimates.

---

## ADR-029 - Bounded OIDC JWKS Retrieval

Status: Accepted

Reason:
External identity verification must fail closed without allowing an arbitrary network target,
unbounded key-discovery latency, or stale signing keys after an issuer rotation.

Decision:
When `AUTH_JWKS_URL` is configured, production requires HTTPS and an explicit hostname in
`AUTH_JWKS_ALLOWED_HOSTS`. The API reuses a bounded `PyJWKClient` cache (maximum eight client
configurations), with a 1–15 second request timeout and a 30–3600 second key-set lifespan. PyJWT
refreshes the cached set when an unknown `kid` is encountered. Invalid endpoint configuration,
network failures, and token errors return the existing generic 401 response; a pinned public-key
configuration remains supported for deployments that do not use JWKS.

Consequence:
Local tests prove the HTTPS/allowlist, bounds, cache reuse, and generic error boundary. A real
OIDC provider, key-rotation drill, hosted JWKS availability, MFA, secret-manager integration, and
independent identity review remain deployment evidence rather than local completion claims.

---

## ADR-030 - Repeatable PostgreSQL Restore Drill

Status: Accepted

Reason:
Backup commands existed, but the local release evidence did not prove that a PostgreSQL dump could
be restored into an isolated database without leaving temporary state behind.

Decision:
`scripts/backup_restore_smoke.ps1` creates a custom-format PostgreSQL dump, restores it into a
generated temporary database, verifies the `public.agents` schema, and removes the temporary
database, container files, and host dump in a `finally` block. OTLP remains opt-in through the
existing API/worker instrumentation and requires an approved external collector/backend.

Consequence:
Local dump/restore mechanics are reproducible and bounded. Managed collector receipt/retention,
encrypted snapshots, scheduled restore drills, and disaster-recovery objectives remain external
release gates.

---

## ADR-045 - Bounded Restore Integrity Evidence

Status: Accepted

Reason:
The local PostgreSQL restore drill previously proved only that one table existed after restore.
That did not detect a truncated/invalid archive, migration-head drift, or silent loss of the
representative agent catalog.

Decision:
Strengthen `scripts/backup_restore_smoke.ps1` with a 1 MiB–512 MiB dump-size bound, `pg_restore
--list` archive validation, host SHA-256 capture, source/restored `public.agents` row-count equality,
and source/restored Alembic-head equality. The temporary database and both dump copies remain
cleaned from a `finally` block.

Consequence:
Local archive and restore integrity are reproducibly checked with bounded storage and cleanup.
Managed encrypted snapshots, retention policy, scheduled restore drills, and RPO/RTO evidence
remain external deployment requirements.

The Compose worker also waits for API health rather than merely container start, preventing a
startup race in which the worker queries the PostgreSQL schema before the API migration command has
completed.

---

## ADR-031 - Fail-Closed Typed Tool Schemas

Status: Accepted

Reason:
The centralized policy gateway bounded serialized size and network hosts, but an undocumented tool
could still fall through to generic low-risk action handling, and known tools accepted arbitrary
fields or type-confused values.

Decision:
Register the five in-repository tool names (`external_action`, `model_inference`,
`wikipedia_search`, `workspace_document_search`, and `http_read`) with explicit required/optional
fields, bounded text and source limits, control-character rejection, URL credential/fragment
rejection, and URL/host equality checks. Unknown tools and unexpected fields fail closed before
allowlist, risk, or approval decisions. Existing HTTPS, localhost-only HTTP, host allowlist, and
high-risk approval semantics remain unchanged.

Consequence:
Current runtime and Research Team callers have a typed, adversarially tested boundary. Adding a
new tool now requires a schema and policy test; a generalized external-tool registry and hosted
policy service remain deployment work.

---

## ADR-032 - Stable Terminal Error and Retry Contract

Status: Accepted

Reason:
Generic, Research Team, workflow, provider, and approval failures previously persisted compatible
but inconsistent JSON. Provider retryability could also be lost at the runtime boundary, leaving
the UI unable to distinguish a safe bounded retry from a permanent configuration or policy failure.

Decision:
All terminal run failures use a versioned payload with `schemaVersion`, `code`, `category`,
`message`, `retryable`, and redacted `details`. The shared contract classifies errors into stable
categories and preserves an explicit provider retryability decision. Legacy persisted errors are
normalized when returned by the API. Retry is accepted for cancelled runs and failed runs whose
terminal payload explicitly has `retryable: true`; other failed runs return a structured
`RUN_NOT_RETRYABLE` conflict. The UI exposes the category and retryability and only offers Retry
when the contract allows it.

Consequence:
Operators and clients have a deterministic, fail-closed retry decision without parsing exception
text or leaking credentials. Adding a new runtime failure must choose its category and retry
semantics; retry remains bounded by the existing attempt, runtime, and resource policies.

---

## ADR-033 - Opt-In Evaluation Gates for Version Publishing

Status: Accepted

Reason:
Evaluation configuration was persisted and displayed, but publishing could not require a
measurable quality signal before an immutable version became active. A gate must be bounded and
backwards-compatible with existing deterministic/local agents that do not configure one.

Decision:
Support an optional `evaluation_config.publish_gate` object with only `min_evaluations` (1--100),
`min_score` (0--100), and `require_passed` fields. When configured, publishing queries only
completed runs for the exact version and workspace, examines the most recent bounded window, and
rejects the publish with `VERSION_QUALITY_GATE` unless every required evaluation meets the score
and pass criteria. Rejections are recorded in actor audit history; the draft remains mutable and
unpublished. No gate is applied when the object is absent.

Consequence:
Operators can require recent, version-specific quality evidence without changing existing agent
defaults. Human review, independent golden datasets, and hosted provider quality evidence remain
separate release work; score thresholds use the existing normalized 0--100 persisted evaluation
scale.

---

## ADR-034 - Conditional Cross-Agent Workflow Routing

Status: Accepted

Reason:
The LangGraph adapter already validated bounded conditional DAGs for individual agent versions,
but the workflow registry only exposed linear or parallel agent lists. Persisting edges without
executing them would make the operator UI misleading and could silently skip intended specialists.

Decision:
Workflow registry edges use stable published agent IDs as node IDs and are allowed only for
sequential orchestration. The API validates the edge list with the existing bounded compiler
before persistence and before a run starts. The workflow worker compiles the same graph, selects a
conditional edge from the explicit run `route` or `sharedContext.route`, persists the next node in
the parent checkpoint, and keeps the existing linear behavior when no edges are configured.
Parallel fan-out remains an explicit all-agents mode and rejects conditional edges.

Consequence:
Operators can build and run bounded route-specific multi-agent workflows without manual JSON/API
calls, while invalid cycles, disconnected nodes, ambiguous defaults, and mode mismatches fail
closed. Route selection is intentionally explicit and does not infer conditions from arbitrary
model output; richer dynamic routing remains a future, separately authorized decision.

---

## ADR-035 - SQL-Backed LangGraph Checkpoints

Status: Accepted

Reason:
The bounded LangGraph adapter compiled graphs correctly, but LangGraph's own state snapshots were
not persisted. The control-plane `Run.checkpoint` was durable, yet a recreated graph could not
inspect the LangGraph checkpoint chain after a process restart.

Decision:
Implement a small SQLAlchemy-backed `BaseCheckpointSaver` using the primary database. Each generic
or workflow run uses its run ID as the LangGraph `thread_id`; checkpoint snapshots, metadata,
parent IDs, channel versions, and pending writes are stored in a bounded JSON row set. The saver
is optional during definition validation, is enabled only for runtime execution, and rejects
non-JSON state rather than silently dropping it. The existing `Run.checkpoint` remains the
authoritative retry/lease record, while the LangGraph table provides graph-native state recovery
and inspection.

Consequence:
A fresh process can construct a new compiled graph and read the latest state for an unfinished
run without in-memory state. The adapter remains intentionally small and run-scoped; managed
multi-node locking, retention/pruning policy, and provider-specific checkpoint encryption remain
deployment follow-ups.

---

## ADR-036 - Bounded LangGraph Checkpoint Retention

Status: Accepted

Reason:
LangGraph writes several internal snapshots for each bounded graph invocation. Without a
retention rule, a long-lived service could grow the checkpoint table indefinitely even though the
runtime only needs the latest state for restart recovery.

Decision:
`SQLAlchemyCheckpointSaver` keeps at most 512 snapshots per run and checkpoint namespace by
default, which covers the current 100-node graph and bounded superstep limits. The constructor
accepts a smaller positive cap for isolated deployments/tests, rejects caps above the safe global
bound, and exposes explicit `keep_latest` and `delete` pruning strategies. The saver retains
JSON-compatible primitive state only; future DeltaChannel or encrypted checkpoint formats must
define their own ancestor-preserving retention policy before being enabled.

Consequence:
Checkpoint storage is bounded by default and the latest snapshot remains recoverable after
automatic pruning. Retention is local and run-scoped; managed multi-node locking, encrypted
retention, and provider-specific checkpoint lifecycle controls remain release follow-ups.

---

## ADR-037 - Bounded Artifact Byte-Range Downloads

Status: Accepted

Reason:
Artifact downloads were bounded and checksum-verified, but large reports could only be fetched
as a complete body. Operators and resumable clients need standards-compatible partial reads without
weakening workspace authorization or artifact integrity checks.

Decision:
The audited artifact endpoint accepts one `bytes=` range and supports explicit, open-ended, and
suffix forms. The service still loads and verifies the complete bounded artifact (maximum 2 MiB)
before slicing, then returns `206` with `Content-Range`, `Accept-Ranges`, and partial
`Content-Length`. Multiple, malformed, and unsatisfiable ranges fail closed with a structured
`416` response and `Content-Range: bytes */size`. Full downloads remain `200` and preserve the
existing checksum/size headers. The same behavior applies to inline and S3-compatible artifacts;
managed object-store lifecycle, encryption, and true streaming remain deployment work.

Consequence:
Clients can resume bounded artifact reads while every response remains tied to an authorized,
checksum-verified artifact. The implementation intentionally avoids unbounded buffering or
multi-range multipart responses; future larger artifacts require a separately reviewed streaming
adapter.

---

## ADR-038 - Run-Scoped External Action Idempotency

Status: Accepted

Reason:
Run creation already accepted an idempotency key, but an approved protected action could be
entered again when a failed run resumed from its execute checkpoint. Repeating a side effect after
a worker crash or bounded retry is unsafe even when the approval is still valid.

Decision:
Persist one `ExternalAction` reservation for each `(run, node, action)` using a stable
`run:node:action` idempotency key that excludes the retry attempt. The policy gateway and approval
check always run before reservation. A completed reservation is reported as a keyed
`external_action.deduplicated` event on a retry; an unresolved reservation fails closed with a
bounded, retryable `EXTERNAL_ACTION_IN_PROGRESS` error. New replay runs receive a new run ID and
therefore a new action key. Request metadata is recursively redacted, and reservation/completion
state is committed with the corresponding audited run event.

Consequence:
The current simulated external action cannot be duplicated by generic run retry and its state is
visible in the durable database. An interrupted real provider call remains deliberately
conservative: the unresolved reservation requires reconciliation or a separately authorized
replay, rather than silently repeating a potentially unsafe side effect. Managed multi-node
locking, provider-native idempotency keys, and external-action reconciliation remain deployment
work.

---

## ADR-039 - Bounded Resumable SSE Connections

Status: Accepted

Reason:
The run stream already persisted cursor-ordered events and heartbeats, but a browser reconnect
could not use the standard `Last-Event-ID` header. A single poll also loaded every event after the
cursor, allowing a busy run to create an unnecessarily large response and leaving proxy buffering
behavior implicit.

Decision:
The stream accepts a non-negative `Last-Event-ID` header and resumes from the greater of that
header and the explicit `after` query cursor. Each database poll is limited to 100 events and a
connection emits at most 1,000 events or remains open for 90 seconds. When the event window is
reached before a run is terminal, the server emits a standard SSE reconnect hint with a one-second
retry and the current cursor. Responses disable proxy transformation/buffering and expose
`X-Content-Type-Options: nosniff`. The web run and Research Team surfaces leave EventSource
reconnect enabled so the browser sends `Last-Event-ID`; bounded polling remains the fallback.

Consequence:
Busy runs cannot produce an unbounded per-poll response, and reconnects resume without duplicate
events under normal EventSource behavior. A proxy or client that drops the reconnect header can
still supply the explicit `after` cursor; malformed headers fail closed with `SSE_CURSOR_INVALID`.
Long-running streams may reconnect periodically by design, so consumers must treat the cursor as
the source of truth rather than connection lifetime.

---

## ADR-040 - Fail-Closed Release Readiness Evaluation

Status: Accepted

Reason:
The production-readiness score and hard-gate evidence were maintained in Markdown, but no
machine-checkable command prevented a release from treating a local staging candidate as a
production candidate.

Decision:
Add the dependency-free `scripts/production_readiness.py` evaluator and expose it as
`pnpm readiness:check`. It parses the score and hard-gate table in
`14-PRODUCTION-READINESS.md`, emits a compact JSON report, and exits non-zero unless the required
score (95 by default) is met and every hard gate starts with `Pass` or `Verified`. A
`--report-only` mode is available for local evidence collection and never changes the release
decision. Fixture tests cover passing, blocked, and malformed ledgers.

Consequence:
The current ledger is machine-reported as blocked at 86/100, making the remaining hosted identity,
infrastructure, security-review, and operations evidence explicit. The parser intentionally treats
`Hardened locally`, `Partial`, and `Blocked` as non-release statuses; changing that policy requires
new evidence and an ADR update rather than a silent text edit.

---

## ADR-041 - Lease-Aware Worker Recovery

Status: Accepted

Reason:
Worker startup recovery previously scanned all queued/running rows and could requeue a run still
owned by a healthy worker with an unexpired lease. That behavior could duplicate generic,
Research Team, or workflow execution in a multi-worker deployment.

Decision:
Centralize recovery candidate selection in `recovery_candidates()`. A row is eligible only when
it is queued/running and has no owner, no lease expiry, or an expiry earlier than the current UTC
time. Generic, Research, and workflow managers use the same predicate. The existing atomic
`claim_run` update remains the final ownership guard. A bounded Compose smoke restarts the worker
during a long generic run and requires exactly one recovery event and terminal completion; a
negative test proves an unexpired worker lease is not stolen.

Consequence:
Worker restarts recover stale work without interrupting a healthy peer, while queued rows remain
recoverable when Redis dispatch is unavailable. Lease-aware recovery is verified locally; managed
multi-node scheduler fairness, fencing tokens, and distributed checkpoint locking remain hosted
deployment work.

---

## ADR-042 - Local Proxy Evidence for Resumable SSE

Status: Accepted

Reason:
The SSE endpoint and browser clients already used durable cursors, but API TestClient and browser
checks did not exercise an HTTP intermediary that slows delivery and drops connections. Without that
boundary, reconnect correctness and duplicate/gap behavior remained only indirectly evidenced.

Decision:
Add the bounded `scripts/sse_proxy_smoke.py` command and `pnpm sse:proxy:smoke`. It runs a local
threaded reverse proxy that forwards only the SSE request, copies `Last-Event-ID`, writes small
chunks with a bounded delay, and lets the client close after a bounded event window. The client
reconnects at most eight times, enforces contiguous unique event sequences, and requires terminal
completion of a 60-node run. The command is local staging evidence and does not claim hosted ingress,
buffering, TLS, or multi-replica backpressure behavior.

Consequence:
The reconnect hard gate can be marked `Pass locally` with reproducible intermediary evidence while
the hosted ingress/proxy configuration and production backpressure test remain explicit release work.

---

## ADR-043 - Local OTLP Receipt Smoke

Status: Accepted

Reason:
API and worker OpenTelemetry instrumentation was present, but the Compose stack had no endpoint
override or end-to-end receipt check. A trace ID in a request log proved correlation locally but not
that an OTLP collector received spans from both processes.

Decision:
Expose an optional `OTEL_EXPORTER_OTLP_ENDPOINT` interpolation in the API and worker Compose
services. Add the bounded `scripts/otel_receipt_smoke.py` command and `pnpm otel:receipt:smoke`.
The command starts a local OTLP/HTTP protobuf collector, recreates API and worker with the endpoint,
executes a bounded run, requires spans from both `agent-os-api` and `agent-os-worker`, and restores
the no-export Compose configuration in a `finally` path. Payloads and waits are capped; no external
credentials are used.

Consequence:
Local collector receipt and API/worker service attribution are reproducibly verified. Hosted
collector availability, retention, alerting, TLS/authentication, and export-failure recovery remain
deployment gates and are not inferred from this smoke.

---

## ADR-044 - Bounded JWKS Rotation Verification

Status: Accepted

Reason:
OIDC-compatible validation already enforced issuer, audience, expiry, HTTPS, and host allowlisting,
but the existing tests covered cache construction rather than the rollover path when an issuer
introduces a new signing-key ID.

Decision:
Add a deterministic security test using real HS256 JWTs and a rotating PyJWT-client seam. The test
validates a token under key A, introduces key B as an unknown key ID and requires one bounded refresh,
validates key B on reuse without another refresh, and rejects an unknown key C with the generic 401
identity error. No network, credentials, or production key material are used.

Consequence:
The cache/refresh contract and fail-closed unknown-key behavior are verified locally. Hosted OIDC
provider rotation, JWKS availability, MFA, secret-manager delivery, and workspace-admin provisioning
remain release evidence requirements.

---

## ADR-047 - Supported Python and Dependency Warning Boundary

Status: Accepted

Reason:
The local interpreter was Python 3.14 while the repository resolved FastAPI 0.115.14 and emitted
both FastAPI's deprecated coroutine helper warning and LangGraph's Pydantic-v1 compatibility
warning. The production Dockerfiles and CI already target Python 3.12, but the package metadata did
not describe that supported-runtime boundary.

Decision:
Raise the FastAPI floor to 0.141, where the deprecated `asyncio.iscoroutinefunction` call is gone,
and raise the LangGraph floor to 1.2.11. Declare the supported API/worker interpreter range as
Python 3.11 through 3.13 in `apps/api/pyproject.toml`; the Dockerfiles and CI remain on Python 3.12.
Do not suppress the Pydantic warning or claim Python 3.14 support. A bounded import check with
warnings promoted to errors is part of the release evidence for the supported runtime.

Consequence:
Supported deployments no longer carry the FastAPI deprecation or LangGraph/Pydantic warning. A
developer running the source tree on Python 3.14 receives the package/runtime compatibility signal
instead of an unsafe silent downgrade; upgrading the LangGraph/Pydantic chain for 3.14 requires a
future dependency review and test milestone.

---

## ADR-048 - ESM-Compatible Shared Test Toolchain

Status: Accepted

Reason:
The shared package's Vitest 2.1.8 dependency resolved Vite 5.4.21 and emitted Vite's deprecated
CommonJS Node API warning during every workspace test run. The warning was repository-owned and
independent of the external `C:\Users\User\postcss.config.js` module-type warning.

Decision:
Upgrade the shared test dependencies to Vitest 3.2.4 and `@vitest/coverage-v8` 3.2.4, and add Vite
6.4.1 as the explicit compatible peer. Run `pnpm dedupe` so Vitest uses that Vite release. Keep the
repository's Node 20 engine and CI runtime; do not modify files outside this workspace to silence
the unrelated parent-directory PostCSS warning.

Consequence:
The shared test command no longer emits the Vite CJS API warning and remains lockfile-reproducible.
The parent-directory Node `MODULE_TYPELESS_PACKAGE_JSON` warning is recorded as external workspace
state and cannot be used as evidence of a repository defect or fixed by changing unrelated files.

---

## ADR-049 - Hashed Python Runtime Dependency Lock

Status: Accepted

Reason:
The API requirements file intentionally expresses bounded compatibility ranges, but resolving
those ranges during every image build could produce different transitive dependency graphs. The
JavaScript workspace already had a committed lockfile; the Python production images needed the
same reproducibility boundary without making the human-maintained input unreadable.

Decision:
Generate `apps/api/requirements.lock` with `uv pip compile` for Python 3.12 using universal
platform markers and hashes. API and worker Dockerfiles install that file with pip's
`--require-hashes` option. `requirements-dev.txt` includes the runtime lock so local and CI test
environments exercise the same runtime graph, while development tools remain separately bounded.
CI performs a hash-verified dry run of the runtime lock. Regeneration is an intentional review
step after changing `requirements.txt`; the generated lock is committed as release input.

Consequence:
Production image builds and CI now fail closed on an unexpected runtime artifact or transitive
version. The lock contains hashes for supported universal platform markers, while SBOM review,
license approval, provenance/signing, and hosted image/dependency policy remain release evidence
requirements.

---

## ADR-050 - Pinned CycloneDX Supply-Chain Evidence

Status: Accepted

Reason:
The runtime lock and image vulnerability scans verify package artifacts, but a release still needs
an inspectable inventory of the workspace and deployable images. The inventory must be reproducible
on the Windows development path and in Linux CI without relying on an unpinned local scanner.

Decision:
Use the pinned `aquasec/trivy:0.59.1` container to generate CycloneDX JSON for the workspace and
the API, worker, and web images. `scripts/sbom.ps1` writes bounded outputs below
`artifacts/sbom/`, excludes generated SBOMs from the filesystem scan, and exits 2 when Docker or
required images are unavailable. CI generates the same four files after its pinned vulnerability
scans and uploads them as an artifact.

Consequence:
Each local/CI image build can produce a reviewable component inventory without committing
generated artifacts. The SBOM is evidence, not approval: license policy, provenance/signing, and
hosted retention/review remain organization-controlled release requirements.

---

## ADR-051 - Fenced Worker Leases

Status: Accepted

Reason:
Worker ownership was represented by a worker ID and an expiry, which prevents most concurrent
claims but does not distinguish an old ORM worker from a successor after lease takeover. A stale
worker could otherwise attempt a heartbeat, append an event, or write terminal state after its
lease had expired.

Decision:
Add an internal, nullable `runs.lease_token` fencing value generated for every successful claim.
Heartbeat and release updates require the worker ID, token, and an unexpired lease; runtime event
appends and terminal transitions assert the same ownership before and immediately after the event
row obtains its run foreign-key lock. Recovery clears stale tokens, and SQLAlchemy bulk updates
disable in-memory evaluator synchronization so SQLite's naive timestamps cannot be compared with
UTC-aware values. The token is never returned by API schemas or serialized into events.

Consequence:
Local SQLite and PostgreSQL tests prove that a successor worker fences heartbeats, events, and
releases from the predecessor while the successor can continue audited execution. Multi-node
database locking, encrypted lease lifecycle, and hosted scheduler evidence remain release gates.

---

## ADR-052 - Fail-Closed Production Deployment Contract

Status: Accepted

Reason:
The local Compose stack intentionally contains development credentials and bundled dependencies,
while production requires external identity, managed data services, immutable images, secret
injection, and approved telemetry. Relying only on API startup validation leaves image and
deployment wiring errors to the hosting environment.

Decision:
Add a secret-safe `production_preflight.py` contract checker, a redacted
`deploy/production.env.example`, and `deploy/docker-compose.production.yml`. The preflight
requires secure production settings, worker execution, S3 artifacts, external JWT verification,
HTTPS telemetry, and immutable image digests; it emits only field-level errors. The production
template references external services and secret-managed environment injection and never bundles
PostgreSQL, Redis, MinIO, or an OTLP collector. Keep the development Compose stack unchanged.

Consequence:
Deployment configuration can be checked before a release job or hosted staging rollout without
printing credentials or claiming that infrastructure exists. Hosted identity, provider, backup,
collector, network, and security evidence remain organization-controlled release gates.

---

## ADR-053 - Artifact Server-Side Encryption Contract

Status: Accepted

Reason:
Artifact checksums and bounded downloads protect integrity and resource use, but an S3-compatible
upload without an explicit encryption request leaves at-rest protection to an undocumented bucket
default.

Decision:
Production configuration must select `AES256` provider-managed encryption or `aws:kms` with an
explicit KMS key ID. The storage adapter sends the corresponding `ServerSideEncryption` and,
when applicable, `SSEKMSKeyId` headers on every upload. Development and MinIO test paths may omit
the setting; production startup fails closed when it is missing or contradictory.

Consequence:
The application expresses an auditable encryption-at-rest contract and tests the exact upload
request without logging credentials. Managed key policy, rotation, retention, and recovery
evidence remain provider-controlled release requirements.

---

## ADR-054 - Production Model Transport Must Use HTTPS

Status: Accepted

Reason:
Local development needs a loopback HTTP exception for fake or sidecar model transports, but
carrying that exception into production would permit an unencrypted model boundary.

Decision:
Keep localhost HTTP available in development and tests. When `APP_ENV` is `production` or `prod`,
both the `PolicyGateway` and the OpenAI-compatible provider adapter reject every non-HTTPS model
endpoint, including loopback addresses. HTTPS endpoints still require the configured model host
allowlist before a call is emitted.

Consequence:
Production model transport fails closed at both authorization and adapter layers, with focused
negative tests. Hosted provider TLS, certificate, and network-policy evidence remain deployment
responsibilities.

---

## ADR-055 - Separate Worker Heartbeat Readiness

Status: Accepted

Reason:
The API liveness probe can succeed while a separate worker is stopped, leaving queued work
unprocessed even though an orchestrator considers the deployment healthy.

Decision:
Worker processes refresh a configurable Redis key with a 5–120 second TTL. `/ready` checks that
marker whenever `EXECUTION_MODE=worker`; `/health` remains liveness-only so the API can start before
the worker and avoid a dependency cycle. The heartbeat contains only an ephemeral worker ID and
is not a runtime audit event.

Consequence:
Local and production-like probes can distinguish API liveness from worker readiness and fail closed
after a bounded worker outage. Multi-node scheduler ownership and hosted orchestration evidence
remain separate release requirements.

---

## ADR-056 - Production Generic Versions Require Provider-Backed Models

Status: Accepted

Reason:
The deterministic runtime is useful for development and for the intentionally deterministic
Research Team synthesis contract, but allowing it for arbitrary production agents would make a
successful run look like real model execution without provider, billing, or quality evidence.

Decision:
When `APP_ENV` is `production` or `prod`, version validation rejects generic versions whose model
provider is missing or deterministic. Supported provider-backed values are the bounded
OpenAI-compatible adapters. The explicit `research_team_role` workflow kind is exempt so the
existing five-role Research Team remains available and its separate quality/evidence contract is
preserved.

Consequence:
Production publication fails closed before a generic deterministic run can be created. Provider
credentials, hosted billing reconciliation, and independent quality datasets remain deployment
and release evidence requirements.

---

## ADR-057 - Production Generic Versions Require Quality Evidence

Status: Accepted

Reason:
A provider-backed model alone does not prove output quality. Optional deterministic evaluation or
an empty publish gate would let a production version bypass recent quality evidence.

Decision:
Generic versions validated in `production` or `prod` must use model-backed evaluation and define a
publish gate with recent evaluations that must pass. Any evaluation override must also name a
supported provider-backed model. The explicit Research Team role remains exempt because its
deterministic cited-quality contract is validated separately.

Consequence:
Production publication fails closed until model quality evidence satisfies the declared gate.
Hosted provider quality, human review, billing reconciliation, and independent golden datasets
remain release evidence requirements.

---

## ADR-058 - Explicit Hosted Browser-Test Origins

Status: Accepted

Reason:
The local Playwright harness intentionally starts isolated API/web servers, but staging evidence
must exercise the deployed web and API origins rather than silently testing localhost.

Decision:
Keep localhost defaults for local and Compose tests. When `STAGING_E2E=1`, Playwright starts no
servers and uses `E2E_BASE_URL` for browser navigation plus `E2E_API_URL` for direct API setup in
the workflow test. Hosted runs must provide approved HTTPS origins and staging identity/session
configuration; example and loopback origins are not production evidence.

Consequence:
The same 13-test suite can be run against a real staging deployment without changing test logic,
while local reproducibility and the clean-database visual baseline remain intact.

---

## ADR-059 - Ephemeral Authentication for Hosted E2E

Status: Accepted

Reason:
Hosted staging must keep `AUTH_REQUIRED=true`, but the browser suite needs a controlled identity
for API setup and UI calls. Embedding credentials in the repository or a public web build would be
unsafe.

Decision:
Playwright may receive a short-lived `E2E_AUTH_TOKEN` and optional `E2E_WORKSPACE_ID` through the
test runner environment. It injects them as request headers only during the run; local defaults
remain unauthenticated development mode. CI/staging secret storage and token issuance remain
outside the repository.

Consequence:
The same browser suite can authenticate a hosted staging session without persisting credentials,
while production identity remains an external OIDC/MFA responsibility.

---

## ADR-060 - Edge-Issued HttpOnly Session Cookie Transport

Status: Accepted

Reason:
Production API authentication requires an external OIDC/MFA identity, but the browser UI must be
able to load API resources and reconnect to run SSE streams without placing bearer tokens in
JavaScript-accessible storage. The checked-in app does not own an identity provider or a login
callback, so it needs a provider-agnostic transport boundary.

Decision:
The API accepts an OIDC-validated bearer token from the configured `AUTH_SESSION_COOKIE_NAME`
cookie when no Authorization header is present. The default name is `agent_os_session`; production
startup rejects an empty configured name. The web API helper uses `credentials: include`, and run
and Research Team EventSource connections use `withCredentials: true`. An edge or identity proxy
must issue and clear the cookie with `Secure` and `HttpOnly`, choose an appropriate `SameSite` and
`Domain`, and configure credentialed CORS for the approved web origin.

Consequence:
The browser core journey works with an external session boundary while bearer-token and local
development behavior remain unchanged. Agent OS never creates, refreshes, logs, or exposes the
session cookie. Hosted IdP, MFA, cookie policy, CSRF strategy, secret-manager rotation, and staging
evidence remain deployment responsibilities.

---

## ADR-061 - Origin Check for Credentialed Session Mutations

Status: Accepted

Reason:
An HttpOnly cookie prevents JavaScript token theft but is automatically attached by browsers. A
cross-site form or fetch could otherwise attempt a state-changing API request with the user's
session, even though the API has no login UI or CSRF token endpoint.

Decision:
In production, `RequestGuardMiddleware` rejects POST, PUT, PATCH, and DELETE requests carrying the
configured session cookie unless the `Origin` header matches the origin derived from `APP_URL`.
Missing and mismatched origins return the generic `CSRF_ORIGIN_FORBIDDEN` error before routing or
authentication. Production CORS allows only the configured application origin; local development
retains the localhost convenience origin. Bearer-only API clients are not forced to send an Origin
header because they do not rely on ambient browser credentials.

Consequence:
Credentialed browser mutations fail closed against cross-site origins while the existing API and
CLI bearer contract remains compatible. This is an origin defense-in-depth boundary, not a
replacement for the identity edge's `Secure`/`HttpOnly`/`SameSite` cookie settings, CSRF review,
MFA, or hosted security testing.

---

## ADR-062 - One-Shot Production Migration Service

Status: Accepted

Reason:
Running Alembic from every API replica couples schema mutation to web-server startup and can
create concurrent migration races during a rolling deployment. Production releases need an
explicit, observable failure boundary before any API instance accepts traffic.

Decision:
The production Compose contract defines a one-shot `migrate` service using the API image and
secret-managed environment. It runs `alembic upgrade head` once with `restart: "no"`. API
services depend on `service_completed_successfully` for that job and run only Uvicorn; workers
continue to depend on API health. The production preflight validates this structure without
printing environment values.

Consequence:
Migration failure blocks API startup and is visible as a release failure, while API replicas no
longer race on schema changes. Local development Compose may retain its simpler API-startup
migration because it is a single-instance smoke stack; hosted deployments must use the production
contract and an approved release-job/backup procedure.

---

## ADR-063 - Guarded Hosted E2E Evidence Workflow

Status: Accepted

Reason:
The browser suite supports explicit staging origins and ephemeral identity, but a local run cannot
prove hosted TLS, ingress, identity, or deployment behavior. Credentials must not be committed or
silently used by ordinary CI runs.

Decision:
The CI workflow exposes an explicit `workflow_dispatch` boolean input, `run_hosted_e2e`. Only when
that input is true does a separate `staging`-environment job run Playwright with `STAGING_E2E=1`.
The job reads HTTPS web/API origins from environment variables and a short-lived bearer/workspace
identity from environment secrets, validates their presence and origins without printing values,
and runs the existing suite unchanged. The default push/pull-request workflow never requests or
uses hosted credentials.

Consequence:
Hosted evidence can be collected reproducibly once an operator configures the staging environment,
while local CI remains credential-free. A successful workflow run is required before the readiness
ledger may mark hosted E2E or identity gates as final `Pass`/`Verified`.

---

## ADR-064 - Runtime API Proxy for Immutable Web Images

Status: Accepted

Reason:
The browser client previously received `NEXT_PUBLIC_API_URL` at build time. That allows a local
or staging origin to be embedded in an image that is later promoted to another environment, which
breaks the browser journey and can leak deployment topology. A runtime-only container setting is
needed without rebuilding the client for every origin.

Decision:
The web client uses relative `/api/*` paths by default. A dynamic Next.js catch-all route proxies
those requests to the runtime `API_URL`, forwarding cookies, `Origin`, authorization, query
parameters, and streaming response bodies. The proxy removes hop-by-hop headers, uses no-store
fetching, returns a structured 502 on upstream failure, and enforces a 10 MiB request-body cap.
Production web images set `NEXT_PUBLIC_API_URL` to an empty value during the build; deployment
configuration supplies only the runtime `API_URL`.

Consequence:
One immutable web image can serve multiple approved origins and preserves credentialed session
cookies and SSE through the same-origin boundary. The proxy is a bounded transport adapter, not an
identity or policy bypass: the API still authenticates, checks origins, and authorizes every
request. Hosted ingress, TLS, timeout, and backpressure evidence remain deployment gates.
