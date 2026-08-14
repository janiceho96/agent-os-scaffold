# Agent OS — Technical Requirements Document

## 1. System Goal

Provide a reliable control plane and runtime interface for AI agents.

## 2. Main Components

1. Web UI
2. API Gateway
3. Agent Registry
4. Workflow Runtime
5. Policy Gateway
6. Event Stream
7. Persistence Layer
8. Artifact Store
9. Evaluation Service
10. Observability Service

## 3. Frontend

Recommended:
- Next.js
- React
- TypeScript
- Tailwind CSS
- React Flow
- TanStack Query
- Zod
- WebSocket/SSE client

Main routes:

- `/`
- `/agents`
- `/agents/[agentId]`
- `/agents/[agentId]/run`
- `/runs`
- `/runs/[runId]`
- `/approvals`
- `/workflows`
- `/evaluations`
- `/knowledge`
- `/connections`
- `/settings`

## 4. Backend

Choose one:
- FastAPI + Python, preferred if LangGraph runtime is Python.
- Node.js + TypeScript, preferred if full-stack TS consistency matters.

Backend responsibilities:
- auth,
- agent registry,
- run creation,
- execution orchestration,
- event ingestion,
- persistence,
- permissions,
- approvals,
- evaluations,
- artifacts.

## 5. Database

PostgreSQL.

Primary entities:
- users,
- agents,
- agent_versions,
- workflows,
- runs,
- run_events,
- node_runs,
- tool_calls,
- approvals,
- artifacts,
- evaluations,
- context_sources,
- memories,
- connections.

## 6. Realtime

Preferred MVP:
- Server-Sent Events for run progress.

Upgrade:
- WebSockets if bidirectional control becomes necessary.

## 7. Queue

Use queue for long-running work.

Options:
- Redis + BullMQ
- Redis + Celery
- managed background jobs

Required:
- retries,
- timeout,
- cancellation,
- deduplication,
- lease/heartbeat.

## 8. Runtime

LangGraph recommended.

Runtime must support:
- checkpointing,
- resumability,
- node-level state,
- human-in-the-loop,
- retries,
- durable execution,
- structured state.

## 9. Event Model

Every meaningful action emits an event.

Examples:
- run.created
- run.queued
- run.started
- node.started
- node.completed
- tool.started
- tool.completed
- approval.requested
- approval.approved
- approval.rejected
- evaluation.started
- evaluation.completed
- run.failed
- run.completed
- run.cancelled

## 10. API Requirements

All write operations must be:
- authenticated,
- authorized,
- validated,
- idempotent where possible,
- auditable.

## 11. Performance Targets

MVP:
- dashboard API p95 < 500 ms,
- run event propagation < 2 s,
- run start acknowledgement < 1 s,
- pagination for historical data,
- asynchronous execution for agent workloads.

## 12. Reliability

- persist run state before external side effects,
- checkpoint after meaningful nodes,
- retries use bounded exponential backoff,
- do not retry unsafe side effects blindly,
- every external write gets an idempotency key where supported.
