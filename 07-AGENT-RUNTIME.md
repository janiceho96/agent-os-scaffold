# Agent OS — Agent Runtime Specification

## Runtime State Machine

```text
QUEUED
  ↓
RUNNING
  ├──→ WAITING_APPROVAL
  │        ↓
  │      RUNNING
  │
  ├──→ PAUSED
  │        ↓
  │      RUNNING
  │
  ├──→ FAILED
  │        ↓
  │      RETRY
  │        ↓
  │      RUNNING
  │
  ├──→ CANCELLED
  │
  └──→ COMPLETED
```

## Standard Agent Graph

```text
START
↓
Validate Input
↓
Build Context
↓
Plan
↓
Execute
↓
Verify
↓
Evaluate
↓
if score < threshold → Revise
↓
Finalize Artifact
↓
END
```

## Node Contract

Each node should expose:

```ts
type NodeResult = {
  status: "success" | "failure" | "waiting_approval"
  output?: unknown
  error?: {
    code: string
    message: string
    retryable: boolean
  }
  events: RunEvent[]
  checkpoint?: unknown
}
```

## Required Runtime Features

- deterministic state transitions,
- durable checkpoints,
- cancellation,
- bounded retries,
- node-level timeout,
- run-level timeout,
- approval interrupts,
- structured errors,
- event emission,
- cost accounting.

## Retry Policy

Default:
- model transient failure: max 3
- HTTP 429/5xx: max 3
- schema validation failure: max 1 repair attempt
- unsafe side effect: never auto-retry unless idempotent
- human rejection: no retry without new instruction

## Terminal Conditions

Every workflow must define:
- success condition,
- failure condition,
- maximum iterations,
- maximum runtime,
- maximum cost,
- escalation condition.

No unbounded loops.
