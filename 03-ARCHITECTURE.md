# Agent OS — Architecture

## High-Level Architecture

```text
                    ┌──────────────────┐
                    │     Agent OS     │
                    │     Frontend     │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │    API Layer     │
                    └────────┬─────────┘
                             │
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│ Agent Registry │  │ Run Controller │  │ Approval Inbox │
└────────────────┘  └───────┬────────┘  └────────────────┘
                            │
                            ▼
                   ┌──────────────────┐
                   │  Policy Gateway  │
                   └────────┬─────────┘
                            │
                            ▼
                   ┌──────────────────┐
                   │ LangGraph Runtime│
                   └────────┬─────────┘
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
          Models           Tools          Memory
             │              │              │
             └──────────────┼──────────────┘
                            ▼
                   ┌──────────────────┐
                   │   Event Stream   │
                   └────────┬─────────┘
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
    Observability       Evaluation        Persistence
```

## Control Plane vs Runtime

### Control Plane
Defines:
- agents,
- versions,
- permissions,
- workflows,
- schedules,
- policies,
- evaluations.

### Runtime
Executes:
- graph,
- tools,
- models,
- state transitions,
- checkpoints,
- approvals.

Do not couple the UI directly to LangGraph internals.

Create a stable internal runtime interface so LangGraph can be replaced later.

## Runtime Adapter Interface

```text
start_run()
pause_run()
resume_run()
cancel_run()
retry_node()
resume_from_checkpoint()
get_state()
stream_events()
```

## Architectural Rule

Agent definitions are immutable once a version is published.

Changes create a new version.
Runs always reference the exact agent version used.
