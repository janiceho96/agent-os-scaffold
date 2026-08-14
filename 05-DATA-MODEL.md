# Agent OS — Data Model

## Agent

```ts
type Agent = {
  id: string
  slug: string
  name: string
  description: string
  category?: string
  status: "active" | "disabled" | "draft"
  currentVersionId?: string
  createdAt: string
  updatedAt: string
}
```

## Agent Version

```ts
type AgentVersion = {
  id: string
  agentId: string
  version: string
  purpose: string
  instructions: string
  inputSchema: object
  outputSchema?: object
  workflowDefinition: object
  toolPolicy: object
  modelConfig: object
  memoryConfig?: object
  evaluationConfig?: object
  immutable: boolean
  createdAt: string
}
```

## Run

```ts
type Run = {
  id: string
  agentId: string
  agentVersionId: string
  status:
    | "queued"
    | "running"
    | "waiting_approval"
    | "paused"
    | "completed"
    | "failed"
    | "cancelled"
  input: object
  contextSnapshotId?: string
  startedAt?: string
  completedAt?: string
  totalCost?: number
  totalTokens?: number
}
```

## Run Event

```ts
type RunEvent = {
  id: string
  runId: string
  sequence: number
  type: string
  timestamp: string
  payload: object
}
```

## Approval

```ts
type Approval = {
  id: string
  runId: string
  nodeId?: string
  actionType: string
  actionPreview: object
  riskLevel: "low" | "medium" | "high" | "critical"
  status: "pending" | "approved" | "rejected" | "expired"
  requestedAt: string
  resolvedAt?: string
  resolvedBy?: string
}
```

## Evaluation

```ts
type Evaluation = {
  id: string
  runId: string
  evaluator: string
  metric: string
  score?: number
  passed?: boolean
  feedback?: string
  createdAt: string
}
```

## Artifact

```ts
type Artifact = {
  id: string
  runId: string
  type: "text" | "json" | "table" | "file" | "image" | "report"
  name: string
  uri?: string
  metadata?: object
  createdAt: string
}
```
